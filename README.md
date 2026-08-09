# VPC Peering

## 🔵 What is VPC Peering?

**VPC Peering** is a networking connection between **two VPCs** that allows resources in both VPCs to communicate **privately** using their private IP addresses.

Traffic stays within the AWS network and does not pass through the public Internet.

![peering](./vpc-peering.png)

---

## 🔵 Why Do We Need VPC Peering?

- Enable communication between two VPCs
- Use private IP addresses for communication
- No Internet Gateway required for VPC-to-VPC traffic
- Low latency communication
- Secure network connectivity

---

## 🔵 What Problem Does It Solve?

Suppose you have:

- Production VPC
- Development VPC

By default, they are isolated and cannot communicate.

```text
Production VPC    ❌    Development VPC
```

VPC Peering creates a private connection between them.

```text
Production VPC  ◄────────────►  Development VPC
```

---

## 🔵 How Does VPC Peering Work?

```text
          VPC Peering Connection
Production VPC ◄──────────────► Development VPC
```

Resources communicate using **Private IP addresses**.

---

## 🔵 Requirements

- Two VPCs
- Non-overlapping CIDR blocks
- Route tables updated in both VPCs
- Security Groups allow required traffic

---

## 🔵 Advantages

- Simple to configure
- Low latency
- Private communication
- No Internet required
- No NAT Gateway required

---

## 🔵 Limitations

- Best for a small number of VPCs
- Route management becomes difficult as VPCs increase
- No transitive routing

Example:

```text
VPC-A ◄────► VPC-B ◄────► VPC-C

VPC-A ❌ VPC-C
```

A cannot communicate with C through B.

---

## 🔵 VPC Peering vs Transit Gateway

| Feature            | VPC Peering    | Transit Gateway |
| ------------------ | -------------- | --------------- |
| Architecture       | Point-to-Point | Hub-and-Spoke   |
| Best For           | 2–5 VPCs       | Multiple VPCs   |
| Scalability        | Low            | High            |
| Route Management   | Manual         | Centralized     |
| Transitive Routing | No             | Yes             |

---

## 🔵 When Should You Use VPC Peering?

Use VPC Peering when:

- Only two or a few VPCs need communication
- Development environments
- Small production workloads
- Simple networking requirements

---

## 🔵 Best Practices

- Use non-overlapping CIDR ranges.
- Update route tables on both VPCs.
- Restrict Security Group access.
- Use Transit Gateway instead of many peering connections.

---

## 🔵 Summary

- VPC Peering privately connects two VPCs.
- Communication uses private IP addresses.
- Traffic stays inside the AWS network.
- Route tables must be updated on both VPCs.
- Best suited for small environments.
- Transit Gateway is preferred for large-scale architectures.

---

# VPC Peering Demo (Production Flow)

## 🔵 Demo Architecture

```text
                 VPC Peering Connection
          ◄────────────────────────────►

     Production VPC                Development VPC
     10.0.0.0/16                   10.1.0.0/16

        Public Subnet                Public Subnet
        10.0.1.0/24                  10.1.1.0/24

        EC2 Instance                 EC2 Instance
```

---

## 🔵 Step 1: Create VPC 1

**AWS Console → VPC → Create VPC**

- Name: `prod-vpc`
- CIDR: `10.0.0.0/16`

---

## 🔵 Step 2: Create VPC 2

**AWS Console → VPC → Create VPC**

- Name: `dev-vpc`
- CIDR: `10.1.0.0/16`

> CIDR blocks must not overlap.

---

## 🔵 Step 3: Create Public Subnets

**AWS Console → VPC → Subnets → Create Subnet**

### Production VPC

- Name: `prod-public-subnet`
- CIDR: `10.0.1.0/24`

### Development VPC

- Name: `dev-public-subnet`
- CIDR: `10.1.1.0/24`

Enable **Auto Assign Public IP** for both.

---

## 🔵 Step 4: Create Internet Gateways

**AWS Console → VPC → Internet Gateways → Create Internet Gateway**

Create:

- `prod-igw`
- `dev-igw`

Attach each Internet Gateway to its respective VPC.

---

## 🔵 Step 5: Create Route Tables

**AWS Console → VPC → Route Tables → Create Route Table**

Create:

- `prod-rt`
- `dev-rt`

Associate:

- `prod-public-subnet` → `prod-rt`
- `dev-public-subnet` → `dev-rt`

---

## 🔵 Step 6: Add Internet Routes

### Production Route Table

**Routes → Edit Routes**

| Destination | Target   |
| ----------- | -------- |
| 0.0.0.0/0   | prod-igw |

---

### Development Route Table

**Routes → Edit Routes**

| Destination | Target  |
| ----------- | ------- |
| 0.0.0.0/0   | dev-igw |

---

## 🔵 Step 7: Launch EC2 Instances

**AWS Console → EC2 → Launch Instance**

Launch one EC2 in each subnet.

### Production

- Name: `prod-server`

### Development

- Name: `dev-server`

Security Group:

- SSH (22) → My IP
- ICMP → Anywhere (for ping testing)

---

## 🔵 Step 8: Create VPC Peering Connection

**AWS Console → VPC → Peering Connections → Create Peering Connection**

Configuration:

- Name: `prod-dev-peering`
- Requester VPC: `prod-vpc`
- Accepter VPC: `dev-vpc`

Create the connection.

---

## 🔵 Step 9: Accept the Peering Request

Open:

**AWS Console → VPC → Peering Connections**

Select:

- `prod-dev-peering`

Choose:

**Actions → Accept Request**

Status becomes **Active**.

---

## 🔵 Step 10: Update Production Route Table

**AWS Console → VPC → Route Tables → prod-rt → Edit Routes**

Add:

| Destination | Target                 |
| ----------- | ---------------------- |
| 10.1.0.0/16 | VPC Peering Connection |

---

## 🔵 Step 11: Update Development Route Table

**AWS Console → VPC → Route Tables → dev-rt → Edit Routes**

Add:

| Destination | Target                 |
| ----------- | ---------------------- |
| 10.0.0.0/16 | VPC Peering Connection |

---

## 🔵 Step 12: Connect to Both EC2 Instances

SSH into both EC2 instances.

Example:

```bash
ssh -i my-key.pem ubuntu@<Public-IP>
```

---

## 🔵 Step 13: Test Connectivity

From the **Production EC2**, connect to the **Development EC2** using its **Private IP**.

Example:

```bash
ping <dev-private-ip>
```

You can also verify connectivity using:

```bash
curl http://<dev-private-ip>
```

> Ensure a web server (such as NGINX or Apache) is running on the destination EC2 for the `curl` command to return a response.

Similarly, test from the Development EC2 to the Production EC2.

---

## 🔵 Result

- Both VPCs communicate using private IP addresses.
- Traffic remains inside the AWS network.
- No Internet is used for VPC-to-VPC communication.
- VPC Peering provides a simple, secure solution for connecting two VPCs.
