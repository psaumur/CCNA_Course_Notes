# 3a. How the TCP/IP Model Actually Works

### <ins>Protocols and Standards</ins>

A protocol is a set of rules defining how data should be communicated between devices over a network.

- The “languages” that computers use to communicate.

Since the early days of computer networking, there have been several attempts to define the functions needed for computers to communicate with each other.

- Often developed by a specific vendor (eg: IBM) to be used with their own products.
- With a proprietary approach, enabling communications between different vendor’s products was difficult.

A <ins>standard</ins> is an agreed-upon specification that describes how a protocol or technology should work.

- With <ins>vendor-neutral</ins> standards, devices of all types can communicate with each other.
    - An Apple MacBook can access a website hosted on a web server running Linux.
    - A PC running Windows can send an email that can be read on a smartphone running Android.

---

### <ins>A Bit of History</ins>

Early work on the computer networks that would evolve into today’s Internet began in the 1960s.

- The US Department of Defense’s <ins>ARPA</ins> (Advanced Research Projects Agency) funded <ins>ARPANET</ins>, which cam online in 1969 to connect mainframes at universities and labs.
- Originally used a protocol called NCP (Network Control Program).

Vint Cerf and Bob Kahn (working at DARPA) began developing <ins>TCP</ins> (Transmission Control Program) in 1974.

- Later divided into two protocols still used today:
    - <ins>Transmission Control Protocol (TCP)</ins>
    - <ins>Internet Protocol (IP)</ins>

These two protocols form the foundation of the protocol suite known as TCP/IP today.

- ARPANET full switched to TCP/IP on January 1, 1983.

TCP/IP became dominant over vendor-proprietary solutions at the time because it was published as a set of open standards that any vendor could complement, and it could run over many different types of networks.

---

### <ins>Who Defines The Standards?</ins>

Most networking standards are developed by independent standards organizations, not by a single vendor, with participation from engineers at many companies.

<ins>IEEE (Institute of Electrical and Electronics Engineers)</ins>

- Develops many of the technologies used on local area netoworks:
    - <ins>Ethernet (802.3)</ins>
    - <ins>Wi-Fi (802.11)</ins>

<ins>IETF (Internet Engineering Task Force)</ins>

- Open community that defines protocols used on the Internet:
    - TCP, IP, UDP, HTTP, DNS, etc.
- Publishes standards in documents called <ins>RFCs</ins> (Request for Comments)

---

### <ins>Layered Models</ins>

Networks do a lot of different jobs to move data from one computer to another.

- Physical transmission of signals, local delivery on a LAN, routing traffic between networks, end-to-end conversations, applications, etc.

A model lets us group related jobs into layers.

- Each layer has a specific role.
- Each layer uses the services of the layer below and provides services to the layer above.

Protocols live (mostly) at one layer.

- Examples later: IP, TCP, HTTP, etc.
- Together they form a <ins>stack</ins> of protocols that work as a team (the <ins>network stack</ins>).

The model is a description, not a law.

- Different textbooks/courses use slightly different models (4-layer, 5-layer, etc.)

<img width="412" height="252" alt="image" src="https://github.com/user-attachments/assets/e7388abb-a6ed-4080-a74c-5b3ab2ddb155" />

---

### <ins>Sending A Letter (An Analogy)</ins>

<img width="806" height="193" alt="image" src="https://github.com/user-attachments/assets/187aba62-908c-4909-a00f-165a460e08f9" />

You write a letter addressed to your friend, <ins>Bob</ins>.

You put the letter in an envelope addressed to <ins>Bob’s house</ins>.

You deliver the envelope in your car to <ins>Post Office A</ins>.

- <ins>Post Office A</ins> moves the envelope to a truck and delivers it to <ins>Post Office B</ins>.
- <ins>Post Office B</ins> moves the envelope to a new truck and delivers it to <ins>Bob’s House</ins>.

The letter, addressed to <ins>Bob</ins>, is read by <ins>Bob</ins>.

---

### <ins>Building A Model</ins>

<img width="806" height="193" alt="image" src="https://github.com/user-attachments/assets/3265cdff-1484-498e-9f86-55e8b81407f4" />


```
Content Layer: 

The text of the letter, what you actually want to say.
```
```
Recipient Layer:

“To Bob” vs “To: Bob’s wife” : the intended recipient inside the house
```

```
Address Layer: 

The intended destination address for the house where the recipient lives.
```

