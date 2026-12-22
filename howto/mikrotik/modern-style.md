This page is a scratchpad for a fully modernised (2026) config running on the latest version of RouterOS (7.22.1). The BGP neighbors use IPv6 link-local addresses on a WireGuard tunnel. They can exchange IPv6 routes only, or both IPv4 and IPv6 routes if both peers support IPv4 with an IPv6 next hop.


Wireguard tunnel setup
====

Wireguard seems to be the most popular option for peering now, so we'll use that. The first step is to setup a Wireguard interface for a tunnel. You need to setup a dedicated Wireguard interface for each peer because the Wireguard daemon uses the (static, equal for all peers) `allowed-address` list and not the OS routing table to decide which peer to send packets to.

For the sake of this example we'll pretend we're peering with Kioubit, one of the most-connected and easiest to connect-with systems on DN42.

Create the interface
----

We have to do this first so we can gather the connection details, which will be used to setup the peering.

The standard port for Wireguard listeners is 51820, but you can use anything you like. An MTU of 1420 is recommended to avoid fragmentation and firewall issues.

```
/interface wireguard
add name=DN42-KIOUBIT listen-port=51820 mtu=1420
```

Without any extra parameters, it'll automatically generate a new private and public key for you. Grab the public key, you'll need that to setup your peering connection.
```
/interface/wireguard/print where name="DN42-KIOUBIT"

[furinkan@helian] > /interface/wireguard/print where name="DN42-KIOUBIT"       
 0  R name="DN42-KIOUBIT" mtu=1420 listen-port=51820 public-key="mGRGoKPl6fRffzUovFp/8AoOtHjCrWeEMN9/9NsVp2Q="
```

Exchange connection parameters
----

If connecting to a system with a self-serve automatic peering interface, now is the time to use it.

You will need:
* Your AS number
* Your public IP address that they can connect to
* Your listening port for Wireguard, eg. 51820 as above
* Your public key for your Wireguard interface
* An IPv4 address for your local end of the tunnel, this is often an address in your DN42 address allocation, but can also be any private-range address like 192.168.x.x; however this may be optional if you use...
* An IPv6 address for your local end of the tunnel. Unlike IPv4, it's possible to use a pure link-local address, like `fe80::1234`
* Which route families the peer will exchange, and whether both ends support Extended Next Hop if you want to carry IPv4 routes with an IPv6 next hop

You will receive:
* Their AS number
* Their public IP address and port to use for the wireguard connection
* Their Wireguard public key
* The IPv4 and/or IPv6 address for the remote end of the tunnel

Add the Wireguard peer
----

```
/interface wireguard peers
add name=DN42-KIOUBIT interface=DN42-KIOUBIT endpoint-address=<THEIR_PUBLIC_ADDRESS> endpoint-port=<THEIR_WIREGUARD_PORT> public-key="<THEIR_WIREGUARD_PUBLIC_KEY>" allowed-address=fd00::/8,fe80::/10,172.20.0.0/14
```

At this point the tunnel should come up on its own, assuming the other end is already configured. However, it's not useful yet without an IP address attached to it.

Add an IP address to your end of the tunnel
----

Once the tunnel is established you will need an address at each end of the link for routing to work. In this Kioubit example we only need an IPv6 address, because we can route IPv4 traffic between IPv6 BGP peers.

Kioubit is using fe80::ade0 on the remote end of the tunnel. We also chose a link-local address for our end of the tunnel, it's `fe80::` plus the last four digits of our AS number. You'll notice that the remote address does not need to be adjacent at all - this is the beauty of IPv6 link-local addressing.
```
/ipv6 address
add address=fe80::2762/128 interface=DN42-KIOUBIT advertise=no
```

**⚠ Note: as of 7.23.2, there seems to be a bug when reusing the same link-local address on multiple tunnels. TCP seems to work fine, but RouterOS will route all responses to ICMP pings through the first tunnel which has that link-local address assigned!**

If you're using an IPv4 address, you can attach it to the loopback interface. This allows the address to be reused for multiple peering connections, without being "owned" by any of the wireguard interfaces.
```
/ip/address
add address=172.31.254.254 interface=lo
```

Test connectivity
----

You should be able to ping the remote end of the tunnel now. If so, packets can make it there and back, correctly routed. Notice that we're appending the interface name to the IP address. This is necessary for IPv6 link-local addresses because the system doesn't know which interface to send the pings out of.
```
[furinkan@helian] > ping fe80::ade0%DN42-KIOUBIT
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 fe80::ade0                                 56  64 133ms383us echo reply
    1 fe80::ade0                                 56  64 136ms229us echo reply
    sent=2 received=2 packet-loss=0% min-rtt=133ms383us avg-rtt=134ms806us max-rtt=136ms229us
```

