# Linux Administration

> An Ubuntu Server added to the `earth.local` domain to build Linux administration skills and integrate Linux with the existing Windows infrastructure.

!!! warning "Work in progress"
    The Linux section is being expanded as each topic in the study plan is completed. New pages are added as they are configured and tested.

---

## Purpose

Most enterprise environments run Windows and Linux side by side. This part of the lab focuses on:

* Building and administering an Ubuntu Server from the command line
* Joining Linux to Active Directory so domain accounts work across both platforms
* Sharing resources between Linux and Windows securely
* Applying the same principles used in the Windows lab: **least privilege**, **dedicated service accounts** and **layered troubleshooting**

---

## Server Overview

<div class="grid cards" markdown>

* **Operating System**

  Ubuntu Server

* **Domain**

  `earth.local`
  Joined to Active Directory

* **Management**

  SSH

* **Virtualisation**

  Fedora Linux
  KVM / libvirt

</div>

---

## Completed Work

<div class="grid cards" markdown>

* :material-server:{ .lg .middle } **Ubuntu Server Configuration**

  ---

  Installation and initial configuration of the Ubuntu Server virtual machine.

  [:octicons-arrow-right-24: View Configuration](ubuntu_server.md)

* :material-domain:{ .lg .middle } **Active Directory Join**

  ---

  Joining Ubuntu Server to the `earth.local` domain over SSH so Active Directory accounts can authenticate on Linux.

  [:octicons-arrow-right-24: View AD Join](ubuntu_ad_join.md)

* :material-swap-horizontal:{ .lg .middle } **Linux-to-Windows SMB Integration**

  ---

  Persistent, read-only access to a Windows file share using a dedicated AD service account, CIFS and `fstab`.

  [:octicons-arrow-right-24: View Integration](smb_integration.md)

</div>

---

## Roadmap

| Phase | Topic | Status |
| --- | --- | :---: |
| Foundations | Filesystem hierarchy | Complete |
| Foundations | Users and groups | Complete |
| Foundations | Permissions and ACLs | In progress |
| Securing the server | SSH hardening | Planned |
| Securing the server | Firewall (`ufw`) | Planned |
| Securing the server | Automatic updates and scheduled backups | Planned |
| Services and infrastructure | File server (SMB and NFS) | Partly complete |
| Services and infrastructure | systemd, journald and services | Planned |
| Services and infrastructure | Networking | Planned |
| Services and infrastructure | Package management | Planned |

After this roadmap, the next goal is the **Red Hat Certified System Administrator (RHCSA)** certification.

---

## Skills Demonstrated

* Linux command-line administration over SSH
* Active Directory integration with Linux
* Cross-platform file sharing with SMB/CIFS
* Service account design and least-privilege access
* Credential security on Linux (`chmod 600` credentials files)
* Persistent mount configuration with `/etc/fstab`
* Troubleshooting across DNS, authentication and protocol versions
