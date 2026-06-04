*This project has been created as part of the 42 curriculum by ldzuba.*

# NetPractice

## Description

NetPractice is a practical networking exercise from the 42 curriculum. The goal is to configure 10 small-scale simulated networks by solving IP addressing problems — setting correct IP addresses, subnet masks, and default gateways so that all devices in a given topology can communicate with each other.

Each level presents a broken network diagram. By filling in the editable fields (IP addresses, masks, routes), you must make the network functional according to the stated objectives. The networks are entirely simulated and run locally in your web browser — no real network infrastructure is involved.

This project builds a concrete understanding of how data travels through a network: how hosts are addressed, how routers forward packets, and how routing tables are consulted to reach destinations outside a local subnet.

---

## Instructions

### Running the training interface

1. Download the NetPractice archive from the project page on the 42 intranet.
2. Extract it into a folder of your choice.
3. Open a terminal in that folder and run:

```bash
bash run.sh
```

This will start a local web server and open the NetPractice interface in your default browser.

> **If `run.sh` doesn't work**, you can start the server manually:
> ```bash
> python3 -m http.server 49242
> ```
> Then navigate to `http://localhost:49242` in your browser.

### Using the interface

- On the welcome page, enter your **42 intranet login** (e.g. `ldzuba`) in the field provided, then click **Start**.
- Use the **Training** tab to work through levels tied to your personal configuration.
- Use the **Evaluation** tab to generate a random configuration (also valid for peer-evaluation).

### Solving a level

- Each level shows a network diagram with editable (white) and fixed (shaded) fields.
- Read the **Goal** at the top: it tells you which hosts must be able to communicate.
- Adjust IP addresses, subnet masks, and routes in the editable fields.
- Click **[Check again]** to verify your configuration.
- Read the **logs at the bottom** of the page — they tell you exactly where packets are failing (missing gateway, wrong subnet, unreachable route, etc.).
- Once the level is solved, click **[Next level]**.

### Exporting your configurations

Before moving to the next level, click **[Get my config]** to download your configuration file for that level. **Do not skip this step** — you need one exported file per level to submit.

### Submission

Place all **10 exported configuration files** (one per level, named as downloaded) at the **root of your Git repository**, alongside this README. Push your repository as usual.

> **Important:** make sure you entered your login in the interface before exporting — Moulinette uses it to identify your personal configuration.

During the defense, you will be asked to solve **3 random levels** under a time limit, without any external tools (a simple calculator like `bc` is tolerated).

---

## Concepts Studied

Working through NetPractice requires understanding the following networking concepts:

- **TCP/IP addressing** — how IPv4 addresses are structured and assigned to network interfaces
- **Subnet masks** — how masks define the boundary between the network portion and the host portion of an address (e.g. `/24` = `255.255.255.0`)
- **Subnetting** — how to divide an address space into subnets and determine valid host ranges, network addresses, and broadcast addresses
- **Default gateways** — how a host routes packets destined for addresses outside its local subnet to a router interface
- **Routing tables** — how routers and hosts use destination/next-hop pairs to forward packets; the role of the default route (`0.0.0.0/0`)
- **Routers** — layer 3 devices that forward packets between different networks based on routing tables
- **Switches** — layer 2 devices that connect hosts within the same network segment without routing
- **OSI model** — the layered model (Physical, Data Link, Network, Transport, Session, Presentation, Application) that contextualises where IP addressing (layer 3) and MAC addressing (layer 2) operate

---

## Resources

### Networking references
- [Binary calculator](https://www.calculator.net/binary-calculator.html)
- [RFC 791 — Internet Protocol (IPv4)](https://datatracker.ietf.org/doc/html/rfc791)
- [Subnet Calculator — subnet-calculator.com](https://www.subnet-calculator.com/)

### AI usage


- **README generation** — drafting the structure and content of this file based on the project subject, then reviewing it for completeness against the requirements.
