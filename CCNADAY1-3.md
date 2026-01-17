## CCNA 200-301 - Day 1 - 3
---
These are personal notes that I have taken while studying CCNA. The structure of days is based on [Jeremy's IT Lab](https://www.youtube.com/@JeremysITLab), which provides a comprehensive day-by-day detailed CCNA study course.

### Networking Devices
#### What is an network?

"A computer network is a digital telecommunications network which allows nodes to share resources."

**Servers and Clients**

A **client** is a _device that accesses a service made available by a server._

A **server** is a _device that provides functions or services for clients._

![](Diagrams/CCNADay1-3/ClientServerDiagram.png)

Note that the same device can be a client in some situations, and a server in other situations.

#### Switches

Switches are used to forward traffic within a LAN (Local Area Network). Switches cannot connect directly to the internet and send data between LANs.

![](Diagrams/CCNADay1-3/SwitchExample.png)

Switches...

- have many network interfaces/ports for end hosts to connect to (usually 24+)
- provide connectivity to hosts within the same LAN (Local Area Network)
- do not provide connectivity between LANs/over the internet.

#### Routers

Routers are used to forward and receive traffic between LANs. They can provide basic network security features, but not much compared to firewalls.

![](Diagrams/CCNADay1-3/RouterExample.png)

Routers...

- have fewer network interfaces than switches.
- are used to provide connectivity **between** LANs.
- are therefore used to send data over the internet.

#### Firewalls

Firewalls are speciality security devices that control network traffic entering and exiting your network. Firewalls can be placed outside or inside your network. They protect the end-hosts (clients and servers) inside. They must be configured with security rules to determine which traffic should be allowed and which should be denied.

![](Diagrams/CCNADay1-3/FirewallExample.png)

Firewalls...

- monitor and control network trafic based on configured rules.
- can be placed 'inside' the network, or 'outside' the network (can filter traffic before it reaches the router, or after it has passed through the router). Some cases have the firewall inside AND outside the network.
- can be known as 'Next-Generation Firewalls (NGFW)' when they include more modern and advanced filtering capabilities.

Additionally firewalls can come on your device. The difference is known as 'Network firewalls' and 'Host-based firewalls.'

Network firewalls are ...

- hardware devices that filter traffic between networks.

Host-based firewalls are...

- software applications that filter traffic entering and exiting a host machine, like a PC.
	+ Each host should have a host-based firewall, as an additional layer of security.
	
#### Summary

A network is a system of interconnected computing devices.

A **client** is a end-host which **accesses/recieves** data/services, while a **server** **provides** data/services.

Switches forward  and recieve traffic within a LAN (Local Area Network).

Routers forward and recieve traffic between LANs.

Firewalls are speciality devices that control network traffic entering and exiting your network through configured rules. Next-Generation Firewalls (NGFW) are firewalls that provide more modern and advanced filtering capabilities.

![](Diagrams/CCNADay1-3/NetworkExample.png)

In the example above, Building A's switch transfers data between PC-A and PC-B, but data going to another LAN requires the router, which can transfer data over the internet to another LAN.