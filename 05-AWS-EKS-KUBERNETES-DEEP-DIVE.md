# AWS EKS and Kubernetes Internals - Deep Dive Interview Guide

This document covers advanced AWS EKS topics, Kubernetes networking at the packet level, IRSA internals, multi-region architecture, and tough troubleshooting scenarios.

---

## Part 0: Fundamentals - Learn From Scratch

Before diving into Kubernetes networking, you need to understand the building blocks. This section explains everything in simple terms with real-world analogies.

---

### 0.1 What is a Network Namespace?

**Simple Definition:**
A network namespace is like giving a process its own private network. It cannot see or talk to other networks unless you explicitly connect them.

**Real-World Analogy - Apartments in a Building:**

```
Think of your computer as an apartment building.

WITHOUT Network Namespaces (Traditional):
┌─────────────────────────────────────────────────────────────────────────────┐
│                        APARTMENT BUILDING                                    │
│                                                                              │
│   All residents share ONE mailbox, ONE phone line, ONE doorbell             │
│                                                                              │
│   ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐                          │
│   │ Apt 101 │ │ Apt 102 │ │ Apt 103 │ │ Apt 104 │                          │
│   │ (App 1) │ │ (App 2) │ │ (App 3) │ │ (App 4) │                          │
│   └─────────┘ └─────────┘ └─────────┘ └─────────┘                          │
│        │           │           │           │                                │
│        └───────────┴───────────┴───────────┘                                │
│                         │                                                   │
│                   SHARED NETWORK                                            │
│                   IP: 192.168.1.10                                          │
│                   All apps fight for ports!                                 │
│                                                                              │
│   Problem: App 1 wants port 8080, App 2 also wants port 8080 → CONFLICT!   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

WITH Network Namespaces (Containers):
┌─────────────────────────────────────────────────────────────────────────────┐
│                        APARTMENT BUILDING                                    │
│                                                                              │
│   Each apartment has its OWN mailbox, phone line, doorbell                  │
│                                                                              │
│   ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐              │
│   │ Apt 101         │ │ Apt 102         │ │ Apt 103         │              │
│   │ (Container 1)   │ │ (Container 2)   │ │ (Container 3)   │              │
│   │                 │ │                 │ │                 │              │
│   │ Own network:    │ │ Own network:    │ │ Own network:    │              │
│   │ eth0: 10.0.1.5  │ │ eth0: 10.0.2.5  │ │ eth0: 10.0.3.5  │              │
│   │ Can use :8080   │ │ Can use :8080   │ │ Can use :8080   │              │
│   │ No conflict!    │ │ No conflict!    │ │ No conflict!    │              │
│   └─────────────────┘ └─────────────────┘ └─────────────────┘              │
│                                                                              │
│   Each container thinks it has its own computer!                            │
│   All can use port 8080 because they each have their own "eth0"            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Technical Explanation:**
When you create a container (like a Docker container or Kubernetes pod), Linux creates a new network namespace. Inside this namespace:
- The container has its own network interfaces (like eth0)
- Its own IP address
- Its own routing table
- Its own firewall rules (iptables)

The container is completely isolated - it cannot see other containers' networks.

---

### 0.2 What is a veth Pair?

**Simple Definition:**
A veth pair is a virtual ethernet cable that connects two network namespaces together. It's like a tube with two ends - what goes in one end comes out the other.

**Real-World Analogy - Tin Can Telephone:**

```
Remember the tin can telephone kids make?

┌─────────────────┐                              ┌─────────────────┐
│                 │                              │                 │
│   TIN CAN A     │══════════════════════════════│   TIN CAN B     │
│   (Your room)   │         STRING               │ (Friend's room) │
│                 │                              │                 │
└─────────────────┘                              └─────────────────┘
        │                                                │
        │                                                │
   You speak here                               Friend hears here
   Friend speaks there                          You hear there

The STRING connects two isolated rooms.
Whatever you say into Can A comes out of Can B.
Whatever friend says into Can B comes out of Can A.

veth pair works EXACTLY the same way!

┌──────────────────────────┐                    ┌──────────────────────────┐
│  Container Network       │                    │  Host Network            │
│  Namespace               │                    │  Namespace               │
│                          │                    │                          │
│  ┌────────────────┐      │                    │      ┌────────────────┐  │
│  │ eth0           │      │                    │      │ veth12345      │  │
│  │ (Container's   │══════╪════════════════════╪══════│ (Host side     │  │
│  │  network       │      │   veth pair        │      │  of the pair)  │  │
│  │  interface)    │      │   (virtual cable)  │      │                │  │
│  └────────────────┘      │                    │      └────────────────┘  │
│                          │                    │             │            │
│  Container sees this     │                    │             │            │
│  as its network card     │                    │             ▼            │
│                          │                    │      ┌────────────────┐  │
│                          │                    │      │ Bridge (cbr0)  │  │
│                          │                    │      │ or other       │  │
│                          │                    │      │ containers     │  │
│                          │                    │      └────────────────┘  │
└──────────────────────────┘                    └──────────────────────────┘

WHAT HAPPENS WHEN CONTAINER SENDS A PACKET:

1. Container application sends data to eth0
2. Data travels through the veth pair (the virtual cable)
3. Data appears on veth12345 in the host namespace
4. Host can now route it to the internet, other containers, etc.
```

**Why Does This Matter?**
Without veth pairs, containers would be completely isolated with no network access. The veth pair is the "door" that lets traffic in and out of the container.

---

### 0.3 What is iptables?

**Simple Definition:**
iptables is Linux's built-in firewall and traffic router. It inspects every network packet and decides: should I allow it, block it, or redirect it somewhere else?

**Real-World Analogy - Building Security Guard:**

```
Think of iptables as a security guard at a building entrance.

