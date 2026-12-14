# 21b. BPDU Guard & BPDU Filter (STP Toolkit)

<aside>

<ins>**BPDU Guard**</ins> :

Automatically disables a port if it receives a BPDU, protecting the STP topology by preventing unauthorized devices from becoming part of the network.

<ins>**BPDU Filter**</ins> :

Stops a port from sending BPDUs or processing received BPDUs.

</aside>

---

### <ins>PortFast & BPDUs</ins>

<img width="689" height="220" alt="image" src="https://github.com/user-attachments/assets/d9782966-41f9-4273-a82d-f96da3fc574b" />

<ins>PortFast</ins> makes a port start in the Forwarding state when it is connected, but it doesn’t disable STP on the port.

The port will continue to send BPDUs every 2 seconds.

Because end hosts don’t run STP and send BPDUs, a PortFast-enabled port shouldn’t receive BPDUs.

If a PortFast-enabled port receives an STP BPDU, it will revert to acting like a regular STP port (without PortFast).

---

### <ins>BPDU Guard (The Problem)</ins>

Currently, each Switch (Left) has a Root Port facing SW1 (the Root Bridge) and frames from the other Switches can reach SW1 efficiently.

<img width="687" height="196" alt="image" src="https://github.com/user-attachments/assets/97ebc4e9-1b6e-4fc8-969e-f679ce24fdfe" />

Bob in Accounting, tired of getting up all the time, plugs in his own Switch to plug his Desktop, Laptop, and Printer into from his own office!

What happens if Bob’s Switch has a <ins>lower</ins> STP Bridge ID than the other Switches and becomes the <ins>Root Bridge</ins>?

The LAN STP topology changes.

Each Switch’s Root Port now faces Bob’s Switch (the <ins>new</ins> Root Bridge).

<img width="693" height="201" alt="image" src="https://github.com/user-attachments/assets/db2801c7-0662-4f0a-a1d4-6b530ed14fb6" />

This is bad if SW1 was the Switch directly connected to the Router Gateway. Now SW2 has to take the LEAST efficient path, sending frames through SW3 first, before arriving at SW1.

<img width="781" height="196" alt="image" src="https://github.com/user-attachments/assets/6657220a-31b5-468a-8722-8d6a09489401" />

PortFast should only be enabled on ports connected to a non-switch devices (end hosts, routers).

- These devices don’t send BPDUs

A PortFast-enabled port still sends BPDUs and will operate like a regular STP port if it receives BPDUs from a neighbor.

If an end-user carelessly connects a Switch to a port meant for end hosts, it could affect the STP topology (see above).

- <ins>**BPDU Guard**</ins> acts as a safeguard against this.

---

### <ins>BPDU Guard (The Solution)</ins>

<ins>BPDU Guard</ins> protects the network from unauthorized switches being connected to ports intended for end hosts.

It can be configured separately from <ins>PortFast</ins>, but both features are usually used together.

- They both enhance STP’s functionality on ports intended for end hosts.

A BPDU Guard-enabled port continues to send BPDUs, but if it receives a BPDU it enters the <ins>error-disabled</ins> state.

- In effect, this disables the port.

<img width="697" height="187" alt="image" src="https://github.com/user-attachments/assets/ecbccefb-3b13-4fe0-a701-f58335bd0589" />

---

### <ins>BPDU Guard Configuration</ins>

Like PortFast, BPDU Guard can be configured in two ways:

1. Per-Port:

<img width="697" height="187" alt="image" src="https://github.com/user-attachments/assets/2a6b7dde-646e-4443-98b8-73f85268c7a6" />

2. Default:

<img width="767" height="222" alt="image" src="https://github.com/user-attachments/assets/79074a0b-86df-4d80-932b-d1403806125d" />

Do not enable this on Switch ports meant to connect to other Switches.

---

### <ins>ErrDisable</ins>

<img width="892" height="316" alt="image" src="https://github.com/user-attachments/assets/59619c92-e90a-41ff-b178-d34c1398dd2d" />

<ins>ErrDisable</ins> is a Cisco Switch feature that disables a port under certain conditions, such as a BPDU Guard violation.

You will learn a few others for the CCNA exam, such as:

- Power Policing violations
- Port Security violations
- DAI (Dynamic ARP Inspection) violations

To re-enable an err-disabled port, <ins>FIRST solve the underlying issue</ins>.

- If you re-enable the port without fixing the issue, it will just be err-disabled again.

You can re-enable an err-disabled port in two ways:

1. Manual: use `shutdown` and `no shutdown` to reset the disabled port.
2. Automatic: **ErrDisable Recovery**

---

### <ins>ErrDisable Recovery</ins>

<ins>**ErrDisable Recovery**</ins> is a feature that automatically re-enables err-disable ports after a certain period of time.

