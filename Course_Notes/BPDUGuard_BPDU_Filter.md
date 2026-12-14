# 21b. BPDU Guard & BPDU Filter (STP Toolkit)

<aside>

**BPDU Guard**:

Automatically disables a port if it receives a BPDU, protecting the STP topology by preventing unauthorized devices from becoming part of the network.

**BPDU Filter**:

Stops a port from sending BPDUs or processing received BPDUs.

</aside>

---

### <u>PortFast & BPDUs</u>

<img width="689" height="220" alt="image" src="https://github.com/user-attachments/assets/d9782966-41f9-4273-a82d-f96da3fc574b" />

<u>PortFast</u> makes a port start in the Forwarding state when it is connected, but it doesn’t disable STP on the port.

The port will continue to send BPDUs every 2 seconds.

Because end hosts don’t run STP and send BPDUs, a PortFast-enabled port shouldn’t receive BPDUs.

If a PortFast-enabled port receives an STP BPDU, it will revert to acting like a regular STP port (without PortFast).

---

### <u>BPDU Guard (The Problem)</u>

Currently, each Switch (Left) has a Root Port facing SW1 (the Root Bridge) and frames from the other Switches can reach SW1 efficiently.

<img width="687" height="196" alt="image" src="https://github.com/user-attachments/assets/97ebc4e9-1b6e-4fc8-969e-f679ce24fdfe" />

Bob in Accounting, tired of getting up all the time, plugs in his own Switch to plug his Desktop, Laptop, and Printer into from his own office!

What happens if Bob’s Switch has a <u>lower</u> STP Bridge ID than the other Switches and becomes the <u>Root Bridge</u>?

The LAN STP topology changes.

Each Switch’s Root Port now faces Bob’s Switch (the <u>new</u> Root Bridge).

<img width="693" height="201" alt="image" src="https://github.com/user-attachments/assets/db2801c7-0662-4f0a-a1d4-6b530ed14fb6" />

This is bad if SW1 was the Switch directly connected to the Router Gateway. Now SW2 has to take the LEAST efficient path, sending frames through SW3 first, before arriving at SW1.

<img width="781" height="196" alt="image" src="https://github.com/user-attachments/assets/6657220a-31b5-468a-8722-8d6a09489401" />

PortFast should only be enabled on ports connected to a non-switch devices (end hosts, routers).

- These devices don’t send BPDUs

A PortFast-enabled port still sends BPDUs and will operate like a regular STP port if it receives BPDUs from a neighbor.

If an end-user carelessly connects a Switch to a port meant for end hosts, it could affect the STP topology (see above).

- <u>**BPDU Guard**</u> acts as a safeguard against this.

---

### <u>BPDU Guard (The Solution)</u>

<u>BPDU Guard</u> protects the network from unauthorized switches being connected to ports intended for end hosts.

It can be configured separately from <u>PortFast</u>, but both features are usually used together.

- They both enhance STP’s functionality on ports intended for end hosts.

A BPDU Guard-enabled port continues to send BPDUs, but if it receives a BPDU it enters the <u>error-disabled</u> state.

- In effect, this disables the port.

<img width="697" height="187" alt="image" src="https://github.com/user-attachments/assets/ecbccefb-3b13-4fe0-a701-f58335bd0589" />

---

### <u>BPDU Guard Configuration</u>

Like PortFast, BPDU Guard can be configured in two ways:

1. Per-Port:

<img width="697" height="187" alt="image" src="https://github.com/user-attachments/assets/2a6b7dde-646e-4443-98b8-73f85268c7a6" />

1. Default:

<img width="767" height="222" alt="image" src="https://github.com/user-attachments/assets/79074a0b-86df-4d80-932b-d1403806125d" />

Do not enable this on Switch ports meant to connect to other Switches.

---

### <u>ErrDisable</u>

<img width="892" height="316" alt="image" src="https://github.com/user-attachments/assets/59619c92-e90a-41ff-b178-d34c1398dd2d" />

<u>ErrDisable</u> is a Cisco Switch feature that disables a port under certain conditions, such as a BPDU Guard violation.

You will learn a few others for the CCNA exam, such as:

- Power Policing violations
- Port Security violations
- DAI (Dynamic ARP Inspection) violations

To re-enable an err-disabled port, <u>FIRST solve the underlying issue</u>.

- If you re-enable the port without fixing the issue, it will just be err-disabled again.

You can re-enable an err-disabled port in two ways:

1. Manual: use `shutdown` and `no shutdown` to reset the disabled port.
2. Automatic: **ErrDisable Recovery**

---

### <u>ErrDisable Recovery</u>

<u>**ErrDisable Recovery**</u> is a feature that automatically re-enables err-disable ports after a certain period of time.

