# ITI-VMware-vSphere-project


## Overview

This project demonstrates the deployment and configuration of a complete VMware vSphere virtual environment using VMware Workstation.  
The lab includes multiple ESXi hosts, vCenter Server, clustering, shared storage, VM lifecycle management, networking configuration, High Availability (HA), Fault Tolerance (FT), Distributed Resource Scheduler (DRS), and vMotion.

The goal of this project is to simulate a real enterprise virtualization environment for learning and administration purposes.

---

# Project Objectives

- Deploy and configure multiple ESXi hosts
- Install and configure vCenter Server Appliance (VCSA)
- Create and manage a vSphere Cluster
- Configure:
  - vMotion
  - High Availability (HA)
  - Distributed Resource Scheduler (DRS)
  - Fault Tolerance (FT)
- Create and manage virtual machines
- Configure virtual networking using vSwitches
- Configure shared storage using NFS datastore
- Perform VM operations:
  - Cloning
  - Snapshots
  - Templates
  - Live Migration (vMotion)
- Upload ISOs to a Content Library
- Test HA failover functionality

---

# Environment Details

| Component | Version |
|---|---|
| VMware Workstation | 17 Pro |
| ESXi Hosts | ESXi 8.x |
| vCenter Server | vCenter Server Appliance (VCSA) 8.x |
| Guest Operating System | Ubuntu Server / Windows Server |
| Shared Storage | NFS |
| Network Type | Host-Only + NAT |

---

# Lab Topology

```text
                     +----------------------+
                     |   VMware Workstation |
                     +----------------------+
                                |
        -------------------------------------------------
        |                                               |
+----------------+                          +----------------+
|   ESXi Host 1  |                          |   ESXi Host 2  |
| 192.168.10.11  |                          | 192.168.10.12  |
+----------------+                          +----------------+
         \                                         /
          \                                       /
           \                                     /
            +-----------------------------------+
            |         vCenter Server            |
            |         192.168.10.10             |
            +-----------------------------------+

                    Shared NFS Storage



# vSphere Virtual Lab Project

## Hardware Requirements

Recommended minimum system requirements for the physical machine:

- CPU: 8 cores or higher
- RAM: 32 GB minimum (64 GB recommended)
- Storage: SSD with at least 200 GB free
- VMware Workstation Pro installed

---

# Network Configuration

## Management Network

| Device | IP Address |
|---|---|
| vCenter Server | 192.168.10.10 |
| ESXi Host 1 | 192.168.10.11 |
| ESXi Host 2 | 192.168.10.12 |

---

## VMkernel Networks

| Purpose | VLAN | Example Subnet |
|---|---|---|
| Management | 10 | 192.168.10.0/24 |
| vMotion | 20 | 192.168.20.0/24 |
| Storage/NFS | 30 | 192.168.30.0/24 |

---

# 1. Install VMware ESXi Hosts

## Tasks

- Create two virtual machines in VMware Workstation
- Attach ESXi ISO
- Install ESXi on both VMs
- Configure:
  - Management IP
  - DNS
  - Hostname

## Screenshots

```text
/docs/screenshots/esxi-install-1.png
/docs/screenshots/esxi-install-2.png
```

---

# 2. Deploy vCenter Server Appliance (VCSA)

## Tasks

- Deploy VCSA using installer
- Configure:
  - IP address
  - SSO domain
  - Datacenter name

## Verification

Access vSphere Client:

```text
https://<vcenter-ip>/ui
```

## Screenshots

```text
/docs/screenshots/vcenter-deployment.png
```

---

# 3. Add ESXi Hosts to vCenter

## Tasks

- Create Datacenter
- Add both ESXi hosts into inventory
- Verify connectivity

## Screenshots

```text
/docs/screenshots/add-hosts.png
```

---

# 4. Create vSphere Cluster

## Tasks

- Create cluster
- Enable:
  - DRS
  - HA
  - vSphere vMotion

## Screenshots

```text
/docs/screenshots/cluster-creation.png
```

---

# 5. Configure Virtual Networking

## vSwitch Configuration

### vSwitch0

Used for:

- Management Network
- VM Network

### vSwitch1

Used for:

- vMotion
- Storage Network

## Tasks

- Create Port Groups
- Configure VMkernel adapters
- Enable vMotion traffic

## Screenshots

```text
/docs/screenshots/vswitch-config.png
```

---

# 6. Configure NFS Datastore

## Tasks

- Configure NFS Server
- Mount NFS datastore on both ESXi hosts

## Verification

- Shared datastore visible on both hosts

## Screenshots

```text
/docs/screenshots/nfs-datastore.png
```

---

# 7. Create Virtual Machine

## Tasks

- Create a VM
- Install operating system
- Verify network connectivity

## Guest OS

Example:

- Ubuntu Server 22.04
- Windows Server 2022

## Screenshots

```text
/docs/screenshots/vm-installation.png
```

---

# 8. Configure Content Library

## Tasks

- Create local content library
- Upload ISO images

## Screenshots

```text
/docs/screenshots/content-library.png
```

---

# 9. VM Operations

## Performed Operations

- Clone VM
- Create snapshots
- Convert VM to template
- Deploy VM from template

## Screenshots

```text
/docs/screenshots/vm-clone.png
/docs/screenshots/vm-snapshot.png
/docs/screenshots/vm-template.png
```

---

# 10. Configure and Test vMotion

## Tasks

- Migrate VM between ESXi hosts
- Verify zero downtime migration

## Verification

- VM remains online during migration

## Screenshots

```text
/docs/screenshots/vmotion.png
```

---

# 11. Configure HA and DRS

## Tasks

- Enable HA
- Enable DRS automation
- Simulate ESXi host failure

## HA Test

### Scenario

- Shut down one ESXi host
- Verify VM restarts automatically on surviving host

## Result

- VM successfully restarted on second host

## Screenshots

```text
/docs/screenshots/ha-test.png
```

---

# 12. Configure Fault Tolerance (FT)

## Tasks

- Enable FT on VM
- Verify secondary VM creation

## Verification

- FT status shows protected

## Screenshots

```text
/docs/screenshots/fault-tolerance.png
```

---

# Features Demonstrated

- vCenter Management
- ESXi Administration
- Cluster Configuration
- Shared Storage
- vMotion
- High Availability
- Distributed Resource Scheduler
- Fault Tolerance
- VM Lifecycle Management
- Virtual Networking
- Content Library Management

---

# Repository Structure

```text
.
├── README.md
├── docs
│   ├── screenshots
│   └── diagrams
├── iso
├── scripts
└── templates
```

---

# Lessons Learned

- Understanding vSphere architecture
- Managing clustered virtualization environments
- Configuring shared storage and networking
- Implementing enterprise-grade availability features
- Troubleshooting host and VM migration issues

---

# Future Improvements

- Add Distributed Switches (vDS)
- Configure iSCSI storage
- Implement vSAN
- Integrate monitoring tools
- Automate deployments using PowerCLI

---

# References

- VMware vSphere Documentation
- VMware Workstation Pro
- VMware ESXi
- VMware vCenter Server
