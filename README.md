# homelab
homl
Design, Topology and
configurations of Rayʼs Home
Lab
Created by
Raynold
Project
Rayʼs Home Lab

Before I settled on which devices I wanted to buy, I wanted to design the home
network first. I wanted something that resembles how enterprises work but that
was going to be costly. But as it always is, design and budget go hand in hand, so
I had to go with a design that closely resembles a very small office workspace.

Below is the initial design and how it changed due to various factors. 

Initial Design
Final Design 1.0
1
Design, Topology and configurations of Ray’s Home Lab
Final Design 2.0
2

Design, Topology and configurations of Ray’s Home Lab
Other considerations for final design (2.0):

I had to change the final design due to physical infrastructure constraints i.e.
Unlike office spaces where there are trunks for cables to run from the network
rack to offices, my home does not and making those modifications to be able to
run the cable from the living room to the home lab area is costly and unnecessary.
Therefore I used a repeater to extend the Wi-Fi coverage and connect the router
to the WLAN via cable.  

Note: 
1. End-users will be included in the network topology
2. I refer to repeater as extender or vice versa but it is being used as an
extender in this case to avoid roaming

Planning

The next step was figuring out the IP addresses for the following:
Home Router
Clientʼs address if connected to Home Router
Extenderʼs address when connected to home router
Clientʼs address if connected to Extender
Note: IPʼs within your LAN are private (not routable over the ISP)and use the
192.168.x.x /16 network generally and therefore I can share them. These are also
covered in Connections and configurations
Based on the screenshot below obtained via cmd comand: ipconfig /all
1. Home routerʼs IP is 192.168.1.254 
3
Design, Topology and configurations of Ray’s Home Lab
2. Clientʼs IP address range is 192.168.1.1-253 obtained via DHCP
3. Extenderʼs address at the time is 192.168.1.238 obtained via DHCP. And itʼs
address according to itʼs clients is 192.168.11.1
4
Design, Topology and configurations of Ray’s Home Lab
Note: There is a slight mismatch of the MAC address but I checked it a couple of
times to make sure it is the correct device on the home router. This is normal as
the MAC addresses are usually assigned to specific interfaces and they may differ
slightly
4. Extender clientʼs IP address range is 192.168.11.2-254 obtained via DHCP
Assigning IP addresses
At the time of designing the network, only have access to one PC that has a LAN
port, therefore the network topology is based off of that and there is no inter-vlan
routing done on the layer 3 switch. Therefore the only addresses I was left to
choose was the network address to which the PC is connected. I therefore chose
the network 192.168.12.0 /24. 
OTHER IMPORTANT FACTORS 
From the screenshots you can tell the extender is assigned an IP address via
DHCP and while that is okay, it will be a problem if the IP address changes in
between the packets being sent out via the edge router and the packets will be
dropped. There are ways to go about making sure the IP stays the same:
5
Design, Topology and configurations of Ray’s Home Lab
1. Changing the lease time on the gateway
2. Setting a fixed IP for the Extender
I decided to use option 2 as the first one means keeping track of the time the IP
was assigned everytime. I used the IP address that was assigned at the time to
avoid booting other clients from the network (192.168.1.238 /24). 
Network topology
Here is the network topology: 
Device names and models (if applicable) in this topology:
1. AT&T router BGW320-505 
6
Design, Topology and configurations of Ray’s Home Lab
2. Wi-Fi Repeater  (
https://www.amazon.com/Extender-Extenders-Wireless
Amplifier-Compatible/dp/B0CKGTP16M/ref=sr_1_5?sr=8-5 )
3. Cisco 2611 router
4. Cisco 3550 router
5. Desktop PC (Windows)
CONFIGURATIONS
Home Router
You need to figure out the router default gateway to configure the repeaterʼs static
IP
1. Connect to the home router 
7
Design, Topology and configurations of Ray’s Home Lab
2. Via CMD use the command: ipconfig /all 
3. Now we know the client IP address and range and the default gateway. We
need to configure the repeater before we can assign it an IP address. 
Wi-Fi Repeater 
The Home router is already up and running, so the first thing to configure is the
repeater. 
1. Plug the repeater into an outlet
2. Connect to the repeater
8
Design, Topology and configurations of Ray’s Home Lab
3. Once in the repeater's gateway, select “Next” on repeater mode settings
4. Select the SSID from the scanned list, I picked the first one but the second one
is still okay cause the repeater only operates at 2.5 GHz
9
Design, Topology and configurations of Ray’s Home Lab
5. Once you enter the SSID password, it should be complete
6. Confirm the IP address of the repeater as well as the client IP addresses range
via CMD using the command: ipconfig /all 
10
Design, Topology and configurations of Ray’s Home Lab
7. Via cmd use the command: arp -a to figure out the mac-address (physical
address) of the repeater. It is 00-16-78-60-88-05
Continuation of Home Router configuration: 
1. Enter the default gateway in your web browser
11
Design, Topology and configurations of Ray’s Home Lab
2. Once in the gateway, select Home network and pick the option IP allocation.
3. Identify the mac address allocate the ip address via ip allocate option. In my
case, I used the ip address 192.168.1.238 as it was already assigned to the
device to avoid disconnecting any device
12
Design, Topology and configurations of Ray’s Home Lab
5. After you allocate the IP from the pool available, it should show Fixed
allocation, and no longer be in the options as seen in the screenshots.
Cisco 2611 Router
1. Power on and connect the Router interface e0/0 to the LAN port of the
repeater. 
2. Connect a rollover cable and connect the RJ45 end to the console and the
USB side to the laptop.
3. MACBOOK OPTION
Open Terminal on your macbook
List the serial connections by using the command:  ls /dev/*usb* 
Launch screen using the exact device path returned above starting with
/dev/tty.usbserial and the common baud rate of 9600 to connect to the
console: screen /dev/tty.usbserial-<device-id> 9600 
WINDOWS OPTION
Download 
PuTTY via its 
official website (putty.org) and install it.
Connect the rollover cable (with USB-to-serial adapter) to the USB port, wait a
minute for Device Manager to detect it under "Ports (COM & LPT)", and note
13
Design, Topology and configurations of Ray’s Home Lab
the assigned COM port number (e.g., COM4).
Open PuTTY, select the Serial connection type radio button, and enter the
serial line (COM4).
Leave the speed at 9600 baud, click Open, and press Enter once or twice to
bring up the console prompt.
4. Skip configuration by saying 
no 
. If there is a startup configuration, erase it via
the following command: 
write erase 
(or 
erase startup-config 
) followed by 
reload
1. Enter enable to enter privileged EXEC mode
2. Enter privileged EXEC mode using the command: configure terminal (You can
also use short forms of the command if you become familiar with them)
3. Set password to protect the router: enable secret <password> or enable
secret <password> (They have to be unique if you opt for both)
14
Design, Topology and configurations of Ray’s Home Lab
4. Configure the console to have your commands start on a new line if it is
interrupted by syslog messages. Enter global configuration mode, then select
the console, and run the command to make the commands start on a new line.
The commands are as follow:
Configure terminal
Line console <console-number>
Logging synchronous
15
Design, Topology and configurations of Ray’s Home Lab
5. To confirm there is no route on the routing table, return to privileged EXEC
mode by typing exit and then the command: show ip route
6. Change your Router name to the one you wish: hostname <Router-Name>
16
Design, Topology and configurations of Ray’s Home Lab
7. Confirm there are no interfaces configured using the command: show ip
interface brief
8. Enter interface mode using the command interface followed by the interface
name at the end: interface <interface-name>
9. To configure the IP, use the command ip address with the IP and subnet mask 
e.g., ip address 192.168.11.2 255.255.255.0
10. Turn on the interface using the command: no shutdown
17
Design, Topology and configurations of Ray’s Home Lab
11. Exit interface mode: exit
12. To configure a default route (as not all networks, such as the ones outside the
edge router, are known to this router), use the command 
ip route 0.0.0.0 
0.0.0.0
 followed by the IP address of the default gateway of the repeater: 
route 0.0.0.0 0.0.0.0 <repeater-gateway-ip> 
(e.g., 
ip route 0.0.0.0 0.0.0.0 
ip 
192.168.11.1 
)
Design, Topology and configurations of Ray’s Home Lab
18
13. Save the configurations by copying running-config to startup-config: copy
running-config startup-config or write memory
19
Design, Topology and configurations of Ray’s Home Lab
13. Exit back into privileged EXEC mode and confirm the routes are in the routing
table: show ip route
14. Confirm that the interface we configured has the right IP and is up: show ip
interface brief
15. Once all are good, we can test connections via the ping command:
Ping the default gateway to confirm connectivity with the repeater: ping
<repeater-gateway-ip>
Ping the edge router: ping <edge-router-ip>
Ping any DNS server to confirm connectivity with the outside: ping
8.8.8.8
16. Once all these are okay, we can proceed to power on the switch and connect
port e0/1 to the g0/1 port of the switch.
17. Let us now configure the internal network on the same console.
18. Enter global configuration mode and then interface mode with the commands:
configure terminal then interface <interface-id>
20
Design, Topology and configurations of Ray’s Home Lab
19. To configure the IP, use the command ip address with a different subnet from
your external interface (e0/0) so the networks do not overlap: ip address
<internal-ip> <subnet-mask> (e.g., ip address 192.168.12.1 255.255.255.0)
20. Turn on the interface using : no shutdown
21. Exit interface mode and global configuration mode: end (or type exit twice)
21
Design, Topology and configurations of Ray’s Home Lab
22. Confirm that the interface we configured has the right IP and is up using the
command: show ip interface brief
23. Save the configurations by copying running-config to startup-config
Switch Catalyst 3550 configuration
There is no need to do configurations on the switch, let it operate using the default
vlan1 and there is no concern for broadcast domains with only one device, which
is an end user connected to it. However, for good practice and as a precaution we
will disable all unused ports.
1. Plug the switch into the power.
2. Skip configuration by saying no. If there is a startup configuration, erase it via
the following command: write erase followed by reload
22
Design, Topology and configurations of Ray’s Home Lab
3. Enter user EXEC mode by pressing Enter
4. Enter privileged EXEC mode: enable
23
Design, Topology and configurations of Ray’s Home Lab
5. Enter global configuration mode via command: configure terminal
6. Change your Switch name to the one you wish: hostname <Switch-Name>
7. Switch interfacesʼ status change to up as soon as the cable is connected to
the port. To confirm they are up, while in privileged EXEC mode, use the
command: show interface brief
24
Design, Topology and configurations of Ray’s Home Lab
8. You can also set a password via commands: enable secret <password> or 
enable secret <password> (They have to be unique if you opt for both)
9. Enter interface mode using the command: Interface <interface-id>
10. To disable unused ports for security purposes, enter interface range mode
and select the unused ports e.g., : interface range g0/2-10
11. Disable them using command :shutdown
12. Confirm this by returning to privileged EXEC mode and using the command: 
show ip interface brief
13. Save the configurations by copying running-config to startup-config: write
memory or itʼs short form wr
25
Design, Topology and configurations of Ray’s Home Lab
IP configuration on PC (Windows)
1. Enter control panel then network and internet then network connections
26
Design, Topology and configurations of Ray’s Home Lab
2. Select the network adapter you plan to use to access the internet and click on
properties and Select IPV4
27
Design, Topology and configurations of Ray’s Home Lab
5. Then change the assign IP to static (Use the following IP address)
6. Enter the static IP as well as netmask and the DNS Server you decided on for
the internal network and click on okay
28
Design, Topology and configurations of Ray’s Home Lab
7. You should notice something on your internet connection.
8. It fails to connect to the internet, even if you check a webpage via web
browser
29
Design, Topology and configurations of Ray’s Home Lab
8. Test out connectivity by first pinging the router. It responds, right?
1. Now letʼs ping the DNS server. It does not respond. 
2. We need to recall we are using the repeater to route packets from the internal
network to the main network and then outside but a repeater does not have a
30
Design, Topology and configurations of Ray’s Home Lab
routing table
3. To solve this, we have two options:
Subdivide the network used by the repeater into subnets i.e. 192.168.11.0 /24.
Two subnets is enough cause we have one point to point connection and one
vlan
Option 2 is to use NAT (Network Address Translation maps the address of the
internal network to an address in the repeater network i.e. Inside local to inside
global
We have to return to the router to finish the configuration.
1. Enter the router secret password to access priv exec
2. Enter privileged EXEC mode using enable and enter the router's secret
password.
3. Enter global configuration mode using the command: configure terminal (or 
conf t).
4. Enter interface configuration mode using the command: interface
<interface-id>.
5. Select the interface connected to the outside network (where traffic leaves
toward the outside/inside global network—in this case, facing the repeater).
Use the command: ip nat outside.
6. Select the interface connected to the inside network (your local LAN) and use
the command: ip nat inside.
7. Exit interface configuration mode to return to global configuration mode using:
exit.
31
Design, Topology and configurations of Ray’s Home Lab
8. Map the inside local address to an inside global address using the command: 
ip nat inside source static <inside-local-ip> <inside-global-ip>.
Note: You must be careful when assigning ip nat inside and ip nat outside to the
correct interfaces; otherwise, NAT translation will fail. In my case, I forgot to
specify the local interface and it took me a minute to figure out why my PC was
not connecting.
9. You should now be able to use your web browser as well as ping the DNS
Server
