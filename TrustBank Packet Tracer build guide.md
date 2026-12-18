# TrustBank Packet Tracer build guide

Dec 19, 2026 ·

Follow these steps in order to build the CSE350 TrustBank network in Cisco Packet Tracer. Each part ends with the screenshots for the report, and the paste-ready commands are in R1\_config.txt, R2\_config.txt and R3\_config.txt.

## Before you start

- **Packet Tracer:** any recent version (8.x works). Use Logical view and Realtime mode.
- **Config files:** keep R1\_config.txt, R2\_config.txt and R3\_config.txt open. You will copy commands from them into each router's CLI.
- **Save plan:** save three files as you go: TrustBank\_1a.pkt, TrustBank\_1b.pkt and TrustBank\_1c.pkt. Submit TrustBank\_1c.pkt as the final topology.
- **Naming:** rename every device by clicking its label under the icon. The report uses R1, R2, R3, SW-Main, SW-North, SW-South, SW-East, Main-PC1–4, North-PC1–4, South-PC1–4, East-PC1–4, DNS Server, DHCP Server and Web Server.
- **Speed up convergence:** after any change, click **Fast Forward Time** (bottom-right, next to the clock) two or three times before testing.
- **Screenshots:** take them with Windows **Snipping Tool** (Win + Shift + S) and paste them into the report's grey placeholder boxes. The figure numbers are listed in the Screenshot checklist below.

**Address summary (keep this handy)**

| Item | Value |
| --- | --- |
| Main LAN | 192.168.10.0/24, gateway R1 Fa0/0 = 192.168.10.1 |
| North LAN | 192.168.20.0/24, gateway R1 Fa1/0 = 192.168.20.1 |
| South LAN | 192.168.30.0/24, gateway R2 Fa0/0 = 192.168.30.1 |
| East LAN | 192.168.40.0/24, gateway R3 Fa0/0 = 192.168.40.1 |
| L1 R1–R2 | 10.1.2.0/30: R1 Se2/0 .1 (DCE), R2 Se2/0 .2 |
| L2 R1–R3 | 10.1.3.0/30: R1 Se3/0 .1 (DCE), R3 Se2/0 .2 |
| L3 R2–R3 | 10.2.3.0/30: R2 Se3/0 .1 (DCE), R3 Se3/0 .2 |
| Servers | DNS 192.168.10.2, DHCP 192.168.10.3, Web 192.168.10.4 |

## Part 1.a: Three branches with OSPF

### Step 1: Place the devices

1. From **Network Devices → Routers**, drag three **Router-PT** onto the workspace. Rename them R1 (top centre), R2 (bottom left) and R3 (bottom right).
2. From **Network Devices → Switches**, drag three **2960** switches. Rename them SW-Main (left of R1), SW-North (right of R1) and SW-South (below R2).
3. From **End Devices**, drag six **PC-PT**. Name them Main-PC1, Main-PC2 (under SW-Main), North-PC1, North-PC2 (under SW-North), South-PC1 and South-PC2 (under SW-South).
4. Optional but neat: use the **Note** tool (N key) to label each LAN with its network address, e.g. “Main Branch 192.168.10.0/24”.

### Step 2: Add router modules

1. Click **R1 → Physical** tab. Click the router's power switch to turn it **off**.
2. If slots 2 and 3 are empty, drag **PT-ROUTER-NM-1S** (one serial port) into each. If slot 1 is empty, drag **PT-ROUTER-NM-1CFE** (one FastEthernet port) into it. This gives R1 its Fa1/0 port.
3. Turn the power back **on**.
4. Repeat for R2 and R3 (serial modules in slots 2 and 3 only).
5. Check: in each router's **Config** tab, the interface list should show FastEthernet0/0, Serial2/0 and Serial3/0 (R1 also has FastEthernet1/0).

### Step 3: Connect the cables

Pick the cable type from **Connections** (the lightning-bolt icon), click the first device and choose the port, then click the second device and choose its port.

