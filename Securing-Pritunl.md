When security is critical the following steps should be taken to keep your Pritunl server as secure as possible. OpenVPN is one of the most secure vpn protocols and if all of the following steps are taken almost all network security issues can be avoided.

#### Block public access to the web console

The web console should not be accessible to the public internet. If single sign-on or key links are used the web console access should be limited to secure environments. Such as requiring users to download their keys at the office on the local network. If the Pritunl server is on a remote server use firewall rules to allow access only from the offices ip address. If remote access is needed consider white-listing the users ip address on the firewall or opening the firewall temporarily for users to download their keys.

#### Always use an external firewall

Avoid using software firewalls that exists on the same server as your Pritunl server such as iptables. Instead always use a firewall that is external to the server such as a hardware firewall or AWS security groups. Only the vpn ports should be open to the public internet.

#### Never email or transfer keys

The vpn keys should never be emailed or transferred from a computer. Always download the keys directly from the Pritunl server using temporary key links or single sign-on.

#### Use single sign-on with Google Apps

Single sign-on with Google Apps is the easiest and most secure way to provide keys to users. This will avoid potential security issues with emailing or sending temporary key links.

#### Use two-step authentication

Two-step authentication with the Google Authenticator app can provide an additional layer of security in the event that a key is compromised. Avoid emailing the two-step authenticator setup code, the QR code should be scanned directly from the temporary key link page or from the key view page with single sign-on.

#### Use secure encryption

Always use the AES 256bit cipher with a DH param size of at least 2048 bits. A 4096 bit DH param will provide the best security but can take several hours to generate, this process will only need to be done once.

#### Sign up for the mailing list

Join the mailing list using the link on the homepage and follow Pritunl on Twitter to be notified of Pritunl updates and any potential security notifications.

#### Block all public access to your networks

All ports for ssh, internal tools and any other internal services on your network should be blocked at the firewall. These services should always be accessed using the vpn connection.
