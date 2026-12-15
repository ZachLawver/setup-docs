# Cisco I - Setup Documentation

## Switch Configuration

## 1. Accessing Cisco IOS

Common access methods:

- Console: Direct physical connection, often used for initial configuration.

- SSH: Encrypted remote management (preferred).
  
- Telnet: Unencrypted remote management (not recommended).

### Cisco IOS modes

User EXEC -- `Switch>` -- Basic monitoring 

Privileged EXEC -- `Switch#` -- Advanced commands

Global configuration -- `Switch(config)#` -- Device-wide settings

Line configuration -- `Switch(config-line)#` -- Console and VTY access

Interface configuration -- `Switch(config-if)#` Interface settings


Switch> enable -- (User Exec to Privileged Exec)

Switch# configure terminal -- (Privileged Exec to Global Config)

Switch(config)# exit -- (Leave Global Config)

Switch# exit -- (Return to User Exec)

Switch>


Useful navigation commands: `enable`, `configure terminal`, `exit`, `end`, and `?` for context-sensitive help.

<br>

## 2. Basic Switch Configuration

### Step 1: Enter configuration mode

Switch> enable

Switch# configure terminal


### Step 2: Set the hostname

Switch(config)# hostname *SW1*

SW1(config)#


### Step 3: Protect privileged EXEC mode

SW1(config)# enable secret *Class123!*

`enable secret` stores a hashed secret for privileged access.


### Step 4: Configure console login

SW1(config)# line console 0

SW1(config-line)# password *Console123!*

SW1(config-line)# login

SW1(config-line)# exit


### Step 5: Configure VTY lines (basic classroom example)

SW1(config)# line vty 0 15

SW1(config-line)# password *Remote123!*

SW1(config-line)# login

SW1(config-line)# exit

VTY lines provide remote terminal access. This alone does **not** establish secure SSH access. Production configurations should use SSH and strong authentication.


### Step 6: Encrypt plaintext passwords

SW1(config)# service password-encryption

**Important:** This uses weak, reversible obfuscation for certain passwords; it is not strong encryption. I decrypted this with 7 lines of code. 


### Step 7: Add a message-of-the-day banner

SW1(config)# banner motd *#Authorized Access Only#*

**Note:** Mandatory legally in order to prosecute unauthorized access


### Step 8: Prevent unwanted DNS Lookups

SW1(config)# no ip domain-lookup 

<br>

## 3. Saving Configuration

Running configuration -- RAM -- Active settings

Startup configuration -- NVRAM -- Settings loaded on boot

SW1# copy running-config startup-config (Copies RAM to NVRAM)

Verification commands:

show running-config

show startup-config

show version

show interface *f0/18*

Unsaved changes can be lost after reboot.

<br>

## 4. Configuring IP Addresses

A typical IPv4 setup uses an IP address, subnet mask, and (when needed) default gateway.

### Switch management SVI (Switch Virtual Interface)

SW1(config)# interface vlan 1

SW1(config-if)# ip address *192.168.1.2 255.255.255.0*

SW1(config-if)# no shutdown (**Important** Command must be used to run VLAN)

SW1(config-if)# exit

SW1(config)# ip default-gateway *192.168.1.1* 

An SVI typically requires an active switch port in the corresponding VLAN to become operational. The default gateway address requires a router at that address to work.

<br>

## 5. Verifying Connectivity

From PC1:

ping *192.168.1.11*

On the switch:

Switch# show ip interface brief

Switch# show running-config

Switch# show interfaces

**Note:** Commands can also be run in global config mode.

<br>

## 6. Complete Basic Switch Setup

enable

configure terminal

hostname *SW1*

no ip domain-lookup

enable secret *Class123!*

service password-encryption

banner motd *#Authorized Access Only#*

line console 0

password *Console123!*

login

exit

line vty 0 15

password *Remote123!*

login

exit

interface vlan 1

ip address *192.168.1.2 255.255.255.0*

no shutdown

exit

ip default-gateway *192.168.1.1*

end

copy running-config startup-config

<br>

## 7. Command Reference

`enable` -- Enter privileged EXEC mode

`configure terminal` -- Enter global configuration

`hostname SW1` -- Set device name

`enable secret` -- Set privileged access secret

`line console 0` -- Configure console access

`line vty 0 15` -- Configure remote terminal lines

`service password-encryption` -- Obfuscate certain plaintext passwords

`banner motd` -- Set login banner

`interface vlan 1` -- Select management SVI

`ip address` -- Assign IPv4 address

`no shutdown` -- Administratively enable interface

`ip default-gateway` -- Set management default gateway

`show ip interface brief` -- Check interface status and IPs

`copy running-config startup-config` -- Save configuration

`ping` -- Test IP connectivity

<br>
<br>

## Ethernet Pinout Instructions/Diagram

- T568B is the modern standard

