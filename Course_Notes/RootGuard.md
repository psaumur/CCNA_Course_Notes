# 21c. Root Guard (STP Toolkit)

<aside>

**Root Guard**:

Prevents a port from becoming a Root Port by disabling it if superior BPDUs are received, thereby enforcing the current Root Bridge.

</aside>


### <ins>Root Bridge Placement</ins>

<img width="687" height="222" alt="image" src="https://github.com/user-attachments/assets/9ba8c7b8-9829-42d1-af76-b91f64b99c85" />

SW1 is currently the Root Bridge. Traffic from Red and Blue VLANs has optimal flow.

STP prevents loops by electing a Root Bridge and ensuring that each other Switch has only <ins>one valid path</ins> to reach it.

You shouldn’t randomly select the Root Bridge. Some things you should consider include:

- Optimal traffic flow
    - minimize latency
    - minimize congestion
- Stability and reliability

What happens if we make SW3, the Root Bridge?

<img width="726" height="232" alt="image" src="https://github.com/user-attachments/assets/99c368ef-75a7-42b0-9da2-bcf661297ea0" />

Traffic from Red Subnet, now, has to traverse SW3, before SW1, before reaching the Gateway Router. This is not designed for optimal traffic flow and can cause congestion on the SW3 — SW1 link from having both VLANs sending frames over the connection.

---

### <ins>Root Guard: The Problem</ins>

<img width="868" height="258" alt="image" src="https://github.com/user-attachments/assets/1b553fda-711b-4e67-9da0-a1b7d3395171" />

Within your own LAN, you can easily control the Root Bridge by setting its priority to 0.

- But there are cases where you might connect your LAN to other Switches outside of your direct control:
    - A Service Provide offering <ins>Metro Ethernet</ins> service to customers
        - often used to connect sites within a MAN (Metropolitan Area Network)

Even if you set your Root Bridge’s priority to 0, its role can be taken by another Switch with a lower MAC address.

<img width="899" height="253" alt="image" src="https://github.com/user-attachments/assets/759c8703-5204-4d8e-b3d1-6affb31f18d3" />

With NO safeguard in place, SW1, SW2, and SW3 accept SW6 as the Root Bridge, affecting the service provider’s STP topology.

- Frames from the SW3 to SW1 must take a detour through the customer’s LAN.

<ins>Root Guard</ins> can be configured to protect your STP topology by preventing your switches from accepting superior <ins>BPDUs</ins> from Switches outside of your control.

- <ins>Superior BPDU</ins> = a BPDU that is superior in the STP algorithm (eg: claiming a better Root Bridge ID).

---

### <ins>Root Guard (The Solution)</ins>

<img width="859" height="260" alt="image" src="https://github.com/user-attachments/assets/a3f4caee-c052-42c4-9410-eb229856ed4f" />

If you want to ensure that the Root Bridge remains in your LAN, you can configure <ins>Root Guard</ins> on the ports connected to Switches outside of your control.

- SW2 G0/2, SW3 G0/2

Use `SW2(config-if)# spanning-tree guard root` to enable Root Guard on a port.

- There is no command to enable it by default from global config mode.

If a Root Guard-enabled port receives a BPDU, it will enter the <ins>Broken</ins> (Root Inconsistent) state, effectively disabling it.

- The port will not be able to forward data frames and will discard any frames it receives.
- SW1, SW2, and SW3 won’t accept SW6 as the Root Bridge.

To re-enable a port disabled by Root Guard, you must <ins>solve the issue that disabled the port</ins>.

- The disabled port must stop receiving superior BDPU’s
- Tell the customer to increase the priority value of their Switch.

Once the superior BPDUs received by SW2 G0/2 and SW3 G0/3 age out, the ports will automatically be re-enabled.

- A BPDU’s Max Age is 20 seconds by default.

---

### <ins>Root Guard: CLI Demonstration</ins>

Customer’s SW6 has the Lowest Priority and MAC address so it’s still sending superior BPDU’s from that Switch BUT we’ve configured our Service Provider Switches to use Root Guard so the G0/2 ports on SW2 and SW3 become Broken (Root Inconsistent).

<img width="957" height="481" alt="image" src="https://github.com/user-attachments/assets/3c42c1ea-4c2e-426d-ab3c-49fa4b050cf0" />

By requesting the Customer to increase the priority of their Root Bridge (SW6), we correct the underlying issue triggering Root Guard.

<img width="960" height="408" alt="image" src="https://github.com/user-attachments/assets/128e575d-6771-45ce-b2d0-8abd1ca911d8" />

And the Broken (Root Inconsistent) message is now gone.

Once the network topology re-converges, SW1 becomes Root Bridge again and SW2 and SW3’s G0/2 ports return to the Forwarding state.

<img width="952" height="408" alt="image" src="https://github.com/user-attachments/assets/6cd82304-d7ac-4589-8307-29b5058ca1a5" />

---
>[!NOTE]
You shouldn’t <ins>always</ins> configure Root Guard on every port connected to another network. 
For example, the Customer Switches connecting to the Service Provider, above, shouldn’t configure Root Guard on their Switch ports - this will cause the ports to Disable, blocking those links, rendering the Service Provider connection useless.

---

### <ins>SUMMARY</ins>

When selecting a LAN’s Root Bridge, you should consider the following:

- Optimal traffic flow
    - minimize latency
    - minimize congestion
- Stability and reliability

Within your own LAN, you can easily control the Root Bridge by setting it’s priority to 0.

- There are cases where you might connect your Switches to other Switches outside of your control (eg: Service Provider + Client)

<ins>Root Guard</ins> can be configured on specific ports to prevent them from accepting <ins>superior BPDUs</ins> from Switches outside of your control. 

Use `SW(config-if)# spanning-tree guard root` to enable Root Guard on a port.

- There is no command to enable it by default from global config mode.

Root Guard prevents a port from becoming a root port if it receives a superior BPDU.

- If the port receives a superior BPDU, it becomes <ins>Broken (BKN) / Root Inconsistent (ROOT_Inc)</ins>.

If the Port stops receiving superior BPDUs, it will automatically recover.

