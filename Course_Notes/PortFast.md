# 21a. PortFast (STP Toolkit)


<aside>

<ins>**PortFast**</ins>:

Allows Switch ports connect to end hosts to immediately enter the STP Forwarding State, bypassing Listening and Learning.

</aside>

---

### <ins>PortFast (The Problem)</ins>

<img width="748" height="214" alt="image" src="https://github.com/user-attachments/assets/09c49d11-d392-415a-b20b-eef8d76d2720" />

When an end host connects to a Switch port, the port becomes <ins>**Up/Up**</ins> but can’t send/receive data yet.

It is a <ins>Designated port</ins> but will take 30 seconds before it enters the <ins>Forwarding</ins> state:

- 15 seconds in <ins>Listening</ins>
- 15 seconds in <ins>Learning</ins>.

This leads to a poor User experience.

- The user probably doesn’t even know STP exists.
- They just know “the internet doesn’t work” for 30 seconds when they connect their computer.
- This wait is unnecessary because there is no risk of a Layer 2 loop occurring between a Switch and a PC

---

### <ins>PortFast Configuration: Default</ins>

<img width="561" height="123" alt="image" src="https://github.com/user-attachments/assets/b74fe3cb-93d4-4717-bd06-99fbbfd8efcc" />

When PortFast is configured on a port, the port immediately enters the Forwarding state when connected to another device.

It bypasses the <ins>Listening / Learning</ins> states and can send/receive data right away.

You can configure PortFast in two ways:

1. Interface config mode:
    
    ```
    SW1 (config-if)# spanning-tree portfast
    ```
    
    This enables PortFast only on the individual interface
    
    <img width="878" height="442" alt="image" src="https://github.com/user-attachments/assets/d29e4542-01b9-4c3f-9996-de04cc33ab87" />

    
2. Global config mode:
    
    ```
    SW1 (config)# spanning-tree portfast default
    ```
    
    This enables PortFast on <ins>all Access ports.</ins>
    
    <aside>
    
    Connections between Switches are almost always <ins>Trunk</ins> links.
    
    Connections to end hosts are almost always <ins>Access</ins> links.
    
    </aside>
    

<img width="905" height="466" alt="image" src="https://github.com/user-attachments/assets/b3a97777-c628-4436-b6be-8919483d006a" />

---

### <ins>PortFast on Trunk ports</ins>

<img width="568" height="99" alt="image" src="https://github.com/user-attachments/assets/e2055bd9-1a8b-41a5-97ce-571015bbd846" />

The standard PortFast configuration commands only enable PortFast on Access ports.

```
Per-port:  SW(config)# spanning-tree portfast
```

```
Default: SW1(config)# spanning-tree portfast default
```

In some cases, you might want to enable PortFast on a Trunk port:

- A port connected to a virtualization server with virtual machines (VMs) in different VLANs.
- A port connected to a router via router-on-a-stick (ROAS).

This can only be configured per-port in interface config mode:

- `SW1(config-if)# spanning-tree portfast trunk`

<img width="868" height="162" alt="image" src="https://github.com/user-attachments/assets/065427e4-ceed-4ac2-9e52-4a07e8bdcf73" />

---

### <ins>PortFast Edge</ins>

In modern Cisco Switches, if you use the commands covered in this lecture, the device will automatically add the `edge` keyword to the configuration.

<img width="522" height="77" alt="image" src="https://github.com/user-attachments/assets/d052af29-68fa-4cb5-999c-c1790ffc9ed3" />

`SW1(config-if)# spanning-tree portfast`

will appear in the running-config as : `spanning-tree portfast edge`

`SW1(config-if)# spanning-tree portfast trunk`

will appear in the running-config as : `spanning-tree portfast edge trunk`

`SW1(config-if)# spanning-tree portfast default` 

will appear in the running-config as :`SW1(config-if)# spanning-tree portfast edge defaults`

<aside>

You can use either version of the commands when configuring PortFast; the end result will be the same - `edge` will always be added in the configuration.

`spanning-tree portfast disable` doesn’t use the `edge` keyword.

</aside>

<img width="888" height="212" alt="image" src="https://github.com/user-attachments/assets/d4cd6771-9f52-44c3-91a4-4d6938c00172" />

---

<ins>**SUMMARY**</ins> :

When a host connects to a Switch port, by default it takes 30 seconds before the port can send/receive data.

<ins>PortFast</ins> allows a Switch port to immediately enter the STP <ins>Forwarding</ins> state, bypassing the <ins>Listening</ins> and <ins>Learning</ins> states.

It can be configured in <ins>two ways</ins>:

1. Interface config mode:
    
    ```
    SW1 (config-if)# spanning-tree portfast [edge]
    ```
    
    This enables PortFast only on the individual interface. Only active in Access mode.
    
2. Global config mode:
    
    ```
    SW1 (config)# spanning-tree portfast [edge] default
    ```
    
    This enables PortFast on <ins>all Access ports.</ins>
    
    You can then use `spanning-tree portfast` disable to disable PortFast on specific ports.
    

PortFast should not be configured on ports connected to a Switch, as it can cause temporary Layer 2 loops.

You can enable PortFast on a Trunk port with `spanning-tree portfast [edge] trunk`.
