---
title: "OpenWrt 25.12: Guest Wi-Fi with an Accept Portal and Speed Limits"
description: Create an isolated guest Wi-Fi network on OpenWrt with an openNDS click-to-continue portal and per-device speed limits.
weight: 9
categories: [tutorial]
tags: [openwrt, opennds, wifi, networking, firewall, captive-portal]
---

This creates a separate **GuestWiFi** network where visitors must click **Accept/Continue** before accessing the Internet.

**Result:**

- Your existing main Wi-Fi stays unchanged.
- Guests cannot access your main LAN or router administration.
- Each guest device gets approximately **10 Mbps download / 2 Mbps upload**.
- Authentication expires after **24 hours**.

## 1. Check prerequisites and back up

This guide assumes:

- OpenWrt is acting as a **router**, not a dumb/bridged AP.
- Internet access uses an existing `wan` firewall zone with masquerading enabled.
- `192.168.50.0/24` is unused by your other networks.
- This is a fresh guest/openNDS setup; the configuration names below do not already exist.
- You use the normal OpenWrt DNS/DHCP service.

Run commands over SSH from your **main LAN**, preferably using Ethernet.

```sh
# Create a backup; download this file somewhere safe.
sysupgrade -b /tmp/before-guest-portal.tar.gz

# Find available Wi-Fi radios.
uci show wireless | grep '=wifi-device'
```

Below, replace `radio0` with your chosen radio if needed. Do not modify your existing Wi-Fi interfaces.

## 2. Create the guest network and Wi-Fi

```sh
uci batch <<'EOF'
set network.br_guest='device'
set network.br_guest.type='bridge'
set network.br_guest.name='br-guest'
set network.br_guest.bridge_empty='1'

set network.guest='interface'
set network.guest.device='br-guest'
set network.guest.proto='static'
set network.guest.ipaddr='192.168.50.1'
set network.guest.netmask='255.255.255.0'
set network.guest.delegate='0'

set dhcp.guest='dhcp'
set dhcp.guest.interface='guest'
set dhcp.guest.start='100'
set dhcp.guest.limit='100'
set dhcp.guest.leasetime='1h'
set dhcp.guest.ignore='0'
set dhcp.guest.ra='disabled'
set dhcp.guest.dhcpv6='disabled'
set dhcp.guest.ndp='disabled'

set wireless.guest_ap='wifi-iface'
set wireless.guest_ap.device='radio0'
set wireless.guest_ap.mode='ap'
set wireless.guest_ap.network='guest'
set wireless.guest_ap.ssid='GuestWiFi'
set wireless.guest_ap.encryption='none'
set wireless.guest_ap.isolate='1'
set wireless.guest_ap.disabled='0'
EOF
```

This creates an **open SSID**, with client isolation on that AP interface. The guest network is deliberately IPv4-only.

**An acceptance portal does not encrypt Wi-Fi traffic.** You can optionally configure WPA2/WPA3 on the guest SSID as well; visitors would enter the Wi-Fi password before seeing the portal.

## 3. Configure guest isolation and Internet access

Allow guests to use DHCP, router DNS, and the portal—but not SSH or LuCI. Forward guest Internet traffic only to WAN.

```sh
uci batch <<'EOF'
set firewall.guest='zone'
set firewall.guest.name='guest'
add_list firewall.guest.network='guest'
set firewall.guest.input='REJECT'
set firewall.guest.output='ACCEPT'
set firewall.guest.forward='REJECT'

set firewall.guest_wan='forwarding'
set firewall.guest_wan.src='guest'
set firewall.guest_wan.dest='wan'

set firewall.guest_dhcp='rule'
set firewall.guest_dhcp.name='Allow-Guest-DHCP'
set firewall.guest_dhcp.src='guest'
set firewall.guest_dhcp.proto='udp'
set firewall.guest_dhcp.dest_port='67'
set firewall.guest_dhcp.family='ipv4'
set firewall.guest_dhcp.target='ACCEPT'

set firewall.guest_dns='rule'
set firewall.guest_dns.name='Allow-Guest-DNS'
set firewall.guest_dns.src='guest'
set firewall.guest_dns.proto='tcp udp'
set firewall.guest_dns.dest_port='53'
set firewall.guest_dns.family='ipv4'
set firewall.guest_dns.target='ACCEPT'

set firewall.guest_portal='rule'
set firewall.guest_portal.name='Allow-Guest-Portal'
set firewall.guest_portal.src='guest'
set firewall.guest_portal.proto='tcp'
set firewall.guest_portal.dest_port='2050'
set firewall.guest_portal.family='ipv4'
set firewall.guest_portal.target='ACCEPT'

set firewall.@defaults[0].flow_offloading='0'
set firewall.@defaults[0].flow_offloading_hw='0'

commit network
commit dhcp
commit wireless
commit firewall
EOF

/etc/init.d/network reload
/etc/init.d/dnsmasq restart
/etc/init.d/odhcpd restart
/etc/init.d/firewall restart
wifi reload
```