┌─────────────────────────────────────────────────────────────────────────────┐
│                           BUILDING ENTRANCE                                  │
│                                                                              │
│                          ┌─────────────────┐                                │
│                          │ SECURITY GUARD  │                                │
│                          │ (iptables)      │                                │
│                          └────────┬────────┘                                │
│                                   │                                          │
│            ┌──────────────────────┼──────────────────────┐                  │
│            │                      │                      │                  │
│            ▼                      ▼                      ▼                  │
│     ┌──────────────┐      ┌──────────────┐      ┌──────────────┐           │
│     │ ACCEPT       │      │ DROP         │      │ REDIRECT     │           │
│     │ (Let them in)│      │ (Block entry)│      │ (Send to     │           │
│     │              │      │              │      │  different   │           │
│     │ "You're on   │      │ "You're not  │      │  floor)      │           │
│     │  the guest   │      │  on the list"│      │              │           │
│     │  list"       │      │              │      │ "Go to floor │           │
│     └──────────────┘      └──────────────┘      │  5 instead"  │           │
│                                                 └──────────────┘           │
│                                                                              │
│  The guard checks each visitor against rules and takes action.              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**iptables Has Different "Checkpoints" Called Chains:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        PACKET JOURNEY THROUGH IPTABLES                       │
│                                                                              │
│  INCOMING PACKET                                                            │
│       │                                                                     │
│       ▼                                                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                         PREROUTING                                   │   │
│  │   "Checkpoint at building entrance"                                  │   │
│  │   Can redirect packet before any decision (DNAT happens here)       │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│       │                                                                     │
│       ├─────────────── Is this packet for ME? ────────────────┐            │
│       │                                                        │            │
│       ▼ YES                                                    ▼ NO         │
│  ┌──────────────────┐                                 ┌──────────────────┐  │
│  │      INPUT       │                                 │     FORWARD      │  │
│  │ "Lobby desk"     │                                 │ "Hallway"        │  │
│  │ Packet is for    │                                 │ Packet passing   │  │
│  │ this machine     │                                 │ through to       │  │
│  │                  │                                 │ another machine  │  │
│  └──────────────────┘                                 └──────────────────┘  │
│       │                                                        │            │
│       ▼                                                        │            │
│  LOCAL PROCESS                                                 │            │
│  (Application)                                                 │            │
│       │                                                        │            │
│       │ Wants to send response                                 │            │
│       ▼                                                        │            │
│  ┌──────────────────┐                                          │            │
│  │     OUTPUT       │                                          │            │
│  │ "Exit security"  │                                          │            │
│  │ For packets      │                                          │            │
│  │ leaving from     │                                          │            │
│  │ local process    │                                          │            │
│  └──────────────────┘                                          │            │
│       │                                                        │            │
│       └────────────────────────────┬───────────────────────────┘            │
│                                    │                                         │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                         POSTROUTING                                  │   │
│  │   "Exit gate"                                                       │   │
│  │   Last chance to modify packet before it leaves (SNAT happens here)│   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                         │
│                                    ▼                                         │
│                           PACKET LEAVES MACHINE                              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### 0.4 What is NAT, DNAT, and SNAT?

**NAT = Network Address Translation**

NAT changes the addresses on a packet, like changing the "From" or "To" address on a letter.

**Real-World Analogy - Corporate Mailroom:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    NAT = CORPORATE MAILROOM                                  │
│                                                                              │
│  Your company has 500 employees but only ONE public mailing address.        │
│  The mailroom translates between internal and external addresses.           │
│                                                                              │
│  INTERNAL (Private IPs)              EXTERNAL (Public IP)                   │
│  ┌─────────────────────┐             ┌─────────────────────┐               │
│  │ John: Desk 101      │             │                     │               │
│  │ Jane: Desk 102      │             │ Company Address:    │               │
│  │ Bob:  Desk 103      │             │ 123 Main Street     │               │
│  │ Alice: Desk 104     │             │                     │               │
│  │ ...500 employees    │             │                     │               │
│  └─────────────────────┘             └─────────────────────┘               │
│           │                                    │                            │
│           │         ┌─────────────────┐        │                            │
│           └────────▶│    MAILROOM     │◀───────┘                            │
│                     │    (NAT)        │                                     │
│                     └─────────────────┘                                     │
│                                                                              │
│  OUTGOING MAIL (SNAT - Source NAT):                                        │
│  ─────────────────────────────────────────────────────────────────────     │
│  John at Desk 101 sends letter to Amazon.                                  │
│                                                                              │
│  Original letter:                                                           │
│    From: John, Desk 101                                                     │
│    To: Amazon                                                               │
│                                                                              │
│  Mailroom rewrites the "From" address:                                     │
│    From: 123 Main Street  ← Changed! (John's internal address hidden)      │
│    To: Amazon                                                               │
│                                                                              │
│  Why? Amazon doesn't know what "Desk 101" means. They only know            │
│  your public address. This is SNAT - Source NAT.                           │
│                                                                              │
│                                                                              │
│  INCOMING MAIL (DNAT - Destination NAT):                                   │
│  ─────────────────────────────────────────────────────────────────────     │
│  Customer sends letter to "Sales Department"                               │
│                                                                              │
│  Original letter:                                                           │
│    From: Customer                                                           │
│    To: Sales Department, 123 Main Street                                    │
│                                                                              │
│  Mailroom rewrites the "To" address:                                       │
│    From: Customer                                                           │
│    To: Jane, Desk 102  ← Changed! (routed to actual person)               │
│                                                                              │
│  Customer doesn't know Jane exists. They sent to "Sales".                  │
│  Mailroom translates to the real destination. This is DNAT - Dest NAT.    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Technical Comparison:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          SNAT vs DNAT                                        │
│                                                                              │
│  SNAT (Source NAT) - Changes the SOURCE address                             │
│  ─────────────────────────────────────────────────────────────────────     │
│                                                                              │
│  WHEN: Packet is LEAVING your network                                       │
│  WHERE: POSTROUTING chain (exit gate)                                       │
│  WHY: Hide internal IPs, share one public IP among many devices            │
│                                                                              │
│  Example: Your home network                                                 │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │ Your laptop: 192.168.1.100 wants to reach google.com                  │ │
│  │                                                                        │ │
│  │ BEFORE SNAT:                                                          │ │
│  │   Source: 192.168.1.100  ← Private IP (not routable on internet!)    │ │
│  │   Dest: 172.217.14.206 (Google)                                       │ │
│  │                                                                        │ │
│  │ AFTER SNAT (by your home router):                                     │ │
│  │   Source: 73.45.123.89   ← Your public IP (routable!)                │ │
│  │   Dest: 172.217.14.206 (Google)                                       │ │
│  │                                                                        │ │
│  │ Google can now respond to 73.45.123.89                                │ │
│  │ Your router remembers "73.45.123.89:54321 = 192.168.1.100:54321"     │ │
│  │ Response gets un-NAT'd back to your laptop                            │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│                                                                              │
│  DNAT (Destination NAT) - Changes the DESTINATION address                   │
│  ─────────────────────────────────────────────────────────────────────     │
│                                                                              │
│  WHEN: Packet is ARRIVING at your network                                   │
│  WHERE: PREROUTING chain (entrance gate)                                    │
│  WHY: Redirect traffic to a different destination (load balancing!)        │
│                                                                              │
│  Example: Kubernetes Service                                                │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │ Pod wants to reach Service ClusterIP 10.96.5.100                      │ │
│  │ But 10.96.5.100 is a VIRTUAL IP - it doesn't exist on any interface! │ │
│  │                                                                        │ │
│  │ BEFORE DNAT:                                                          │ │
│  │   Source: 10.244.1.5 (Pod IP)                                         │ │
│  │   Dest: 10.96.5.100 (Service IP - virtual, doesn't exist!)           │ │
│  │                                                                        │ │
│  │ AFTER DNAT (by kube-proxy iptables rules):                           │ │
│  │   Source: 10.244.1.5 (Pod IP - unchanged)                             │ │
│  │   Dest: 10.244.2.8 (Actual Pod IP - real, exists!)                   │ │
│  │                                                                        │ │
│  │ The packet now goes to a REAL pod instead of a virtual IP.           │ │
│  │ This is how Kubernetes Services work!                                 │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Kubernetes Uses DNAT for Services:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              HOW KUBERNETES USES DNAT FOR SERVICE LOAD BALANCING            │
│                                                                              │
│  Service: my-service (ClusterIP: 10.96.5.100)                               │
│  Endpoints: 3 pods at 10.244.1.5, 10.244.2.3, 10.244.3.7                   │
│                                                                              │
│  kube-proxy creates these iptables rules:                                  │
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │ # If destination is 10.96.5.100:8080, jump to service chain          │ │
│  │ -A KUBE-SERVICES -d 10.96.5.100/32 -p tcp --dport 8080 \             │ │
│  │    -j KUBE-SVC-XXXXX                                                  │ │
│  │                                                                        │ │
│  │ # Service chain: randomly pick one of 3 endpoints                    │ │
│  │ -A KUBE-SVC-XXXXX -m statistic --mode random --probability 0.33 \    │ │
│  │    -j KUBE-SEP-POD1                                                   │ │
│  │ -A KUBE-SVC-XXXXX -m statistic --mode random --probability 0.50 \    │ │
│  │    -j KUBE-SEP-POD2                                                   │ │
│  │ -A KUBE-SVC-XXXXX -j KUBE-SEP-POD3                                   │ │
│  │                                                                        │ │
│  │ # Each endpoint chain does the DNAT                                   │ │
│  │ -A KUBE-SEP-POD1 -p tcp -j DNAT --to-destination 10.244.1.5:8080    │ │
│  │ -A KUBE-SEP-POD2 -p tcp -j DNAT --to-destination 10.244.2.3:8080    │ │
│  │ -A KUBE-SEP-POD3 -p tcp -j DNAT --to-destination 10.244.3.7:8080    │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  Result:                                                                    │
│  - 33% of traffic goes to pod 1                                            │
│  - 33% of traffic goes to pod 2                                            │
│  - 33% of traffic goes to pod 3                                            │
│  - Load balancing achieved with simple iptables rules!                     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### 0.5 What is ndots? (Very Detailed)

**Simple Definition:**
`ndots` is a DNS setting that controls when your system tries adding search domains to a hostname vs treating it as a complete address.

**The Problem ndots Solves:**

```
When you type "my-service", the computer doesn't know if you mean:

A) "my-service" - a short name that needs domain appended
   Example: "john" → should become "john.mycompany.com"

B) "my-service" - a complete address (FQDN)
   Example: "google.com" → should be used as-is

How does the computer decide? It COUNTS THE DOTS!
```

**How ndots Works:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ndots EXPLAINED                                    │
│                                                                              │
│  /etc/resolv.conf contains:                                                 │
│    nameserver 10.96.0.10                                                    │
│    search default.svc.cluster.local svc.cluster.local cluster.local        │
│    options ndots:5                                                          │
│                                                                              │
│  ndots:5 means: "If the hostname has FEWER than 5 dots,                    │
│                  try adding search domains FIRST."                          │
│                                                                              │
│  ────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  EXAMPLE 1: Lookup "my-service"                                            │
│                                                                              │
│  Step 1: Count the dots in "my-service"                                    │
│          Dots = 0                                                           │
│          Is 0 < 5? YES                                                      │
│          → Try search domains FIRST                                         │
│                                                                              │
│  Step 2: DNS queries sent (in order):                                      │
│          1. my-service.default.svc.cluster.local  → FOUND! Returns IP     │
│                                                                              │
│  Total queries: 1 (best case for internal service)                         │
│                                                                              │
│  ────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  EXAMPLE 2: Lookup "api.stripe.com"                                        │
│                                                                              │
│  Step 1: Count the dots in "api.stripe.com"                                │
│          Dots = 2 (api.stripe.com has 2 dots)                              │
│          Is 2 < 5? YES                                                      │
│          → Try search domains FIRST (even though this is external!)        │
│                                                                              │
│  Step 2: DNS queries sent (in order):                                      │
│          1. api.stripe.com.default.svc.cluster.local  → NXDOMAIN (fail)   │
│          2. api.stripe.com.svc.cluster.local          → NXDOMAIN (fail)   │
│          3. api.stripe.com.cluster.local              → NXDOMAIN (fail)   │
│          4. api.stripe.com                            → FOUND! Returns IP │
│                                                                              │
│  Total queries: 4 (wasteful! 3 unnecessary queries)                        │
│                                                                              │
│  ────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  EXAMPLE 3: Lookup "kafka-0.kafka.default.svc.cluster.local"               │
│                                                                              │
│  Step 1: Count the dots                                                    │
│          Dots = 5 (kafka-0.kafka.default.svc.cluster.local)                │
│          Is 5 < 5? NO (5 is not less than 5)                               │
│          → Query as-is FIRST (treat as complete address)                   │
│                                                                              │
│  Step 2: DNS queries sent (in order):                                      │
│          1. kafka-0.kafka.default.svc.cluster.local   → FOUND! Returns IP │
│                                                                              │
│  Total queries: 1 (efficient!)                                              │
│                                                                              │
│  ────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  EXAMPLE 4: Lookup "api.stripe.com." (note the trailing dot!)              │
│                                                                              │
│  The trailing dot means "this is already a complete address"               │
│  It BYPASSES ndots completely!                                              │
│                                                                              │
│  Step 1: Trailing dot detected → Skip search domains                       │
│                                                                              │
│  Step 2: DNS queries sent:                                                 │
│          1. api.stripe.com   → FOUND! Returns IP                           │
│                                                                              │
│  Total queries: 1 (efficient! Trailing dot is a performance trick)        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Why is Kubernetes Default ndots:5?**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       WHY KUBERNETES USES ndots:5                           │
│                                                                              │
│  Kubernetes Service names can be:                                           │
│                                                                              │
│  1. Short name:        my-service                     (0 dots)             │
│  2. With namespace:    my-service.production          (1 dot)              │
│  3. With svc:          my-service.production.svc      (2 dots)             │
│  4. Full internal:     my-service.prod.svc.cluster    (3 dots)             │
│  5. Complete FQDN:     my-service.prod.svc.cluster.local (4 dots)          │
│                                                                              │
│  To make ALL of these work with search domains, you need ndots:5           │
│  (because the longest one with 4 dots needs to be < ndots)                 │
│                                                                              │
│  If ndots was 2:                                                           │
│  - "my-service" (0 dots) → search domains tried → WORKS                    │
│  - "my-service.production" (1 dot) → search domains tried → WORKS          │
│  - "my-service.production.svc" (2 dots) → NOT < 2, queried as-is → FAILS!  │
│                                                                              │
│  So ndots:5 ensures all internal naming conventions work.                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**The ndots Problem and Solutions:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      THE ndots PERFORMANCE PROBLEM                          │
│                                                                              │
│  PROBLEM:                                                                   │
│  With ndots:5, EVERY external domain causes extra DNS queries.             │
│                                                                              │
│  If your app calls 10 external APIs (stripe.com, sendgrid.com, etc.):      │
│  - Each lookup tries 3-4 search domains first                              │
│  - 10 APIs × 4 extra queries = 40 wasted DNS queries!                      │
│  - Each query adds latency                                                  │
│                                                                              │
│  SOLUTIONS:                                                                 │
│                                                                              │
│  Solution 1: Use trailing dot for external domains                         │
│  ─────────────────────────────────────────────────────────────────────     │
│  Instead of: http://api.stripe.com/v1/charges                              │
│  Use:        http://api.stripe.com./v1/charges (trailing dot)              │
│                                                                              │
│  The dot tells DNS resolver: "This is complete, don't append anything"    │
│                                                                              │
│                                                                              │
│  Solution 2: Reduce ndots for external-heavy workloads                     │
│  ─────────────────────────────────────────────────────────────────────     │
│  In your Pod spec:                                                         │
│                                                                              │
│  spec:                                                                      │
│    dnsConfig:                                                               │
│      options:                                                               │
│        - name: ndots                                                        │
│          value: "2"                                                         │
│                                                                              │
│  Now "api.stripe.com" (2 dots) is NOT < 2, so it's queried directly.      │
│  But "my-service" (0 dots) is still < 2, so search domains work.          │
│                                                                              │
│  Trade-off: "my-service.production" (1 dot) would also work                │
│             "my-service.production.svc" (2 dots) would NOT work            │
│                                                                              │
│                                                                              │
│  Solution 3: Use FQDN for everything                                       │
│  ─────────────────────────────────────────────────────────────────────     │
│  Instead of: http://my-service:8080                                        │
│  Use:        http://my-service.default.svc.cluster.local:8080              │
│                                                                              │
│  5 dots → NOT < 5 → queried directly, no search domain attempts           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### 0.6 Key Terms Glossary

**CNI (Container Network Interface)**
```
A standard that defines how container runtimes set up networking for containers.
When a pod starts, the CNI plugin:
1. Creates a network namespace for the pod
2. Creates veth pair connecting pod to host
3. Assigns IP address to pod
4. Sets up routes so pod can reach other pods

Examples: AWS VPC CNI, Calico, Flannel, Cilium
```

**ClusterIP**
```
A virtual IP address assigned to a Kubernetes Service.
This IP doesn't exist on any network interface - it only exists in iptables rules.
When traffic is sent to this IP, iptables redirects (DNAT) it to a real pod IP.
```

**Conntrack (Connection Tracking)**
```
Linux kernel feature that tracks network connections.
Remembers: "This outgoing packet went to X, so incoming response from X should go back to original sender"
Important for NAT - without conntrack, return packets wouldn't know where to go.
```

**CIDR (Classless Inter-Domain Routing)**
```
A way to specify IP address ranges.
Example: 10.244.0.0/16
- 10.244.0.0 is the network address
- /16 means first 16 bits are fixed, last 16 bits can vary
- This gives you 65,536 IP addresses (10.244.0.0 to 10.244.255.255)

Common CIDRs:
- /8  = 16 million IPs
- /16 = 65,536 IPs
- /24 = 256 IPs
- /32 = 1 IP (single host)
```

**ENI (Elastic Network Interface)**
```
A virtual network card in AWS.
Each EC2 instance has one or more ENIs.
AWS VPC CNI assigns secondary IPs from ENIs to pods.
This is why pod IPs in EKS are real VPC IPs!
```

**OIDC (OpenID Connect)**
```
An identity protocol built on OAuth 2.0.
Used in IRSA: EKS cluster has an OIDC provider that issues tokens.
AWS IAM trusts these tokens for authentication.
```

**JWT (JSON Web Token)**
```
A signed piece of JSON data that proves identity.
Structure: HEADER.PAYLOAD.SIGNATURE
- Header: Algorithm used for signing
- Payload: Claims (who you are, when token expires)
- Signature: Proof that the token wasn't tampered with

In IRSA, the ServiceAccount token is a JWT signed by Kubernetes.
AWS verifies this signature using the OIDC provider's public key.
```

---

## Part 1: Multi-Region EKS Architecture

### 1.1 Why Multi-Region?

Organizations deploy across multiple AWS regions for several critical reasons:

**Disaster Recovery (DR)**
If an entire AWS region becomes unavailable (rare but has happened - US-EAST-1 outages), your application continues serving from another region.

**Latency Reduction**
Users in Europe connecting to US-based servers experience 100-150ms latency. With a European region, latency drops to 20-30ms.

**Compliance Requirements**
GDPR requires EU citizen data to remain in EU. Having an EU region satisfies data residency requirements.

**Blast Radius Reduction**
A bad deployment or configuration change only affects one region, not your entire global infrastructure.

---

### 1.2 Multi-Region EKS Patterns

**Pattern 1: Active-Passive (Pilot Light)**

```
                        ┌─────────────────────────────────────────────────────┐
                        │                    ROUTE 53                          │
                        │           (Failover Routing Policy)                  │
                        └─────────────────────────────────────────────────────┘
                                    │                          │
                          PRIMARY (100%)              SECONDARY (0%)
                                    │                    (health check fail)
                                    ▼                          ▼
┌───────────────────────────────────────────┐    ┌───────────────────────────────────────────┐
│              US-EAST-1 (Active)           │    │           EU-WEST-1 (Passive)             │
│                                           │    │                                           │
│  ┌─────────────────────────────────────┐  │    │  ┌─────────────────────────────────────┐  │
│  │           EKS Cluster               │  │    │  │         EKS Cluster (Minimal)       │  │
│  │   ┌─────┐ ┌─────┐ ┌─────┐          │  │    │  │   ┌─────┐                           │  │
│  │   │Pod 1│ │Pod 2│ │Pod 3│  (Full)  │  │    │  │   │Pod 1│  (Scaled to minimum)     │  │
│  │   └─────┘ └─────┘ └─────┘          │  │    │  │   └─────┘                           │  │
│  └─────────────────────────────────────┘  │    │  └─────────────────────────────────────┘  │
│                                           │    │                                           │
│  ┌─────────────────────────────────────┐  │    │  ┌─────────────────────────────────────┐  │
│  │     RDS Primary (Multi-AZ)          │  │    │  │     RDS Read Replica               │  │
│  │     ┌─────────────────────────┐     │  │    │  │     (Can be promoted)              │  │
│  │     │    Writes + Reads       │     │  │    │  │     ┌─────────────────────────┐     │  │
│  │     └─────────────────────────┘     │  │    │  │     │    Reads Only            │     │  │
│  └─────────────────────────────────────┘  │    │  │     └─────────────────────────┘     │  │
│                    │                      │    │  └─────────────────────────────────────┘  │
│                    │                      │    │                    ▲                      │
│                    └──────────────────────┼────┼────────────────────┘                      │
│                       Async Replication   │    │          (typically 1-5 second lag)      │
└───────────────────────────────────────────┘    └───────────────────────────────────────────┘

HOW IT WORKS:
1. All traffic goes to US-EAST-1 (primary)
2. Route 53 health checks monitor primary region
3. If primary fails health checks for 30 seconds:
   - Route 53 automatically routes traffic to EU-WEST-1
   - DBA promotes RDS read replica to standalone primary
   - Application connects to new primary
4. RPO: 1-5 seconds (replication lag)
5. RTO: 5-15 minutes (promotion + DNS propagation)

PROS:
- Lower cost (secondary runs minimal resources)
- Simple to understand and operate
- Good for compliance (data replicated to EU)

CONS:
- Manual intervention for database promotion
- RTO measured in minutes, not seconds
- Secondary may have stale data
```

**Pattern 2: Active-Active**

```
                        ┌─────────────────────────────────────────────────────┐
                        │                    ROUTE 53                          │
                        │         (Latency-Based or Geolocation)               │
                        └─────────────────────────────────────────────────────┘
                                    │                          │
                          US Users (50%)              EU Users (50%)
                                    │                          │
                                    ▼                          ▼
┌───────────────────────────────────────────┐    ┌───────────────────────────────────────────┐
│              US-EAST-1 (Active)           │    │           EU-WEST-1 (Active)              │
│                                           │    │                                           │
│  ┌─────────────────────────────────────┐  │    │  ┌─────────────────────────────────────┐  │
│  │           EKS Cluster               │  │    │  │           EKS Cluster               │  │
│  │   ┌─────┐ ┌─────┐ ┌─────┐          │  │    │  │   ┌─────┐ ┌─────┐ ┌─────┐          │  │
│  │   │Pod 1│ │Pod 2│ │Pod 3│          │  │    │  │   │Pod 1│ │Pod 2│ │Pod 3│          │  │
│  │   └─────┘ └─────┘ └─────┘          │  │    │  │   └─────┘ └─────┘ └─────┘          │  │
│  └─────────────────────────────────────┘  │    │  └─────────────────────────────────────┘  │
│                                           │    │                                           │
│  ┌─────────────────────────────────────┐  │    │  ┌─────────────────────────────────────┐  │
│  │     RDS Primary                     │  │◄───┼──│     RDS Primary                     │  │
│  │     Writes for US users             │──┼───►│  │     Writes for EU users             │  │
│  └─────────────────────────────────────┘  │    │  └─────────────────────────────────────┘  │
│                                           │    │                                           │
└───────────────────────────────────────────┘    └───────────────────────────────────────────┘
                                │                              │
                                └──────────────────────────────┘
                                    Cross-Region Replication
                                    (Conflict Resolution Required!)

THE BIG PROBLEM: Write Conflicts

Scenario:
- User in US updates email to "john@gmail.com" at timestamp T1
- User in EU updates email to "john@yahoo.com" at timestamp T2
- T1 and T2 are within the replication lag window
- BOTH writes succeed locally
- When replication catches up: CONFLICT!

SOLUTIONS TO WRITE CONFLICTS:

1. SINGLE WRITER REGION
   - All writes go to one region
   - Other regions are read-only
   - Defeats purpose of active-active for writes

2. SHARDING BY USER/TENANT
   - User ID 1-1000000: writes to US
   - User ID 1000001-2000000: writes to EU
   - Works well for multi-tenant SaaS

3. CONFLICT-FREE REPLICATED DATA TYPES (CRDTs)
   - Data structures designed for eventual consistency
   - Counters, sets, registers with merge rules
   - Complex to implement

4. LAST WRITER WINS (DANGEROUS)
   - Latest timestamp wins
   - Can lose data silently
   - Only for non-critical data

WHEN TO USE ACTIVE-ACTIVE:
- Read-heavy workloads (90%+ reads)
- Can shard writes by geography
- Can tolerate eventual consistency
- Latency is critical for global users
```

---

### 1.3 Global Accelerator vs Route 53 for Multi-Region

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ROUTE 53 (DNS-Based)                                  │
│                                                                              │
│  User in Tokyo                                                              │
│       │                                                                     │
│       ▼                                                                     │
│  DNS Query: "api.example.com"                                               │
│       │                                                                     │
│       ▼                                                                     │
│  Route 53 responds: "52.1.2.3" (US-EAST-1 ALB IP)                          │
│       │                                                                     │
│       ▼                                                                     │
│  User connects to 52.1.2.3                                                  │
│       │                                                                     │
│       └──── Traffic goes over PUBLIC INTERNET ────► US-EAST-1              │
│             (150ms+ latency, variable path)                                 │
│                                                                              │
│  PROBLEM: DNS caching means failover takes 60-300 seconds                   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                    GLOBAL ACCELERATOR (Anycast IP)                          │
│                                                                              │
│  User in Tokyo                                                              │
│       │                                                                     │
│       ▼                                                                     │
│  Connects to: 75.2.60.5 (Global Accelerator Anycast IP)                    │
│       │                                                                     │
│       ▼                                                                     │
│  Enters AWS Network at TOKYO EDGE LOCATION                                  │
│       │                                                                     │
│       └──── Traffic goes over AWS BACKBONE ────► US-EAST-1                 │
│             (Lower latency, consistent path, private network)               │
│                                                                              │
│  BENEFIT: Failover in SECONDS (no DNS TTL wait)                            │
│  BENEFIT: 30% lower latency due to AWS backbone                            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

COMPARISON TABLE:

Feature                     Route 53              Global Accelerator
─────────────────────────────────────────────────────────────────────
Failover Speed              60-300 seconds        < 30 seconds
Latency Improvement         None (DNS only)       Up to 60% better
Static IP                   No (IPs change)       Yes (2 anycast IPs)
TCP/UDP Support             DNS only              Full TCP/UDP proxy
Cost                        $0.50/M queries       $0.025/hour + data
Health Checks               Yes                   Yes
Weighted Routing            Yes                   Yes
Works With                  Any endpoint          AWS resources only

RECOMMENDATION:
- Use Global Accelerator for: critical APIs, real-time applications, gaming
- Use Route 53 for: websites, cost-sensitive workloads, non-AWS backends
```

---

## Part 2: RDS Cross-Region Replication Deep Dive

### 2.1 How Cross-Region Read Replicas Work

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     RDS CROSS-REGION REPLICATION                            │
│                                                                              │
│   US-EAST-1                                                                 │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                        RDS PRIMARY                                   │   │
│   │                                                                     │   │
│   │   ┌──────────────────────────────────────────────────────────────┐  │   │
│   │   │                    PostgreSQL/MySQL                           │  │   │
│   │   │                                                               │  │   │
│   │   │   Transaction Log (WAL for Postgres / Binlog for MySQL)      │  │   │
│   │   │   ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐         │  │   │
│   │   │   │ T1  │ T2  │ T3  │ T4  │ T5  │ T6  │ T7  │ T8  │         │  │   │
│   │   │   └─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘         │  │   │
│   │   │                         │                                    │  │   │
│   │   └─────────────────────────┼────────────────────────────────────┘  │   │
│   │                             │                                       │   │
│   │                             ▼                                       │   │
│   │   ┌──────────────────────────────────────────────────────────────┐  │   │
│   │   │               REPLICATION AGENT                               │  │   │
│   │   │   1. Reads transaction log continuously                       │  │   │
│   │   │   2. Packages changes into replication stream                │  │   │
│   │   │   3. Encrypts with TLS                                       │  │   │
│   │   │   4. Sends to replica over secure channel                    │  │   │
│   │   └──────────────────────────────────────────────────────────────┘  │   │
│   │                             │                                       │   │
│   └─────────────────────────────┼───────────────────────────────────────┘   │
│                                 │                                           │
│                                 │ Encrypted Replication Stream              │
│                                 │ (Over AWS internal network)               │
│                                 │                                           │
│   EU-WEST-1                     ▼                                           │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                        RDS READ REPLICA                              │   │
│   │                                                                     │   │
│   │   ┌──────────────────────────────────────────────────────────────┐  │   │
│   │   │               REPLICATION RECEIVER                            │  │   │
│   │   │   1. Receives encrypted stream                                │  │   │
│   │   │   2. Decrypts and validates                                   │  │   │
│   │   │   3. Writes to local transaction log                         │  │   │
│   │   │   4. Applies changes to database                             │  │   │
│   │   └──────────────────────────────────────────────────────────────┘  │   │
│   │                                                                     │   │
│   │   Database State: T1, T2, T3, T4, T5 (T6, T7, T8 not yet applied) │   │
│   │                                       ─────────────────────────────│   │
│   │                                       REPLICATION LAG: 3 transactions │ │
│   │                                                                     │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

REPLICATION LAG EXPLAINED:

Replication lag is the time difference between:
- When a transaction commits on primary
- When the same transaction is visible on replica

CAUSES OF REPLICATION LAG:

1. NETWORK LATENCY
   - US-EAST-1 to EU-WEST-1: ~80ms round trip
   - Each transaction must cross the Atlantic
   - Minimum lag = network latency

2. WRITE VOLUME SPIKES
   - Primary: 10,000 writes/second during batch job
   - Replica can only apply 5,000/second
   - Lag increases during spike, recovers after

3. REPLICA UNDER-PROVISIONED
   - Primary: db.r5.4xlarge (16 vCPU, 128GB RAM)
   - Replica: db.r5.large (2 vCPU, 16GB RAM)
   - Replica cannot keep up with apply rate

4. LONG-RUNNING QUERIES ON REPLICA
   - Analytics query holds locks for 30 minutes
   - Replication apply blocked waiting for locks
   - Lag grows until query finishes

5. LARGE TRANSACTIONS
   - DELETE FROM orders WHERE created_at < '2020-01-01'
   - Deletes 10 million rows in single transaction
   - Must replicate entire transaction atomically
```

### 2.2 Monitoring Replication Lag

```
POSTGRESQL REPLICA LAG MONITORING:

-- On the REPLICA, check lag in seconds:
SELECT 
    CASE 
        WHEN pg_last_wal_receive_lsn() = pg_last_wal_replay_lsn() 
        THEN 0 
        ELSE EXTRACT(EPOCH FROM now() - pg_last_xact_replay_timestamp()) 
    END AS replication_lag_seconds;

-- On the PRIMARY, check all replicas:
SELECT 
    client_addr,
    state,
    sent_lsn,
    write_lsn,
    flush_lsn,
    replay_lsn,
    pg_wal_lsn_diff(sent_lsn, replay_lsn) AS replication_lag_bytes
FROM pg_stat_replication;

CLOUDWATCH METRICS TO MONITOR:

Metric                          Alert Threshold    Why
──────────────────────────────────────────────────────────────────
ReplicaLag                      > 60 seconds       Data staleness
ReplicaLag                      > 300 seconds      DR risk - too much data loss
ReadIOPS                        > 80% of max       Replica struggling to apply
CPUUtilization (replica)        > 80%              Under-provisioned replica
FreeStorageSpace                < 10%              Replication may stop
NetworkReceiveThroughput        Baseline + 50%     Unusual replication volume

ALERTING EXAMPLE (CLOUDWATCH ALARM):

{
  "AlarmName": "RDS-Replica-Lag-Critical",
  "MetricName": "ReplicaLag",
  "Namespace": "AWS/RDS",
  "Dimensions": [
    {
      "Name": "DBInstanceIdentifier",
      "Value": "mydb-replica-eu"
    }
  ],
  "Statistic": "Average",
  "Period": 60,
  "EvaluationPeriods": 5,
  "Threshold": 300,
  "ComparisonOperator": "GreaterThanThreshold",
  "AlarmActions": ["arn:aws:sns:us-east-1:123456789:critical-alerts"]
}
```

### 2.3 RDS Failover vs Promotion

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    MULTI-AZ FAILOVER (Within Region)                        │
│                                                                              │
│   This is AUTOMATIC. No manual intervention needed.                         │
│                                                                              │
│   BEFORE FAILOVER:                                                          │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  Availability Zone A          Availability Zone B                   │   │
│   │  ┌────────────────┐           ┌────────────────┐                   │   │
│   │  │ RDS PRIMARY    │──sync────▶│ RDS STANDBY    │                   │   │
│   │  │ (Active)       │  repl     │ (No connections)│                   │   │
│   │  │ DNS: mydb.xxx  │           │                │                   │   │
│   │  └────────────────┘           └────────────────┘                   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   TRIGGER: Primary instance fails (hardware, OS, network)                   │
│                                                                              │
│   DURING FAILOVER (60-120 seconds):                                         │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  1. RDS detects primary failure                                      │   │
│   │  2. Promotes standby to primary                                      │   │
│   │  3. Updates DNS record to point to new primary                      │   │
│   │  4. Applications reconnect (DNS TTL refresh)                        │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   AFTER FAILOVER:                                                           │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  Availability Zone A          Availability Zone B                   │   │
│   │  ┌────────────────┐           ┌────────────────┐                   │   │
│   │  │ (Old primary   │           │ RDS PRIMARY    │                   │   │
│   │  │  being         │◀──sync────│ (Now active)   │                   │   │
│   │  │  recovered)    │   repl    │ DNS: mydb.xxx  │                   │   │
│   │  └────────────────┘           └────────────────┘                   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   DATA LOSS: ZERO (synchronous replication)                                │
│   DOWNTIME: 60-120 seconds                                                 │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                   CROSS-REGION PROMOTION (Manual DR)                        │
│                                                                              │
│   This is MANUAL. Requires human decision and action.                       │
│                                                                              │
│   SCENARIO: Entire US-EAST-1 region is unavailable                         │
│                                                                              │
│   BEFORE PROMOTION:                                                         │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  US-EAST-1 (DOWN)             EU-WEST-1 (Healthy)                   │   │
│   │  ┌────────────────┐           ┌────────────────┐                   │   │
│   │  │ RDS PRIMARY    │──async───▶│ RDS REPLICA    │                   │   │
│   │  │ (Unreachable)  │  repl     │ (Read-only)    │                   │   │
│   │  └────────────────┘           └────────────────┘                   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   PROMOTION STEPS:                                                          │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  1. DECISION: Confirm region is truly down (not transient)          │   │
│   │                                                                     │   │
│   │  2. PROMOTE REPLICA:                                                │   │
│   │     aws rds promote-read-replica \                                  │   │
│   │       --db-instance-identifier mydb-replica-eu                      │   │
│   │                                                                     │   │
│   │  3. WAIT: Promotion takes 5-15 minutes                              │   │
│   │     - Replica stops accepting replication                          │   │
│   │     - Applies any pending transactions                              │   │
│   │     - Converts to standalone primary                                │   │
│   │     - Enables writes                                                │   │
│   │                                                                     │   │
│   │  4. UPDATE APPLICATION:                                             │   │
│   │     - Change database endpoint in config                           │   │
│   │     - OR update Route 53 to point to new primary                   │   │
│   │     - Restart applications to pick up new endpoint                 │   │
│   │                                                                     │   │
│   │  5. VERIFY: Test writes are working                                 │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   AFTER PROMOTION:                                                          │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  US-EAST-1 (DOWN)             EU-WEST-1                             │   │
│   │  ┌────────────────┐           ┌────────────────┐                   │   │
│   │  │ RDS PRIMARY    │    X      │ RDS PRIMARY    │                   │   │
│   │  │ (Unreachable)  │ (no link) │ (Standalone)   │                   │   │
│   │  └────────────────┘           └────────────────┘                   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   DATA LOSS: 0 to N seconds (depending on replication lag at failure time)│
│   DOWNTIME: 15-30 minutes (decision + promotion + app update)             │
│                                                                              │
│   CRITICAL WARNING:                                                        │
│   Once promoted, you CANNOT re-establish replication to old primary!       │
│   If US-EAST-1 comes back, you have TWO independent databases.            │
│   Manual data reconciliation required.                                     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.4 RDS Cross-Region Replication: Pros, Cons, and Real Issues

```
PROS:
─────────────────────────────────────────────────────────────────────────────

1. DISASTER RECOVERY
   - Protection against entire region failure
   - Data exists in geographically separate location
   - Can promote to primary in minutes

2. READ SCALING
   - Offload read traffic to replica in other region
   - Reduce latency for users in that region
   - Primary handles only writes

3. COMPLIANCE
   - Data residency requirements satisfied
   - EU data stays in EU region
   - Audit trail for data location

4. MIGRATION PATH
   - Can use for zero-downtime region migration
   - Build up replica, promote, retire old region


CONS:
─────────────────────────────────────────────────────────────────────────────

1. COST
   - Double the database cost (two instances)
   - Data transfer charges (~$0.02/GB cross-region)
   - Storage costs in both regions
   - At scale: additional $10K-50K/month

2. OPERATIONAL COMPLEXITY
   - Must monitor replication lag
   - Promotion is manual and stressful
   - Post-failover reconciliation is painful
   - More infrastructure to manage

3. CONSISTENCY CHALLENGES
   - Reads from replica may be stale
   - Application must handle eventual consistency
   - Cannot use replica for transactions requiring latest data

4. REPLICATION LAG
   - Always some lag (1 second to minutes)
   - Lag increases under load
   - May lose recent data on failover


REAL PRODUCTION ISSUES WE'VE ENCOUNTERED:
─────────────────────────────────────────────────────────────────────────────

ISSUE 1: "Replication lag spiked to 2 hours during batch job"

CAUSE: Nightly batch job deleted 50 million rows in single transaction.
       Replica had to apply entire DELETE as atomic operation.
       
SYMPTOMS:
- CloudWatch alarm: ReplicaLag > 300 seconds
- Replica CPU: 100%
- Application reads from replica returning stale data

SOLUTION:
- Break large deletes into batches of 10,000 rows
- Add 100ms sleep between batches
- Reduced peak lag from 2 hours to 30 seconds

CODE CHANGE:
-- BEFORE (single massive delete):
DELETE FROM events WHERE created_at < '2020-01-01';

-- AFTER (batched deletes):
DO $$
DECLARE
  rows_deleted INTEGER;
BEGIN
  LOOP
    DELETE FROM events 
    WHERE id IN (
      SELECT id FROM events 
      WHERE created_at < '2020-01-01' 
      LIMIT 10000
    );
    GET DIAGNOSTICS rows_deleted = ROW_COUNT;
    EXIT WHEN rows_deleted = 0;
    PERFORM pg_sleep(0.1);  -- 100ms pause
  END LOOP;
END $$;


ISSUE 2: "Promoted replica but application still writing to old primary"

CAUSE: Application cached DNS for database endpoint.
       Even after Route 53 update, app used old IP.

SYMPTOMS:
- Some writes going to old primary (now in limbo)
- Some writes going to new primary
- Data split between two databases

SOLUTION:
- Set DNS TTL to 5 seconds (not 300 seconds)
- Application connection pool must respect TTL
- Force connection pool refresh on failover
- Add health check that verifies write capability


ISSUE 3: "Replica promotion failed - 'cannot promote, replication still active'"

CAUSE: Tried to promote replica while primary was still partially reachable.
       RDS detected ongoing replication and blocked promotion.

SYMPTOMS:
- promote-read-replica command returned error
- Primary was flapping (up/down)
- Uncertainty about which database was "source of truth"

SOLUTION:
- Manually stop replication first:
  aws rds stop-db-instance-automated-backups-replication \
    --source-db-instance-arn <primary-arn> \
    --region eu-west-1
- Then promote replica
- Had 30 seconds of data loss (transactions during flapping)


ISSUE 4: "Cross-region replication using 500GB/day bandwidth"

CAUSE: Application logging every API request to database.
       10,000 requests/second × 1KB each = 864GB/day of writes.
       All replicated cross-region.

COST IMPACT:
- Data transfer: 500GB × $0.02 × 30 days = $300/month just for replication
- Plus storage growth on replica

SOLUTION:
- Moved request logs to CloudWatch Logs (not database)
- Reduced replication bandwidth by 90%
- Saved $270/month and reduced replica lag
```

---

## Part 3: Kubernetes Networking Deep Dive

### 3.1 What Happens When You Run "curl" From a Pod

This is the most common interview question. Let me explain every step at packet level.

```
SCENARIO: Pod A wants to call Pod B using Service name

Pod A runs: curl http://my-service:8080/api/users

┌─────────────────────────────────────────────────────────────────────────────┐
│                         COMPLETE PACKET JOURNEY                              │
│                                                                              │
│  STEP 1: APPLICATION MAKES DNS QUERY                                        │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  Inside Pod A's container:                                                  │
│                                                                              │
│  Application calls: getaddrinfo("my-service", ...)                          │
│                                                                              │
│  libc reads /etc/resolv.conf:                                               │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ nameserver 10.96.0.10      ← CoreDNS ClusterIP                         │ │
│  │ search default.svc.cluster.local svc.cluster.local cluster.local      │ │
│  │ options ndots:5                                                        │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  IMPORTANT: ndots:5 means:                                                  │
│  - "my-service" has 0 dots                                                 │
│  - 0 < 5, so search domains are tried FIRST                                │
│  - Query becomes: "my-service.default.svc.cluster.local"                   │
│                                                                              │
│                                                                              │
│  STEP 2: DNS PACKET CREATED                                                 │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ UDP Packet                                                              │ │
│  │ ┌──────────────────────────────────────────────────────────────────┐   │ │
│  │ │ IP Header                                                         │   │ │
│  │ │   Source IP: 10.244.1.5 (Pod A's IP)                             │   │ │
│  │ │   Dest IP: 10.96.0.10 (CoreDNS ClusterIP)                        │   │ │
│  │ ├──────────────────────────────────────────────────────────────────┤   │ │
│  │ │ UDP Header                                                        │   │ │
│  │ │   Source Port: 54321 (random high port)                          │   │ │
│  │ │   Dest Port: 53 (DNS)                                            │   │ │
│  │ ├──────────────────────────────────────────────────────────────────┤   │ │
│  │ │ DNS Query                                                         │   │ │
│  │ │   Type: A                                                         │   │ │
│  │ │   Name: my-service.default.svc.cluster.local                     │   │ │
│  │ └──────────────────────────────────────────────────────────────────┘   │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│                                                                              │
│  STEP 3: PACKET LEAVES POD'S NETWORK NAMESPACE                             │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  Pod A has its own network namespace (isolated network stack):             │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ Pod A Network Namespace                                                 │ │
│  │                                                                         │ │
│  │   eth0 (10.244.1.5)  ◄──── This is a veth pair endpoint               │ │
│  │        │                                                                │ │
│  │        │  Packet: src=10.244.1.5, dst=10.96.0.10                       │ │
│  │        │                                                                │ │
│  └────────┼────────────────────────────────────────────────────────────────┘ │
│           │                                                                  │
│           │  veth pair (virtual ethernet cable)                             │
│           │                                                                  │
│  ┌────────┼────────────────────────────────────────────────────────────────┐ │
│  │ Host Network Namespace                                                  │ │
│  │        │                                                                │ │
│  │   veth12345  ◄──── Other end of veth pair                              │ │
│  │        │                                                                │ │
│  │        ▼                                                                │ │
│  │   cbr0 (Container Bridge)  or  AWS: attached to ENI                    │ │
│  │                                                                         │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│                                                                              │
│  STEP 4: IPTABLES INTERCEPTS THE PACKET                                    │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  10.96.0.10 is a ClusterIP - it's a VIRTUAL IP that doesn't exist on any  │
│  interface. iptables rules (created by kube-proxy) intercept this.         │
│                                                                              │
│  The packet traverses iptables chains:                                     │
│                                                                              │
│  OUTPUT chain → KUBE-SERVICES chain                                        │
│                                                                              │
│  Rule matching 10.96.0.10 (CoreDNS Service):                               │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ -A KUBE-SERVICES -d 10.96.0.10/32 -p udp -m udp --dport 53 \          │ │
│  │    -j KUBE-SVC-TCOU7JCQXEZGVUNU                                        │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  KUBE-SVC-TCOU7JCQXEZGVUNU chain (Service endpoints):                      │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ # CoreDNS has 2 replicas, load balance with probability               │ │
│  │ -A KUBE-SVC-TCOU7JCQXEZGVUNU -m statistic --mode random                │ │
│  │    --probability 0.50 -j KUBE-SEP-XXXXXX  (Pod 1)                      │ │
│  │ -A KUBE-SVC-TCOU7JCQXEZGVUNU -j KUBE-SEP-YYYYYY  (Pod 2)              │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  KUBE-SEP-XXXXXX chain (actual DNAT):                                      │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ -A KUBE-SEP-XXXXXX -p udp -j DNAT --to-destination 10.244.0.2:53      │ │
│  │                                                                         │ │
│  │ DNAT = Destination NAT                                                 │ │
│  │ Changes packet destination from 10.96.0.10:53 to 10.244.0.2:53        │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  After DNAT, packet looks like:                                            │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ IP Header                                                               │ │
│  │   Source IP: 10.244.1.5 (Pod A - unchanged)                            │ │
│  │   Dest IP: 10.244.0.2 (CoreDNS Pod - CHANGED by DNAT)                  │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│                                                                              │
│  STEP 5: PACKET ROUTED TO COREDNS POD                                      │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  Now the packet needs to reach 10.244.0.2 (CoreDNS Pod).                   │
│                                                                              │
│  AWS VPC CNI Case (No overlay network):                                    │
│  - Pod IPs are real VPC IPs                                                │
│  - VPC routing table knows how to reach 10.244.0.2                         │
│  - Packet goes directly via ENI                                            │
│                                                                              │
│  Overlay Network Case (Calico, Flannel):                                   │
│  - 10.244.0.2 is overlay IP, not routable in underlying network           │
│  - Packet encapsulated in VXLAN:                                           │
│    ┌──────────────────────────────────────────────────────────────────┐    │
│    │ Outer IP Header                                                   │    │
│    │   Source: 192.168.1.10 (Node A real IP)                          │    │
│    │   Dest: 192.168.1.20 (Node B real IP, where CoreDNS runs)        │    │
│    ├──────────────────────────────────────────────────────────────────┤    │
│    │ VXLAN Header (UDP port 4789)                                      │    │
│    ├──────────────────────────────────────────────────────────────────┤    │
│    │ Inner IP Header (original packet)                                 │    │
│    │   Source: 10.244.1.5                                             │    │
│    │   Dest: 10.244.0.2                                               │    │
│    └──────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│                                                                              │
│  STEP 6: COREDNS RECEIVES QUERY                                            │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  CoreDNS pod receives the DNS query.                                       │
│                                                                              │
│  CoreDNS Corefile configuration:                                           │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ cluster.local {                                                        │ │
│  │     kubernetes cluster.local in-addr.arpa ip6.arpa {                  │ │
│  │         pods insecure                                                  │ │
│  │         upstream                                                       │ │
│  │         fallthrough in-addr.arpa ip6.arpa                             │ │
│  │     }                                                                  │ │
│  │     cache 30                                                           │ │
│  │     forward . /etc/resolv.conf                                        │ │
│  │ }                                                                      │ │
│  │                                                                        │ │
│  │ . {                                                                    │ │
│  │     forward . /etc/resolv.conf  ← External domains go here           │ │
│  │     cache 30                                                           │ │
│  │ }                                                                      │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  Query: my-service.default.svc.cluster.local                               │
│  - Matches "cluster.local" zone                                            │
│  - kubernetes plugin queries Kubernetes API                                │
│  - Finds Service "my-service" in namespace "default"                       │
│  - Returns ClusterIP: 10.96.5.100                                          │
│                                                                              │
│                                                                              │
│  STEP 7: DNS RESPONSE RETURNS TO POD A                                     │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  Response packet:                                                          │
│  - Source: 10.244.0.2:53                                                   │
│  - Dest: 10.244.1.5:54321                                                  │
│  - DNS Answer: my-service.default.svc.cluster.local = 10.96.5.100         │
│                                                                              │
│  Packet traverses back through iptables.                                   │
│  Conntrack (connection tracking) remembers the DNAT and applies reverse.   │
│  Pod A sees response from 10.96.0.10 (original destination).              │
│                                                                              │
│                                                                              │
│  STEP 8: APPLICATION CONNECTS TO SERVICE IP                                │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  Application now has IP: 10.96.5.100                                       │
│  Establishes TCP connection to 10.96.5.100:8080                            │
│                                                                              │
│  Same process as DNS:                                                      │
│  1. TCP SYN packet: src=10.244.1.5, dst=10.96.5.100                       │
│  2. iptables DNAT: 10.96.5.100 → 10.244.2.8 (actual Pod B IP)             │
│  3. Packet routed to Pod B (same node or cross-node)                      │
│  4. TCP SYN-ACK returns                                                    │
│  5. Connection established                                                 │
│  6. HTTP request sent, response received                                   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 External Domain Resolution Inside Pod

```
SCENARIO: Pod runs "curl https://api.stripe.com"

What happens differently than internal service?

┌─────────────────────────────────────────────────────────────────────────────┐
│                    EXTERNAL DNS RESOLUTION FLOW                             │
│                                                                              │
│  STEP 1: ndots CHECK                                                        │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  "api.stripe.com" has 2 dots                                               │
│  ndots:5 means: 2 < 5, so search domains tried FIRST                       │
│                                                                              │
│  CoreDNS receives queries in order:                                        │
│  1. api.stripe.com.default.svc.cluster.local    → NXDOMAIN                 │
│  2. api.stripe.com.svc.cluster.local            → NXDOMAIN                 │
│  3. api.stripe.com.cluster.local                → NXDOMAIN                 │
│  4. api.stripe.com.us-east-1.compute.internal   → NXDOMAIN (if AWS)        │
│  5. api.stripe.com                              → FOUND! (finally)         │
│                                                                              │
│  PROBLEM: 4 unnecessary queries before the real one!                       │
│  SOLUTION: Add trailing dot: "api.stripe.com." (FQDN)                      │
│            Or reduce ndots:2 if most queries are external                  │
│                                                                              │
│                                                                              │
│  STEP 2: COREDNS FORWARDS TO UPSTREAM                                      │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  CoreDNS Corefile:                                                         │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ . {                                                                    │ │
│  │     forward . /etc/resolv.conf                                        │ │
│  │     cache 30                                                           │ │
│  │ }                                                                      │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  CoreDNS pod's /etc/resolv.conf points to:                                 │
│  - 169.254.169.253 (Amazon VPC DNS Resolver)                               │
│                                                                              │
│  The forward happens:                                                      │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ CoreDNS Pod                                                             │ │
│  │     │                                                                   │ │
│  │     │ UDP Query: api.stripe.com?                                       │ │
│  │     ▼                                                                   │ │
│  │ 169.254.169.253 (Amazon VPC DNS)                                       │ │
│  │     │                                                                   │ │
│  │     │ Resolves via Route 53 Resolver                                   │ │
│  │     │ (or forwards to public DNS)                                      │ │
│  │     ▼                                                                   │ │
│  │ Response: api.stripe.com = 54.187.174.169                              │ │
│  │                                                                         │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│                                                                              │
│  STEP 3: POD CONNECTS TO EXTERNAL IP                                       │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  Pod A (10.244.1.5) wants to reach Stripe (54.187.174.169)                 │
│                                                                              │
│  Problem: 10.244.1.5 is a private IP, not routable on internet!           │
│                                                                              │
│  Solution: SNAT (Source NAT) via NAT Gateway                               │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                                                                         │ │
│  │  Pod A                                 Internet                        │ │
│  │  10.244.1.5                            Stripe: 54.187.174.169          │ │
│  │      │                                            ▲                    │ │
│  │      │                                            │                    │ │
│  │      ▼                                            │                    │ │
│  │  Node (192.168.1.10)                              │                    │ │
│  │      │                                            │                    │ │
│  │      │ (If pod IP is VPC IP, no SNAT here)       │                    │ │
│  │      │ (If overlay, SNAT to node IP)             │                    │ │
│  │      ▼                                            │                    │ │
│  │  VPC Router                                       │                    │ │
│  │      │                                            │                    │ │
│  │      │ Route: 0.0.0.0/0 → NAT Gateway            │                    │ │
│  │      ▼                                            │                    │ │
│  │  NAT Gateway (52.1.2.3 public IP)                 │                    │ │
│  │      │                                            │                    │ │
│  │      │ SNAT: 10.244.1.5 → 52.1.2.3               │                    │ │
│  │      │                                            │                    │ │
│  │      └────────────────────────────────────────────┘                    │ │
│  │                                                                         │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  Stripe sees connection from: 52.1.2.3 (NAT Gateway public IP)             │
│  Response comes back to NAT Gateway                                        │
│  NAT Gateway reverse-translates to 10.244.1.5                              │
│  Response reaches Pod A                                                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.3 AWS VPC CNI Deep Dive

```
AWS EKS uses the VPC CNI plugin, which is DIFFERENT from other CNIs.

┌─────────────────────────────────────────────────────────────────────────────┐
│                     TRADITIONAL CNI (Calico, Flannel)                       │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Node 1 (192.168.1.10)            Node 2 (192.168.1.20)              │   │
│  │                                                                      │   │
│  │ ┌─────────┐ ┌─────────┐          ┌─────────┐ ┌─────────┐           │   │
│  │ │ Pod A   │ │ Pod B   │          │ Pod C   │ │ Pod D   │           │   │
│  │ │10.244.1.5│ │10.244.1.6│          │10.244.2.5│ │10.244.2.6│           │   │
│  │ └─────────┘ └─────────┘          └─────────┘ └─────────┘           │   │
│  │      │           │                    │           │                 │   │
│  │      └─────┬─────┘                    └─────┬─────┘                 │   │
│  │            │                                │                       │   │
│  │       cbr0 Bridge                      cbr0 Bridge                  │   │
│  │       10.244.1.1                       10.244.2.1                   │   │
│  │            │                                │                       │   │
│  │            └────────── VXLAN Tunnel ────────┘                       │   │
│  │                    (Overlay Network)                                │   │
│  │                                                                      │   │
│  │  Pod IPs (10.244.x.x) are NOT routable in VPC                       │   │
│  │  Cross-node traffic MUST be encapsulated                            │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                     AWS VPC CNI (No Overlay!)                               │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Node 1                               Node 2                         │   │
│  │ Primary ENI: 192.168.1.10           Primary ENI: 192.168.1.20      │   │
│  │ Secondary IPs: 192.168.1.50-59      Secondary IPs: 192.168.1.60-69 │   │
│  │                                                                      │   │
│  │ ┌─────────┐ ┌─────────┐          ┌─────────┐ ┌─────────┐           │   │
│  │ │ Pod A   │ │ Pod B   │          │ Pod C   │ │ Pod D   │           │   │
│  │ │192.168. │ │192.168. │          │192.168. │ │192.168. │           │   │
│  │ │ 1.50    │ │ 1.51    │          │ 1.60    │ │ 1.61    │           │   │
│  │ └─────────┘ └─────────┘          └─────────┘ └─────────┘           │   │
│  │      │           │                    │           │                 │   │
│  │      │           │                    │           │                 │   │
│  │  [ENI eth1]   [ENI eth1]          [ENI eth1]   [ENI eth1]          │   │
│  │      │           │                    │           │                 │   │
│  │      └─────┬─────┘                    └─────┬─────┘                 │   │
│  │            │                                │                       │   │
│  │      VPC Subnet                       VPC Subnet                    │   │
│  │     192.168.1.0/24                   192.168.1.0/24                │   │
│  │            │                                │                       │   │
│  │            └──────── VPC Router ────────────┘                       │   │
│  │                   (Native L3 Routing)                               │   │
│  │                   (No encapsulation!)                               │   │
│  │                                                                      │   │
│  │  Pod IPs ARE real VPC IPs!                                          │   │
│  │  VPC routing handles cross-node traffic natively                   │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  HOW VPC CNI ASSIGNS IPs:                                                   │
│                                                                              │
│  1. CNI plugin runs on each node as DaemonSet (aws-node)                   │
│  2. Pre-allocates ENIs (Elastic Network Interfaces) to node               │
│  3. Each ENI can have multiple secondary private IPs                      │
│  4. When pod starts, assigns one secondary IP from pool                   │
│  5. Pod gets real VPC IP - no overlay needed!                              │
│                                                                              │
│  ENI LIMITS BY INSTANCE TYPE:                                              │
│                                                                              │
│  Instance Type    Max ENIs    IPs per ENI    Max Pods                      │
│  ─────────────────────────────────────────────────────                     │
│  t3.small         3           4              11                            │
│  t3.medium        3           6              17                            │
│  m5.large         3           10             29                            │
│  m5.xlarge        4           15             58                            │
│  m5.4xlarge       8           30             234                           │
│                                                                              │
│  Formula: Max Pods = (ENIs × IPs per ENI) - 1 (reserved for node)         │
│                                                                              │
│  RUNNING OUT OF IPs:                                                        │
│  If subnet has /24 (256 IPs) and you have 10 nodes needing 30 pods each:  │
│  10 nodes × 30 pods = 300 pod IPs needed                                   │
│  But only 256 available → PODS WILL FAIL TO SCHEDULE!                     │
│                                                                              │
│  SOLUTION: Use larger subnets (/20 = 4096 IPs) or secondary CIDR          │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.4 kube-proxy Modes Explained

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         IPTABLES MODE (Default)                              │
│                                                                              │
│  How it works:                                                              │
│  - kube-proxy watches Kubernetes API for Service/Endpoint changes          │
│  - Generates iptables rules for each Service                               │
│  - Rules implement load balancing via probability                          │
│                                                                              │
│  Example rules for a Service with 3 endpoints:                             │
│                                                                              │
│  # Service ClusterIP rule                                                  │
│  -A KUBE-SERVICES -d 10.96.5.100/32 -p tcp --dport 8080 \                 │
│     -j KUBE-SVC-XYZABC123                                                  │
│                                                                              │
│  # Load balancing rules (probability-based)                                │
│  -A KUBE-SVC-XYZABC123 -m statistic --mode random --probability 0.33333 \ │
│     -j KUBE-SEP-ENDPOINT1                                                  │
│  -A KUBE-SVC-XYZABC123 -m statistic --mode random --probability 0.50000 \ │
│     -j KUBE-SEP-ENDPOINT2                                                  │
│  -A KUBE-SVC-XYZABC123 -j KUBE-SEP-ENDPOINT3                              │
│                                                                              │
│  # DNAT to actual pod IPs                                                  │
│  -A KUBE-SEP-ENDPOINT1 -p tcp -j DNAT --to-destination 10.244.1.5:8080    │
│  -A KUBE-SEP-ENDPOINT2 -p tcp -j DNAT --to-destination 10.244.2.3:8080    │
│  -A KUBE-SEP-ENDPOINT3 -p tcp -j DNAT --to-destination 10.244.3.7:8080    │
│                                                                              │
│  PROBLEM AT SCALE:                                                          │
│  - 10,000 Services × 10 rules each = 100,000 iptables rules               │
│  - Rule evaluation is O(n) - each packet checks rules sequentially        │
│  - Rule updates require full table rewrite                                 │
│  - CPU spikes during updates                                               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                            IPVS MODE                                         │
│                                                                              │
│  How it works:                                                              │
│  - Uses Linux IPVS (IP Virtual Server) kernel module                       │
│  - Hash-based lookup instead of sequential rules                           │
│  - Much better performance at scale                                        │
│                                                                              │
│  IPVS configuration for same Service:                                      │
│                                                                              │
│  TCP  10.96.5.100:8080 rr  (rr = round-robin)                             │
│    -> 10.244.1.5:8080      Masq    1      0          0                    │
│    -> 10.244.2.3:8080      Masq    1      0          0                    │
│    -> 10.244.3.7:8080      Masq    1      0          0                    │
│                                                                              │
│  PERFORMANCE COMPARISON:                                                    │
│                                                                              │
│                     iptables           IPVS                                │
│  ─────────────────────────────────────────────────                         │
│  Lookup Time        O(n)               O(1) hash                           │
│  Rule Update        Full rewrite       Incremental                         │
│  10K Services       Slow               Fast                                │
│  Memory             High (rules)       Lower (hash table)                  │
│  Supported LB       Random only        RR, LC, WRR, SH, DH                │
│                                                                              │
│  Load Balancing Algorithms:                                                │
│  - rr: Round Robin                                                         │
│  - lc: Least Connections                                                   │
│  - wrr: Weighted Round Robin                                               │
│  - sh: Source Hash (session affinity)                                     │
│  - dh: Destination Hash                                                    │
│                                                                              │
│  ENABLING IPVS:                                                            │
│                                                                              │
│  # kube-proxy ConfigMap                                                    │
│  apiVersion: v1                                                            │
│  kind: ConfigMap                                                           │
│  metadata:                                                                 │
│    name: kube-proxy                                                        │
│    namespace: kube-system                                                  │
│  data:                                                                     │
│    config.conf: |                                                          │
│      mode: "ipvs"                                                          │
│      ipvs:                                                                 │
│        scheduler: "rr"                                                     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Part 4: IRSA (IAM Roles for Service Accounts) Deep Dive

### 4.1 The Problem IRSA Solves

```
BEFORE IRSA: How did pods access AWS services?

Option 1: Hardcode credentials (TERRIBLE)
┌─────────────────────────────────────────────────────────────────────────────┐
│  env:                                                                       │
│    - name: AWS_ACCESS_KEY_ID                                               │
│      value: "AKIAIOSFODNN7EXAMPLE"  ← Hardcoded in YAML!                   │
│    - name: AWS_SECRET_ACCESS_KEY                                           │
│      value: "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"                     │
│                                                                              │
│  PROBLEMS:                                                                  │
│  - Credentials in source control                                           │
│  - Same credentials for all pods                                           │
│  - No rotation without redeployment                                        │
│  - Cannot audit which pod used credentials                                 │
└─────────────────────────────────────────────────────────────────────────────┘

Option 2: EC2 Instance Role (ALSO BAD)
┌─────────────────────────────────────────────────────────────────────────────┐
│  Node has IAM Role attached                                                │
│  All pods on node inherit the role                                         │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ EC2 Node (IAM Role: eks-node-role)                                   │   │
│  │                                                                       │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                  │   │
│  │  │ Payment Pod │  │ Logging Pod │  │ Hacker Pod  │                  │   │
│  │  │ Needs: S3   │  │ Needs: CW   │  │ Gets: ALL!  │                  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘                  │   │
│  │       │                 │                 │                          │   │
│  │       └─────────────────┴─────────────────┘                          │   │
│  │                         │                                            │   │
│  │              All inherit same IAM role!                              │   │
│  │              (S3 + CloudWatch + EC2 + IAM + ...)                    │   │
│  │                                                                       │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  PROBLEMS:                                                                  │
│  - Over-privileged: all pods get all permissions                           │
│  - Any pod can access any AWS resource the node can                       │
│  - Blast radius of compromise = entire node's permissions                  │
└─────────────────────────────────────────────────────────────────────────────┘

IRSA SOLUTION: Per-pod IAM roles!
┌─────────────────────────────────────────────────────────────────────────────┐
│  Each pod gets ONLY the permissions it needs                               │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ EC2 Node                                                             │   │
│  │                                                                       │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                  │   │
│  │  │ Payment Pod │  │ Logging Pod │  │ Other Pod   │                  │   │
│  │  │ SA: payment │  │ SA: logging │  │ SA: default │                  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘                  │   │
│  │       │                 │                 │                          │   │
│  │       ▼                 ▼                 ▼                          │   │
│  │   IAM Role:         IAM Role:         IAM Role:                      │   │
│  │   payment-role      logging-role      (none)                         │   │
│  │   ┌──────────┐      ┌──────────┐                                    │   │
│  │   │ S3:Read  │      │ CW:Write │      No AWS access                 │   │
│  │   │ SQS:Send │      │          │                                    │   │
│  │   └──────────┘      └──────────┘                                    │   │
│  │                                                                       │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  BENEFITS:                                                                  │
│  - Least privilege: each pod gets exactly what it needs                   │
│  - Auditability: CloudTrail shows which pod made which API call          │
│  - No secrets: no credentials to rotate or leak                           │
│  - Dynamic: credentials automatically refreshed                            │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 IRSA Architecture and Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         IRSA COMPLETE FLOW                                  │
│                                                                              │
│  SETUP PHASE (Done once by administrator):                                 │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  Step 1: EKS creates OIDC Provider                                         │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ AWS IAM                                                                 │ │
│  │                                                                         │ │
│  │ OIDC Identity Provider:                                                │ │
│  │   URL: oidc.eks.us-east-1.amazonaws.com/id/ABCDEF123456                │ │
│  │   Audience: sts.amazonaws.com                                          │ │
│  │   Thumbprint: 9E99A48A9960B14926BB7F3B02E22DA2B0AB7280                 │ │
│  │                                                                         │ │
│  │ This tells AWS: "I trust tokens signed by this EKS cluster"           │ │
│  │                                                                         │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  Step 2: Create IAM Role with Trust Policy                                 │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ IAM Role: payment-service-role                                         │ │
│  │                                                                         │ │
│  │ Trust Policy:                                                          │ │
│  │ {                                                                      │ │
│  │   "Version": "2012-10-17",                                            │ │
│  │   "Statement": [{                                                      │ │
│  │     "Effect": "Allow",                                                │ │
│  │     "Principal": {                                                     │ │
│  │       "Federated": "arn:aws:iam::123456789:oidc-provider/             │ │
│  │                     oidc.eks.us-east-1.amazonaws.com/id/ABCDEF"       │ │
│  │     },                                                                 │ │
│  │     "Action": "sts:AssumeRoleWithWebIdentity",                        │ │
│  │     "Condition": {                                                     │ │
│  │       "StringEquals": {                                               │ │
│  │         "oidc.eks....:sub": "system:serviceaccount:default:payment"   │ │
│  │         ─────────────────────────────────────────────────────────────  │ │
│  │         Only THIS specific ServiceAccount can assume this role!       │ │
│  │       }                                                                │ │
│  │     }                                                                  │ │
│  │   }]                                                                   │ │
│  │ }                                                                      │ │
│  │                                                                         │ │
│  │ Permissions Policy:                                                    │ │
│  │ {                                                                      │ │
│  │   "Version": "2012-10-17",                                            │ │
│  │   "Statement": [{                                                      │ │
│  │     "Effect": "Allow",                                                │ │
│  │     "Action": ["s3:GetObject", "s3:PutObject"],                       │ │
│  │     "Resource": "arn:aws:s3:::my-bucket/*"                            │ │
│  │   }]                                                                   │ │
│  │ }                                                                      │ │
│  │                                                                         │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  Step 3: Create ServiceAccount with Annotation                             │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ apiVersion: v1                                                         │ │
│  │ kind: ServiceAccount                                                   │ │
│  │ metadata:                                                              │ │
│  │   name: payment                                                        │ │
│  │   namespace: default                                                   │ │
│  │   annotations:                                                         │ │
│  │     eks.amazonaws.com/role-arn: arn:aws:iam::123456789:role/payment   │ │
│  │     ─────────────────────────────────────────────────────────────────  │ │
│  │     This annotation links ServiceAccount to IAM Role                   │ │
│  │                                                                         │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│                                                                              │
│  RUNTIME PHASE (Every pod startup):                                        │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  Step 4: Pod Created, Webhook Intercepts                                   │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                                                                         │ │
│  │  User/Controller creates Pod                                           │ │
│  │       │                                                                │ │
│  │       ▼                                                                │ │
│  │  API Server receives request                                           │ │
│  │       │                                                                │ │
│  │       ▼                                                                │ │
│  │  Admission Webhook: pod-identity-webhook                               │ │
│  │       │                                                                │ │
│  │       │  Checks: Does ServiceAccount have IRSA annotation?            │ │
│  │       │  Answer: Yes! eks.amazonaws.com/role-arn exists                │ │
│  │       │                                                                │ │
│  │       ▼                                                                │ │
│  │  Webhook MUTATES the Pod spec:                                         │ │
│  │                                                                         │ │
│  │  ADDS environment variables:                                           │ │
│  │  ┌───────────────────────────────────────────────────────────────────┐ │ │
│  │  │ env:                                                               │ │ │
│  │  │   - name: AWS_ROLE_ARN                                            │ │ │
│  │  │     value: "arn:aws:iam::123456789:role/payment-service-role"    │ │ │
│  │  │   - name: AWS_WEB_IDENTITY_TOKEN_FILE                             │ │ │
│  │  │     value: "/var/run/secrets/eks.amazonaws.com/serviceaccount/token"│ │
│  │  └───────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                         │ │
│  │  ADDS volume mount:                                                    │ │
│  │  ┌───────────────────────────────────────────────────────────────────┐ │ │
│  │  │ volumes:                                                           │ │ │
│  │  │   - name: aws-iam-token                                           │ │ │
│  │  │     projected:                                                     │ │ │
│  │  │       sources:                                                     │ │ │
│  │  │         - serviceAccountToken:                                    │ │ │
│  │  │             audience: sts.amazonaws.com                           │ │ │
│  │  │             expirationSeconds: 86400  # 24 hours                  │ │ │
│  │  │             path: token                                           │ │ │
│  │  │ volumeMounts:                                                      │ │ │
│  │  │   - mountPath: /var/run/secrets/eks.amazonaws.com/serviceaccount  │ │ │
│  │  │     name: aws-iam-token                                           │ │ │
│  │  └───────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                         │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  Step 5: Pod Starts, Token File Contains JWT                              │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ Inside the Pod:                                                        │ │
│  │                                                                         │ │
│  │ $ cat /var/run/secrets/eks.amazonaws.com/serviceaccount/token         │ │
│  │                                                                         │ │
│  │ eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOlsic3RzLmFtYXpvbmF3cy   │ │
│  │ 5jb20iXSwiZXhwIjoxNjQwMDAwMDAwLCJpYXQiOjE2Mzk5MTM2MDAsImlzcyI6Imh0   │ │
│  │ dHBzOi8vb2lkYy5la3MudXMtZWFzdC0xLmFtYXpvbmF3cy5jb20vaWQvQUJDREVGIi   │ │
│  │ wic3ViIjoic3lzdGVtOnNlcnZpY2VhY2NvdW50OmRlZmF1bHQ6cGF5bWVudCJ9...    │ │
│  │                                                                         │ │
│  │ Decoded JWT payload:                                                   │ │
│  │ {                                                                      │ │
│  │   "aud": ["sts.amazonaws.com"],        ← Audience                     │ │
│  │   "exp": 1640000000,                    ← Expiration                   │ │
│  │   "iat": 1639913600,                    ← Issued at                    │ │
│  │   "iss": "https://oidc.eks.../id/ABC",  ← Issuer (OIDC provider)      │ │
│  │   "sub": "system:serviceaccount:default:payment"  ← Subject (SA)      │ │
│  │ }                                                                      │ │
│  │                                                                         │ │
│  │ This token is:                                                         │ │
│  │ - Signed by Kubernetes (EKS)                                          │ │
│  │ - Valid for specific ServiceAccount                                   │ │
│  │ - Rotated automatically every 24 hours                                │ │
│  │ - Never leaves the pod                                                │ │
│  │                                                                         │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  Step 6: Application Uses AWS SDK                                          │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ Application code:                                                      │ │
│  │                                                                         │ │
│  │ import boto3                                                           │ │
│  │ s3 = boto3.client('s3')  # No credentials specified!                  │ │
│  │ s3.get_object(Bucket='my-bucket', Key='file.txt')                     │ │
│  │                                                                         │ │
│  │ AWS SDK credential chain:                                              │ │
│  │ 1. Check environment variables → AWS_ROLE_ARN found!                  │ │
│  │ 2. Check AWS_WEB_IDENTITY_TOKEN_FILE → Token path found!              │ │
│  │ 3. SDK calls STS AssumeRoleWithWebIdentity                            │ │
│  │                                                                         │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  Step 7: STS Validates and Returns Credentials                            │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                                                                         │ │
│  │  AWS SDK                         AWS STS                               │ │
│  │      │                              │                                  │ │
│  │      │  AssumeRoleWithWebIdentity   │                                  │ │
│  │      │  - RoleArn: ...payment-role  │                                  │ │
│  │      │  - WebIdentityToken: <JWT>   │                                  │ │
│  │      ├─────────────────────────────▶│                                  │ │
│  │      │                              │                                  │ │
│  │      │                         STS validates:                          │ │
│  │      │                         1. JWT signature (OIDC public key)      │ │
│  │      │                         2. Token not expired                    │ │
│  │      │                         3. Issuer matches OIDC provider         │ │
│  │      │                         4. Subject matches trust policy         │ │
│  │      │                              │                                  │ │
│  │      │         Temporary Credentials│                                  │ │
│  │      │  - AccessKeyId: ASIA...      │                                  │ │
│  │      │  - SecretAccessKey: ...      │                                  │ │
│  │      │  - SessionToken: ...         │                                  │ │
│  │      │  - Expiration: 1 hour        │                                  │ │
│  │      │◀─────────────────────────────┤                                  │ │
│  │      │                              │                                  │ │
│  │                                                                         │ │
│  │  SDK caches credentials and auto-refreshes before expiry              │ │
│  │                                                                         │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  Step 8: Application Accesses AWS Service                                  │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                                                                         │ │
│  │  AWS SDK uses temporary credentials to call S3                         │ │
│  │  S3 validates credentials came from assumed role                      │ │
│  │  Request succeeds!                                                     │ │
│  │                                                                         │ │
│  │  CloudTrail shows:                                                     │ │
│  │  - Principal: arn:aws:sts::123456789:assumed-role/payment-role/...    │ │
│  │  - SourceIdentity: system:serviceaccount:default:payment              │ │
│  │                                                                         │ │
│  │  Full audit trail of which pod accessed which resource!               │ │
│  │                                                                         │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Part 5: Tough Troubleshooting Scenarios

### 5.1 Scenario: Pod Cannot Resolve DNS

```
SYMPTOM: Application logs show "Name resolution failed" or "NXDOMAIN"

STEP-BY-STEP DEBUGGING:
─────────────────────────────────────────────────────────────────────────────

Step 1: Verify resolv.conf inside pod

$ kubectl exec -it my-pod -- cat /etc/resolv.conf

Expected output:
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5

PROBLEM INDICATORS:
- nameserver is wrong IP
- search domains missing
- ndots not set


Step 2: Test DNS resolution from pod

$ kubectl exec -it my-pod -- nslookup kubernetes.default.svc.cluster.local

If this fails, CoreDNS is not working.

$ kubectl exec -it my-pod -- nslookup google.com

If internal works but external fails, forward chain is broken.


Step 3: Check CoreDNS pods

$ kubectl get pods -n kube-system -l k8s-app=kube-dns

NAME                       READY   STATUS    RESTARTS
coredns-5644d7b6d9-abcde   1/1     Running   0
coredns-5644d7b6d9-fghij   1/1     Running   0

If pods are not Running, check events:
$ kubectl describe pod coredns-xxx -n kube-system


Step 4: Check CoreDNS logs

$ kubectl logs -n kube-system -l k8s-app=kube-dns --tail=100

Look for:
- "connection refused" → Can't reach API server
- "plugin/kubernetes" errors → RBAC issues
- "dial tcp ... timeout" → Network issues


Step 5: Check if NetworkPolicy blocking DNS

$ kubectl get networkpolicy -A

DNS requires:
- Egress to kube-dns pods on UDP 53
- Egress to kube-dns Service on UDP 53

Common mistake: Allow TCP 53 but forget UDP 53!

FIX: Add NetworkPolicy allowing DNS:
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53


Step 6: Check ndots issue

$ kubectl exec -it my-pod -- nslookup api.stripe.com

Takes a long time? Probably trying search domains first.

FIX: Use FQDN with trailing dot:
$ kubectl exec -it my-pod -- nslookup api.stripe.com.

Or reduce ndots in pod spec:
spec:
  dnsConfig:
    options:
      - name: ndots
        value: "2"
```

### 5.2 Scenario: Intermittent Connection Timeouts

```
SYMPTOM: Random "connection timed out" errors, maybe 1% of requests

STEP-BY-STEP DEBUGGING:
─────────────────────────────────────────────────────────────────────────────

Step 1: Check if it's conntrack table exhaustion

$ cat /proc/sys/net/netfilter/nf_conntrack_count
249832

$ cat /proc/sys/net/netfilter/nf_conntrack_max
262144

If count > 90% of max, connections are being dropped!

FIX: Increase conntrack max:
$ sysctl -w net.netfilter.nf_conntrack_max=1000000


Step 2: Check for SNAT port exhaustion

$ conntrack -L | wc -l
50000

$ conntrack -L | grep "src=10.244.1.5" | awk '{print $4}' | sort | uniq -c

If same destination has >65000 connections, running out of SNAT ports.

This happens when:
- Many pods on same node
- All connecting to same external service
- All NAT'd through same node IP

FIX: Use more nodes, or enable source IP preservation.


Step 3: Check for kube-proxy race condition

During endpoint changes, there's a brief window where iptables rules
may route to non-existent endpoints.

Signs:
- Errors happen right after deployments
- "connection refused" for 1-2 seconds then works

FIX: Use pod readiness probes with initial delay:
readinessProbe:
  httpGet:
    path: /health
  initialDelaySeconds: 10  # Give time for iptables update


Step 4: Check MTU issues

$ kubectl exec -it my-pod -- ping -M do -s 1472 10.244.2.5

"Message too long" = MTU mismatch

Common with:
- VXLAN overlay (1450 MTU)
- AWS jumbo frames disabled
- VPN tunnels

FIX: Set consistent MTU in CNI config.


Step 5: Check for asymmetric routing

$ kubectl exec -it my-pod -- traceroute 10.244.2.5

If packets go through different paths on send vs receive,
stateful firewalls/NAT may drop packets.

Common with:
- Multiple ENIs on node
- Multiple routes to same destination
```

### 5.3 Scenario: IRSA Not Working

```
SYMPTOM: Pod gets "Unable to locate credentials" or "AccessDenied"

STEP-BY-STEP DEBUGGING:
─────────────────────────────────────────────────────────────────────────────

Step 1: Verify ServiceAccount annotation

$ kubectl get sa payment -o yaml

Look for:
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789:role/payment-role

Missing? Add the annotation.


Step 2: Verify pod has environment variables

$ kubectl exec -it my-pod -- env | grep AWS

Expected:
AWS_ROLE_ARN=arn:aws:iam::123456789:role/payment-role
AWS_WEB_IDENTITY_TOKEN_FILE=/var/run/secrets/eks.amazonaws.com/serviceaccount/token

Missing? Webhook didn't mutate. Check:
- Pod created BEFORE ServiceAccount was annotated (recreate pod)
- Webhook not installed (check amazon-eks-pod-identity-webhook deployment)


Step 3: Verify token file exists

$ kubectl exec -it my-pod -- cat /var/run/secrets/eks.amazonaws.com/serviceaccount/token

Should output a long JWT. If empty or missing:
- Projected volume not mounted
- ServiceAccount token not generated


Step 4: Decode and check token

$ kubectl exec -it my-pod -- cat /var/run/.../token | jwt decode -

Check:
- "iss" matches your OIDC provider URL
- "sub" is "system:serviceaccount:NAMESPACE:SA_NAME"
- "exp" is in the future (not expired)


Step 5: Verify IAM trust policy

Get the trust policy:
$ aws iam get-role --role-name payment-role --query 'Role.AssumeRolePolicyDocument'

Check:
- Federated principal matches YOUR cluster's OIDC provider ARN
- Condition has correct ServiceAccount namespace and name

Common mistakes:
- Wrong OIDC provider ARN (copy-pasted from different cluster)
- Typo in ServiceAccount name
- Wrong namespace


Step 6: Test AssumeRoleWithWebIdentity manually

$ aws sts assume-role-with-web-identity \
    --role-arn arn:aws:iam::123456789:role/payment-role \
    --role-session-name test \
    --web-identity-token $(cat token-file)

If this fails with specific error:
- "InvalidIdentityToken" → OIDC provider issue, check thumbprint
- "AccessDenied" → Trust policy doesn't match
- "ExpiredTokenException" → Token expired, kubelet needs to refresh


Step 7: Check OIDC provider thumbprint

$ aws iam get-open-id-connect-provider \
    --open-id-connect-provider-arn arn:aws:iam::123456789:oidc-provider/oidc.eks...

The thumbprint must match the TLS certificate of the OIDC endpoint.

If you recreated the cluster or renewed certs, thumbprint may be stale.

FIX: Update thumbprint:
$ aws iam update-open-id-connect-provider-thumbprint \
    --open-id-connect-provider-arn arn:aws:iam::... \
    --thumbprint-list <new-thumbprint>


Step 8: Check clock skew

If node clock is >5 minutes off from AWS:
- Token appears expired (or not yet valid)
- STS rejects the token

$ kubectl exec -it my-pod -- date
$ date

FIX: Ensure NTP is running on nodes:
$ systemctl status chronyd
```

### 5.4 Scenario: Service Unreachable After Deployment

```
SYMPTOM: New deployment rolled out, but 503 errors or connection refused

STEP-BY-STEP DEBUGGING:
─────────────────────────────────────────────────────────────────────────────

Step 1: Check if pods are Ready

$ kubectl get pods -l app=my-app

NAME                        READY   STATUS    RESTARTS
my-app-6b86d75c9d-abc12     0/1     Running   0
my-app-6b86d75c9d-def34     0/1     Running   0

0/1 Ready = Readiness probe failing!


Step 2: Check why readiness probe fails

$ kubectl describe pod my-app-6b86d75c9d-abc12

Events:
  Warning  Unhealthy  1s  kubelet  Readiness probe failed: HTTP probe failed with statuscode: 500

$ kubectl logs my-app-6b86d75c9d-abc12

Look for application errors:
- Database connection failed
- Missing config
- Dependency not ready


Step 3: Check Endpoints

$ kubectl get endpoints my-service

NAME         ENDPOINTS
my-service   <none>   ← NO ENDPOINTS!

Endpoints are empty because no pods are Ready.

When pods become Ready:
$ kubectl get endpoints my-service
NAME         ENDPOINTS                         
my-service   10.244.1.5:8080,10.244.2.3:8080


Step 4: Check iptables rules updated

$ sudo iptables-save | grep my-service

If no rules or rules point to old pod IPs:
- kube-proxy hasn't synced yet
- Wait a few seconds and check again


Step 5: Check selector matches

$ kubectl get svc my-service -o yaml | grep -A5 selector
  selector:
    app: my-app
    version: v2   ← Does this match pod labels?

$ kubectl get pods -l app=my-app,version=v2
No resources found.  ← Selector doesn't match!

FIX: Update selector or pod labels.


Step 6: Check targetPort matches container port

$ kubectl get svc my-service -o yaml | grep targetPort
    targetPort: 8080

$ kubectl get pod my-app-xxx -o yaml | grep containerPort
    containerPort: 9090  ← MISMATCH!

FIX: Change Service targetPort to 9090.
```

---

## Part 6: Interview Q&A Section

### Q1: Walk me through what happens when you curl from a pod

**Answer:**

"When I run `curl http://my-service:8080` from a pod, here's the complete flow:

First, the application needs to resolve `my-service` to an IP. It reads `/etc/resolv.conf` which points to the CoreDNS ClusterIP at 10.96.0.10. Because of `ndots:5` and `my-service` having zero dots, it appends the search domain, making the query `my-service.default.svc.cluster.local`.

The DNS packet is a UDP packet destined for 10.96.0.10 port 53. But 10.96.0.10 is a virtual IP - it doesn't exist on any interface. When the packet leaves the pod's network namespace through its veth pair, it enters the host namespace where iptables rules created by kube-proxy intercept it.

The KUBE-SERVICES chain has a rule matching 10.96.0.10. This jumps to a service-specific chain that uses probabilistic matching to select one of the CoreDNS pod IPs. A DNAT rule rewrites the destination from 10.96.0.10 to something like 10.244.0.2 - the actual CoreDNS pod IP.

With AWS VPC CNI, 10.244.0.2 is a real VPC IP, so the packet routes natively through VPC routing. CoreDNS receives the query, looks up the Service in the Kubernetes API, and returns the ClusterIP for my-service, say 10.96.5.100.

Now the application has an IP. It creates a TCP connection to 10.96.5.100:8080. Same process - iptables DNAT rewrites this to an actual pod IP. The TCP handshake completes, and the HTTP request goes through."

---

### Q2: How does IRSA work internally?

**Answer:**

"IRSA allows pods to assume IAM roles without using node credentials. There are three main components:

First, the OIDC Identity Provider. EKS creates an OIDC endpoint, and we register this as an identity provider in IAM. This tells AWS to trust tokens signed by our EKS cluster.

Second, the IAM Role with a trust policy. The trust policy specifies the OIDC provider ARN and includes a condition that only a specific ServiceAccount can assume the role. For example, `system:serviceaccount:production:payment-service`.

Third, the ServiceAccount with an annotation pointing to the IAM role ARN.

At runtime, when a pod using that ServiceAccount is created, a mutating webhook intercepts the pod creation. It injects two things: environment variables for AWS_ROLE_ARN and AWS_WEB_IDENTITY_TOKEN_FILE, and a projected volume containing a JWT token signed by Kubernetes.

When the application uses the AWS SDK, the SDK sees these environment variables, reads the JWT from the file, and calls STS AssumeRoleWithWebIdentity. STS validates the JWT signature against the OIDC provider's public key, checks that the token's subject matches the trust policy condition, and returns temporary credentials.

The beauty is there are no static credentials anywhere. The token is short-lived, automatically rotated, and specific to that pod. CloudTrail can trace every API call back to the specific ServiceAccount."

---

### Q3: How would you design a multi-region EKS setup for disaster recovery?

**Answer:**

"I'd approach this based on the RTO and RPO requirements.

For most cases, I'd recommend Active-Passive with a pilot light in the secondary region. The primary region runs the full cluster. The secondary runs minimal replicas - maybe one pod per deployment, just enough to be ready to scale.

For the database, I'd use RDS with a cross-region read replica. This gives us continuous replication with typically 1-5 seconds lag. The replica is read-only but can be promoted to primary during failover.

Route 53 would handle DNS with a failover routing policy. Health checks monitor the primary region's ALB. If health checks fail for 30 seconds, Route 53 starts returning the secondary region's endpoint.

For failover procedure: Route 53 automatically routes traffic to secondary. Then a DBA promotes the RDS read replica to a standalone primary - this takes about 5-15 minutes. We might also need to scale up the EKS deployments from minimum to full capacity.

RPO would be 1-5 seconds - whatever replication lag was at failure time. RTO would be 10-20 minutes including database promotion and DNS propagation.

For GitOps, I'd use ArgoCD with a centralized repo. Both clusters sync from the same Git repository, ensuring configuration consistency. Application manifests would be identical, but the secondary would have lower replica counts via Kustomize overlays.

One critical thing: we regularly test the failover. At least quarterly, we do a planned failover to secondary, run there for an hour, then fail back. This ensures our runbooks work and the team knows the procedure."

---

### Q4: What's the difference between ClusterIP, NodePort, and LoadBalancer Services?

**Answer:**

"Each Service type builds on the previous one.

ClusterIP is internal-only. Kubernetes assigns a virtual IP from the service CIDR. This IP only exists in iptables rules - it's not on any interface. When traffic hits this IP, iptables DNAT rewrites the destination to one of the pod IPs. It's load-balanced probabilistically. The key point: this IP is only reachable from within the cluster.

NodePort extends ClusterIP. In addition to the ClusterIP, Kubernetes opens a port on every node, typically between 30000-32767. Traffic to any node's IP on that port gets forwarded to the Service. So if I have three nodes at 192.168.1.10-12 and NodePort 30080, I can reach the service at 192.168.1.10:30080, or .11:30080, or .12:30080. Externally accessible, but I need to manage load balancing myself.

LoadBalancer extends NodePort. It provisions an external load balancer - in AWS, this creates an ELB or NLB. The load balancer distributes traffic to the NodePort across all nodes. This gives a stable external endpoint without managing node IPs. The controller handles health checks and removes unhealthy nodes.

There's also ExternalName, which is different. It doesn't create any iptables rules or cluster IP. It just returns a CNAME record. Useful for pointing to external services like an RDS endpoint, so your app can use a consistent internal name."

---

### Q5: How do you troubleshoot high latency between pods?

**Answer:**

"I'd investigate in layers.

First, isolate where the latency is. Use `kubectl exec` to ping directly between pods. If ping shows 50ms latency but I expect 1ms, the issue is at the network layer, not the application.

Second, check if it's same-node or cross-node. If pods on the same node are fast but cross-node is slow, look at the overlay network or VPC routing.

Third, for cross-node issues on EKS with VPC CNI, check ENI attachment. ENI rate limits can cause latency under high throughput. Also check if pods are in different AZs - cross-AZ traffic has 1-2ms additional latency inherently.

Fourth, look at conntrack table. If `nf_conntrack_count` is near `nf_conntrack_max`, connection tracking is thrashing and adding latency. Increase the max.

Fifth, check for CPU throttling. Pods with CPU limits that are too low get throttled by cgroups. The `container_cpu_cfs_throttled_seconds_total` metric shows this. Either remove CPU limits or increase them.

Sixth, network policies. Complex NetworkPolicy rules can add processing overhead. Each packet must be evaluated against all matching rules.

For diagnostics, I'd run `tcpdump` in the pod's network namespace to capture actual packet timing. Also check node-level metrics: network throughput, packet drops, retransmits. These all indicate underlying network problems."

---

### Q6: Explain the difference between Deployment rollout strategies

**Answer:**

"There are two main strategies: RollingUpdate and Recreate, plus blue-green and canary which are patterns you implement on top.

Recreate is simple: kill all old pods, then start new pods. This causes downtime because there's a gap where no pods are running. Use it only when you can't have two versions running simultaneously - like schema changes that are backward incompatible.

RollingUpdate is the default. It gradually replaces old pods with new ones. Two parameters control it: maxSurge and maxUnavailable.

maxSurge controls how many extra pods can exist during update. If I have 10 replicas and maxSurge is 25%, I can have up to 13 pods running at once (10 + 25%).

maxUnavailable controls how many pods can be down. If it's 25%, I must have at least 8 pods running at all times.

With maxSurge:25% and maxUnavailable:25%, the rollout goes: scale up to 13 total, kill 2 old pods (still 11 running), wait for 2 new to be ready, kill 2 more old, and so on until all are replaced.

For blue-green, I'd use two Deployments with different labels. The Service selector switches from blue to green labels. Instant cutover, easy rollback by switching selector back.

For canary, I'd use the Service selector to match both Deployments, but with different replica counts. 9 replicas of stable, 1 replica of canary means 10% of traffic goes to canary. Monitor metrics, if good, gradually increase canary replicas and decrease stable."

---

### Q7: What happens during a node failure in EKS?

**Answer:**

"When a node fails, several things happen in sequence.

First, the kubelet stops sending heartbeats to the API server. By default, the node-controller waits for 40 seconds of missed heartbeats before marking the node as Unknown.

After another 5 minutes (the `pod-eviction-timeout`), the node-controller starts evicting pods from that node. It marks pods for deletion.

For pods managed by Deployments or ReplicaSets, the controller sees the pod count is below desired replicas and immediately schedules new pods on healthy nodes.

StatefulSets are trickier. By default, Kubernetes won't schedule a new pod until the old one is confirmed terminated. This prevents split-brain with stateful apps. With a truly failed node, you might need to force delete the pod: `kubectl delete pod --force --grace-period=0`.

PersistentVolumes attached to pods on the failed node also complicate things. EBS volumes can only attach to one node at a time. The VolumeAttachment must be deleted before the volume can attach elsewhere. This can take 6+ minutes.

Pod Disruption Budgets are honored during eviction. If your PDB says minAvailable:2 and you only have 2 pods left after node failure, Kubernetes won't evict until you scale up.

To speed up recovery, you can reduce tolerations on pods. The default toleration for node.kubernetes.io/unreachable is 300 seconds. Reducing it means pods get evicted faster, but also makes you more sensitive to transient network blips."

---

### Q8: How do you monitor RDS replication lag and what actions do you take if it increases?

**Answer:**

"For monitoring, I use CloudWatch metric `ReplicaLag`. I set up alarms at two thresholds: warning at 60 seconds, critical at 300 seconds. The warning gives us time to investigate before it becomes a customer-impacting issue.

I also monitor `ReadIOPS` on the replica. If the replica's IOPS is maxed out, it's struggling to apply changes fast enough. CPU utilization over 80% on the replica also indicates it's under-provisioned.

When lag increases, I investigate the cause:

First, check for long-running queries on the replica. A query holding locks can block replication apply. I'd look at `pg_stat_activity` or Performance Insights to find blocking queries.

Second, check for large write volume on primary. A batch job that deletes millions of rows in one transaction will cause lag. The replica has to apply it atomically. Solution: break into smaller batches.

Third, check if replica is under-provisioned. If primary is db.r5.4xlarge and replica is db.r5.large, the replica simply can't keep up. Upgrade the replica instance class.

Fourth, check network throughput. Cross-region replication uses significant bandwidth. If you're hitting network limits, consider a larger instance class which has higher network bandwidth.

For immediate mitigation: if reads are hitting stale data and that's critical, I can direct reads back to the primary temporarily. If it's a batch job causing the spike, I can pause it or throttle it."

---

### Q9: What are common causes of pod OOMKilled and how do you investigate?

**Answer:**

"OOMKilled means the pod exceeded its memory limit and the kernel killed it. I investigate in layers.

First, check if the limit was set too low. Compare actual memory usage before the kill (from metrics or `kubectl top pod`) against the limit. If the application genuinely needs more memory, increase the limit.

Second, check for memory leaks. Look at memory over time in Grafana. If it grows continuously until hitting the limit, that's a leak. Profile the application with language-specific tools - heap dumps for Java, memory profilers for Python or Go.

Third, check for specific operations causing spikes. Maybe memory is fine under normal load but spikes during specific operations like large file uploads or report generation. These need code optimization or streaming approaches.

Fourth, understand the difference between memory requests and limits. If a pod with 256Mi limit but no request gets scheduled on a node with pressure, it might get killed even before hitting its limit due to node-level eviction. Always set requests equal to or slightly below limits.

Fifth, check for kernel memory. Some applications use significant kernel memory (network buffers, file handles) which also counts against cgroup limits. High connection counts or many open files can contribute.

For investigation, I enable core dumps in the pod, then when it crashes, analyze the dump. I also add resource monitoring sidecars that log memory stats before crashes occur.

Prevention: implement proper memory limits based on load testing, not guessing. Use Vertical Pod Autoscaler in recommendation mode to see what resources your pods actually need."

---

### Q10: How does the Kubernetes scheduler decide where to place a pod?

**Answer:**

"The scheduler follows a multi-step process.

First, filtering. The scheduler filters out nodes that can't run the pod. This includes:
- Node doesn't have enough resources (CPU, memory)
- Node has taints the pod doesn't tolerate
- Pod has nodeSelector that doesn't match node labels
- Pod has node affinity rules that don't match
- Pod violates pod anti-affinity rules
- PersistentVolume is in a different zone

After filtering, you have a set of feasible nodes.

Second, scoring. Each feasible node gets a score based on priorities:
- Balance resource utilization (prefer nodes with more available resources)
- Spread pods across nodes (for high availability)
- Affinity scoring (prefer nodes that match pod affinity rules)
- Image locality (prefer nodes that already have the container image)

The node with the highest score wins.

Third, binding. The scheduler creates a Binding object that assigns the pod to the selected node. The kubelet on that node sees it and starts the containers.

You can influence scheduling with:
- nodeSelector: simple key-value matching
- Node affinity: expressive rules with operators (In, NotIn, Exists)
- Pod affinity/anti-affinity: schedule relative to other pods
- Taints and tolerations: repel pods unless they tolerate the taint
- Topology spread constraints: spread across zones or nodes

At scale, scheduling performance matters. The scheduler scores nodes in parallel and uses caching to avoid repeated API calls. For very large clusters, pod priority and preemption let high-priority pods evict lower-priority ones."

---

## Quick Reference Summary

**Key Numbers to Remember:**

| Item | Value |
|------|-------|
| Cross-region network latency | 80-150ms |
| RDS replication lag (typical) | 1-5 seconds |
| RDS promotion time | 5-15 minutes |
| Route 53 DNS failover | 60-300 seconds |
| Global Accelerator failover | < 30 seconds |
| Node heartbeat timeout | 40 seconds |
| Pod eviction timeout | 5 minutes |
| IRSA token expiry | 24 hours (configurable) |
| DNS ndots default | 5 |
| conntrack max default | 262144 |

**Common Port Numbers:**

| Service | Port |
|---------|------|
| DNS (CoreDNS) | 53 (UDP/TCP) |
| Kubernetes API | 6443 |
| kubelet | 10250 |
| VXLAN overlay | 4789 |
| etcd | 2379, 2380 |
| Prometheus | 9090 |
| NodePort range | 30000-32767 |
