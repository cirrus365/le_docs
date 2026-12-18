---
title: Remote LUKS Unlock on Fedora 45 with dracut-sshd
description: How to unlock an encrypted Fedora root partition over SSH after a reboot, using dracut-sshd in the initramfs with early-boot networking and a dedicated host key.
weight: 4
categories: [tutorial]
tags: [fedora, luks, dracut, ssh, encryption, security, linux]
---

## Overview

Fedora normally asks for the LUKS passphrase on the physical console. With
`dracut-sshd`, the initramfs instead starts an SSH server before the root
filesystem is mounted, so you can SSH in after a reboot and type the passphrase
from anywhere. This guide sets up early-boot networking, a dedicated host key,
and the `root` account changes needed to make key-based login work in the
initramfs.

**Stack:** dracut-sshd (SSH server in the initramfs) · NetworkManager (early-boot
networking) · LUKS (disk encryption)

**How it reaches the network:** the box has a wired Ethernet connection with DHCP
and a reserved lease, so it keeps the same LAN IP across reboots. It also works
over a Tailscale subnet router, because you connect to the box's LAN IP either
directly or through the subnet route.

{{% callout warning %}}
Keep a monitor and keyboard handy for the first test. If early-boot networking or
SSH fails, the passphrase prompt still appears only on the physical console.
{{% /callout %}}

### Prerequisites

- A Fedora machine with a LUKS-encrypted root partition.
- Wired Ethernet with DHCP.
- A reserved DHCP lease for the box, so the address it boots with is the address
  you connect to.
- Your client's SSH public key.

## 1. Install dracut-sshd and add your public key

```bash
sudo dnf install dracut-sshd
sudo install -d -m 0755 /etc/dracut-sshd
sudoedit /etc/dracut-sshd/authorized_keys   # paste your client's PUBLIC key
sudo chmod 600 /etc/dracut-sshd/authorized_keys
```

Paste the **public** key of the client you will connect from — the contents of
`id_ed25519.pub` or similar, not the private key.

## 2. Create a dedicated early-boot host key

```bash
sudo ssh-keygen -t ed25519 -N '' -f /etc/ssh/dracut_ssh_host_ed25519_key
sudo ssh-keygen -lf /etc/ssh/dracut_ssh_host_ed25519_key.pub   # note the fingerprint
```

Note the fingerprint it prints — you will verify it on first connection.

{{% callout warning %}}
This key sits unencrypted in `/boot`, so anyone with access to that partition
could read it. Do not reuse your normal system host key; keep the early-boot
identity separate.
{{% /callout %}}

## 3. Enable early-boot networking

The initramfs needs both the `network-manager` and `sshd` dracut modules, plus
kernel arguments telling it to bring the network up:

```bash
printf '%s\n' 'add_dracutmodules+=" network-manager sshd "' \
  | sudo tee /etc/dracut.conf.d/90-remote-unlock.conf
sudo grubby --update-kernel=ALL --args="rd.neednet=1 ip=dhcp"
```

## 4. Let root accept key login in the initramfs

Fedora locks the `root` account with `!` in `/etc/shadow`, which makes the
initramfs `sshd` reject key logins even though no password is involved. Switch it
to `*`:

```bash
sudo grep '^root:' /etc/shadow | cut -d: -f1-2   # if it shows root:!
sudo usermod -p '*' root
```

{{% callout note %}}
`*` is not a password hash, so password login stays impossible. It only unblocks
key-based authentication, which is exactly what the initramfs `sshd` needs.
{{% /callout %}}

## 5. Rebuild the initramfs and verify

Rebuild the initramfs for the running kernel:

```bash
kernel=$(sudo grubby --default-kernel); ver=${kernel##*/vmlinuz-}
sudo dracut --force "/boot/initramfs-${ver}.img" "$ver"
```

Then verify everything actually landed in the image:

```bash
sudo lsinitrd -m "/boot/initramfs-${ver}.img" | grep -E 'sshd|network-manager'
sudo lsinitrd -f etc/ssh/ssh_host_ed25519_key.pub "/boot/initramfs-${ver}.img" | ssh-keygen -lf -
sudo lsinitrd -f root/.ssh/authorized_keys "/boot/initramfs-${ver}.img" | ssh-keygen -lf -
sudo grubby --info="$kernel" | grep args   # should include rd.neednet=1 ip=dhcp
```

The two fingerprint lines must match step 2 (host key) and step 1
(authorized_keys). If they do not, the image was built from the wrong files —
fix that before rebooting, because you only get one chance per boot.

## 6. Unlock after a reboot

Reboot the box, then connect from your client:

```bash
ssh -i ~/.ssh/<yourkey> -o IdentitiesOnly=yes -o HostKeyAlias=fedora-initramfs root@<FEDORA_LAN_IP>
systemd-tty-ask-password-agent
```

On first connection, verify the host fingerprint against the one you noted in
step 2. `systemd-tty-ask-password-agent` shows the pending passphrase prompt —
enter the LUKS passphrase. The session drops and the box continues booting.

## Notes

- **Unlock is not automatic.** After every reboot, anything that depends on the
  encrypted disk — for example Docker containers — waits until you enter the
  passphrase.
- **Rebuild after changes.** Re-run `dracut --force` after kernel updates, key
  changes, or `/etc/shadow` edits. Fedora normally rebuilds the initramfs for new
  kernels on its own, but re-check that your config is still in the image with
  the `lsinitrd` commands from step 5.
- **`Permission denied (publickey)`.** Check the `root:!` lock in `/etc/shadow`
  first (step 4). Other causes are covered in the
  [dracut-sshd FAQ](https://github.com/gsauthof/dracut-sshd#faq).
- **Host key warnings.** The `HostKeyAlias=fedora-initramfs` option keeps the
  early-boot identity separate from your normal SSH host key in
  `~/.ssh/known_hosts`, so the two different keys the same machine presents
  before and after boot do not trigger mismatch warnings.