- T568A is the crossover pinout for legacy devices that do not have Auto MDIX technology

- T568A was an old color coding standard that will still work (electricity doesn't care about wire color), 
but shouldn't be practiced do to maintain uniformity. 

- Connector orientation for diagram is gold contacts facing you, clip away

<br>
<br>

![Ethernet Pinout Diagram](Images/ethernet_pinout.webp)

<br>
<br>

## Router Configuration

### Initial Configuration Settings

### 1. Configure the device name

`Router(config)# hostname *hostname*`

### 2. Secure privileged EXEC mode.

`Router(config)# enable secret *password*`

### 3. Secure user EXEC mode.

`Router(config)# line consol 0`

`Router(config-line)# password *password*`

`Router(config-line)# login`

### 4. Secure remote Telnet/SSH Telnet / SSH access.

`Router(config-line)# line vty 0 4`

`Router(config-line)# password *password*`

`Router (config-line)# login`

`Router(config-line)# transport input ssh telnet`

### 5. Secure all passwords in the config file. 

`Router(config-line)# exit`

`Router(config)# service password-encryption`

### 6. Provide legal notification. 

`Router(config)# banner motd *delimiter message delimeter*`

### 7. Save the Configuration.

`Router(config)# end`

`Router# copy running-config startup-config`

## Full Initial Configuration Runthrough

Router> enable

Router# configure terminal

Router(config)# hostname *R1*

R1(config)# enable secret *class*

R1(config)# line console 0

R1(config-line)# password *cisco*

R1(config-line)# login

R1(config-line)# exit

R1(config)# line vty 0 4

R1(config-line)# password *cisco*

R1(config-line)# login

R1(config)# transport input ssh telnet

R1(config)# exit

R1(config)# service password-encryption

R1(config)# banner motd *"Unauthorized Access is Prohibited"*

R1(config)# exit

R1# copy running-config startup-config

## Configuring Router Interfaces

Similar to configuring the SVI on switch. Below are commands for configuring the GigabitEthernet 0/0/0 (G0/0/0) interface.

R1> enable

R1# configure terminal

R1(config)# interface gigabitEthernet 0/0/0

R1(config-if)# description *Link to LAN*

R1(config-if)# ip address *192.168.10.1 255.255.255.0*

R1(config-if)# no shutdown

R1(config-if)# exit

## Configuring IPv6 Addresses

### GUA (Global Unicast Address)

2001:db8:acad::/64 is dedicated for educational purposes

Needed for remote access to router, but router can still route without a GUA. 

### LLA (Link Local Address) 

Have the prefix fe80::/10 (fe80:: to febf::)

Similar to default-gateway in ipv4. 

R1(config)# ipv6 unicast-routing

R1(config)# interface gigabitethernet 0/0/0

R1(config-if)# ipv6 address fe80::*1:1* link-local

R1(config-if)# ipv6 address *2001:db8:acad:10::1/64*

R1(config-if)# no shutdown

R1(config-if)# exit

### Verify Interface Configuration

Display all interfaces, their IP addresses, and their current status. Status UP/Protocol UP = configured and running

`show ip interface brief`

`show ipv6 interface brief`

Display the contents of the IP routing tables stored in RAM.

`show ip route`

`show ipv6 route`

Display statistics for all interfaces on the device (Only displays IPv4 addressing information).

`show interfaces`

Display the IPv4/IPv6 statistics for all interfaces on a router.

`show ip interface`

`show ipv6 interface`

Display ARP Table

`show ip arp`

## Troubleshooting Commands

### IOS Commands

Extended ping

`ping` (Note: No ip address to access additional options)

Extended traceroute

`traceroute`  (Note: No ip address to access additional options)

Verify the list of known hosts on the local Ethernet LANs

`show arp`

Verify which protocols are operational

`show protocols`

Verify the memory, interfaces, and licenses of the device

`show version`

Discover directly-connected Cisco devices

`show cdp neighbors`

Show real-time live diagnostics (Note: ip icmp is just one of many debug options)

`debug ip icmp`  (Note: ensure debug is defined and always shut off debugging when complete.)

Turn off debug

`no debug ip icmp`

Alternatively

`undebug ip icmp` 

If using more than one debug or which tool you're using

`undebug all`

Use for seeing debug options

`debug ?`

To display debug output

`terminal monitor`

### Powershell Commands

Trace Route

`tracert *ip address*`

To access additional options for configuring the tracert command

`tracert /?`

To access IP configuration data

`ipconfig`

`ipconfig /all`

If there are issues with the DHCP assignment, the connection can be renewed

`ipconfig /release`

Then

`ipconfig /renew`

Display all cached DNS entries

`ipconfig /displaydns`

Display ARP cache

`arp -a`

Clear ARP cache

`netsh interface ip delete arpcache`

DNS troubleshooting

`nslookup`
