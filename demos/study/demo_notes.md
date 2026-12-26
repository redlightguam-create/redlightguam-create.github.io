## DNS records

DNS translates names into addresses. An A record maps a hostname to an IPv4 address. An AAAA record maps a hostname to an IPv6 address. A CNAME record points one name at another name.

## TCP and UDP

TCP sets up a connection with a three-way handshake and resends lost data. UDP sends datagrams without a handshake or delivery guarantee. DNS lookups normally use UDP port 53.

## Subnetting

A subnet mask separates the network portion of an address from the host portion. A /24 network has 256 addresses, and 254 of them are usable by hosts in a traditional subnet.

## Zero trust

Zero trust means never assuming a request is safe because of where it comes from. Every request is verified explicitly, access is limited to the least privilege needed, and the design assumes a breach has already happened.

## Linux permissions

Linux file permissions are set for the owner, the group, and everyone else. The mode 640 lets the owner read and write, lets the group read, and gives everyone else no access.

## Network security groups

An Azure network security group filters traffic with allow and deny rules. Rules are processed in priority order, and lower numbers are processed first. Once traffic matches a rule, processing stops.
