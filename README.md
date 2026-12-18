# Azure Lab 02: Building a Secure 2-Tier Web Application

![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_Server-E95420?style=flat&logo=ubuntu&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Cloud_Network_Security-2ea44f?style=flat)
![Level](https://img.shields.io/badge/Level-Beginner-blue?style=flat)

This lab shows how to put a **database server out of reach of the internet** in Azure while still letting a **web server** talk to it.

It uses the classic **IaaS (Infrastructure as a Service)** 2-tier design that sits behind a large share of real-world web applications. Each step below explains **what to do** and **why it matters for security**, so anyone can follow along and get the same result.

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Security Design Decisions](#security-design-decisions)
4. [Prerequisites](#prerequisites)
5. [Lab Variables](#lab-variables)
6. [Step-by-Step Build](#step-by-step-build)
   - [Phase 1: Network Foundation](#phase-1-network-foundation)
   - [Phase 2: Web Server (Front End)](#phase-2-web-server-front-end)
   - [Phase 3: Database Server (Back End)](#phase-3-database-server-back-end)
   - [Phase 4: Validate Connectivity (The Jump)](#phase-4-validate-connectivity-the-jump)
   - [Phase 5: Configure the Firewall (NSG)](#phase-5-configure-the-firewall-nsg)
   - [Phase 6: Clean Up](#phase-6-clean-up)
7. [Troubleshooting](#troubleshooting)
8. [Security Review: Gaps and Hardening](#security-review-gaps-and-hardening)
9. [Cost](#cost)
10. [Screenshots](#screenshots)
11. [Key Takeaways](#key-takeaways)
12. [Author](#author)

---

## Overview

| | |
|---|---|
| **Goal** | Public web tier + private database tier, isolated with network segmentation and firewall rules |
| **Platform** | Microsoft Azure (Portal) |
| **Estimated time** | 60 minutes |
| **Difficulty** | Beginner |
| **Main services** | Virtual Network, Subnets, Virtual Machines, Network Security Groups, Public IP |

**What you will build:**

- A **VNet (Virtual Network)** split into a **public subnet** and a **private subnet**
- A **web server** VM (Virtual Machine) that the internet can reach
- A **database server** VM with **no public IP (Internet Protocol) address**
- An **NSG (Network Security Group)** rule that allows the database to accept traffic from the web subnet

---

## Architecture

### Diagram 1: Network Layout

```mermaid
flowchart TB
    Internet(("Internet"))
    Admin["Admin PC<br/>(PowerShell + SSH key)"]

    subgraph RG["Resource Group: rg-lab02-jassiel  |  Region: East US"]
        subgraph VNET["vnet-lab02  |  10.0.0.0/16"]
            direction TB
            subgraph WEB["snet-web  |  10.0.1.0/24  |  PUBLIC"]
                VMWEB["vm-web-01<br/>Ubuntu  |  Standard_D4s_v4<br/>Public IP: Yes<br/>NSG: HTTP 80, SSH 22"]
            end
            subgraph DB["snet-db  |  10.0.2.0/24  |  PRIVATE"]
                VMDB["vm-db-01<br/>Ubuntu  |  Standard_D4s_v4<br/>Public IP: None<br/>Private IP: 10.0.2.4"]
            end
        end
    end

    Internet -- "HTTP 80" --> VMWEB
    Admin -- "SSH 22" --> VMWEB
    VMWEB -- "Allow-Web-Subnet<br/>(NSG priority 100)" --> VMDB
    Internet -. "BLOCKED: no public IP" .-> VMDB
```

### Diagram 2: How the Admin Reaches the Private Server

```mermaid
sequenceDiagram
    participant PC as Admin PC
    participant WEB as vm-web-01 (public)
    participant DB as vm-db-01 (10.0.2.4, private)

    PC->>WEB: ssh -i key-lab02.pem azureuser@[public-ip-of-web]
    WEB-->>PC: Shell session opens
    Note over PC,WEB: Every command below runs ON the web server
    PC->>WEB: ping 10.0.2.4
    WEB->>DB: ICMP echo request (stays inside the VNet)
    DB-->>WEB: ICMP echo reply
    PC--xDB: Direct connection from home fails (no public IP)
```

### Diagram 3: How the DB Server's NSG Decides

```mermaid
flowchart TD
    A["Traffic headed to vm-db-01"] --> B{"Coming from<br/>the internet?"}
    B -- Yes --> X["Never arrives<br/>(vm-db-01 has no public IP)"]
    B -- "No, from inside the VNet" --> C{"Source inside<br/>10.0.1.0/24?"}
    C -- Yes --> D["Priority 100: Allow-Web-Subnet<br/>ALLOW"]
    C -- No --> E["Priority 65000: AllowVnetInBound (Azure default)<br/>ALLOW  -- this is a gap"]
    E -.-> F["Hardening fix: add Deny-Other-VNet<br/>at priority 200 (see Security Review)"]
```

> **How to read Diagram 3:** NSG rules are checked from the **lowest priority number to the highest**. The **first rule that matches wins**, and no later rules are checked.

---

## Security Design Decisions

| Decision | Security principle | Why it matters |
|---|---|---|
| Database VM has **no public IP** | Attack surface reduction | Nobody on the internet can open a connection to the database. This is the strongest protection in the whole lab. |
| Separate **public** and **private** subnets | Network segmentation | Web and data tiers live in different network zones, so each zone can have its own rules. |
| **NSG** on the database VM | Least privilege | The firewall states exactly which network is meant to reach the database. |
| **SSH key pair** instead of a password | Strong authentication | Keys can't be guessed or brute-forced the way passwords can. |
| Admin access goes **through the web server** | Controlled entry point | The private server is reachable only from inside the VNet, through one known path. |
| Everything in **one resource group** | Lifecycle management | The entire lab can be removed in one action, so no forgotten resources are left exposed. |

---

## Prerequisites

- An active **Azure subscription**
- A terminal: **PowerShell** on Windows, or **Terminal** on Mac/Linux
- Basic familiarity with the **Azure Portal** (portal.azure.com)

---

## Lab Variables

> If you are replicating this lab, replace `jassiel` with your own name. Keep everything else the same.

| Item | Value |
|---|---|
| Resource Group | `rg-lab02-jassiel` |
| Region | `East US` |
| VNet | `vnet-lab02` |
| VNet address space | `10.0.0.0/16` |
| Subnet 1 (Public) | `snet-web` : `10.0.1.0/24` |
| Subnet 2 (Private) | `snet-db` : `10.0.2.0/24` |
| Web VM | `vm-web-01` |
| Database VM | `vm-db-01` |
| VM size (both) | `Standard_D4s_v4` (4 vCPUs, 16 GiB memory) |
| Image | `Ubuntu Server 20.04 LTS` (use 22.04 LTS if 20.04 is not listed) |
| SSH key pair | `key-lab02` |
| Admin username | `azureuser` |

---

## Step-by-Step Build

### Phase 1: Network Foundation

**Purpose:** Create the private network and divide it into a public zone and a private zone.

1. In the Azure Portal search bar, type **Virtual networks** and click **+ Create**.
2. **Basics** tab:

   | Setting | Value |
   |---|---|
   | Resource group | **Create new** : `rg-lab02-jassiel` |
   | Name | `vnet-lab02` |
   | Region | `East US` |

3. **IP addresses** tab:
   - Address space: `10.0.0.0/16`
   - **Delete** the auto-created `default` subnet (trash can icon).
   - Click **+ Add a subnet**: Name `snet-web`, range `10.0.1.0/24`.
   - Click **+ Add a subnet**: Name `snet-db`, range `10.0.2.0/24`.
4. Click **Review + create**, then **Create**.

> **Why /16 and /24?** In **CIDR (Classless Inter-Domain Routing)** notation, `/16` is the whole network (about 65,000 addresses) and each `/24` is a slice of 256 addresses. Separate slices let you apply separate security rules.

---

### Phase 2: Web Server (Front End)

**Purpose:** Deploy the internet-facing server in the public subnet.

1. Search **Virtual machines** and click **+ Create** then **Azure virtual machine**.
2. **Basics** tab:

   | Setting | Value |
   |---|---|
   | Resource group | `rg-lab02-jassiel` |
   | Virtual machine name | `vm-web-01` |
   | Region | `East US` |
   | Image | `Ubuntu Server 20.04 LTS` |
   | Size | `Standard_D4s_v4` |
   | Authentication type | **SSH public key** |
   | Username | `azureuser` |
   | SSH public key source | **Generate new key pair** |
   | Key pair name | `key-lab02` |
   | Public inbound ports | **Allow selected ports**: `HTTP (80)`, `SSH (22)` |

3. **Networking** tab:

   | Setting | Value |
   |---|---|
   | Virtual network | `vnet-lab02` |
   | Subnet | `snet-web` |
   | Public IP | **Create new** (Standard) |

4. Click **Review + create**, then **Create**.
5. When prompted, click **Download private key and create resource**. This saves `key-lab02.pem` to your Downloads folder.

> **Important:** Azure shows this download **only once**. Store the `.pem` file safely and **never upload it to GitHub**.

---

### Phase 3: Database Server (Back End)

**Purpose:** Deploy the protected server in the private subnet, with no way in from the internet.

1. Create another **Virtual machine**.
2. **Basics** tab:

   | Setting | Value |
   |---|---|
   | Resource group | `rg-lab02-jassiel` |
   | Virtual machine name | `vm-db-01` |
   | Region | `East US` |
   | Image | Same image as the web server |
   | Size | `Standard_D4s_v4` |
   | SSH public key source | **Use existing key stored in Azure** : `key-lab02` |
   | Public inbound ports | **Allow selected ports**: `SSH (22)` |

3. **Networking** tab (**critical step**):

   | Setting | Value |
   |---|---|
   | Virtual network | `vnet-lab02` |
   | Subnet | **`snet-db`** (change it from the default) |
   | Public IP | **None** |

4. Click **Review + create**, then **Create**.

> **Why this step matters most:** Setting **Public IP = None** is what makes this server private. Without a public IP, the internet has no address to reach it.

---

### Phase 4: Validate Connectivity (The Jump)

**Purpose:** Prove the two servers can talk inside the VNet, even though the database can't be reached from outside.

**4.1 Get the database server's private IP**

- Open `vm-db-01` and go to **Overview**, then find **Private IP address**.
- It should be `10.0.2.4`. Azure reserves the first four addresses (`.0` through `.3`) in every subnet, so the first VM gets `.4`.

**4.2 Go to your key file**

```powershell
cd Downloads
```

> Moves the terminal into the folder where `key-lab02.pem` was saved.

**4.3 SSH into the web server**

Copy the **Public IP address** from the `vm-web-01` **Overview** page, then run:

```powershell
ssh -i key-lab02.pem azureuser@[public-ip-of-web]
```

> - `ssh` opens a remote command line on another machine.
> - `-i key-lab02.pem` chooses the private key to sign in with.
> - `azureuser@[public-ip-of-web]` is the username and the web server's public IP.
>
> If asked `Are you sure you want to continue connecting?`, type `yes`.

**Expected result:** the prompt changes to `azureuser@vm-web-01:~$`.

> **On Windows and getting `UNPROTECTED PRIVATE KEY FILE`?** See [Troubleshooting](#troubleshooting).

**4.4 Ping the database server from the web server**

```bash
ping 10.0.2.4
```

> Sends small ICMP (Internet Control Message Protocol) test messages to the database server and shows each reply.

**Expected result:** lines like `64 bytes from 10.0.2.4: icmp_seq=1 ttl=64 time=1.02 ms`.

Press `Ctrl + C` to stop the ping.

---

### Phase 5: Configure the Firewall (NSG)

**Purpose:** Add a firewall rule that names the web subnet as the source allowed to reach the database.

1. Open `vm-db-01` and go to **Networking**.
2. Click the attached NSG (named like `vm-db-01-nsg`).
3. Go to **Inbound security rules** and click **+ Add**.
4. Enter these settings:

   | Setting | Value |
   |---|---|
   | Source | IP Addresses |
   | Source IP addresses/CIDR ranges | `10.0.1.0/24` (the web subnet) |
   | Source port ranges | `*` |
   | Destination | Any |
   | Service | Custom |
   | Destination port ranges | `*` (use `3306` for MySQL or `5432` for PostgreSQL in production) |
   | Protocol | **Any** (choosing TCP only would block ping) |
   | Action | Allow |
   | Priority | `100` |
   | Name | `Allow-Web-Subnet` |

5. Click **Add**.
6. **Verify:** SSH into the web server again and rerun `ping 10.0.2.4`. Replies should continue.

> **Note:** Internet traffic to `vm-db-01` is already blocked because the VM has no public IP. This rule explicitly documents and allows the intended internal traffic. See the [Security Review](#security-review-gaps-and-hardening) for how to make it the **only** allowed internal traffic.

---

### Phase 6: Clean Up

**Purpose:** Stop all charges and leave no unused, exposed resources behind.

1. In your terminal, type `exit` to leave the web server.
2. In the portal, go to **Resource groups** and open `rg-lab02-jassiel`.
3. Click **Delete resource group**, type `rg-lab02-jassiel` to confirm, then click **Delete**.

> This deletes the VMs, disks, public IP, NSGs, and VNet in a single action.

---

## Troubleshooting

### SSH error on Windows: `UNPROTECTED PRIVATE KEY FILE`

**Symptom:**

```
WARNING: UNPROTECTED PRIVATE KEY FILE!
Permissions for 'key-lab02.pem' are too open.
```

**Cause:** OpenSSH refuses to use a private key that other accounts on the computer can read. The file picked up broad permissions from its parent folder.

**Why `chmod 600` doesn't work:** `chmod` is a Linux/Mac command. PowerShell does not have it. On Windows, `icacls` does the same job.

**Fix (run in PowerShell, in the folder with the key):**

| Step | Command | What it does |
|---|---|---|
| 1 | `icacls key-lab02.pem /inheritance:r` | Removes permissions inherited from the parent folder (the "00" in `chmod 600`) |
| 2 | `icacls key-lab02.pem /grant:r "${env:USERNAME}:(R,W)"` | Gives only your account read + write access (the "6" in `chmod 600`) |
| 3 | `icacls key-lab02.pem` | Shows who has access now. Only your user (plus SYSTEM and Administrators) should be listed |
| 4 | `icacls key-lab02.pem /remove "BUILTIN\Users" "Authenticated Users"` | **Only if step 3 still lists them:** removes those broad groups |
| 5 | `ssh -i key-lab02.pem azureuser@[public-ip-of-web]` | Connect again |

### Other common issues

| Issue | Likely cause | Fix |
|---|---|---|
| Ping to `10.0.2.4` fails | `vm-db-01` is in the wrong subnet or VNet | Confirm `vm-db-01` is in `snet-db` and both VMs are in `vnet-lab02` |
| Ping stops working after Phase 5 | NSG rule protocol set to TCP | Edit `Allow-Web-Subnet` and set Protocol to **Any** |
| Can't SSH directly to `vm-db-01` | Expected: it has no public IP | SSH to `vm-web-01` first. Don't copy your `.pem` key onto the web server; use Azure Bastion instead (see hardening) |
| SSH to the web server times out | Wrong IP, or port 22 not allowed | Use the **web** VM's public IP and confirm the SSH (22) inbound rule exists |
| Deployment fails with a quota error | Two D4s_v4 VMs need 8 vCPUs, which can exceed the subscription's regional limit | Use `Standard_D2s_v4` for `vm-db-01`, or request a quota increase |
| Ubuntu 20.04 not listed | 20.04 is end-of-life | Use `Ubuntu Server 22.04 LTS`; the steps are identical |

---

## Security Review: Gaps and Hardening

A lab build is not finished until it has been reviewed the way an attacker would look at it. These are the gaps in the build above and how to close them.

| # | Gap | Risk | Hardening fix |
|---|---|---|---|
| 1 | Azure's default rule **`AllowVnetInBound`** (priority 65000) lets **every** subnet in the VNet reach `vm-db-01`, so the Phase 5 rule doesn't restrict anything on its own | A compromised VM in any other subnet could reach the database | Add a **Deny** rule: Source = Service Tag `VirtualNetwork`, Destination = Any, Ports = `*`, Protocol = Any, Priority = `200`, Name = `Deny-Other-VNet`. The web subnet still matches rule 100 first. |
| 2 | Web server **SSH (22)** is open to **any** source on the internet | Constant brute-force and scanning attempts | Change the SSH rule's source to **My IP address** only |
| 3 | Reaching `vm-db-01` over SSH would require copying the private key onto the web server | If the web server is compromised, the key is stolen too | Use **Azure Bastion** for browser-based SSH to private VMs with no keys on servers |
| 4 | Web traffic uses **HTTP**, not HTTPS | Traffic can be read or altered in transit | Add a TLS certificate and serve the site over **HTTPS (443)** |
| 5 | **Ubuntu 20.04** has reached end of standard support | Unpatched vulnerabilities | Use **22.04/24.04 LTS** and keep packages updated (`sudo apt update && sudo apt upgrade`) |
| 6 | NSG allows **all ports** from the web subnet | More access than a database needs | Limit the rule to the database port only, e.g. `3306` (MySQL) or `5432` (PostgreSQL) |

---

## Cost

| Resource | Approximate cost |
|---|---|
| `Standard_D4s_v4` VM | about **$140/month** each (about $0.19/hour) |
| Two VMs running together | about **$0.38/hour** |
| One full 60-minute run, deleted right after | **under $1** |

> **Tip:** The cheapest lab is a deleted lab. Always finish with [Phase 6](#phase-6-clean-up).

---

## Screenshots

> Upload screenshots to a `screenshots/` folder in this repository using the file names below. **Blur or crop out public IP addresses** before uploading.

| Step | Screenshot |
|---|---|
| VNet with both subnets | ![VNet subnets](screenshots/01-vnet-subnets.png) |
| `vm-db-01` with no public IP | ![DB VM no public IP](screenshots/02-db-no-public-ip.png) |
| Windows key permission fix | ![icacls fix](screenshots/03-icacls-fix.png) |
| Successful ping from web to DB | ![Ping test](screenshots/04-ping-test.png) |
| NSG inbound rules | ![NSG rules](screenshots/05-nsg-rules.png) |

---

## Key Takeaways

- **No public IP is the strongest control.** Traffic can't reach a server that has no address on the internet.
- **NSG rules run in priority order.** Lower numbers are checked first, and the first match wins.
- **Always check the default rules.** `AllowVnetInBound` quietly allows all VNet traffic. Adding an Allow rule doesn't restrict anything until there is also a Deny rule.
- **Protocol choices have side effects.** A TCP-only rule blocks ICMP, which means ping stops working.
- **Key hygiene is part of security.** Lock down `.pem` permissions, never commit keys, and don't copy them onto servers.
- **Clean up is a security task too.** Forgotten resources cost money and expand the attack surface.

---

## Repository Structure

```
.
|-- README.md          # This documentation
|-- .gitignore         # Blocks private keys (*.pem) from being committed
`-- screenshots/       # Evidence of each phase
```

---

## Author

**Jassiel Alvarez**
CompTIA CySA+  |  Security+  |  Network+

[LinkedIn](https://www.linkedin.com/in/jassielalvarez/)  |  [GitHub](https://github.com/JassielAlvarezLabs)