<img width="884" height="172" alt="image" src="https://github.com/user-attachments/assets/b347fb91-e760-48e7-a0ad-bc72a3c9f710" />

User `errdisable recover cause <cause>` to enable ErrDisable Recover for ports disabled by a particular cause.

<img width="883" height="233" alt="image" src="https://github.com/user-attachments/assets/fa7e5db6-6c5e-4e69-9cfa-514e6c4cdb9e" />

---

### <u>BPDU Filter (The Problem)</u>

<img width="639" height="170" alt="image" src="https://github.com/user-attachments/assets/af50d883-4f3f-4b29-8f89-9050c4d213f1" />

A Switch port connected to an end host continues sending BPDUs every 2 seconds.

- regardless of whether PortFast and/or BPDU Guard are enabled.

If the port doesn’t connect to a Switch, sending BPDUs is unnecessary and undesirable for a couple of reasons:

Sending BPDUs uses some bandwidth and processing power on the Switch (although it’s minimal).

- BPDUs contain information about a LAN’s STP topology.
- If maximum security is a concern, you should avoid sending this info to user devices.

<u>**BPDU Filter**</u> solves this by preventing a port from sending BPDUs.

- Unlike BPDU Guard, it does not disable the port if it receives a BPDU.

BPDU Filter can be enabled in <u>two ways</u>:

- Per-port: `SW3(config-if)# spanning-tree bpdufilter enable`
    - The port will not send BPDUs.
    - The port will ignore any BPDUs it receives.
    - In effect, this disables STP on the port. <u>**USE WITH CAUTION!**</u>
- Default: `SW3(config-if)# spanning-tree portfast [edge] bpdufilter default`
    - BPDU Filter will be activated on all <u>PortFast-enabled ports</u>.
        - You can use `spanning-tree bpdufilter disable` to disable it on specific ports.
    - The port will not send BPDUs.
    - If the port receives a BPDU, PortFast and BPDU Filter are disabled, and it operates as a normal STP port.
    
---

<ins>Jeremy’s Recommendation:</ins>


Enable PortFast and BPDU Guard however you prefer (per-port or default).

Only enable BPDU Filter by default (global config mode) UNLESS you have a very good reason to enable it per-port.

<u>**BPDU Guard**</u> and <u>**BPDU Filter**</u> can be enabled on the same port at the same time:

- If BPDU Filter is enabled in <u>global config mode</u> and the port receives a BPDU:
1. BPDU Filter will be disabled.
2. BPDU Guard will be triggered (and err-disable the interface).

If BPDU Filter is enabled in <u>interface config mode</u> and the port receives a BPDU:

- The BPDU will be ignored.
- BPDU Guard will no be triggered.
    
    

---

### <u>SUMMARY</u>

<u>PortFast</u> should only be enabled on ports connected to non-switch devices (end hosts, routers) that don’t send BPDUs.

- A PortFast-enabled port still sends BPDUs and will operate like a regular STP port if it receives BPDUs from a neighbor.
- If an end user carelessly connects a Switch to a port meant for end hosts, it could affect the STP topology.

<u>BPDU Guard</u> protects the network from unauthorized Switches being connected to ports intended for end hosts.

If the port receives a BPDU, it enters the <u>error-disabled</u> (err-disabled) state, effectively disabling the port.

Per-port: `SW1(config-if)# spanning-tree bpduguard enable`

Default: `SW1(config-if)# spanning-tree portfast [edge] bpduguard default`

- Enables BPDU Guard on <u>all PortFast-enabled ports</u>.
- Use `spanning-tree bpduguard disable` to disable it on specific ports.

An err-disabled port can be re-enabled in <u>two ways</u>:

1. Manual: `shutdown` and `no shutdown`
2. Automatic: <u>ErrDisable Recovery</u>
    - `SW1(config)# errdisable recovery cause bpduguard`
- In either case, make sure you fix the underlying problem FIRST that caused the port to be err-disabled.

<u>BPDU Filter</u> prevents a port from sending BPDUs.

- Unlike BPDU Guard, it does not disable the port if it receives a BPDU.
- <u>Per-port</u>: `SW1(config-if)# spanning-tree bpdufilter enable`
    - The port will ignore any BPDUs it receives. <u>USE WITH CAUTION!</u>
- <u>Default</u>: `SW1(config)# spanning-tree portfast [edge] bpdufilter default`
    - Enables BPDU Filter on <u>all PortFast-enabled ports</u>
    - If the port receives a BPDU, Portfast and BPDU Filter are disabled, and it operates as a normal STP port.
    - Use `spanning-tree bpdufilter disable` to disable it on specific ports.