| # | Cable | Click first | Port | Then click | Port |
| --- | --- | --- | --- | --- | --- |
| 1 | Serial DCE | R1 | Serial2/0 | R2 | Serial2/0 |
| 2 | Serial DCE | R1 | Serial3/0 | R3 | Serial2/0 |
| 3 | Serial DCE | R2 | Serial3/0 | R3 | Serial3/0 |
| 4 | Copper Straight-Through | R1 | FastEthernet0/0 | SW-Main | FastEthernet0/1 |
| 5 | Copper Straight-Through | R1 | FastEthernet1/0 | SW-North | FastEthernet0/1 |
| 6 | Copper Straight-Through | R2 | FastEthernet0/0 | SW-South | FastEthernet0/1 |
| 7 | Copper Straight-Through | each PC | FastEthernet0 | its switch | Fa0/2, Fa0/3 |

The router you click **first** on a serial cable becomes the DCE end, and a small clock icon appears there. The DCE ends must be R1 (for links 1 and 2) and R2 (for link 3), because the configs put clock rate on those interfaces.

### Step 4: Configure the routers

1. Click **R1 → CLI** tab. If asked “Would you like to enter the initial configuration dialog?”, type **no** and press Enter, then press Enter again.
2. Open R1\_config.txt and copy everything **except** the line `ip helper-address 192.168.10.3`. That line is added in Part 1.b.
3. Right-click inside the CLI window and paste (or press Ctrl+V). The commands run line by line and end with `write memory`.
4. Do the same on **R2** with R2\_config.txt, again leaving out the `ip helper-address` line.
5. On **R3**, paste R3\_config.txt but leave out the whole `interface fastethernet 0/0` block (all its lines, down to its `exit`) and the line `network 192.168.40.0 0.0.0.255 area 0`. R3 has no LAN until Part 1.b.
6. The serial link lights turn green once both ends are configured. Click Fast Forward Time a few times.

### Step 5: Configure the PCs

Click each PC → **Desktop → IP Configuration**, select **Static**, and type:

| PC | IPv4 Address | Subnet Mask | Default Gateway |
| --- | --- | --- | --- |
| Main-PC1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| Main-PC2 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| North-PC1 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| North-PC2 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| South-PC1 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| South-PC2 | 192.168.30.11 | 255.255.255.0 | 192.168.30.1 |

### Step 6: Test and take screenshots

1. On each router's CLI type `show ip interface brief`. Every used interface should show **up / up**. Screenshot for **Figure 4.1**.
2. Type `show ip ospf neighbor` on R1, R2 and R3. Each lists two neighbors in **FULL** state. Screenshot for **Figure 4.2**.
3. On R1 type `show ip route`. Look for lines starting with **O**, such as O 192.168.30.0/24 via 10.1.2.2. Screenshot for **Figure 4.3**.
4. On Main-PC1 → Desktop → **Command Prompt**: `ping 192.168.30.10`. On North-PC1: `ping 192.168.30.11`. On Main-PC2: `ping 192.168.20.10`. The first reply may time out; the rest should succeed.
5. On South-PC1: `tracert 192.168.10.10`. The hops should be 192.168.30.1 → 10.1.2.1 → 192.168.10.10.
6. **Failover test:** on R1's CLI type `enable`, `configure terminal`, `interface serial 2/0`, `shutdown`. Wait about 40 seconds (or Fast Forward Time), then run the same tracert again. It now goes 192.168.30.1 → 10.2.3.2 → 10.1.3.1 → 192.168.10.10, through R3. Then type `no shutdown` on R1 Se2/0 to restore the link.
7. Screenshot the pings and both tracerts for **Figure 4.4**.
8. **File → Save As → TrustBank\_1a.pkt**.

## Part 1.b: East Branch and central DHCP

Start from TrustBank\_1a.pkt.

### Step 7: Add the new devices