**Do not add guest-to-LAN forwarding.** Reloading Wi-Fi may briefly disconnect your existing wireless clients. Disabling flow offloading is router-wide and can reduce maximum routing throughput on some devices.

**Test now:** connect to `GuestWiFi` with mobile data disabled. Internet should work, but your main LAN devices and router administration should be inaccessible.

## 4. Install and configure openNDS

OpenWrt 25.12 uses **`apk`**, not `opkg`. Basic click-to-continue does not require replacing your existing `dnsmasq` with `dnsmasq-full`.

```sh
apk update
apk add opennds
/etc/init.d/opennds stop
```

Configure immediately after installation: some versions initially default to protecting `br-lan`.

```sh
uci batch <<'EOF'
set opennds.@opennds[0].enabled='1'
set opennds.@opennds[0].gatewayinterface='br-guest'
set opennds.@opennds[0].gatewayname='Guest Portal'
set opennds.@opennds[0].login_option_enabled='1'
set opennds.@opennds[0].sessiontimeout='1440'

set opennds.@opennds[0].downloadrate='10000'
set opennds.@opennds[0].uploadrate='2000'
set opennds.@opennds[0].ratecheckwindow='2'
set opennds.@opennds[0].downloadquota='0'
set opennds.@opennds[0].uploadquota='0'

set opennds.@opennds[0].users_to_router_passthrough='1'
set opennds.@opennds[0].auto_run='1'

commit opennds
EOF

/etc/init.d/opennds enable
/etc/init.d/opennds restart
```

Notes:

- Mode `1` enables the built-in **click-to-continue** pages.
- `sessiontimeout` is in **minutes**.
- Rates are in **kilobits per second**, applied **per device**, with short bursts possible.
- Data quotas are disabled: guests are speed-limited, not given a total data allowance.
- `auto_run` is required by newer openNDS releases; older versions do not use it.
- Router-access passthrough makes the firewall rules above authoritative. **Do not copy that setting onto a management-LAN portal without appropriate firewall allowances.**

## 5. Test the finished setup

On a phone connected to `GuestWiFi`, with mobile data temporarily disabled:

1. Look for **“Sign in to Wi-Fi network.”**
2. If no prompt appears, open **http://neverssl.com** explicitly.
3. Confirm Internet access is blocked before acceptance.
4. Click **Accept/Continue** and confirm Internet works.
5. Confirm main LAN devices, SSH, and LuCI remain inaccessible.
6. Run a speed test; expect roughly **10 Mbps down / 2 Mbps up**.

Do **not** whitelist Apple/Google connectivity-check sites just to trigger the popup—allowing their checks through can prevent captive-portal detection.

## Everyday management

```sh
# Portal status and clients.
ndsctl status
ndsctl clients

# Troubleshooting logs.
logread -e opennds

# Restart after changing settings.
/etc/init.d/opennds restart

# Force a test device to authenticate again.
ndsctl deauth aa:bb:cc:dd:ee:ff
```

To change speeds later:

```sh
# Example: 5 Mbps download, 1 Mbps upload per device.
uci set opennds.@opennds[0].downloadrate='5000'
uci set opennds.@opennds[0].uploadrate='1000'
uci commit opennds
/etc/init.d/opennds restart
```

Test with a freshly authenticated session after changing limits.

{{< details summary="Limitations and LuCI management" >}}

- **Limits are per device, not shared.** Five devices could collectively use around 50 Mbps down and 10 Mbps up with this configuration. A shared guest-network cap requires additional traffic shaping.
- **Acceptance is remembered for the session**, so reconnecting does not necessarily show the portal again.
- **Automatic popups are client-dependent.** Plain HTTP is the fallback; never bypass HTTPS certificate warnings.
- **Stopping openNDS is not a reliable way to block guests.** Once its rules are removed, ordinary guest-to-WAN forwarding may allow Internet without acceptance. Disable the guest SSID if you need to take it offline.
- **There is no official `luci-app-opennds`.** Use LuCI for Wi-Fi, interfaces, firewall settings, and service control; use SSH/UCI or `/etc/config/opennds` for portal settings.
- This setup discourages bandwidth hogging; it is not strong identity-based authentication.

{{< /details >}}

**References:** [openNDS configuration](https://opennds.readthedocs.io/en/latest/config.html) · [Rate limits and quotas](https://opennds.readthedocs.io/en/latest/traffic.html)
