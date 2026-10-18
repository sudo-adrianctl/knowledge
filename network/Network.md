# Router


# Swithch

# Network Namespace
A **network namespace** is a Linux kernel feature that gives a process its own isolated network environment.

The easiest mental model:

> **A network namespace is like giving a process its own virtual network stack.**

Inside a network namespace, you can have its own:

- Network interfaces
- IP addresses
- Routing table
- ARP/neighbor table
- Firewall rules
- Network sockets
- Network statistics
- `/proc/net` state