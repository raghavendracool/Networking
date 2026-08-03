# OSI Model - Complete Beginner Guide

> **Prerequisites:** Basic understanding of IP Address, IPv4, CIDR, and
> Subnetting.

## Table of Contents

1.  What is the OSI Model?
2.  Why Do We Need It?
3.  The 7 Layers
4.  Mnemonics
5.  Encapsulation & Decapsulation
6.  Layer-by-Layer Explanation
7.  Protocols by Layer
8.  Devices by Layer
9.  Real-Life Example
10. AWS Examples
11. Troubleshooting Using OSI
12. OSI vs TCP/IP
13. Interview Questions
14. Quick Revision

------------------------------------------------------------------------

# 1. What is the OSI Model?

OSI stands for **Open Systems Interconnection**.

It is a **7-layer reference model** that explains **how data moves from
one computer to another** over a network.

Think of it like sending a courier.

    You
     │
    Pack Parcel
     │
    Courier Office
     │
    Transport
     │
    Destination Office
     │
    Receiver

Networking works the same way---each layer has a different
responsibility.

------------------------------------------------------------------------

# 2. Why Do We Need It?

Without a standard model, devices from different vendors would struggle
to communicate.

Benefits:

-   Standard communication
-   Easy troubleshooting
-   Better security
-   Easier learning
-   Vendor independent

------------------------------------------------------------------------

# 3. The 7 Layers

    +----------------------------+
    | 7. Application             |
    +----------------------------+
    | 6. Presentation            |
    +----------------------------+
    | 5. Session                 |
    +----------------------------+
    | 4. Transport               |
    +----------------------------+
    | 3. Network                 |
    +----------------------------+
    | 2. Data Link               |
    +----------------------------+
    | 1. Physical                |
    +----------------------------+

------------------------------------------------------------------------

# 4. Easy Mnemonics

Top → Bottom

    All
    People
    Seem
    To
    Need
    Data
    Processing

Bottom → Top

    Please
    Do
    Not
    Throw
    Sausage
    Pizza
    Away

------------------------------------------------------------------------

# 5. Encapsulation & Decapsulation

When sending data:

    Application
     ↓
    Presentation
     ↓
    Session
     ↓
    Transport
     ↓
    Network
     ↓
    Data Link
     ↓
    Physical

Each layer adds its own header.

Receiving does the reverse (removes headers).

    Application Data
          ↓
    TCP Segment
          ↓
    IP Packet
          ↓
    Ethernet Frame
          ↓
    Bits

------------------------------------------------------------------------

# 6. Layer-by-Layer Explanation

## Layer 7 -- Application

Provides network services directly to applications.

Examples:

-   Chrome
-   Firefox
-   Outlook
-   WhatsApp

Protocols:

-   HTTP
-   HTTPS
-   FTP
-   SMTP
-   DNS
-   SSH

AWS:

-   API Gateway
-   Route53
-   CloudFront

------------------------------------------------------------------------

## Layer 6 -- Presentation

Responsible for:

-   Encryption
-   Compression
-   Data Formatting

Examples:

-   SSL/TLS
-   JPEG
-   PNG
-   UTF-8

HTTPS encrypts your banking traffic here.

------------------------------------------------------------------------

## Layer 5 -- Session

Creates, manages and closes sessions.

Examples:

-   Zoom Meeting
-   SSH Login
-   Database Connection

------------------------------------------------------------------------

## Layer 4 -- Transport

Responsible for end-to-end communication.

Protocols:

-   TCP
-   UDP

Functions:

-   Reliability
-   Sequencing
-   Flow Control
-   Error Recovery

Ports:

-   HTTP = 80
-   HTTPS = 443
-   SSH = 22
-   DNS = 53

------------------------------------------------------------------------

## Layer 3 -- Network

Responsible for routing packets between networks.

Uses:

-   IPv4
-   IPv6
-   Routers

Protocols:

-   IP
-   ICMP
-   OSPF
-   BGP

AWS Components:

-   Route Tables
-   Internet Gateway
-   NAT Gateway
-   Transit Gateway

------------------------------------------------------------------------

## Layer 2 -- Data Link

Responsible for communication inside the same LAN.

Uses:

-   MAC Address

Devices:

-   Switch
-   Bridge

Protocols:

-   Ethernet
-   PPP

AWS:

-   ENI (Elastic Network Interface)

------------------------------------------------------------------------

## Layer 1 -- Physical

Physical transmission of bits.

Examples:

-   Fiber
-   Ethernet Cable
-   WiFi Radio
-   Hub

Only 0s and 1s travel here.

------------------------------------------------------------------------

# 7. Common Protocols

  Layer          Protocols
  -------------- -----------------------------
  Application    HTTP, HTTPS, FTP, SMTP, DNS
  Presentation   SSL, TLS
  Session        NetBIOS, RPC
  Transport      TCP, UDP
  Network        IP, ICMP
  Data Link      Ethernet
  Physical       Fiber, Copper

------------------------------------------------------------------------

# 8. Devices by Layer

  Device          Layer
  --------------- -------
  Hub             1
  Switch          2
  Router          3
  Firewall        3/4
  Load Balancer   4/7

------------------------------------------------------------------------

# 9. Real World Example

Opening https://github.com

    Chrome
    ↓
    HTTPS Encryption
    ↓
    TCP Connection
    ↓
    IP Routing
    ↓
    Switch
    ↓
    Ethernet Cable
    ↓
    Internet

------------------------------------------------------------------------

# 10. AWS Examples

  AWS Service        OSI Layer
  ------------------ -----------
  Route53            7
  API Gateway        7
  ALB                7
  NLB                4
  Security Group     3/4
  NACL               3
  Internet Gateway   3
  Route Table        3
  ENI                2

------------------------------------------------------------------------

# 11. Troubleshooting Using OSI

  Problem               Check Layer
  --------------------- -------------
  Cable unplugged       Physical
  MAC issue             Data Link
  Routing problem       Network
  Port blocked          Transport
  Website not opening   Application

------------------------------------------------------------------------

# 12. OSI vs TCP/IP

  OSI               TCP/IP
  ----------------- -----------------
  7 Layers          4 Layers
  Reference Model   Practical Model
  Learning          Real Internet

------------------------------------------------------------------------

# 13. Interview Questions

### What layer uses IP Address?

**Answer:** Layer 3 (Network)

### What layer uses MAC Address?

**Answer:** Layer 2 (Data Link)

### Which layer handles routing?

**Answer:** Network Layer

### Difference between TCP and UDP?

TCP is reliable; UDP is faster.

### Which AWS service works at Layer 7?

-   ALB
-   API Gateway
-   Route53

------------------------------------------------------------------------

# 14. Quick Revision

  Layer   Responsibility
  ------- -------------------
  7       User Applications
  6       Encryption
  5       Sessions
  4       Reliable Delivery
  3       Routing
  2       MAC Communication
  1       Signals

------------------------------------------------------------------------

## Next Topic

➡️ TCP vs UDP

------------------------------------------------------------------------

Happy Learning 🚀

**LEARN → PRACTICE → TEACH → GROW**
