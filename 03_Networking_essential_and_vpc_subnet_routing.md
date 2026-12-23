# AWS Networking Essentials & VPC Architecture

Core concepts, routing workflows, and security boundaries for **Amazon Virtual Private Cloud (VPC)**—a high-weight topic on the **AWS Certified Cloud Practitioner (CLF-C02)** exam.

---

## 1. Core VPC Building Blocks
* **Amazon VPC:** A logically isolated virtual network dedicated to your AWS account within a single **AWS Region** (spans multiple Availability Zones).
* **CIDR Block:** The IPv4 address range assigned to a VPC (e.g., `10.0.0.0/16` gives 65,536 IP addresses).
* **Subnets:** Smaller subdivisions of a VPC CIDR block. **One subnet = One Availability Zone (AZ)** (cannot span multiple AZs).
  * **Public Subnet:** Has a route in its Route Table pointing to an **Internet Gateway (IGW)**; used for public-facing web servers or load balancers.
  * **Private Subnet:** Has no direct route to an Internet Gateway; used for backend application servers and databases (RDS).

---

## 2. Gateways & Traffic Routing
* **Route Table:** Contains rules (routes) determining where network traffic from a subnet is directed. Every subnet must be associated with a route table.
* **Internet Gateway (IGW):** A horizontally scaled, redundant VPC component that allows bidirectional communication between instances in **public subnets** and the internet.
* **NAT Gateway:** Placed inside a **public subnet** to allow instances in **private subnets** to initiate outbound internet traffic (e.g., downloading OS/security updates) while blocking unsolicited inbound connections from the internet.
* **VPC Peering:** Connects two VPCs privately using internal IP addresses (non-transitive: if A peers with B, and B peers with C, A cannot talk to C through B).
* **AWS Direct Connect:** A dedicated physical fiber-optic connection between an on-premises data center and AWS (consistent low latency, bypasses public internet).
* **AWS Site-to-Site VPN:** Encrypted IPsec tunnel over the public internet connecting an on-premises network to an AWS VPC.

---

## 3. Defense-in-Depth: Security Groups vs. Network ACLs (NACLs)
This comparison is frequently tested on the **CLF-C02** exam:

| Feature | Security Group (SG) | Network ACL (NACL) |
| :--- | :--- | :--- |
| **Operates At** | **Instance level** (EC2 ENI) | **Subnet level** (all traffic entering/exiting subnet) |
| **Rule Types** | **Allow rules only** (implicit deny by default) | **Both Allow and Deny rules** (evaluated in numerical order) |
| **Statefulness** | **Stateful** — return traffic is automatically allowed regardless of outbound rules | **Stateless** — return traffic must be explicitly allowed in both inbound & outbound rules |
| **Evaluation** | Evaluates **all rules** together before deciding | Evaluates rules **in order** starting with lowest rule number (e.g., `100` before `200`) |

---

## 4. Edge & DNS Services
* **Amazon Route 53:** Highly available, scalable cloud Domain Name System (DNS) web service (also performs health checks and traffic routing).
* **Amazon CloudFront:** Global Content Delivery Network (CDN) that caches static and dynamic content at **Edge Locations** closer to end users for low latency.
* **Elastic Load Balancing (ELB):** Automatically distributes incoming application traffic across multiple targets (EC2 instances) in multiple Availability Zones for fault tolerance.
