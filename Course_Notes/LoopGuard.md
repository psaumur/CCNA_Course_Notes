# 21d. Loop Guard (STP Toolkit)

<ins>Loop Guard</ins> :

Protects the network from loops by disabling a port if it unexpectedly stops receiving BPDUs, ensuring it does not mistakenly enter the Forwarding State

---

### <ins>Unidirectional Links</ins>

<img width="796" height="133" alt="image" src="https://github.com/user-attachments/assets/32912d7f-fad4-49ae-b6c7-177485ba1872" />

A <ins>unidirectional link</ins> is a network link where data transmission occurs in only one direction.

- eg: SW1 can send frames to SW2, but SW2 can’t send frames to SW1.

Unidirectional links are typically caused by Layer 1 (Physical) issues.

- Damaged cables
- Faulty connectors or transceivers (eg: SFP modules)

Unidirectional links are more common with fiber-optical cables than copper UTP.

- Fiber optic connections typically use two separate fibers.
    - If one fiber is damaged, it can disrupt data flow in one direction while the other remains unaffected.
- More vulnerable to physical damage than copper UTP cables.

<img width="801" height="129" alt="image" src="https://github.com/user-attachments/assets/d9f24591-a843-4ee6-b916-8b32c1b7ef8d" />

For a fiber-optic interface to be <ins>Up/Up</ins>, both fibers must be connected and functional.

<img width="805" height="138" alt="image" src="https://github.com/user-attachments/assets/017f93ec-cdce-4879-9f7f-166e83a9ed29" />

If there is a physical problem with either fiber, the devices <ins>should</ins> be able to detect it and disable their interfaces.

If the devices fail to detect the physical problem, it could result in a <ins>unidirectional link</ins>.

<img width="800" height="138" alt="image" src="https://github.com/user-attachments/assets/54846602-d0a3-4428-87cd-98f110930b91" />

---

## <ins>Loop Guard (The Problem)</ins>

<img width="278" height="218" alt="image" src="https://github.com/user-attachments/assets/afff1e96-c079-4ed7-ae12-99d4e7e66f5d" />

BPDUs originate from the Root Bridge and are forwarded out of Designated ports.

SW3 G0/1 is a <ins>Non-Designated</ins> blocking port because it receives superior BPDUs from SW2.

- ie: SW2 has a superior Root Cost or Bridge ID

If the SW2-SW3 link becomes unidirectional and SW2’s BPDUs can’t reach SW3, what will happen?

- SW3 G0/1 will become a <ins>Designated</ins> port and start forwarding BPDUs.

<img width="389" height="227" alt="image" src="https://github.com/user-attachments/assets/7f603c02-cc0e-46ee-b787-0ef90ee56c78" />

Because SW3’s BPDUs are inferior to SW2’s, SW2 simply ignores SW3’s BPDUs.

- SW2 G0/1 and SW3 G0/1 are both in the Forwarding state.
    - <ins>SW1-SW3-SW2 loop!</ins>

<img width="463" height="219" alt="image" src="https://github.com/user-attachments/assets/f756083e-5a85-490f-8f29-efdcf3e5f58b" />

---

### <ins>Loop Guard (The Solution)</ins>

<img width="238" height="220" alt="image" src="https://github.com/user-attachments/assets/3fd039c7-0f49-41d6-b279-21a65492d96c" />

When a <ins>Loop Guard</ins>-enabled port’s Max Age timer counts down to 0, it doesn’t become a Designated port and start transitioning to Forwarding.

- It enters the <ins>Broken</ins> *(Loop Inconsistent)* state.
- Like the <ins>Broken</ins> *(Loop Inconsistent)* state triggered by a Root Guard violation, this blocks the port.
        
> [!NOTE]
 In both cases, the port remains <ins>Up/Up</ins>, but STP blocks it.
        

<img width="475" height="226" alt="image" src="https://github.com/user-attachments/assets/650a1e1b-83b2-4201-8dd9-3c7659884bcb" />

If the broken port starts receiving BPDUs again, it will automatically re-enabled.

Loop Guard can be enabled in two ways:

- Per-port: `SW3(config-if)# spanning-tree guard loop`
- Default: `SW3(config-if)# spanning-tree loopguard default`
    - This enables Loop Guard on <ins>all ports</ins>
    - Use `SW3(config-if)# spanning-tree guard none` to disable it on specific ports, if needed.

