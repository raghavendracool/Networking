# Networking Fundamentals - Complete Beginner Guide

## Table of Contents

1. What is an IP Address?
2. IPv4 Basics
3. Bits and Bytes
4. Binary and Decimal Conversion
5. IPv4 Structure
6. CIDR Notation
7. Subnet Masks
8. CIDR Calculations (/8, /16, /24, /32)
9. Subnetting
10. Types of Subnets
11. AWS Networking Examples
12. CIDR Cheat Sheet

---

# 1. What is an IP Address?

An IP Address (Internet Protocol Address) is a unique identifier assigned to a device on a network.

Think of it like a house address.

Example:

```bash
192.168.1.10
```

This address uniquely identifies a device on a network.

---

# 2. What is IPv4?

IPv4 stands for Internet Protocol Version 4.

Example:

```bash
192.168.1.10
```

IPv4 consists of:

* 4 Octets
* Each Octet = 8 Bits
* Total = 32 Bits

Structure:

```bash
192 . 168 . 1 . 10
 |     |    |    |
8bits 8bits 8bits 8bits
```

Total:

```bash
4 × 8 = 32 Bits
```

---

# 3. What are Bits?

A Bit is the smallest unit of data.

Possible values:

```bash
0
1
```

Example:

```bash
1 Bit = 0 or 1
```

---

# 4. What are Bytes?

A Byte consists of 8 Bits.

```bash
8 Bits = 1 Byte
```

Example:

```bash
10101010
```

Contains 8 bits = 1 Byte

---

## Data Size Hierarchy

| Unit | Value      |
| ---- | ---------- |
| Bit  | 0 or 1     |
| Byte | 8 Bits     |
| KB   | 1024 Bytes |
| MB   | 1024 KB    |
| GB   | 1024 MB    |
| TB   | 1024 GB    |

---

# 5. Binary and Decimal Conversion

## Binary Values

| Bit Position | Value |
| ------------ | ----- |
| 7            | 128   |
| 6            | 64    |
| 5            | 32    |
| 4            | 16    |
| 3            | 8     |
| 2            | 4     |
| 1            | 2     |
| 0            | 1     |

Example:

```bash
11111111
```

Calculation:

```bash
128+64+32+16+8+4+2+1
=
255
```

Therefore:

```bash
11111111 = 255
```

---

# 6. IPv4 in Binary

Example IP:

```bash
192.168.1.10
```

Binary Representation:

```bash
192 = 11000000
168 = 10101000
1   = 00000001
10  = 00001010
```

Result:

```bash
11000000.10101000.00000001.00001010
```

Total:

```bash
32 Bits
```

---

# 7. Why Does IPv4 Range from 0-255?

Each octet contains 8 bits.

Maximum binary value:

```bash
11111111
```

Calculation:

```bash
128+64+32+16+8+4+2+1
=
255
```

Range:

```bash
0 - 255
```

---

# 8. Total IPv4 Addresses

IPv4 uses 32 bits.

Formula:

```bash
2^32
```

Result:

```bash
4,294,967,296
```

Approximately 4.3 Billion IPv4 addresses.

---

# 9. What is a Subnet Mask?

A Subnet Mask separates:

* Network Portion
* Host Portion

Example:

```bash
IP Address:
192.168.1.10

Subnet Mask:
255.255.255.0
```

CIDR Form:

```bash
192.168.1.10/24
```

---

# 10. CIDR Notation

CIDR = Classless Inter-Domain Routing

Example:

```bash
/24
```

Means:

```bash
24 Network Bits
8 Host Bits
```

---

# 11. CIDR Calculations

## Formula

### Host Bits

```bash
32 - CIDR
```

### Total IPs

```bash
2^(Host Bits)
```

### Usable IPs

```bash
2^(Host Bits) - 2
```

---

## /8 Network

Subnet Mask:

```bash
255.0.0.0
```

Network Bits:

```bash
8
```

Host Bits:

```bash
24
```

Total IPs:

