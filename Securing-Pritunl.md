When security is critical the following steps should be taken to keep your Pritunl server as secure as possible. OpenVPN is one of the most secure vpn protocols and if all of the following steps are taken almost all network security issues can be avoided.

#### Block public access to the web console

The web console should not be accessible to the public internet. If single sign-on or key links are used the web console access should be limited to secure environments. Such as requiring users to download their keys at the office on the local network. If the Pritunl server is on a remote server use firewall rules to allow access only from the offices ip address. If remote access is needed consider white-listing the users ip address on the firewall or opening the firewall temporarily for users to download their keys.

#### Always use an external firewall

Avoid using software firewalls that exists on the same server as your Pritunl server such as iptables. Instead always use a firewall that is external to the server such as a hardware firewall or AWS security groups. Only the vpn ports should be open to the public internet.

#### Never email or transfer keys

The vpn keys should never be emailed or transferred from a computer. Always download the keys directly from the Pritunl server using temporary key links or single sign-on.

#### Use single sign-on with Okta or Duo

Single sign-on with Okta is the easiest and most secure way to authenticate users by requiring users to permit key downloads and vpn connections with the Okta mobile app. Alternatively Duo can be used alone or in combination with another single sing-on service. This will avoid potential security issues with emailing or sending temporary key links and will also provide an additional layer of security in the event that a key is compromised.

#### Use secure encryption

Always use the AES 256bit cipher with a DH param size of at least 2048 bits. A 4096 bit DH param will provide the best security but can take several hours to generate, this process will only need to be done once.

#### Sign up for the mailing list

Join the mailing list using the link on the homepage and follow Pritunl on Twitter to be notified of Pritunl updates and any potential security notifications.

#### Block all public access to your networks

All ports for ssh, internal tools and any other internal services on your network should be blocked at the firewall. These services should always be accessed using the vpn connection.

#### Always use a password on the MongoDB server

It is important to consider that with most configurations the vpn users will have NAT'd access to the same network that contains the MongoDB server for Pritunl. If you are running an Enterprise cluster with a separate MongoDB database and the vpn users are given access to that same network the users will have access to the MongoDB database. Often it is the intention to give the vpn users access to all the servers on the local network but if it isn't necessary for the users to access the Pritunl MongoDB database adding a password will prevent an unnecessary risk.