```
Local Delivery Layer:

Delivery to the next stop on the path using cars/trucks: Post Office A, then Post Office B, then Bob’s House.
```
<img width="317" height="204" alt="image" src="https://github.com/user-attachments/assets/2f8ccb8a-8887-4896-ab12-2913f95818b4" />

```
Infrastructure Layer:

The roads that carry the cars and trucks.
```

---

### <ins>Separation of Layers</ins>

Each layer has it’s own job

- Layers work together to deliver the message, but each one focuses on it’s own task.

What happens inside one layer doesn’t change the job of the other layers.

- Changing the content of the letter doesn’t change the delivery steps.
- Changing the delivery path doesn’t affect the letter itself.

---

### <ins>The TCP/IP Model</ins>

<img width="707" height="355" alt="image" src="https://github.com/user-attachments/assets/ae71dc38-ae05-49a6-b597-923151652c82" />

Analogy mapped to actual network processes

<img width="776" height="406" alt="image" src="https://github.com/user-attachments/assets/a7f0d115-2a2a-4648-9054-d347a1b5ec05" />

---

### <ins>Layer 1: The Physical Layer</ins>

<img width="183" height="221" alt="image" src="https://github.com/user-attachments/assets/abec9dfa-0813-402f-b8c6-ffb7f2601e81" />

<img width="658" height="71" alt="image" src="https://github.com/user-attachments/assets/96d5d8c0-160a-4a4b-9d32-1b4fd3836ca9" />

The <ins>Physical Layer</ins> (Layer 1) sends and receives bits as electrical, optical, radio signals over the medium.

Defines things like cables, connectors, signal levels, and link speeds.

<ins>Examples</ins>:

- Copper UTP cables, fibre-optic cables, Wi-Fi radios and antennas.

The physical aspects of transmitting data are very complex.

- Network engineers typically don’t have to know the low-level details.

<img width="610" height="183" alt="image" src="https://github.com/user-attachments/assets/6e98a1b7-ed24-4e76-8d2f-3c4b0179c2cb" />

---

### <ins>Layer 2: Local Network Layer</ins>

<img width="174" height="219" alt="image" src="https://github.com/user-attachments/assets/be857641-5826-4709-8301-09ea90bca672" />

<img width="681" height="122" alt="image" src="https://github.com/user-attachments/assets/ccbd2de8-8341-4355-a44d-1e10da054772" />

The <ins>Local Network layer</ins> (Layer 2) provides <ins>hop-to-hop</ins> delivery of messages on a local network.

- A hop is one step along the path between two devices:
    - From one router or host, to the next router or host in the path.
- Switches don’t count: a switch just extends the local network, allowing multiple devices to connect.

Uses <ins>MAC (Media Access Control) addresses</ins> to identify interfaces.

- <ins>PC1</ins> sends the message to the MAC address of <ins>R1’s G1 interface (NIC)</ins>.
- <ins>R1</ins> sends the message to the MAC address of <ins>R2’s G1 interface (NIC)</ins>.
- <ins>R2</ins> sends the message to the MAC address of <ins>SRV1’s interface (NIC)</ins>.

Protocols at this layer include:

- Ethernet (IEEE 802.3)
- Wi-Fi (IEEE 802.11)

---

### <ins>Layer 3: Internet Layer</ins>

<img width="179" height="221" alt="image" src="https://github.com/user-attachments/assets/9022bed3-85c8-4c61-9fbe-237e449bd364" />

<img width="655" height="102" alt="image" src="https://github.com/user-attachments/assets/445eabb1-bcc4-473c-af58-e697865efd26" />

The Internet layer (Layer 3) provides end-to-end delivery between hosts across multiple networks.

- Internet = Internetwork (between networks)

Uses IP addresses to identify hosts in the network.

- When PC1 sends a message to SRV1, it addresses the message to SRV1’s IP address.

Routers operate mainly at this layer, using the message’s destination IP address to forward the message toward its final destination host.

Protocols at this layer include:

- IP (IPv4, IPv6)
- ICMP (Internet Control Message Protocol)

---

### <ins>Layer 4: Transport Layer</ins>

<img width="177" height="222" alt="image" src="https://github.com/user-attachments/assets/6bfe47c5-c6eb-4261-ac95-3916689d14c7" />

<img width="708" height="178" alt="image" src="https://github.com/user-attachments/assets/34daf503-3c51-4720-8b7d-6c0ac769663b" />