```bash
2^24
=
16,777,216
```

Usable:

```bash
16,777,214
```

---

## /16 Network

Subnet Mask:

```bash
255.255.0.0
```

Network Bits:

```bash
16
```

Host Bits:

```bash
16
```

Total:

```bash
2^16
=
65,536
```

Usable:

```bash
65,534
```

---

## /24 Network

Subnet Mask:

```bash
255.255.255.0
```

Network Bits:

```bash
24
```

Host Bits:

```bash
8
```

Total:

```bash
2^8
=
256
```

Usable:

```bash
254
```

---

## /32 Network

Subnet Mask:

```bash
255.255.255.255
```

Network Bits:

```bash
32
```

Host Bits:

```bash
0
```

Total:

```bash
2^0
=
1
```

Used for:

```bash
Single Host
```

Example:

```bash
10.10.10.5/32
```

---

# 12. CIDR Quick Reference Table

| CIDR | Total IPs | Usable IPs |
| ---- | --------- | ---------- |
| /32  | 1         | 1          |
| /30  | 4         | 2          |
| /29  | 8         | 6          |
| /28  | 16        | 14         |
| /27  | 32        | 30         |
| /26  | 64        | 62         |
| /25  | 128       | 126        |
| /24  | 256       | 254        |
| /23  | 512       | 510        |
| /22  | 1024      | 1022       |
| /21  | 2048      | 2046       |
| /20  | 4096      | 4094       |
| /19  | 8192      | 8190       |
| /18  | 16384     | 16382      |
| /17  | 32768     | 32766      |
| /16  | 65536     | 65534      |
| /8   | 16777216  | 16777214   |

---

# 13. What is Subnetting?

Subnetting is the process of dividing a large network into smaller networks.

Example:

```bash
10.0.0.0/16
```

Can be divided into:

```bash
10.0.1.0/24
10.0.2.0/24
10.0.3.0/24
10.0.4.0/24
```

Benefits:

* Better Security
* Better Routing
* Efficient IP Utilization
* Network Isolation

---

# 14. Types of Subnets

## Public Subnet

Has route to Internet Gateway.

Example Route:

```bash
0.0.0.0/0 → IGW
```

Used For:

* Load Balancers
* Bastion Hosts
* Web Servers

---

## Private Subnet

No direct internet access.

Used For:

* Application Servers
* EKS Worker Nodes
* ECS Tasks
* Backend Services

---

## Isolated Subnet

No route to internet.

Used For:

* Databases
* Internal Services
* Sensitive Workloads

---

# 15. AWS Example

VPC:

```bash
10.0.0.0/16
```

Total IPs:

```bash
65,536
```

Subnets:

```bash
10.0.1.0/24
10.0.2.0/24
10.0.3.0/24
```

Each subnet:

```bash
256 IPs
```

AWS reserves 5 IP addresses in every subnet.

Example:

```bash
10.0.1.0/24
```

Reserved:

```bash
10.0.1.0
10.0.1.1
10.0.1.2
10.0.1.3
10.0.1.255
```

Usable:

```bash
251 IPs
```

---

# 16. Interview Questions

### Q1: How many IPs are available in a /24 network?

Answer:

```bash
2^(32-24)
=
256
```

Usable:

```bash
254
```

---

### Q2: How many IPs are available in a /27 subnet?

Answer:

```bash
2^(32-27)
=
32
```

Usable:

```bash
30
```

---

### Q3: What is the difference between Public and Private Subnet?

Public Subnet:

* Has Internet Gateway Route
* Accessible from Internet

Private Subnet:

* No Direct Internet Route
* Accesses internet through NAT Gateway

---

# Next Topics

* OSI Model
* TCP vs UDP
* ARP
* DNS
* DHCP
* NAT Gateway
* Route Tables
* Security Groups
* NACLs
* VPC Peering
* Transit Gateway
* Load Balancers
* EKS Networking
* VPN & Direct Connect

---

Happy Learning 🚀
LEARN → TEACH → GROW
