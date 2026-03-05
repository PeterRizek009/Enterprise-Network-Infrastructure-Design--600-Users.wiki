# Internet Connectivity

The organization connects to the internet through an Internet Service Provider (ISP).

## Components

ISP Router
Public IP address allocation
Internet gateway through the firewall

## Design Considerations

All outbound internet traffic is routed through the FortiGate firewall for inspection and policy enforcement.

The firewall performs:

Network Address Translation (NAT)
Traffic inspection
Access control policies
