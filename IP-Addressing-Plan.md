# IP Addressing Plan

The internal network uses a private IP addressing scheme.

## Address Range

10.10.0.0/16

### VLAN Subnets

* HR VLAN 10 → 10.10.10.0/24
* Finance VLAN 20 → 10.10.20.0/24
* Marketing VLAN 30 → 10.10.30.0/24
* Users VLAN 50 → 10.10.50.0/23
* CCTV VLAN 70 → 10.10.70.0/24
* Guest WiFi VLAN 80 → 10.10.80.0/23
* Management VLAN 99 → 10.10.99.0/24

## Gateway

The gateway for each VLAN is configured on the Layer-3 core switch.
