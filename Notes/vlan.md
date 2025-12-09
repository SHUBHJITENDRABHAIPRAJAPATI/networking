Basic Device Setup
hostname NAME

This command changes the device’s name to something meaningful. A hostname helps you easily identify which router or switch you are working on, especially when managing several devices. It also appears in the command prompt, making navigation clearer.
Example:
hostname MAIN-ROUTER
This sets the device name to MAIN-ROUTER.

banner motd # MESSAGE

The MOTD (Message of the Day) banner displays a custom text message each time someone connects to the device. This is often used for legal notices or warnings, such as informing users that only authorized personnel may access the device. Anyone connecting through console, SSH, or Telnet will see this message before logging in.
Example:
banner motd #Authorized Users Only#

enable secret PASSWORD

This sets an encrypted password used to access privileged EXEC mode. Unlike the older "enable password" command, "enable secret" encrypts the password using a stronger algorithm, making it safer. This prevents someone from reading the password directly from the configuration.
Example:
enable secret MySecurePass123

Interface Configuration
interface GigabitEthernet0/0

This command selects a specific physical interface so that you can configure it. Each interface on routers and switches must be entered individually to modify its settings.
Example:
interface GigabitEthernet0/0

ip address 192.X.X.X 255.0.0.0

Assigns an IP address and subnet mask to the selected interface. Without an IP address, a router cannot communicate with other networks, and a switch layer 3 interface cannot perform routing.
Example:
ip address 192.x.x.x 255.0.0.0
This sets the interface’s IP to 192.x.x.x and its subnet mask to 255.0.0.0.

no shutdown

Most interfaces on routers are turned off by default. The "no shutdown" command enables the interface, making it operational. Without it, the interface will remain administratively down and unable to send or receive traffic.

VLAN Configuration
vlan x

Creates Virtual LAN x on a switch. VLANs allow you to split a physical switch into multiple logical networks. Devices in different VLANs cannot communicate unless a router or layer 3 switch connects them.

name STAFF

Assigns a readable name to the VLAN. Naming VLANs makes management easier, especially in large environments.
Example:
name STAFF
This labels VLAN x as STAFF.

interface FastEthernet0/1

Selects a physical switch port to configure. This is required before applying VLAN or port mode settings.

switchport mode access

Forces the selected port into access mode. Access mode is meant for end-user devices like PCs, printers, cameras, and phones. An access port carries traffic for only one VLAN.

switchport access vlan x

Assigns the access port to VLAN x. Any device connected to this port becomes part of VLAN x automatically. This determines the broadcast domain the device belongs to.

Trunk Ports
switchport mode trunk

Configures the port to operate as a trunk. Trunk ports carry traffic from multiple VLANs at the same time. They are typically used between switches or from a switch to a router using router-on-a-stick.

switchport trunk allowed vlan x,y,z

Specifies which VLANs are allowed to pass through the trunk port. Limiting VLANs improves security and performance by preventing unnecessary traffic from travelling across links.
Example:
switchport trunk allowed vlan x,y,z
Only VLANs x, y, and z    are permitted.

Static Routing
ip route 10.0.0.0 255.0.0.0 192.x.x.x

This manually tells the router where to send traffic destined for a specific network. Static routes do not change unless manually updated. They are useful in small networks or when routing paths are simple.
Example:
ip route 10.0.0.0 255.0.0.0 192.x.x.x
Traffic for the 10.0.0.0/8 network will be forwarded to the next-hop IP 192.x.x.x.

DHCP Configuration
ip dhcp pool HOME-NETWORK

Creates a DHCP pool, which is a group of IP addresses the router can automatically assign to devices. DHCP makes network setup easier by allowing devices to obtain IP settings automatically.

network 192.168.0.0 255.0.0.0

Specifies the network from which DHCP will allocate IP addresses. This must match the network where client devices exist.

default-router 192.168.0.0

Sets the default gateway that DHCP clients will use. This is usually the IP address of the router interface connected to that network.

Access Control Lists (ACLs)
access-list 1 permit 192.168.0.0 0.0.0.255

Creates a standard ACL entry allowing traffic from the network 192.168.0.0 through 192.168.0.255. Standard ACLs filter traffic based only on source IP.

The wildcard mask 0.0.0.255 means "all IP addresses from 192.168.0.0 to 192.168.0.255."

access-list 1 deny any

Blocks all other traffic. ACLs always have an implicit "deny all" at the end, meaning if a packet is not matched, it is blocked. Adding this explicitly improves readability and avoids confusion.

NAT (Network Address Translation)
ip nat inside

Marks the internal network interface. This is the LAN side of the router where private IP addresses exist.

ip nat outside

Marks the external interface. This is typically the WAN or Internet-facing side of the router.

ip nat inside source list 1 interface GigabitEthernet0/0 overload

This enables Port Address Translation (PAT). PAT allows many internal private IP addresses to share one public IP address. This is necessary for home and business networks when only one public IP is available.
The "overload" keyword enables multiple devices to connect to the Internet at once by using different port numbers.

Verification Commands
show ip interface brief

Displays a summary of interface statuses. It shows interface names, assigned IP addresses, and whether they are up. This is one of the most useful troubleshooting commands.

show vlan brief

Lists all VLANs on a switch and the interfaces assigned to each VLAN. Helpful for identifying port-to-VLAN mapping.

show run

Shows the entire running configuration currently active in the device. This is useful for reviewing settings or copying the configuration.

show ip route

Displays all known routes and how the router forwards traffic. It shows static routes, directly connected networks, and dynamically learned routes.

show interfaces trunk

Shows which interfaces are operating as trunk ports and what VLANs are allowed across them. This is helpful when troubleshooting VLAN communication issues



===============================
This document provides a quick reference for common commands used in configuring VLANs (Virtual Local Area Networks) on network devices such as switches and routers. VLANs are essential for segmenting networks, improving security, and managing traffic efficiently.
===============================
===============================
===============================
now,give me a short summary of this file in one sentence.
This document serves as a quick reference guide for configuring VLANs and basic network settings on routers and switches.
===============================
now,
I am writing easy-to-use VLAN configuration commands.

enable
configure terminal

! CREATE VLANS with NAMES
! =============================
vlan XX
 name VLAN00XX
exit


you can replace XX and YY with your desired VLAN numbers and VLAN00XX, VLAN00YY with your desired VLAN names.and then,i will continue as per the vlan numbers i have.

! =============================
! ASSIGN VLANs TO ACCESS PORTS
! =============================
interface Fa0/A
 switchport mode access
 switchport access vlan XX
exit

above,you can replace Fa0/A with your desired interface number.just repeat the same for other access ports with different VLANs.
and for fa0/A,you can replace A with your given port number.and vlan XX with your given  vlan number in the beginging.

! =============================
! CONFIGURE TRUNK TO ROUTER
! =============================
now,configure trunk port to router or other switch as below:
so,i need to replace Gi0/1 with my desired interface number and XX,YY with my given vlan numbers.
interface Gi0/1
 switchport mode trunk
 switchport trunk allowed vlan XX,YY
 no shutdown
exit

thats all for configration of vlans.
then just use wr to save the configuration.