<img width="884" height="172" alt="image" src="https://github.com/user-attachments/assets/b347fb91-e760-48e7-a0ad-bc72a3c9f710" />

User `errdisable recover cause <cause>` to enable ErrDisable Recover for ports disabled by a particular cause.

<img width="883" height="233" alt="image" src="https://github.com/user-attachments/assets/fa7e5db6-6c5e-4e69-9cfa-514e6c4cdb9e" />

---

### <ins>BPDU Filter (The Problem)</ins>

<img width="639" height="170" alt="image" src="https://github.com/user-attachments/assets/af50d883-4f3f-4b29-8f89-9050c4d213f1" />

A Switch port connected to an end host continues sending BPDUs every 2 seconds.

- regardless of whether PortFast and/or BPDU Guard are enabled.

If the port doesn’t connect to a Switch, sending BPDUs is unnecessary and undesirable for a couple of reasons:

Sending BPDUs uses some bandwidth and processing power on the Switch (although it’s minimal).

- BPDUs contain information about a LAN’s STP topology.
- If maximum security is a concern, you should avoid sending this info to user devices.

<ins>**BPDU Filter**</ins> solves this by preventing a port from sending BPDUs.

- Unlike BPDU Guard, it does not disable the port if it receives a BPDU.

BPDU Filter can be enabled in <ins>two ways</ins>:

- Per-port: `SW3(config-if)# spanning-tree bpdufilter enable`
    - The port will not send BPDUs.
    - The port will ignore any BPDUs it receives.
    - In effect, this disables STP on the port. <ins>**USE WITH CAUTION!**</ins>
- Default: `SW3(config-if)# spanning-tree portfast [edge] bpdufilter default`
    - BPDU Filter will be activated on all <ins>PortFast-enabled ports</ins>.
        - You can use `spanning-tree bpdufilter disable` to disable it on specific ports.
    - The port will not send BPDUs.
    - If the port receives a BPDU, PortFast and BPDU Filter are disabled, and it operates as a normal STP port.
    
---

<ins>Jeremy’s Recommendation:</ins>


Enable PortFast and BPDU Guard however you prefer (per-port or default).

Only enable BPDU Filter by default (global config mode) UNLESS you have a very good reason to enable it per-port.

<ins>**BPDU Guard**</ins> and <ins>**BPDU Filter**</ins> can be enabled on the same port at the same time:

- If BPDU Filter is enabled in <ins>global config mode</ins> and the port receives a BPDU:
1. BPDU Filter will be disabled.
2. BPDU Guard will be triggered (and err-disable the interface).

If BPDU Filter is enabled in <ins>interface config mode</ins> and the port receives a BPDU:

- The BPDU will be ignored.
- BPDU Guard will no be triggered.
    
    

---

### <ins>SUMMARY</ins>

<ins>PortFast</ins> should only be enabled on ports connected to non-switch devices (end hosts, routers) that don’t send BPDUs.

- A PortFast-enabled port still sends BPDUs and will operate like a regular STP port if it receives BPDUs from a neighbor.
- If an end user carelessly connects a Switch to a port meant for end hosts, it could affect the STP topology.

<ins>BPDU Guard</ins> protects the network from unauthorized Switches being connected to ports intended for end hosts.

If the port receives a BPDU, it enters the <ins>error-disabled</ins> (err-disabled) state, effectively disabling the port.

Per-port: `SW1(config-if)# spanning-tree bpduguard enable`

Default: `SW1(config-if)# spanning-tree portfast [edge] bpduguard default`

- Enables BPDU Guard on <ins>all PortFast-enabled ports</ins>.
- Use `spanning-tree bpduguard disable` to disable it on specific ports.

An err-disabled port can be re-enabled in <ins>two ways</ins>:

1. Manual: `shutdown` and `no shutdown`
2. Automatic: <ins>ErrDisable Recovery</ins>
    - `SW1(config)# errdisable recovery cause bpduguard`
- In either case, make sure you fix the underlying problem FIRST that caused the port to be err-disabled.

<ins>BPDU Filter</ins> prevents a port from sending BPDUs.

- Unlike BPDU Guard, it does not disable the port if it receives a BPDU.
- <ins>Per-port</ins>: `SW1(config-if)# spanning-tree bpdufilter enable`
    - The port will ignore any BPDUs it receives. <ins>USE WITH CAUTION!</ins>
- <ins>Default</ins>: `SW1(config)# spanning-tree portfast [edge] bpdufilter default`
    - Enables BPDU Filter on <ins>all PortFast-enabled ports</ins>
    - If the port receives a BPDU, Portfast and BPDU Filter are disabled, and it operates as a normal STP port.
    - Use `spanning-tree bpdufilter disable` to disable it on specific ports.