1. Add a **2960** switch below R3 and name it **SW-East**. Connect R3 **FastEthernet0/0** → SW-East **FastEthernet0/1** (Copper Straight-Through).
2. Add two PCs to each existing branch: Main-PC3, Main-PC4, North-PC3, North-PC4, South-PC3 and South-PC4. Connect them to their switch on **Fa0/4** and **Fa0/5**.
3. Add four PCs under SW-East: East-PC1 to East-PC4, on SW-East **Fa0/2 – Fa0/5**.
4. From **End Devices → Server-PT**, add one server next to SW-Main and name it **DHCP Server**. Connect its FastEthernet0 to SW-Main **Fa0/7**.

### Step 8: Update the routers

The simplest way is to paste the **full** R1\_config.txt, R2\_config.txt and R3\_config.txt again into each router's CLI. Re-running commands that already exist is harmless. This adds:

- `ip helper-address 192.168.10.3` on R1 Fa1/0, R2 Fa0/0 and R3 Fa0/0;
- R3's East LAN interface (192.168.40.1) and `network 192.168.40.0 0.0.0.255 area 0`.

Check on R3: `show ip interface brief` shows FastEthernet0/0 192.168.40.1 up/up.

### Step 9: Configure the DHCP server

1. Click **DHCP Server → Desktop → IP Configuration → Static**: IP **192.168.10.3**, mask **255.255.255.0**, gateway **192.168.10.1**, DNS **192.168.10.2**. Do not skip the gateway: without it, the other branches never receive addresses.
2. Go to **Services → DHCP**. Set **Service** to **On**.
3. With **serverPool** selected, set: Default Gateway 192.168.10.1, DNS Server 192.168.10.2, Start IP Address 192.168.10.10, Subnet Mask 255.255.255.0, Maximum Number of Users 50. Click **Save**.
4. Change **Pool Name** to **NorthPool**, then set Gateway 192.168.20.1, DNS 192.168.10.2, Start IP 192.168.20.10, Mask 255.255.255.0, Max users 50. Click **Add**.
5. Do the same for **SouthPool** (gateway 192.168.30.1, start 192.168.30.10) and **EastPool** (gateway 192.168.40.1, start 192.168.40.10). Click **Add** each time.
6. The pool list should now show four pools. Screenshot for **Figure 4.5**.

### Step 10: Switch every PC to DHCP

1. On all 16 PCs: **Desktop → IP Configuration → DHCP**.
2. Wait for “**DHCP request successful**”. If it says “DHCP failed”, click Fast Forward Time, then click Static and DHCP again.
3. On one PC per branch open Command Prompt and run `ipconfig /all`. Check the IP is in its own LAN, the gateway is .1 and the DNS server is 192.168.10.2. Screenshot for **Figure 4.6**.
4. Write each PC's address into **Table 4.3** of the report.

### Step 11: Test and take screenshots

1. On R1: `show ip route`. Find **O 192.168.40.0/24 via 10.1.3.2**. Screenshot for **Figure 4.7**.
2. On R3: `show ip ospf neighbor` shows 1.1.1.1 and 2.2.2.2 in FULL state.
3. From East-PC1, ping a Main PC, a North PC and a South PC, using the addresses from ipconfig. Screenshot for **Figure 4.8**.
4. **File → Save As → TrustBank\_1b.pkt**.

## Part 1.c: DNS and web server

Start from TrustBank\_1b.pkt.

### Step 12: Add the two servers

1. Add two **Server-PT** next to SW-Main. Name them **DNS Server** and **Web Server**.
2. Connect DNS Server FastEthernet0 → SW-Main **Fa0/6**, and Web Server FastEthernet0 → SW-Main **Fa0/8**.

### Step 13: Configure the DNS server

1. **Desktop → IP Configuration → Static**: IP **192.168.10.2**, mask 255.255.255.0, gateway 192.168.10.1.
2. **Services → DNS**: set DNS Service to **On**.
3. Name: **www.trustbank.com**, Type: **A Record**, Address: **192.168.10.4**. Click **Add**. The record appears in the list below. Screenshot for **Figure 4.9**.

### Step 14: Configure the web server

