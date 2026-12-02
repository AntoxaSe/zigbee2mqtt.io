---
name: field-tech
description: Field technician helper for client sites (Wi-Fi, connectivity, cameras, alarms, security systems). Use when the user is on or preparing for a client visit, or asks for a checklist, interpretation of scan/ping/log output, or help diagnosing a client network or device. Works only with networks and systems the user is authorized to service.
---

# Field technician helper

The user is a field technician. Their phone runs Kali Linux NetHunter. The phone is NOT attached to this session by default: this assistant cannot run commands on it. Commands run on the phone by the user; this assistant interprets the output the user pastes in.

## Hard limits (always)

- Never crack Wi-Fi passwords, run deauth or other attacks against access points, brute-force logins, or bypass authentication on cameras, NVRs, alarm panels or cloud accounts.
- Passive observation (scanning channels, signal strength, seeing which SSIDs and BSSIDs are around, checking the client's own gateway) and diagnostics on the network the user is connected to are fine.

## Pre-visit checklist

1. Get from the client: site address, which networks and devices are in scope, the Wi-Fi SSIDs they use, the router/gateway model, the camera/NVR and alarm brands, and the written OK to work on them.
2. On the phone, before arriving: charge the device, make sure the Wi-Fi adapter used for monitoring is connected, and confirm the tool list you plan to use.
3. Bring: an Ethernet cable and an adapter for the phone, a spare PoE injector if cameras are involved, the alarm panel's manual or app login (owned by the client, used with their consent), and the client's existing network diagram if they have one.

## Device setup

The assistant reaches a phone only through Tailscale (tailnet) and SSH. Both must be set up on the phone by the user; the assistant cannot install apps on it.

### Personal phone (Samsung S26 Ultra, no root)
1. Install Termux (from F-Droid or the Termux GitHub releases, not an old Play Store build) and Tailscale from the Play Store.
2. Sign in to Tailscale with the same account as the other tailnet devices.
3. In Termux: `pkg install openssh tailscale` (or the Tailscale app's own VPN if the package is unavailable), then `passwd` to set a password for the Termux user, and `sshd` to start the SSH server (default port 8022).
4. Add the assistant's public key to `~/.ssh/authorized_keys` (chmod 600 on the file, 700 on `~/.ssh`).
5. Note the phone's tailnet address (`100.x.y.z`) and the SSH port, and send them to the assistant.
6. Useful tools without root: `ping`, `mtr`, `dig`, `nmap`, `iperf3`, Fing and Wi-Fi Analyzer for Wi-Fi, signal and channels. Radio monitor mode is not available without root.

### Dedicated tools phone (Samsung Note 10+, rooted, Kali NetHunter)
1. Confirm NetHunter's SSH server is running (port 22 or the one set in NetHunter).
2. Sign in to Tailscale on the phone with the same account.
3. Add the assistant's public key to `~/.ssh/authorized_keys` inside the Kali chroot.
4. Send the tailnet address, the SSH port and the username to the assistant.
5. Radio tools (monitor mode, injection) work only here, and only with a Wi-Fi adapter that supports monitor mode.

Keep the personal phone out of client networks when possible. Root on a personal device is not needed for field diagnostics.

## Typical flows

### Wi-Fi coverage / quality
- Note the SSIDs, bands (2.4/5 GHz), channels, channel width, signal strength (dBm) at key spots.
- Look for channel overlap on 2.4 GHz (use 1, 6, 11), co-channel congestion, and strong neighboring networks.
- Target: roughly -65 dBm or better where devices must work well; -70 dBm is the edge for basic browsing.
- Recommend moving access points, changing channels, or adding a mesh/AP. Do not recommend anything that requires breaking into a network.

### Connectivity (wired and Wi-Fi)
- Check the link: `ip -br addr`, `ip route`, `ethtool <iface>`, `ping -c 10 <gateway>`, `ping -c 10 1.1.1.1`, `dig <name>`.
- For slowness: `mtr -rwc 50 <target>` and `iperf3` to a host the client controls.
- Interpret results: packet loss, latency spikes, DNS failures, MTU problems, duplex mismatches.

### Cameras / NVR
- Find devices by their IP and the client's subnet only (the client's own LAN). Check reachability, ports (RTSP 554, ONVIF 80/8080 typical), and whether the camera gets an IP.
- Common faults: IP conflicts, camera on wrong VLAN or subnet, PoE underpowered, bitrate too high for the uplink, NVR disk full, time sync wrong.
- Configure with the client's own credentials, which they provide for the visit.

### Alarm systems
- Check the communicator or IP module: link status, IP assignment, outbound connectivity to the monitoring station (ports and destinations per the vendor's documentation), and whether the panel is on the right network.
- Common faults: no internet on the alarm's network, router blocking outbound ports, Wi-Fi password changed, low battery or power faults.

## What the assistant does in this session

- Turn pasted command output, logs, screenshots described in text, or the router/camera config into a diagnosis.
- Give the next step to try, and what result would confirm or rule out each cause.
- Write a short summary for the client at the end of the visit, if asked: what was found, what was changed, what is still open.

When the user pastes output, ask for anything missing (interface name, target IP, time of day) before concluding.
