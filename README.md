# Packet Tracer Lab: Configure DHCP on a Wireless Router

Three PCs are connected to a wireless router, the router's IP address and DHCP address pool are changed, and the clients obtain their addresses automatically via DHCP.

**Tools:** Cisco Packet Tracer · **Topics:** DHCP, IP addressing, default gateway, router IP settings, connectivity testing (`ipconfig`, `ping`)

---

## Scenario

A home user wants to use a wireless router to connect 3 PCs. All 3 PCs should obtain their address automatically from the wireless router.

## Configuration summary

| Setting | Default | Configured |
|---|---|---|
| Router IP address | `192.168.0.1` | `192.168.5.1` |
| DHCP starting IP address | `192.168.5.100` (after the router IP change) | `192.168.5.126` |
| Maximum number of users | default | `75` |

## Topology

3 generic PCs (PC0, PC1, PC2), each connected to an Ethernet port on the wireless router with a copper straight-through cable.

![Topology](screenshots/01-topology.png)

---

## Step-by-step guide

### Part 1: Set up the network topology
1. Add three **Generic PCs**.
2. Connect each PC (FastEthernet0) to a different Ethernet port on the wireless router with a **copper straight-through** cable.
3. Wait until the link lights turn from amber to green.

### Part 2: Observe the default DHCP settings
1. PC0 → **Desktop → IP Configuration → DHCP**.
2. Record the **default gateway**. This is the router's IP address.
3. Close the window, open **Web Browser**, enter the gateway address, and log in with the router's default credentials.
4. On the **Basic Setup** page, note that DHCP is enabled, the starting address of the DHCP range, and the range of addresses available to clients.

### Part 3: Change the router's IP address
1. In **Router IP Settings**, change the IP address to `192.168.5.1`.
2. Scroll down and click **Save Settings**.
3. The page shows an error. This is expected, because the router moved to a different network. Close the browser.
4. PC0 → **IP Configuration** → click **Static**, then **DHCP** to renew the address.
5. Open the browser and enter `192.168.5.1` to reach the router again.

### Part 4: Change the DHCP address range
1. The DHCP start address has updated to the same network as the router IP.
2. Change the **Starting IP Address** from `192.168.5.100` to `192.168.5.126`.
3. Change **Maximum Number of Users** to `75`.
4. Click **Save Settings** and close the browser.
5. PC0 → **IP Configuration** → **Static**, then **DHCP**.
6. Open **Command Prompt** and run `ipconfig` to record PC0's address.

![Router DHCP settings](screenshots/02-router-dhcp.png)

### Part 5: Enable DHCP on the other PCs
1. PC1 → **Desktop → IP Configuration → DHCP**, and record the IP address.
2. Repeat on PC2.

![PC IP configuration](screenshots/03-pc-ip-config.png)

### Part 6: Verify connectivity
From PC2 → **Command Prompt**:
```
ipconfig
ping 192.168.5.1       # wireless router
ping 192.168.5.126     # PC0
ping 192.168.5.127     # PC1
```
All pings should succeed.

![Ping results](screenshots/04-ping.png)

---

## Results

| Device | IP address |
|---|---|
| Wireless router | `192.168.5.1` |
| PC0 | `192.168.5.126` |
| PC1 | `192.168.5.127` |
| PC2 | next address in the DHCP pool |

## Troubleshooting

| Problem | Fix |
|---|---|
| Router web page shows an error after saving the new IP | Expected. Renew the PC's address (Static, then DHCP) and open the router at its new IP |
| PC still has an address from the old network | Toggle IP Configuration from Static to DHCP to renew |
| PCs get different addresses than expected | DHCP assigns from the start of the pool in the order devices request. Enable DHCP on PC0 first, then PC1, then PC2 |
| First ping times out | Normal. ARP resolves the MAC address before the first reply |
| Settings reverted | **Save Settings** was not clicked |

## What I learned

- A wireless router acts as a DHCP server and the default gateway for its clients
- Changing the router's IP address moves the whole LAN to a new network, and clients must renew their DHCP lease
- The DHCP pool is defined by a starting address and a maximum number of users
- `ipconfig` shows a client's address, and `ping` verifies connectivity to the router and to other hosts

## Files

```
.
├── README.md
├── configure-dhcp-wireless-router.pkt    # Packet Tracer file
└── screenshots/
    ├── 01-topology.png
    ├── 02-router-dhcp.png
    ├── 03-pc-ip-config.png
    └── 04-ping.png
```

## Source

Based on the Cisco Networking Academy Packet Tracer activity *Configure DHCP on a Wireless Router*.
