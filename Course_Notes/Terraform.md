# 63a. Terraform

<ins>Infrastructure as Code (IaC)</ins> is the practice of provisioning and managing infrastructure (servers, networks, cloud resources) using machine-readable configuration files (code) instead of manual configuration (eg: CLI/GUI).

Ansible, Puppet, and Chef are examples of IaC configuration management tools.

- Ansible manages device configurations using several files:

<img width="787" height="176" alt="image" src="https://github.com/user-attachments/assets/62bdac0a-e9b3-44ce-b9f7-28e692713c56" />

<ins>Terraform</ins> is an IaC-based provisioning tool that automates the creation of infrastructure resources.

 IaC automates infrastructure deployments and management, ensuring consistency, scalability, and repeatability.

---

### <ins>Provisioning vs. Management</ins>

<ins>Configuration Management</ins> (eg: Ansible, Puppet, Chef)

- Manages existing infrastructure by installing software, configuring settings, and maintaining system state.
- Ensures consistency by applying and enforcing configurations across multiple devices.

<ins>Infrastructure Provisioning</ins>

- Creates, modifies, and deletes infrastructure resources such as servers and networking infrastructure.
- Focuses on initial setup rather than ongoing configuration management.

Configuration management tools work on already existing systems, whereas provisioning tools <ins>build infrastructure from scratch</ins>.

<ins>Terraform</ins> (provisioning) and <ins>Ansible</ins> (configuration management) can work together:

- Terraform provisions infrastructure (VMs, networks, storage, etc.) and Ansible provides ongoing configuration and management.

<img width="741" height="187" alt="image" src="https://github.com/user-attachments/assets/cf7fd24f-4b83-4c0c-a9e9-019b71ca8113" />

---

### <ins>Mutable vs. Immutable infrastructure</ins>

Configuration management tools typically use a <ins>mutable infrastructure</ins> approach.

- Infrastructure can be modified after deployment (eg: applying updates, patches, or configuration changes)
- Changes are made in place, meaning existing resources are updated rather than replaced.

<img width="496" height="92" alt="image" src="https://github.com/user-attachments/assets/f6d4e027-a034-4bd0-96b2-18f3860eb0c9" />

<ins>Provisioning tools</ins> employ an <ins>immutable infrastructure</ins> approach.

- Infrastructure cannot be changed after deployment.
    - “Changes” involve replacing the previous resource with a new version.
- No <ins>configuration drift</ins>, since each deployment starts from a fresh, predefined state.

<img width="503" height="119" alt="image" src="https://github.com/user-attachments/assets/20985a5c-4640-411d-9520-4453b5207353" />

---

### <ins>Procedural vs. Declaritive</ins>

<ins>Procedural approach</ins> (aka Imperative)

- Follows <ins>explicit steps</ins> in a <ins>specific order</ins> to achieve the desired outcome.
- The user must define each action to configure the infrastructure.
- Provides greater control compared to a declarative approach.

<ins>Declarative approach</ins>

- Defines the desired end state.
- The tool (eg: Terraform) figures out the steps needed to achieve the goal.
- Easier to maintain and ensures consistency across deployments.

A <ins>procedural</ins> approach focuses on <ins>how</ins> to make changes (explicit steps).

- “Configure router’s hostname with `hostname R1`”
- “Configure the IP address of G0/1 with `ip address 192.168.1.1 255.255.255.0`”
- “Enable the interface with `no shutdown`”
- etc…

A <ins>declarative</ins> approach focuses on <ins>what</ins> the final state should be.

- “Create a router named R1 with IP address 192.168.1.1/24 on its G0/1 interface, ensuring the interface is enabled”.

<img width="637" height="102" alt="image" src="https://github.com/user-attachments/assets/809990c0-4339-47ed-a520-a2b782d59c97" />

---

### <ins>Terraform</ins>

<ins>Terraform</ins> is an open-source IaC tool developed by Hashicorp (acquired by IBM in 2025).

It is primarily a <ins>provisioning</ins> tool, focused on deploying infrastructure resources on various cloud & on-prem platforms.

- These platforms are called <ins>providers</ins> and include AWS, Azure, GCP, Kubernetes, and many more (1000+).
    - This includes integrations with Cisco platforms like <ins>Catalyst Center</ins>, <ins>ACI</ins>, and <ins>IOS XE</ins>.

Like Ansible, Terraform uses a <ins>push</ins> model and is <ins>agentless</ins>; it does not require a software agent on infrastructure it provisions or manages.

<img width="791" height="231" alt="image" src="https://github.com/user-attachments/assets/c69ca92d-e1c8-413c-a56c-424d26bf9aef" />

The basic Terraform workflow consists of <ins>three main steps</ins>:

1. <ins>Write</ins>: Define the desired state of your infrastructure resources in configuration files. 
2. <ins>Plan</ins>: Verify the changes that will be executed before applying them.
3. <ins>Apply</ins>: Execute the plan to provision and manage the infrastructure resources.

While Terraform Core is written in <ins>Go</ins>, configuration files are written in <ins>Hashicorp Configuration Language (HCL)</ins>.

- HCL is an example of a <ins>domain-specific language (DSL)</ins>, a type of language specialized for a particular purpose.
    - Because DSLs are specialized, they allow users to perform complex tasks with much less effort than a general language (like Python or Go) would require.
    

---

### <ins>SUMMARY</ins>

<ins>Infrastructure as Code (IaC)</ins> is the practice and provisioning and managing infrastructure (servers, networks, cloud resources) using machine-readable configuration files (code) instead of manual configuration (eg: CLI/GUI).

<ins>Configuration management</ins> tools (eg: Ansible, Puppet, Chef) focus on managing existing infrastructure by installing software, configuring settings (eg: router configurations) and maintaining system state.

<ins>Infrastructure provisioning</ins> tools (eg: Terraform) focus on creating, modifying, and deleting infrastructure resources.

<ins>Mutable infrastructure</ins> can be modified after deployment (eg: applying updates, patches, or configuration changes).

<ins>Immutable infrastructure</ins> cannot be charged after deployment; changes involve replacing the previous resource with a new version.

A <ins>procedural</ins> (imperative) approach follows explicit steps in a specific order to achieve the desired outcome.

A <ins>declarative</ins> approach defines the desired end state, and the IaC tool figures out the steps needed to achieve the goal.

<ins>Terraform</ins> is an open-source IaC tool developed by Hashicorp.

- It is primarily a provisioning tool used for deploying infrastructure on <ins>providers</ins> like AWS, Azure, GCP, Kubernetes, etc.
- It interacts with these providers via their APIs.
- Like Ansible, it uses a <ins>push</ins> model and is <ins>agentless</ins>.
- Main components: <ins>Terraform Core</ins>, <ins>configuration files</ins>, <ins>state file</ins>, <ins>providers</ins>.
- The basic Terraform workflow consists of three main steps:
    1. <ins>Write</ins>: Define the desired state of your infrastructure resources in configuration files.
    2. <ins>Plan</ins>: Verify the changes that will be executed before applying them.
    3. <ins>Apply</ins>: Execute the plan to provision and manage the infrastructure resources.
- Terraform Core is written in <ins>Go</ins>, and configuration files are written in <ins>HashiCorp Configuration Language (HCL)</ins>, a DSL.
