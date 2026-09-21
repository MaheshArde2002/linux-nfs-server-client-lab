# Linux NFS Server-Client Lab

A hands-on Linux project demonstrating NFS-based network file sharing between a Linux server and client.

## Project Overview

In this project, an NFS server is configured to share a directory over the network. A Linux client connects to the NFS server, discovers the exported directory, mounts it locally, and accesses the shared files.

## Lab Environment

* **NFS Server:** 192.168.0.106
* **NFS Client:** 192.168.0.101
* **Operating System:** CentOS/RHEL 8
* **NFS Package:** nfs-utils
* **Server Share:** `/mnt/nfs-share`
* **Client Mount Point:** `/mnt/data`

## Architecture

```text
NFS Server
192.168.0.106
      |
      |  NFS
      |
/mnt/nfs-share
      |
      | Network
      |
NFS Client
192.168.0.101
      |
/mnt/data
```

## Tasks Performed

* Installed `nfs-utils`
* Created an NFS shared directory
* Configured `/etc/exports`
* Applied NFS exports using `exportfs`
* Started and verified `rpcbind` and `nfs-server`
* Configured firewall rules for NFS
* Verified exported directories using `showmount`
* Mounted the NFS share on the client
* Tested access to shared files

## Result

The NFS server successfully exported `/mnt/nfs-share`, and the client successfully mounted the share at `/mnt/data`.

The client was able to access the files stored on the NFS server over the network.

## Skills Demonstrated

* Linux System Administration
* NFS
* Network File Sharing
* Client-Server Configuration
* Firewall Configuration
* Linux Networking
* Service Management with `systemctl`
* NFS troubleshooting

## Screenshots

Screenshots documenting the configuration and testing process are available in the `screenshots/` directory.
