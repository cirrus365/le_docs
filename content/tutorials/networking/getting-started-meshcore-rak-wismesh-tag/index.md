---
title: Getting Started with MeshCore on the RAK WisMesh Tag
description: Flash a RAK WisMesh Tag as a Bluetooth companion node, connect the MeshCore app and test it on your local mesh.
weight: 8
categories: [tutorial]
tags: [meshcore, rakwireless, wismesh, lora, networking]
---

This tutorial sets up a RAK WisMesh Tag as a personal MeshCore companion node. You will use your phone to send and receive messages through the Tag. It will not be configured as a dedicated repeater.

## What you will need

- A RAK WisMesh Tag in the frequency variant appropriate for your local mesh.
- Its magnetic USB data and charging cable.
- A computer with a browser that supports Web Serial, such as Chrome or Edge.
- A phone with the MeshCore app.
- Internet access to download and flash the firmware.

{{% callout warning %}}
Flashing replaces the existing firmware. The optional erase step also removes stored data and the device's MeshCore identity, if it has one. Do not perform a full erase for a routine MeshCore update unless you are prepared to lose those settings.
{{% /callout %}}

## 1. Connect the Tag

Connect the magnetic cable to the Tag and plug it into your computer. Make sure the magnetic contacts are seated properly.

Open the [MeshCore Web Flasher](https://flasher.meshcore.io/), then:

1. Select **RAK WisMesh Tag** as the device.
2. Select **Companion (Bluetooth)** as the firmware role.

The companion build lets you use the Tag with the MeshCore phone app. Choose the repeater build only if you specifically want a dedicated repeater.

## 2. Enter DFU mode

DFU mode is the Tag's firmware-update mode.

In the flasher, click **Enter DFU mode** and grant access to the Tag's serial port if your browser asks. You may need to click **Enter DFU mode** again after granting permission.

If the web button does not work, the [WisMesh Tag setup guide](https://nodakmesh.org/setup/rak-wismesh-tag) describes quickly double-tapping the reset button to enter DFU mode manually.

## 3. Erase old firmware data (optional)

For a fresh setup where you want to clear the existing data:

1. With the Tag in DFU mode, select **Erase Flash**.
2. Wait for the process to finish. The flasher installs a small erase firmware first, so do not disconnect the Tag while it is working.
3. Look for confirmation that the erase firmware was flashed and the flash erased.

This step is destructive. Skip it for a routine MeshCore firmware update if you want to keep your identity and settings.

## 4. Flash MeshCore

After erasing, the Tag may need to enter DFU mode again before the MeshCore firmware can be installed. If the flasher prompts you, use **Enter DFU mode** or the manual reset method.

1. Check that **RAK WisMesh Tag** and **Companion (Bluetooth)** are selected.
2. Click **Flash!**
3. Grant the requested device access if prompted.
4. Wait for the flasher to report that flashing is complete before disconnecting.

## 5. Connect the MeshCore app

1. Install and open the MeshCore app on your phone.
2. Turn on Bluetooth and connect to your Tag through the app.
3. If prompted for a PIN, the Tag setup guide lists `123456`.
4. Give your node a name you are comfortable sharing on the mesh.

The Tag has no screen, so you will use the app to see messages and manage its settings.

## 6. Select your local radio preset

In the app's radio settings, choose the preset used by your local MeshCore community. Your Tag needs to match the local network's:

- Frequency.
- Bandwidth.
- Spreading factor.
- Coding rate.
- Path hash size, where specified.

Save the settings before testing. If you are unsure which preset to use, check with your local MeshCore group rather than guessing.

A matching frequency band alone is not enough: two devices can both be sold as “915 MHz” but still use different radio settings and be unable to communicate. Use hardware, frequencies and transmit-power settings permitted in your country.

Location sharing is optional. You do not have to share your GPS location to send and receive ordinary mesh messages.

## 7. Listen and test

Start by checking the Public channel and watching for messages or node advertisements. If you see traffic, your Tag is receiving something, but receiving alone does not prove your messages are getting back out.

For a two-way test:

1. Send a brief test message on an appropriate local channel and ask for a reply. Alternatively, use a local test bot if your community operates one.
2. Follow the community's instructions for the correct channel and any bot commands.
3. Check for a reply addressed to you.

Bot commands are not universal. Do not assume commands used by another community will work on your local mesh.

A reply from another user or bot confirms that your message reached them and their response made it back. If a bot reports a route, check its documentation to understand which direction that route describes: the return path may differ.

## 8. Troubleshoot missing replies

If you can receive traffic but get no replies, try moving the Tag near a window, holding it higher or taking it outside. Buildings can weaken signals in either direction, and a lack of replies does not by itself prove the transmitter is faulty.

Also check that:

- Your radio settings match the local mesh.
- You are using the correct channel.
- The person or bot you are testing with is available.
- The Tag has sufficient battery charge.

Placement can make a significant difference. A windowsill or clearer outdoor position may provide a usable link where a spot deeper inside a building does not.

A distant node appearing in the app does not necessarily mean your Tag has a direct radio link to it. Advertisements and messages may have travelled through several repeaters.

## Further reading

- [MeshCore Web Flasher](https://flasher.meshcore.io/)
- [RAK WisMesh Tag setup guide](https://nodakmesh.org/setup/rak-wismesh-tag) — use your own local radio settings rather than copying the guide's US examples.
- [MeshCore radio preset documentation](https://github.com/meshcore-dev/MeshCore/blob/main/docs/radio_presets.md)
