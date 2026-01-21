*This project has been created as part of the 42 curriculum by oafidi.*

# NetPractice

## Description

NetPractice is a networking training project from the 42 curriculum.  
The goal of this project is to understand and apply fundamental networking concepts by configuring small virtual networks so that they function correctly.

Through an interactive web-based interface, the project presents multiple levels where each level represents a network topology containing devices such as **hosts, routers, and switches**.  
The objective is to correctly configure IP addresses, subnet masks, and routing so that all devices can communicate as expected.

This project focuses on **logical reasoning and networking knowledge**, rather than programming.

## Instructions

### Prerequisites
- A modern web browser (Chrome, Firefox, etc.)
- Basic understanding of networking concepts (TCP/IP, subnetting, routing)

### Running the Training Interface

1. Download the file attached on the NetPractice project page on the 42 intranet.
2. Extract the files into any directory of your choice.
3. Open the file `index.html` in your web browser.

Once opened, the interface will allow you to:
- Enter your **42 login** to practice using your personal configuration.
- Use the **Evaluation** tab to generate a random configuration similar to exam conditions.

### Completing Levels

- Each level represents a network that must be fixed by assigning correct values (IP address, subnet mask, gateway, etc.).
- When a level is successfully completed, you can **export the configuration**.
- Exported configurations are saved as files.

### Submission Requirements

- You must export **10 configuration files**, one for each level.
- These **10 exported files must be placed at the root of your Git repository**.
- Only the exported configuration files and the `README.md` are required for submission.

## Networking Concepts Studied

This project covers the following networking fundamentals:

- TCP/IP addressing
- IPv4 addresses
- Subnet masks
- Network and broadcast addresses
- Default gateway
- Routing basics
- Routers and switches
- OSI model layers
- Communication between hosts across different networks

## What I Learned

Through the NetPractice project, I developed a strong understanding of how networks operate at both logical and physical levels.

### Networking Protocols
- **ARP (Address Resolution Protocol)**: how IP addresses are mapped to MAC addresses within a local network.
- **ICMP (Internet Control Message Protocol)**: how devices exchange diagnostic and error messages (e.g., ping, traceroute).
- **DHCP (Dynamic Host Configuration Protocol)**: how devices automatically receive IP addresses, subnet masks, and default gateways.

### Network Technologies
- **Ethernet**: wired network communication, MAC addressing, and frame transmission.
- **Bluetooth (overview)**: basic principles of short-range wireless communication and how it differs from Ethernet.

### Network Devices
- **Router**: connects multiple networks and routes packets between them.
- **Switch**: forwards frames inside a local network using MAC address tables.
- **Hub**: broadcasts data to all connected devices (legacy technology).
- **Optical Fiber**: high-speed data transmission using light signals.

### OSI Model (Brief Overview)
- **Layer 1 – Physical**: cables, optical fiber, electrical and light signals.
- **Layer 2 – Data Link**: Ethernet, MAC addresses, switches.
- **Layer 3 – Network**: IP addressing, routing, routers.
- **Layer 4 – Transport**: TCP and UDP basics.
- **Layers 5–7**: session management, data representation, and application-level communication.

This project helped bridge the gap between networking theory and practical problem-solving.

## Resources

### Networking Reference
- https://www.geeksforgeeks.org/computer-network-tutorials/

### AI Usage

AI tools were used strictly as **learning and assistance resources**, not to directly solve the exercises.  
They were mainly used for:
- Clarifying networking concepts (TCP/IP, subnetting, routing)
- Understanding how routers, switches, and protocols operate
- Improving documentation quality and structure (README formatting and clarity)

All network configurations were analyzed and completed manually by the student.

## Notes

- NetPractice does not require programming.
- Precision is critical: a single incorrect IP address or subnet mask can break the entire network.
- This project provides a solid foundation for future system, network, and DevOps studies.

---
