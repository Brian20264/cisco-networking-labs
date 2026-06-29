# Lab: Simulated Home Network Topology

## 1. Objective
To design and simulate a basic home network using a star topology in Cisco Packet Tracer, mimicking an ISP gateway router, a local switch, and three endpoint devices (PCs).

## 2. Network Components (from Packet Tracer)
*   **Router (Router1):** Cisco 2911 Router acting as the default gateway to simulate internet routing.
*   **Switch (Switch0):** Cisco Catalyst 2960 24-port switch distributing connections across the local network.
*   **Hosts (PC0, PC1, PC2):** End devices simulating a laptop, smartphone, or smart TV connected to the home network.

## 3. Status & Observations
*   **PC to Switch Links:** The links are green, indicating the physical layer and data link layer are active on the switch ports.
*   **Router to Switch Link:** The link is currently red (down). On Cisco routers, interfaces are disabled by default and require manual configuration.
## 3. Status & Observations
*   **PC to Switch Links:** The links are green, indicating the physical layer and data link layer are active on the switch ports.
*   **Router to Switch Link:** The link is currently red (down). On Cisco routers, interfaces are disabled by default and require manual configuration.

**UPDATE:** 
The router interface has been successfully configured and activated using the `no shutdown` command. All link lights in the star topology are now solid green!
## 4. Required Configuration to Fix the Router Link
To activate the gateway interface and allow the PCs to communicate outside their local switch network, the following commands must be run on Router1's CLI:

```text
Router1> enable
Router1# configure terminal
Router1(config)# interface gigabitEthernet 0/0  (or whichever port is connected)
Router1(config-if)# ip address 192.168.1.1 255.255.255.0
[Router1(config-if)# no shutdown]
Summary of Lessons Learned
Cisco switches automatically bring interfaces up when a device connects, but routers require an explicit no shutdown command.

A star topology isolates traffic through a central switch, so if one PC cable fails, the rest of the network stays online.

