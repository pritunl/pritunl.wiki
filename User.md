A user represents a client certificate that is generated using the CA certificate from the users organization.

## Settings

##### Name
Name of user.

##### Email
Optional email address of user. This will be used to set the Gravatar image for the user and for emailing the users configuration. If the user was created from single sign-on this value should not be changed.

##### Network Link
Network address to forward. When the user connects other vpn users will have access to the users network links local to the network link user.

##### DNS Forwarding Server
DNS server for forwarded dns requests.

##### DNS Forwarding Suffix
Suffix for dns forwarding. A user with a dns of `user.org.vpn` and a dns suffix of `node.consul` will forward the dns request `search.user.org.vpn` to `search.node.consul` via the dns forwarding server.

##### Bypass Secondary Authentication
Bypass all secondary authentication systems such as two factor authentication or Duo. Useful for server users.