If you're using IPv4 inside the tunnel, it'll look something like this:
```
[furinkan@helian] > ping 172.20.53.105%DN42-KIOUBIT
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 172.20.53.105                              56  64 133ms544us
    1 172.20.53.105                              56  64 131ms672us
    2 172.20.53.105                              56  64 133ms521us
    sent=3 received=3 packet-loss=0% min-rtt=131ms672us avg-rtt=132ms912us max-rtt=133ms544us
```

Notice that we specified the egress interface again, you don't normally do this with IPv4 addresses. The router doesn't know how to get to the destination because it doesn't belong to a known subnet - it doesn't have a route!

We'll add a static route to fix this:
```
/ip route
add dst-address=172.20.53.105/32 gateway=DN42-KIOUBIT

[furinkan@helian] > ping 172.20.53.105
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 172.20.53.105                              56  64 131ms152us
    1 172.20.53.105                              56  64 131ms128us
    sent=2 received=2 packet-loss=0% min-rtt=131ms128us avg-rtt=131ms140us max-rtt=131ms152us
```

That's better. Now we're ready for some BGP peering.


Setup BGP
====

We'll create an instance for DN42, some basic route filters for security, a template to hold common DN42 peering settings, then finally the actual peering connection.

Instance
----

An important part of the routing protocols is your router's ID, a 32-bit value usually written like an IPv4 address. It's common convention to use your router's IP address as the router ID, so we'll do that here too. I've picked the highest IP address in our IPv4 allocation as the router's IP, which we'll also use as the router's ID.

This gives a text label to our router ID:
```
/routing id
add id=172.22.124.62 name=my-DN42-router select-dynamic-id=""
```

Create the BGP instance, which will identify itself with your AS number:
```
/routing bgp instance
add as=424242<YOUR_ASN> name=DN42 router-id=my-DN42-router
```

Route filters
----

Filters are necessary to prevent other people from hijacking our routing table. A malicious peer could send routes that override your default route to public internet services like Google, government services, your online banking, etc.

