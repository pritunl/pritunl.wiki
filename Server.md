## Settings

##### Name
Name of the server.

##### Port
Port number that vpn server will run on. Multiple servers cannot use the same port. When this setting is changed users must download their OpenVPN configuration file again. Pritunl clients will automatically update.

##### Protocol
Protocol that vpn server will run on. For best performance udp should be used. When this setting is changed users must download their OpenVPN configuration file again. Pritunl clients will automatically update.

##### Network
The subnet that will be used for vpn clients. Currently the only subnet masks supported are 8, 16 and 24. Below is a list of example networks that can be used.

* 10.0.0.0/8
* 10.50.0.0/16
* 10.50.100.0/24
* 100.64.0.0/16
* 100.127.0.0/16
* 172.16.0.0/16
* 172.31.0.0/16
* 192.168.0.0/16
* 198.18.0.0/16
* 198.19.0.0/16
* 50.203.0.0/16 (Reserved in public space)

##### DNS Server
The dns server that will be pushed to connecting clients.

##### Server Mode
The vpn server mode.

**All Traffic**
All internet traffic will be sent through the vpn server.

**Local Traffic Only**
Local traffic for networks specified and client-to-client traffic will be sent through vpn server.

**VPN Traffic Only**
Only client-to-client traffic on the vpn network will be sent through the vpn server.

##### Local Networks
Only available with Local Traffic Only server mode. List of networks to route to clients. A list of auto detected networks will be displayed, networks that are not auto detected can be manually entered.

##### Enable Two-Step Authentication
Require clients to use Google Authenticator. After enabling a button will appear next to users that will display a barcode and code for use with Google Authenticator. The code will also appear on the key view page. The two-step code should be entered as the password when using an OpenVPN client, the username field can be any value or empty. When this setting is changed users must download their OpenVPN configuration file again. Pritunl clients will automatically update.

##### Enable IPv6
Enables IPv6 support, requires an IPv6 interface with an IPv6 address. The client IPv6 addresses will be derived from the IPv4 address. The algorithm used to derive an IPv6 address from an IPv4 address can be found in the [network utils](https://github.com/pritunl/pritunl/blob/master/pritunl/utils/network.py).

## Advanced Settings

##### DH Param Bits
Length of DH parameters, a longer length provides greater encryption for connections. Lengths greater then 1536 bits can take several hours to generate depending on the performance and availability of random data on the server.

##### Encryption Chiper
Encryption chiper used for encrypting client connections. When this setting is changed users must download their OpenVPN configuration file again. Pritunl clients will automatically update.

##### Hash Algorithm
Authentication hash algorithm. When this setting is changed users must download their OpenVPN configuration file again. Pritunl clients will automatically update.

##### Ping Interval
The interval in seconds that pings will be sent between the server and client to verify client is still connected. When this setting is changed users must download their OpenVPN configuration file again. Pritunl clients will automatically update.

##### Ping Timeout
The time in seconds that must pass without a ping from a client before the client is disconnected. When this setting is changed users must download their OpenVPN configuration file again. Pritunl clients will automatically update.

##### User Link Ping Interval
The time in seconds between pings that will be sent to redundant network links. Used to determine when a redundant network link has failed at which point the link will be switched to an available failover.

##### User Link Ping Timeout
The timeout in seconds for a redundant network link. When exceeded the network link will switch to an available failover.

##### Max Clients
The maximum number of clients that can connect to a server on a Pritunl host. If multiple hosts are used the limit will apply separately to each host.

##### Bind Address
The interface address that the vpn server will bind to. By default the vpn server will bind to all interfaces.

##### DNS Search Domain
The dns search domain that will be pushed to clients.

##### Allow Multiple Devices
Allow users to use their key on multiple devices and connect at the same time. Additional clients from one user will be given a random IP address when connecting.

##### Inter-Client Communication
Allow client-to-client communication.

##### Enable Debugging Output
Show verbose output for the server. This should not be enabled on a production server.

##### Enable VPN Client DNS Mapping
Map the vpn clients ip address to the .vpn domain such as example_user.example_org.vpn. A [custom dns server](https://github.com/pritunl/pritunl-dns) is run to support this feature. Clients should all use the vpn server address as the primary dns server, this will be the first host on the vpn network such as 192.168.100.1.

##### Routed IPv6 Firewall
When IPv6 with a routed subnet is used NAT will not be used and therefor the protections provided by NAT will also not be available. To replicate this protection stateful iptables rules are automatically added to allow incoming traffic only from established connections. The only exception made is for ICMP packets which are required for IPv6 to operate correctly.

##### Replication Count
Available only with Enterprise subscription. The number of hosts that the server will run on. If there is not enough hosts online to satisfy the replication count the server will still run on the available hosts and be in the online state.

##### Network Mode
Available only with Enterprise subscription. The network mode the vpn server will use. Tunnel is the default which uses tun adapters, bridged uses tap adapters. When bridged mode is used the server network must match the local network of a network interface on the host.

##### Network Start
Shown when Network Mode is set to Bridged. The starting address for vpn clients, the address range must be in the vpn servers network and should not be in use by any other devices on the network.

##### Network End
Shown when Network Mode is set to Bridged. The ending address for vpn clients, the address range must be in the vpn servers network and should not be in use by any other devices on the network.

## Debugging

Enabling debugging output will show more detailed information when the server runs, the server id can be shown by holding shift or ctrl and clicking the blue "Server" label.