> [!NOTE]
<ins>Loop Guard</ins> should be enabled on Root and Non-Designated ports (ports that are supposed to receive BPDUs).


---

### <ins>Loop Guard: CLI Demonstration</ins>

<img width="234" height="218" alt="image" src="https://github.com/user-attachments/assets/94435b24-6392-43ec-b042-96095db67c00" />

Using “Per-Port” method:

<img width="931" height="220" alt="image" src="https://github.com/user-attachments/assets/369f925f-d172-4b00-a744-3982b83b1ca9" />

Using “Default” method:

<img width="931" height="207" alt="image" src="https://github.com/user-attachments/assets/c376898f-5537-43ed-961d-767a1f85123c" />

What if the link connecting SW2-SW3 becomes unidirectional?

<img width="381" height="222" alt="image" src="https://github.com/user-attachments/assets/066918c1-a51e-48f8-af81-180cb5e451d3" />

<img width="935" height="185" alt="image" src="https://github.com/user-attachments/assets/a85e311b-2307-49f2-b9b5-c94dd3f7be50" />

…. then someone fixes the cable and the connection re-establishes.

<img width="241" height="227" alt="image" src="https://github.com/user-attachments/assets/82168511-8473-4be8-81b0-2eb84a88498f" />

<img width="936" height="182" alt="image" src="https://github.com/user-attachments/assets/8d9f49e9-7edf-431b-a4df-2c31a1bc852d" />

Loop Guard re-enables the port and SW3’s G0/1 port returns to Non-Designated / Blocking status.

---

### <ins>Loop Guard & Root Guard</ins>

<img width="469" height="222" alt="image" src="https://github.com/user-attachments/assets/8be3f402-4aaf-4052-b423-4af66c230598" />

<ins>Loop Guard</ins> and <ins>Root Guard</ins> are mutually exclusive.

- They can’t be enabled on the same port at the same time.
- <ins>Root Guard</ins> is meant to prevent <ins>Designated ports</ins> from becoming <ins>Root ports</ins>.
- <ins>Loop Guard</ins> is meant to prevent <ins>Non-Designated or Root ports</ins> from becoming <ins>Designated ports</ins>.

If Loop Guard is configured on a port (`spanning-tree guard loop`) and you then configure Root Guard (`spanning-tree guard root`), Loop Guard will be disabled on the port and vice-versa.

If Loop Guard is enabled by Default (`spanning-tree loopguard default`) and you then configure Root Guard on a port, Loop Guard will be disabled on the port.

- The more SPECIFIC configuration (interface vs. global) takes effect.

---

### <ins>SUMMARY</ins>

<ins>Loop Guard</ins> protects the network from loops by blocking a port if it unexpectedly stops receiving BPDUs.

- A software bug preventing a Switch from sending BPDUs.
- A hardware issue causing a unidirectional link.

A <ins>unidirectional link</ins> is a network link where data transmission occurs in only one direction.

- Typically caused by Layer 1 issues on fiber-optical cables.
    - If the connected devices don’t detect the issue and disable their interfaces, it can result in a unidirectional link.
    - If a Root or Non-Designated port stops receiving BPDUs, it will become a Designated port, potentially causing a Layer 2 loop.

If a Loop Guard-enabled port stops receiving BPDUs, it enters the <ins>Broken</ins> *(Loop Inconsistent)* state, effectively disabling the port.

- If it starts receiving BPDUs again, it will be automatically re-enabled.

Loop Guard can be enabled in <ins>two ways</ins>:

1. Per-port: `SW3(config-if)# spanning-tree guard loop`
2. Default: `SW3(config-if)# spanning-tree loopguard default`
    - This enables Loop Guard on all ports
    - Use `SW3(config-if)# spanning-tree guard none` to disable it on specific ports, if needed.

<ins>Loop Guard</ins> and <ins>Root Guard</ins> are mutually exclusive.

- If Loop Guard is configured on a port and you then configure Root Guard, Loop Guard will be disabled on the port (and vice-versa).
- If Loop Guard is enabled by default (`spanning-tree loopguard default`) and you then configure Root Guard on a port, Loop Guard will be disabled on the port.
