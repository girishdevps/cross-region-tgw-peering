# 🌐 AWS Cross-Region Transit Gateway Peering | Mumbai ↔ Osaka

![AWS](https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws)
![Networking](https://img.shields.io/badge/Networking-Advanced-blue)
![Transit Gateway](https://img.shields.io/badge/AWS-Transit%20Gateway-purple)
![Regions](https://img.shields.io/badge/Regions-Mumbai%20%7C%20Osaka-green)
![Status](https://img.shields.io/badge/Project-Implemented-success)

## 📌 Project Overview

This project demonstrates a multi-region AWS networking architecture using **AWS Transit Gateway (TGW)** and **Inter-Region Transit Gateway Peering**.

The objective is to establish private network connectivity between five VPCs distributed across two AWS regions:

- **Mumbai Region:** Three VPCs connected through one Transit Gateway.
- **Osaka Region:** Two VPCs connected through another Transit Gateway.
- **Cross-Region Connectivity:** Both Transit Gateways are connected using a Transit Gateway Peering Attachment.

This architecture enables communication between VPCs across different AWS regions using private IP addresses without exposing application traffic directly to the public internet.

## 🎯 Project Objectives

- Build a multi-VPC networking architecture.
- Connect multiple VPCs using AWS Transit Gateway.
- Establish cross-region connectivity between Mumbai and Osaka.
- Configure Transit Gateway Peering.
- Implement static routing between regions.
- Configure VPC route tables.
- Test private IP connectivity between EC2 instances.
- Understand AWS network routing and troubleshooting.

## 🏗️ Architecture Diagram

![AWS Cross-Region Transit Gateway Architecture](architecture.png)

**Architecture Summary:**

| Component | Mumbai | Osaka |
|---|---|---|
| AWS Region | ap-south-1 | ap-northeast-3 |
| Transit Gateway | 1 | 1 |
| VPCs | 3 | 2 |
| TGW Peering | Connected | Connected |
| Cross-region routing | Configured | Configured |

## 🌍 Network Architecture & CIDR Planning

### Mumbai Region (ap-south-1)

| VPC | CIDR Block |
|---|---|
| VPC-1 | `31.0.0.0/16` |
| VPC-2 | `41.0.0.0/16` |
| VPC-3 | `51.0.0.0/16` |

**Mumbai Transit Gateway ID:**

` tgw-0262d63d1abc0d67b `

### Osaka Region (ap-northeast-3)

| VPC | CIDR Block |
|---|---|
| VPC-4 | `61.0.0.0/16` |
| VPC-5 | `71.0.0.0/16` |

**Osaka Transit Gateway ID:**

` tgw-028f1b1de520cbf8b `

## 🔗 Implementation Steps

### 1. Create VPC Infrastructure

Created five independent VPCs across two AWS regions.

- Three VPCs in Mumbai.
- Two VPCs in Osaka.
- Configured subnet networking and EC2 instances.
- Used non-overlapping CIDR blocks.

### 2. Configure Mumbai Transit Gateway

Created a Transit Gateway in Mumbai and attached all three Mumbai VPCs.

**Connected VPCs:**
- VPC-1: `31.0.0.0/16`
- VPC-2: `41.0.0.0/16`
- VPC-3: `51.0.0.0/16`

Configured Transit Gateway route tables to enable communication between the attached VPCs.

### 3. Configure Osaka Transit Gateway

Created another Transit Gateway in Osaka and attached both Osaka VPCs.

**Connected VPCs:**
- VPC-4: `61.0.0.0/16`
- VPC-5: `71.0.0.0/16`

Configured routing for communication between the Osaka VPCs.

### 4. Establish Inter-Region TGW Peering

Created a Transit Gateway Peering Attachment between the existing Mumbai and Osaka Transit Gateways.

Implementation:

1. Selected the existing Mumbai TGW as the requester.
2. Selected the Osaka region.
3. Selected the existing Osaka TGW as the accepter.
4. Created the peering attachment.
5. Accepted the peering request in Osaka.
6. Verified that the attachment reached `Available` state.

**Peering Attachment ID:**

` tgw-attach-08bd40fb7694590a4 `

### 5. Configure Mumbai TGW Static Routes

Added static routes in the Mumbai Transit Gateway route table.

| Destination CIDR | Target |
|---|---|
| `61.0.0.0/16` | TGW Peering Attachment |
| `71.0.0.0/16` | TGW Peering Attachment |

These routes direct traffic destined for Osaka through the inter-region peering connection.

### 6. Configure Osaka TGW Static Routes

Added static routes in the Osaka Transit Gateway route table.

| Destination CIDR | Target |
|---|---|
| `31.0.0.0/16` | TGW Peering Attachment |
| `41.0.0.0/16` | TGW Peering Attachment |
| `51.0.0.0/16` | TGW Peering Attachment |

These routes direct traffic destined for Mumbai through the peering connection.

**Important:** Transit Gateway peering routes are configured statically and are not automatically propagated across the peering attachment.

### 7. Configure VPC Route Tables

Added remote-region routes to the VPC route tables.

**Mumbai VPC route tables:**

| Destination | Target |
|---|---|
| `61.0.0.0/16` | Mumbai TGW |
| `71.0.0.0/16` | Mumbai TGW |

Applied to the relevant subnet route tables in all three Mumbai VPCs.

**Osaka VPC route tables:**

| Destination | Target |
|---|---|
| `31.0.0.0/16` | Osaka TGW |
| `41.0.0.0/16` | Osaka TGW |
| `51.0.0.0/16` | Osaka TGW |

Applied to the relevant subnet route tables in both Osaka VPCs.

## 🧪 Connectivity Testing

The objective of testing is to verify private communication between EC2 instances across the two AWS regions.

### 1. ICMP Connectivity (Ping)

From a Mumbai EC2 instance:

```bash
ping -c 4 <OSAKA-VPC-4-PRIVATE-IP>
ping -c 4 <OSAKA-VPC-5-PRIVATE-IP>
```

From an Osaka EC2 instance:

```bash
ping -c 4 <MUMBAI-VPC-1-PRIVATE-IP>
ping -c 4 <MUMBAI-VPC-2-PRIVATE-IP>
ping -c 4 <MUMBAI-VPC-3-PRIVATE-IP>
```

### 2. Routing Verification

Check the EC2 operating system routing decision:

```bash
ip route
ip route get <REMOTE-PRIVATE-IP>
```

### 3. TCP Connectivity Testing

On an Osaka EC2 instance:

```bash
sudo dnf install nginx -y
sudo systemctl enable --now nginx
```

From a Mumbai EC2 instance:

```bash
curl -I http://<OSAKA-PRIVATE-IP>
```

Test TCP port connectivity:

```bash
nc -zv <OSAKA-PRIVATE-IP> 80
```

### 4. Network Path Testing

Install traceroute:

```bash
sudo dnf install traceroute -y
```

Test the network path:

```bash
traceroute <OSAKA-PRIVATE-IP>
```

Note: Some intermediate AWS network hops may not respond to traceroute probes. This does not necessarily indicate a connectivity failure.

## 🔐 Security Configuration

The following network security configurations are important:

- Configure Security Groups to allow required application traffic.
- Allow ICMP traffic for ping testing.
- Configure NACL inbound and outbound rules.
- Restrict access to required VPC CIDR ranges.
- Use private IP addresses for inter-region communication.
- Avoid unnecessary public exposure of EC2 instances.

## 📊 Expected Connectivity Matrix

| Source | Destination | Expected Connectivity |
|---|---|---|
| Mumbai VPC-1 | Osaka VPC-4 | Yes |
| Mumbai VPC-1 | Osaka VPC-5 | Yes |
| Mumbai VPC-2 | Osaka VPC-4 | Yes |
| Mumbai VPC-2 | Osaka VPC-5 | Yes |
| Mumbai VPC-3 | Osaka VPC-4 | Yes |
| Mumbai VPC-3 | Osaka VPC-5 | Yes |
| Osaka VPC-4 | All Mumbai VPCs | Yes |
| Osaka VPC-5 | All Mumbai VPCs | Yes |

Connectivity requires correct routing in both directions and appropriate security rules.

## ⚠️ Important Networking Concepts Learned

### VPC Peering vs Transit Gateway Peering

| Feature | VPC Peering | TGW Peering |
|---|---|---|
| Connection | Direct VPC-to-VPC | TGW-to-TGW |
| Multiple VPCs | Individual connections | Centralized hub architecture |
| Cross-region | Supported | Supported |
| Transitive routing | Not supported | Not supported |

### Important TGW Peering Limitation

Transit Gateway Peering does not support transitive routing.

In this project, each Mumbai VPC can communicate with each Osaka VPC because the required remote VPC CIDR routes are explicitly configured on both sides.

A peered TGW cannot be used as a transit path to reach additional networks beyond the peer TGW.

## 🛠️ Troubleshooting

| Problem | Possible Cause |
|---|---|
| Ping fails | Security Group or NACL rules |
| No route to destination | Missing VPC route |
| TGW traffic fails | Missing or incorrect TGW route |
| Peering unavailable | Pending acceptance or attachment issue |
| TCP connection fails | Service not running or port blocked |
| One-way connectivity | Missing return route |

## 📚 AWS Services Used

- Amazon VPC
- AWS Transit Gateway
- Transit Gateway VPC Attachments
- Transit Gateway Peering Attachments
- Transit Gateway Route Tables
- Amazon EC2
- VPC Route Tables
- Security Groups
- Network ACLs

## 🚀 Future Improvements

- Implement VPC Flow Logs for network traffic analysis.
- Integrate Amazon CloudWatch for monitoring.
- Explore centralized network security.
- Study hybrid connectivity between on-premises infrastructure and AWS.
- Automate infrastructure provisioning using Terraform.

## 💡 Key Learning Outcomes

Through this hands-on project, I gained practical experience in:

1. Designing multi-VPC AWS architectures.
2. Connecting VPCs using Transit Gateway.
3. Establishing cross-region TGW peering.
4. Configuring static routes across AWS regions.
5. Understanding network traffic flow.
6. Troubleshooting private IP connectivity.
7. Understanding scalable cloud networking architecture.

---

## 👨‍💻 Author

**Girish Kumar Lohar**

BCA Graduate | Cloud & DevOps Enthusiast

GitHub: [@girishdevps](https://github.com/girishdevps)

---

⭐ If you find this project useful, feel free to explore the implementation and learn AWS networking through hands-on practice.

**Built with AWS | Hands-on Cloud Networking | Mumbai ↔ Osaka**