The <ins>Transport layer</ins> (Layer 4) provides end-to-end communication between application processes.

- Also called “process-to-process” or “service-to-service”.

Uses <ins>port numbers</ins> to identify the processes on each host.

- When the web client on PC1 wants to send a request to the web server running on SRV1, it addresses the message to port 80.

Runs mainly on the communicating hosts (PC1 and SRV1); routers normally operate based on IP (Layer 3), not on Transport-layer information.

Protocols at this layer include:

- UDP (User Datagram Protocol): simple and efficient.
- TCP (Transmission Control Protocol): more robust features beyond basic message addressing.

---

### <ins>Layer 5: Application Layer</ins>

<img width="174" height="218" alt="image" src="https://github.com/user-attachments/assets/e443dd0d-4404-41b8-9d1b-e8c0be7f3f3e" />

<img width="727" height="166" alt="image" src="https://github.com/user-attachments/assets/c9fc0c06-2e08-4ef3-94b4-877412c33730" />

The <ins>Application layer</ins> (Layer 5) is where network communications meet applications.

- Usually called <ins>Layer 7</ins> (more info on that later…)

Defines how application processes format, send, and interpret data.

Protocols at this layer define message formats and rules for specific tasks, such as:

- Browsing web pages (HTTP/HTTPS)
- Transferring files (FTP, TFTP)
- Sending/receiving email (SMTP, POP3, IMAP)

Network infrastructure devices (router, switches) don’t care about Application-layer details.

- They just move messages across the network
- Only the communicating hosts interpret the data.

---

### <ins>Encapsulation & Decapsulation</ins>

<ins>Encapsulation</ins>:

The <ins>Application Layer</ins> prepares the data to be sent over the network.

As the message moves down the stack, each layer <ins>encapsulates</ins> the data with a <ins>header</ins>, including the information needed for that layer.

- Source and Destination addresses (port numbers, IP addresses, MAC addresses), etc.
- Layer 2 also adds a <ins>trailer</ins> that the receiving device uses to check for transmission errors.

The <ins>Physical Layer</ins> transmits the bits as signals over the physical medium.

- The <ins>L2 header</ins> is transmitted first, and the <ins>L2 trailer</ins> is transmitted last.

<img width="742" height="315" alt="image" src="https://github.com/user-attachments/assets/e9c29ec9-dee0-40a5-adcf-30602b1c2e3d" />

<ins>Decapsulation</ins>:

The receiving device receives the message as a stream of bits at Layer 1.

The device examines the information in the Layer 2 header and trailer, and then removes them (<ins>decapsulation</ins>).

- The decapsulation process continues up the stack: Layer 3 removes the Layer 3 header, then Layer 4 removes the L4 header, then the data is delivered to the Application Layer.

The application processes the data and, if needed, generates a response that goes back down the stack.

<img width="735" height="303" alt="image" src="https://github.com/user-attachments/assets/06c1c2a0-c23a-44e4-9c44-ad7568286a5f" />

---

### <ins>Protocol Data Units (PDUs)</ins>

<img width="328" height="377" alt="image" src="https://github.com/user-attachments/assets/cf551d99-cd74-41c1-977f-ebd04121a956" />

At each stage in the encapsulation / decapsulation process, there is a name given to the message:

- The combination of data and a L4 Header is called a <ins>segment</ins> (TCP) or <ins>datagram</ins> (UDP).
    - TCP creates segments, UDP creates datagrams.
- The combination of a <ins>segment/datagram</ins> and a L3 header is called a <ins>packet</ins>.
- The combination of a packet and a L2 header/trailer is called a <ins>frame</ins>.
    - This is what is actually sent over the wire.

We can use alternative names to describe the message at each stage: <ins>protocol data unit (PDU).</ins>

- A segment or datagram is a <ins>Layer 4 PDU (L4PDU)</ins>.
- A packet is a <ins>Layer 3 PDU (L3PDU)</ins>.
- A frame is a <ins>Layer 2 PDU (L2PDU)</ins>.

The contents of each PDU (everything encapsulated by that layer’s header/trailer) are called the <ins>payload</ins>.

- A <ins>segment</ins> or <ins>datagram’s</ins> payload is the <ins>application data</ins>.
- A <ins>packet</ins>’s payload is a <ins>segment</ins> or <ins>datagram</ins>.
- A <ins>frame</ins>’s payload is a <ins>packet</ins>.

