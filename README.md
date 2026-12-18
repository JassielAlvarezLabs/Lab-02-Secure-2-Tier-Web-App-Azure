# Lab 02: Building a Secure 2-Tier Web Application (Azure)

## What This Lab Was About

- Built a classic **IaaS (Infrastructure as a Service)** architecture in Microsoft Azure.
- Created a **Virtual Network (VNet)** with two subnets:
  - A **public** subnet for a **Web Server**
  - A **private** subnet for a **Database Server**
- Deployed the Database Server with **no public IP**, so it can't be reached from the internet.
- Connected to the Web Server over **SSH (Secure Shell)** and "jumped" from it to test the Database Server.
- Configured **Network Security Group (NSG)** rules so the Database Server accepts traffic from the Web Subnet and blocks traffic from the internet.

---
## Video Walkthrough

[![Watch on Loom](https://img.shields.io/badge/Watch_the_walkthrough-Loom-625DF5?style=for-the-badge&logo=loom&logoColor=white)]([https://www.loom.com/share/d896c5b271354b079b0055cea890e787](https://www.loom.com/share/d96ea6622fed41c78dae7a37a866031c)) <-- Click Here!

## Architecture Diagram

![Architecture Diagram](architecture-diagramv2.png)

---

## Lab Variables

| Item | Value |
|---|---|
| Resource Group | `rg-lab02-jassiel` |
| Region | East US |
| VNet | `vnet-lab02` (`10.0.0.0/16`) |
| Subnet 1 (Public) | `snet-web` (`10.0.1.0/24`) |
| Subnet 2 (Private) | `snet-db` (`10.0.2.0/24`) |
| Web VM | `vm-web-01` |
| Database VM | `vm-db-01` |
| VM Size | `Standard_D4s_v4` |
| Image | Ubuntu Server 20.04 LTS |
| Key Pair | `key-lab02` |

---

## Steps

### Phase 1: The Network Foundation

1. Searched **Virtual Networks** and clicked **Create**.
2. Basics: Resource Group `rg-lab02-jassiel`, Name `vnet-lab02`, Region East US.
3. IP Addresses: Space `10.0.0.0/16`, Subnet `snet-web` (`10.0.1.0/24`), Subnet `snet-db` (`10.0.2.0/24`).
4. Clicked **Review + create** and then **Create**.

### Phase 2: Deploying the Web Server (Front End)

1. Created a Virtual Machine named `vm-web-01` in `rg-lab02-jassiel`, East US.
2. Image Ubuntu Server 20.04 LTS, Size `Standard_D4s_v4`, Key pair `key-lab02`.
3. Public inbound ports: **HTTP (80)** and **SSH (22)**.
4. Networking: Subnet `snet-web`, Public IP **Create New (Standard)**.
5. Created the VM and downloaded the private key (`.pem`).

### Phase 3: Deploying the Database Server (Back End)

1. Created a Virtual Machine named `vm-db-01` in `rg-lab02-jassiel`, East US.
2. Image Ubuntu Server 20.04 LTS, Size `Standard_D4s_v4`, existing key `key-lab02`.
3. Public inbound ports: **SSH (22)**.
4. Networking: VNet `vnet-lab02`, Subnet **`snet-db`**, Public IP **None**.
5. Created the VM.

### Phase 4: Validating Connectivity (The "Jump")

1. Got the Database Server's private IP: `10.0.2.4`.
2. SSH'd into the Web Server using its public IP:

   ```powershell
   ssh -i key-lab02.pem azureuser@[public-ip-of-web]
   ```

3. From inside the Web Server, pinged the Database Server:

   ```bash
   ping 10.0.2.4
   ```

4. Received replies, which showed the two servers are connected inside the VNet.

### Phase 5: Configuring the Firewall (NSG)

Added two inbound security rules to `vm-db-01`'s NSG, then deleted the `SSH` rule (priority `300`) that Azure created with the VM. Rule `100` already lets the Web Subnet reach the Database Server, so the extra SSH rule was not needed.

**Rule 1: Allow-Web-Subnet**

| Setting | Value |
|---|---|
| Source | IP Addresses |
| Source IP addresses/CIDR ranges | `10.0.1.0/24` (Web Subnet) |
| Source port ranges | `*` |
| Destination | Any |
| Service | Custom |
| Destination port ranges | `*` |
| Action | Allow |
| Priority | `100` |
| Name | `Allow-Web-Subnet` |

**Rule 2: Deny-Internet**

| Setting | Value |
|---|---|
| Source | Service Tag: `Internet` |
| Source port ranges | `*` |
| Destination | Any |
| Destination port ranges | `*` |
| Protocol | Any |
| Action | Deny |
| Priority | `110` |
| Name | `Deny-Internet` |

**How the rules work together:**

- Azure checks rules from the lowest priority number to the highest, and the first match wins.
- Traffic from the Web Subnet matches rule `100` and is allowed.
- Traffic from the internet matches rule `110` and is blocked.
- Internet traffic already can't reach the VM because it has no public IP. `Deny-Internet` adds a second layer of protection in case a public IP is ever added by mistake.

**Final inbound access to `vm-db-01`:** Web Subnet only, on all ports. The internet is blocked.

### Clean Up

- Stopped both VMs in the portal until they showed **Stopped (deallocated)**, which stops the compute charges.
- When the lab is finished, delete the resource group `rg-lab02-jassiel` to remove everything.

---

## Troubleshooting

**Windows SSH key permission error**

The first SSH attempt failed because the `.pem` key file's permissions were too open. `chmod 600` doesn't work in PowerShell, so I used `icacls` instead:

```powershell
icacls key-lab02.pem /inheritance:r
icacls key-lab02.pem /grant:r "${env:USERNAME}:(R,W)"
icacls key-lab02.pem
icacls key-lab02.pem /remove "BUILTIN\Users" "Authenticated Users"
```

1. Removed the inherited permissions.
2. Gave only my account read and write access.
3. Checked the permissions.
4. Removed leftover groups
   
After this, SSH connected.

**Ping fails:** check that `vm-db-01` is in `snet-db` and both VMs are in `vnet-lab02`.

**Can't SSH into `vm-db-01`:** it has no public IP, so you have to SSH into `vm-web-01` first.
