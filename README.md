# TryHackMe: OSI Model — 2025 Newcomer Cheat Sheet (EchoLynx)

A fast, practical companion for the **OSI Model** room (Pre‑Security → Network Fundamentals). Exact Q&A, step‑by‑step flow, lab flag, and beginner‑friendly terms — updated for **2025**.

---

## TL;DR — What you’ll do
- **Task 1:** Meet the **OSI model** (7 layers) and the idea of **encapsulation**.
- **Tasks 2–8:** Walk layers **1 → 7** (Physical → Application) with quick checks.
- **Task 9:** Play the **OSI dungeon** memory game → capture the flag.
- **Task 10:** Continue to **Packets & Frames**.

---

## Room Q&A (exact answers)
### Task 1 — What is the OSI Model?
- **What does “OSI” stand for?** → **Open Systems Interconnection**
- **How many layers?** → **7**
- **Key term for adding information to data?** → **encapsulation**

### Task 2 — Layer 1 (Physical)
- **Layer name?** → **Physical**
- **Numbering system of 0s and 1s?** → **Binary**
- **Cables used to connect devices?** → **Ethernet Cables**

### Task 3 — Layer 2 (Data Link)
- **Layer name?** → **Data Link**
- **Hardware all networked devices have?** → **Network Interface Card**

### Task 4 — Layer 3 (Network)
- **Layer name?** → **Network**
- **Will packets take the most optimal route?** → **Y**
- **What does “OSPF” stand for?** → **Open Shortest Path First**
- **What does “RIP” stand for?** → **Routing Information Protocol**
- **What type of addresses are dealt with at this layer?** → **IP Addresses**

### Task 5 — Layer 4 (Transport)
- **Layer name?** → **Transport**
- **TCP stands for?** → **Transmission Control Protocol**
- **UDP stands for?** → **User Datagram Protocol**
- **Which guarantees accuracy?** → **TCP**
- **Which doesn’t care if data is received?** → **UDP**
- **What would email use?** → **TCP**
- **What would a file download use?** → **TCP**
- **What would video streaming use?** → **UDP**

### Task 6 — Layer 5 (Session)
- **Layer name?** → **Session**
- **Technical term when a connection is successfully established?** → **Session**

### Task 7 — Layer 6 (Presentation)
- **Layer name?** → **Presentation**
- **Main purpose?** → **Translator**

### Task 8 — Layer 7 (Application)
- **Layer name?** → **Application**
- **Technical term for the software users interact with?** → **Graphical User Interface**

### Task 9 — Practical (OSI Game)
- **Flag:** → **THM{OSI_DUNGEON_ESCAPED}**

### Task 10 — Continue Your Learning
- **Join “Packets & Frames”** → **No answer needed**

---

## Step‑by‑step walkthrough
### Task 1 — Model & encapsulation
- **OSI (Open Systems Interconnection):** a conceptual 7‑layer model for how data moves from one device to another.
- **Encapsulation:** as data goes **down** the stack (App → Physical), each layer **adds** headers/trailers; as it goes **up**, each layer **removes** its part.

### Task 2 — Layer 1: Physical
- **Bits on media** (0/1) over cables or radio. Examples: **Ethernet cables**, fiber, Wi‑Fi radio.
- Concerned with **voltages**, **timing**, **pinouts**, **bit rate**.

### Task 3 — Layer 2: Data Link
- **Frames** and **MAC** addressing on the local network.
- **NIC (Network Interface Card)** provides a unique **MAC address** (can be spoofed).
- **Switches** forward frames to the correct port using **MAC tables**.

### Task 4 — Layer 3: Network
- **Packets**, **IP addressing**, and **routing** between networks.
- Routing protocols (know names only here): **OSPF**, **RIP** decide optimal paths.
- **Routers** are Layer‑3 devices.

### Task 5 — Layer 4: Transport
- **TCP:** reliable, ordered, connection‑oriented; error checking and reassembly → **accuracy** first.
- **UDP:** connectionless, best‑effort; **speed** and low overhead; loss tolerated (good for realtime).
- Examples: **Email / file downloads → TCP**; **live video / calls → UDP**.

### Task 6 — Layer 5: Session
- **Starts, maintains, and ends sessions** between hosts. Can set **checkpoints** for efficient resumes.

### Task 7 — Layer 6: Presentation
- **Translation** between formats so different apps still understand each other; may include **encryption** (e.g., HTTPS/TLS).

### Task 8 — Layer 7: Application
- **User‑facing protocols** and software behaviors (e.g., **HTTP, DNS, SMTP, IMAP**); interfaces via a **GUI**.

### Task 9 — OSI Game
- Memorize order: **Physical → Data Link → Network → Transport → Session → Presentation → Application**.
- Escape the dungeon, record the flag **THM{OSI_DUNGEON_ESCAPED}**.

### Task 10 — Next steps
- Open **Packets & Frames** next (pairs perfectly with the OSI model).

---

## Acronyms & terms — plain English (2025)
- **OSI:** Open Systems Interconnection (7‑layer model)
- **Encapsulation:** Layer‑by‑layer wrapping/unwrapping of data
- **NIC:** Network Interface Card (provides a MAC address)
- **MAC address:** Hardware identifier used on the local network (Layer 2)
- **IP address:** Logical address for internetwork routing (Layer 3)
- **TCP / UDP:** Transport protocols (reliable vs. fast, respectively)
- **OSPF / RIP:** Routing protocols used by routers
- **GUI:** Graphical User Interface (what users interact with at Layer 7)

---

## 2025 notes & good practice
- Think **PDU names** by layer: **Bits (L1) → Frames (L2) → Packets (L3) → Segments/Datagrams (L4)**.
- Real networks mix models: OSI is conceptual; the **TCP/IP model** is the pragmatic stack you’ll also see.
- **Encryption placement** varies by model explanation; for beginners, remember “Presentation translates & may encrypt,” while modern stacks often handle crypto near the app/transport.

---

## Quick reference (layer map)
- **L1 Physical:** cabling, radio, PHY, repeaters
- **L2 Data Link:** Ethernet, Wi‑Fi (802.11), ARP, switches, MAC
- **L3 Network:** IPv4/IPv6, ICMP, routers, OSPF/RIP
- **L4 Transport:** TCP, UDP, ports
- **L5 Session:** sessions, checkpoints
- **L6 Presentation:** translation, (TLS/SSL conceptually)
- **L7 Application:** HTTP(S), DNS, SMTP/IMAP/POP3, FTP, SSH, DHCP (app‑layer behavior)