---

### <ins>Adjacent-Layer Interaction</ins>

<img width="787" height="308" alt="image" src="https://github.com/user-attachments/assets/ae827f77-16da-4e80-80be-c28c6f623caf" />

Each layer provides a service to the layer above it, and is serviced by the layer below it (<ins>adjacent-layer interaction</ins>).

<ins>Layer 4</ins> provides a service to <ins>Layer 5</ins>, by delivering data to the correct application using port numbers.

<ins>Layer 3</ins> provides a service to <ins>Layer 4</ins>, by delivering segments/datagrams to the correct destination host using IP addresses.

<ins>Layer 2</ins> provides a service to <ins>Layer 3</ins>, by delivering packets to the next hop using MAC addresses.

<ins>Layer 1</ins> provides a service to <ins>Layer 2</ins>, by sending and receiving frames as electrical, optical, or radio signals.

---

### <ins>Same-Layer Interaction</ins>

<img width="780" height="307" alt="image" src="https://github.com/user-attachments/assets/041c9210-b51e-4fc9-9f1e-c9bb7acb5f98" />

Each layer communicates with the same layer on other devices (<ins>same-layer interaction</ins>).

- The Application layer on one host sends data to the Application layer on the other host.
- A segment/datagram is addressed to the <ins>Layer 4 port number</ins> of the correct application on the destination host.
- A packet is addressed to the <ins>Layer 3 IP address</ins> of the destination host.
- A frame is addressed to the <ins>Layer 2 MAC address</ins> of the next hop.
- Signals sent out of a physical port are received by a <ins>physical port</ins> on the connected device.

---

### <ins>Separation of Layers</ins>

<img width="800" height="309" alt="image" src="https://github.com/user-attachments/assets/69b30746-9312-4dc8-a1d0-5799a192ad9e" />

Each layer has it owns job and provides a specific service to the layers above.

- The layers are modular.

As long as each layer keeps its “contract” with the other layers, we can improve or replace protocols at different layers without redesigning everything.

That flexibility is one of the main benefits of a layered model.

---

### <ins>The OSI Model</ins>

<img width="304" height="251" alt="image" src="https://github.com/user-attachments/assets/a3432667-7bd0-40e4-8bdd-8eb7a24e5164" />

TCP/IP development started in the 1970s (ARPANET work, early TCP/IP specs).

In the late 1970s and 198s, the <ins>International Organization for Standardization (ISO)</ins> designed a 7-layer <ins>Open Systems Interconnection (OSI)</ins> model and a matching protocol suite.

- The goal was to create international, vendor-neutral networking standards that could unify existing proprietary stacks and potentially replace TCP/IP.

Governments, including the US, promoted OSI as the preferred/recommended stack for new deployments.

OSI protocols ended up being late and complex, and never gained the same deployment as TCP/IP.

- TCP/IP “won” in the real world, although some OSI technologies are still used.

Today, almost all real networks use TCP/IP, but the 7-layer OSI model survives as a reference/teaching model and a common way to talk about “layers”.

Most networking resources use a 5-layer model like the one covered in this video, but with names from the OSI model.

- That is why the TCP/IP Application layer is often called <ins>Layer 7</ins>.

---

### <ins>Other versions (not on exam)</ins>

<img width="757" height="428" alt="image" src="https://github.com/user-attachments/assets/e1769a31-ac13-4027-abb3-f3584b98ac31" />

---

<ins>REVIEW (TCP/IP model)</ins>

Understand that TCP/IP Layer model (and the Common 5-Layer model names) and their function.

<img width="745" height="425" alt="image" src="https://github.com/user-attachments/assets/76c59eb1-41e9-41b3-97e3-0a2c6f2a4033" />

Understand the Encapsulation and Decapsulation processes.

<img width="801" height="236" alt="image" src="https://github.com/user-attachments/assets/211d6e76-f9af-4918-80a9-15bc46c0256e" />

Understand PDUs (The layers they function on, and what they do)

<img width="354" height="383" alt="image" src="https://github.com/user-attachments/assets/68e0b2e6-595e-4d06-9879-c253794e4f3b" />

Understand adjacent-layer and same-layer interaction

<img width="792" height="311" alt="image" src="https://github.com/user-attachments/assets/1dd43a05-5775-4d45-b1e8-86fd8c54fff6" />