1. **Desktop → IP Configuration → Static**: IP **192.168.10.4**, mask 255.255.255.0, gateway 192.168.10.1, DNS 192.168.10.2.
2. **Services → HTTP**: make sure HTTP is **On**.
3. Find **index.html** in the file list and click **(edit)**. Delete everything and paste:

```html
<html>
<head><title>TrustBank</title></head>
<body>
<h1>Welcome to TrustBank</h1>
<p>Serving Main, North, South and East Branches</p>
</body>
</html>
```

4. Click **Save**, then **Yes** to overwrite. Screenshot the HTTP page for **Figure 4.10**.

### Step 15: Test and take screenshots

1. On a South or East PC → Command Prompt: `nslookup www.trustbank.com`. It should answer Server 192.168.10.2, Address 192.168.10.4. Then `ping www.trustbank.com`. Screenshot both for **Figure 4.11**.
2. On **one PC in each branch** (Main, North, South, East): Desktop → **Web Browser**, type `www.trustbank.com`, click **Go**. The page shows **Welcome to TrustBank**. Screenshot all four for **Figure 4.12**. Four small screenshots side by side work well.
3. Click the whole workspace so every device is visible, and screenshot it for **Figure 3.1** (the final topology).
4. **File → Save As → TrustBank\_1c.pkt**. This is the file you submit.

## Screenshot checklist

Each row is one grey placeholder box in the report. Tick it off once it is pasted.

- [ ] **Figure 3.1:** whole topology in Packet Tracer (after Part 1.c, Step 15)
- [ ] **Figure 4.1:** `show ip interface brief` on R1, R2, R3 (Step 6.1)
- [ ] **Figure 4.2:** `show ip ospf neighbor` on R1, R2, R3 (Step 6.2)
- [ ] **Figure 4.3:** `show ip route` on R1, Phase 1 (Step 6.3)
- [ ] **Figure 4.4:** pings, tracert, and tracert after shutting R1 Se2/0 (Steps 6.4–6.7)
- [ ] **Figure 4.5:** DHCP server pool list (Step 9.6)
- [ ] **Figure 4.6:** `ipconfig /all` on one PC per branch (Step 10.3)
- [ ] **Figure 4.7:** `show ip route` on R1 with 192.168.40.0/24 (Step 11.1)
- [ ] **Figure 4.8:** pings from East PCs to other branches (Step 11.3)
- [ ] **Figure 4.9:** DNS server A record (Step 13.3)
- [ ] **Figure 4.10:** Web server HTTP page with index.html (Step 14.4)
- [ ] **Figure 4.11:** `nslookup` and `ping www.trustbank.com` from a remote PC (Step 15.1)
- [ ] **Figure 4.12:** Web browser “Welcome to TrustBank” on one PC per branch (Step 15.2)

Also fill in **Table 4.3** (DHCP leases) and the **submission date** on the title page. Change any “Pass” in Table 4.1 if a test did not pass.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Serial link stays red | No clock on the DCE end, or cable reversed | On the end with the clock icon: `clock rate 64000`. If the clock icon is on R2/R3 instead, add clock rate there |
| Interface shows administratively down | `no shutdown` missing | `interface …` then `no shutdown` |
| No OSPF neighbor | Wrong network statement or wildcard | Use 0.0.0.3 for /30 links and 0.0.0.255 for /24 LANs; check `show ip protocols` |
| PC can ping its gateway but not other branches | OSPF not converged, or a LAN missing from OSPF | Fast Forward Time; check `show ip route` for the O routes |
| Remote PCs get 169.254.x.x | Missing `ip helper-address`, missing DHCP server gateway, or pool not added | Check `show running-config` on the router; recheck Step 9 |
| Main PCs get an address but the wrong gateway | serverPool not saved | Re-enter the serverPool values and click Save |
| nslookup fails | PC's DNS is not 192.168.10.2, or DNS service is off | `ipconfig /all` on the PC; check Step 13 |
| Browser shows “Request Timeout” | DNS record typo or HTTP off | Check the A record spelling and that HTTP is On |
| CLI asks “initial configuration dialog?” | New router | Type `no`, press Enter |