These rules are reasonably tight, you can tighten or relax them as desired. [Interconnected networks'](/Interconnections) IPv4 ranges are included as well, if you don't want then you can ignore that rule.
```
/routing filter rule
add chain=dn42-in comment="reject prefixes clashing with home network" disabled=no rule="if (dst in 192.168.0.0/16 && dst-len >= 16) { reject }"
add chain=dn42-in comment="reject v4 auto-addressing prefixes" rule="if (dst in 169.254.0.0/16 && dst-len >= 16) { reject }"
add chain=dn42-in comment="accept DN42 v4 prefixes" disabled=no rule="if (dst in 172.20.0.0/14) { accept }"
add chain=dn42-in comment="accept DN42 interconnected network v4 prefixes" disabled=no rule="if (dst in 10.0.0.0/8) { accept }"
add chain=dn42-in comment="accept DN42 and interconnected v6 prefixes" disabled=no rule="if (dst in fd00::/8) { accept }"
```

**Broad export example, not an own-prefix-only filter:** `dn42-out` below accepts whole address ranges. With the redistribution shown later, even a local subnet inside `10.0.0.0/8` could be advertised. If you only intend to announce your own prefixes, do not use this chain as written.

```
/routing filter rule
add chain=dn42-out comment="don't advertise our home network" rule="if (dst in 192.168.0.0/16 && dst-len >= 16) { reject }"
add chain=dn42-out comment="don't advertise v4 auto-addressing prefixes" rule="if (dst in 169.254.0.0/16 && dst-len >= 16) { reject }"
add chain=dn42-out comment="tag my prefixes with community" disabled=no rule="if ( dst in 172.20.0.0/14 && bgp-communities-empty ) { append bgp-communities DN42-communities; }"
add chain=dn42-out comment="advertise DN42 v4 prefixes" disabled=no rule="if (dst in 172.20.0.0/14) { accept }"
add chain=dn42-out comment="advertise DN42 interconnected network v4 prefixes" disabled=no rule="if (dst in 10.0.0.0/8) { accept }"
add chain=dn42-out comment="tag my IPv6 prefixes with community" disabled=no rule="if ( dst in fd00::/8 && bgp-communities-empty ) { append bgp-communities DN42-communities; }"
add chain=dn42-out comment="advertise DN42 and interconnected v6 prefixes" disabled=no rule="if (dst in fd00::/8) { accept }"
```

Connection template
----

Create a template with the common BGP settings used for DN42:
```
/routing bgp template
add as=424242<YOUR_ASN> input.filter=dn42-in name=DN42-thighhighs output.filter-chain=dn42-out .redistribute=connected,bgp routing-table=main
```

This template leaves `afi` to each peer connection: one peer may exchange only IPv6 routes while another exchanges both IPv4 and IPv6. The example also omits `multihop=yes` because the BGP neighbors are on the same WireGuard link. Use multihop if you reach the BGP neighbor through another router, not just because the WireGuard packets cross the Internet.

Create an address list containing your DN42 subnet allocation:

```
/ipv6 firewall address-list
add address=YOUR_ALLOCATED_SUBNET/MASK list=DN42_allocated_v6
```

Before enabling the peer
----

* If the peer needs to initiate WireGuard, allow UDP to the tunnel's listen port on the WAN interface. Restrict that rule to the peer's public address if it is stable. Inside the tunnel, allow BGP (TCP/179) to the router from the agreed neighbor address on that WireGuard interface. Peering does not require adding the tunnel to a trusted LAN list or opening WinBox, SSH or the API to the peer.
* For a non-transit session, prepare an outbound filter that accepts only the exact registered prefixes you intend to originate, then rejects everything else. Set the connection's `output.filter-chain` to that chain **before** enabling it. WireGuard's `allowed-address` selects tunnel traffic; it does not filter BGP announcements.

Add a peer connection
----

For each tunnel, you need to add a BGP connection to the respective peer's BGP server, and bind it to the respective link-local addresses:

Choose the address families on the connection:

* IPv6 only: use `afi=ipv6`, as in the example below.
* IPv4 and IPv6 on the same session: use `afi=ip,ipv6` instead. For IPv4 routes with an IPv6 next hop, both ends need [Extended Next Hop](https://www.rfc-editor.org/rfc/rfc8950). The WireGuard peer's `allowed-address` must also cover the IPv4 traffic you intend to carry. Setting `afi` does not originate an IPv4 prefix.

```
/routing bgp connection
add afi=ipv6 as=424242<YOUR_ASN> disabled=no input.filter=dn42-in instance=DN42 local.address=fe80::2762%DN42-KIOUBIT .role=ebgp name=iedon output.filter-chain=\
    dn42-out .network=DN42_allocated_v6 .redistribute=connected,static,bgp remote.address=<THEIR_IPV6_PEER_ADDRESS>%DN42-KIOUBIT/128 .as=424242<THEIR_ASN> templates=DN42-thighhighs
```

Preferred Source Address
----

By default, the router's own outgoing traffic will use the respective tunnel's address, which is link-local and so won't get routed. You can give your router an address from your allocation by assigning it to an existing interface or by creating an empty bridge. Then you need to **replace the `accept` filter** in the `dn42-in` filter in order to set the the preferred address for all routes:

```
/interface/bridge
add name=dn42-dummy
/ipv6/address
add address=<YOUR_ALLOCATED_SUBNET>::1/64 advertise=no interface=dn42-dummy
/routing/filter/rule
add chain=dn42-in comment="set source address and accept" rule=\
    "if (dst in fd00::/8) { set pref-src <YOUR_ALLOCATED_SUBNET>::1; accept }"
```

However, this will *not* affect ICMP errors generated by the router on Wireguard tunnels (those errors that make it show up in a traceroute). To fix traceroute, you also **need to add the ULA address to each tunnel**:

```
/ipv6/address
add address=<YOUR_ALLOCATED_SUBNET>::1/128 advertise=no interface=DN42-KIOUBIT
```

Check the session and the traffic
----

1. After sending traffic, check `last-handshake` under WireGuard → Peers. A recent handshake tells you the tunnel is up; it does not tell you whether BGP is up.
2. Run `/routing/bgp/session/print detail`. Find the expected remote ASN and the `E` (established) flag. Compare `local.afi` and `remote.afi` with the families you agreed on. For IPv4 with an IPv6 next hop, also check for the `enhe` capability.
3. On RouterOS versions with the advertisements menu, run `/routing/bgp/advertisements/print where peer="<SESSION_NAME>"`, using the name from the session list. For a non-transit peer, the list should match your intended announcements exactly: no default route, internal subnet or route learned from another peer. If sent routes aren't retained locally, ask the peer what they receive from your ASN.
4. Pick a DN42 service and check the longest active route to its address in the client's routing table on the router. Its `immediate-gw` should point through the intended tunnel. From the client, try the service by IP (for example, `dig @<SERVER_IP> <SERVED_ZONE> SOA +norecurse` against an authoritative DNS server). If you agreed on both families, repeat with an IPv4 and an IPv6 destination.