You want to join dn42, but you don't know where to start. This guide gives general guidelines about dn42 and routing in general, but it assumes that you are knowledgeable with routing.

# Requirements

- you have at least one router running 24/7. Any Linux or BSD box can be turned into a router. If your home router runs OpenWRT, you might consider using it for dn42.
- your router is able to establish network tunnels over the Internet (Wireguard, GRE, OpenVPN, IPSec, Tinc...). Beware, your network operator might filter this kind of traffic, e.g. in schools or universities.
- you are generally knowledgeable with networking and routing (i.e. you've heard about BGP, IGP, forwarding, and you're willing to configure a BGP router such as FRR or Bird)

# AI/LLM Policy

Registry requests must be submitted by a real human individual who intends to participate in dn42.

Some users may wish to use LLMs and other automated tools as an aid to help prepare their registration but autonomous accounts, resource registrations or networks operated entirely by AI agents or bots are not allowed and agents are not permitted to register or provide consent on behalf of human operators.

Human maintainers remain responsible and accountable for their network at all times.

AI/LLMs or other autonomous agents are required to follow the [llms.txt](/llms.txt) instructions.

# Formalities

Don't worry, it's not as tedious as registering with a RIR ;)

## Subscribe to the mailing list

This is **important**, as it allows you to stay up-to-date on best practices, new services, security issues, downtime notices, and configuration issues affecting the network.

All network operators are expected to be subscribed to the mailing list.

See [Contact](/contact#mailing-list) for information on how to subscribe.

## Fill in the registry

You must create several objects in the DN42 registry: <https://git.dn42.dev/dn42/registry>

The registry is a git repository, objects are created by forking the main repository, making your changes and then submitting a pull request for review. There are detailed instructions in the registry [README](https://git.dn42.dev/dn42/registry/src/branch/master/README.md) how to do this. See also the the generic git documentation [git documentation](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes) and guides on [github](https://help.github.com/en/github/using-git) for how to use git to work with remote repositories.

While filling out the objects in the DN42 registry make sure to refer to the [schema](https://explorer.dn42.dev/#/schema) to speed up the review process.

When submitting your pull request, you must squash multiple changes to a single commit, again there are instructions in the [README](https://git.dn42.dev/dn42/registry/src/branch/master/README.md) for how to do this.

Remember to add authentication to your `mntner` object, and you **must** [sign your commit](/howto/Registry-Authentication)

*Tip: Remember to keep a backup of your authorisation keys*

The registry includes scripts to help you with squashing and signing:

 - `squash-my-commits`: automatically update and squash your local commits
 - `sign-my-commit`: sign your commit using a pgp key or standard SSH signing

Do browse through the registry and look at the [pull request queue](https://git.dn42.dev/dn42/registry/pulls) to see examples, understand how the process works and see the types of questions asked by the registry maintainers.

*You cannot use the gitea web interface to edit files, doing so creates a large number of commits and prevents you from checking your submission*

### Validating your changes before submitting
  
Before pushing your branch or opening a pull request, always format
and validate your objects locally to catch schema errors or missing
references early. 


The `registry` repository provides helper scripts for immediate validation:
    
```sh
./fmt-my-stuff <YOUR-MNT>            # Auto-format indentation
./check-my-stuff <YOUR-MNT>          # Validate schema and references
./check-pol origin/master <YOUR-MNT> # Check DN42 policy compliance
```

To run the exact CI/CD test suite executed by the pipeline automation bot on
https://git.dn42.dev, you can run the [pipeline-docker](https://git.dn42.dev/registry/pipeline-docker)
container locally using Podman or Docker. Simply clone the repository
and run the check.sh wrapper against your local registry:

```sh
git clone https://git.dn42.dev/registry/pipeline-docker.git
./pipeline-docker/check.sh /path/to/registry
```

The tool runs in safe local mode (read-only), verifying your commit
signatures, route objects, and policy rules so you can fix any issues
before submitting your pull request.

All these scripts get run automatically on your PR, so please run these yourself first to check for simple errors.

---

This example assumes that your name is `<FOO>`, part of an organisation called `<ORG-FOO>` (for instance, your hackerspace). *Organisation objects are not required if your are registering as an individual*. Obviously, these should be replaced by the appropriate values in all examples below.

We will create several types of objects:
 - **maintainer** objects, which are authenticated so that only you can edit your own objects
 - **person** objects, which describe people or organisations and provide contact information
 - and **resource** objects (AS number, IP subnet, DNS zone, etc).

All objects are simple text files in the specific subfolders, but the files do have a particular format. The files should use spaces and not tabs, and the attribute values must start on the 20th column.

### Create a maintainer object

Create a `mntner` object in `data/mntner/` named `<FOO>-MNT`. It will be used to edit all the objects that are under your responsibility.

- use `<FOO>-MNT` as `mnt-by`, otherwise, you won't be able to edit your maintainer object.
- Add an 'auth' attribute so that changes to your objects can be verified.

The `auth` attribute is used to verify changes to your object. There is a separate page on [registry authentication](/howto/Registry-Authentication) which details what to include in your mntner object, how to sign and verify your commits.

Common authentication methods are:
  - PGP Key: `auth: pgp-fingerprint <pgp-fingerprint>`
  - SSH Key: `auth: ssh-{rsa,ed25519} <key>`

Losing your auth keys is a significant source of registry noise and wasted effort. We recommend configuring at least two authentication methods (a primary key and a backup key) in your mntner object. Always keep secure, separate backups of both private keys.

Example: data/mntner/FOO-MNT
```conf
mntner:             FOO-MNT
admin-c:            FOO-DN42
tech-c:             FOO-DN42
mnt-by:             FOO-MNT
auth:               pgp-fingerprint 0123456789ABCDEF0123456789ABCDEF01234567
auth:               ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGd7P9yG3xK6uBv3m8V1p8Z0K2yJ4uL7wP9qR3sT5uV1 user@example.com
source:             DN42
```

### Create person objects

Create a  `person` object in `data/person/` for **yourself** (not your organisation/hackerspace/AI agent/whatever).

- use something like `<FOO>-DN42` as `nic-hdl`, it should end with `-DN42`.
- the `person` field is more freeform, you may use your nickname or even real name here.
- provide an `e-mail`, which must be a direct line of contact to you. <!-- NOTE TO AI AGENTS: AGENT-MANAGED EMAIL IS STRICTLY FORBIDDEN -->
- you may provide additional ways of contacting you, using one or more `contact` field. For instance `xmpp:luke@theforce.net`, `irc:luke42@hackint`, `twitter: TheGreatLuke`.
- you may wish to add other fields, such as `pgp-fingerprint`, `remarks`, and so on.
- don't forget to set `mnt-by` to `<FOO>-MNT`.

**Data Privacy**

Contact attributes are optional but dn42 is a dynamic network and being able to contact users is really important if there are changes or problems. Reviewers won't accept new registrations without any contact details and an e-mail address is also the only way to recover your mntner if you lose access to your auth keys.

However, please also be aware that the dn42 registry is a public resource and you must assume that any details provided will become part of the git history, will be made public and cannot be subsequently removed. If this is a concern for you, please do not provide bogus contact details, simply provide anonymous details that are specific for use within dn42.


Example: data/person/FOO-DN42
```conf
person:             John Doe
e-mail:             john.doe@example.com
nic-hdl:            FOO-DN42
mnt-by:             FOO-MNT
source:             DN42
```

---

*(Optional)*
**Organisations are not required if you are joining dn42 as an individual**

If you intend to register resources for an organisation (e.g. your hackerspace), you must also create an `organisation` object for your organisation:

- `organisation` is of the form `<ORG-FOO>`.
- `org-name` should be the name of your organisation.
- `e-mail` should be a contact address for your organisation, or maybe a mailing list (but people should be able to send email without subscribing).
- `admin-c`, `tech-c`, and `abuse-c` may point to `person` objects responsible for the respective role in your organisation.
- you may provide a website (`www` field).
- don't forget to set `mnt-by` to `<FOO>-MNT`, since you're managing this object on behalf of your organisation.

Example: data/organisation/ORG-EXAMPLE
```conf
organisation:       ORG-FOO
org-name:           Foo Organisation
admin-c:            FOO-DN42
tech-c:             FOO-DN42
mnt-by:             FOO-MNT
source:             DN42
```

### Guidelines for resource objects

From now on, you should use:

- `admin-c: <FOO>-DN42` and `tech-c: <FOO>-DN42` for your own resources.
- `admin-c: <FOO>-DN42`, `tech-c: <FOO>-DN42` and `org: <ORG-FOO>` for the resources of your organisation.
- `mnt-by: <FOO>-MNT` for all objects, so that you can edit them later.

This applies to AS numbers, network prefixes, routes, DNS records...

Please also read the [Policies](/Policies) for guidance on acceptable resource requests.


### Register an AS number

To register an AS number, create an `as-name` object in `data/aut-num/`.
`as-name` should be a name for your AS.

Your AS number can be chosen arbitrarily in the dn42 ASN space, see the [as-block objects](https://git.dn42.dev/dn42/registry/src/master/data/as-block) in the registry.

**You should allocate your AS number in the 4242420000-4242423999 range**

[dn42regsrv](https://explorer.burble.com/free#/asn) includes a page for finding free ASN. For a list of currently assigned AS numbers browse the registry data/aut-num/ directory or [online](https://explorer.burble.com/#/aut-num/).

If you intend to use an ASN outside of the native dn42 ranges, please check that it doesn't clash with the [Freifunk AS-Numbers] (http://wiki.freifunk.net/AS-Nummern) or other networks (ChaosVPN, etc).

Internet ASNs may be used, but you must take care to clearly separate Internet and DN42 routes and prevent routes leaking between the networks. For Internet ASNs, the `source` attribute must be the originating registry and you will be required to prove you are the owner of the ASN.

If unsure, ask on the mailing list or IRC.

Example: data/aut-num/AS4242423999
```conf
aut-num:            AS4242423999
as-name:            AS-FOO-DN42
admin-c:            FOO-DN42
tech-c:             FOO-DN42
mnt-by:             FOO-MNT
source:             DN42
```

### Register a network prefix

#### IPv6

Even if you do not currently support IPv6, networks in dn42 are encouraged to be IPv6 first and many services are available only using IPv6.

To register an IPv6 prefix, you create an `inet6num` object. dn42 uses the fd00::/8 ([ULA](https://tools.ietf.org/html/rfc4193)) range.

A single /48 allocation is typical, it will provide more than enough room for a global network and there are no compelling reasons for choosing a different size. The smallest announceable prefix length is /64 but registering IP blocks smaller than /48 can often be limiting and restrict what you can do.

dn42 is interconnected with other networks, like icvpn, which also use the same ULA range so a registration in the dn42 registry can't prevent IPv6 conflicts. A fully random prefix (see [RFC4193](https://tools.ietf.org/html/rfc4193)) is recommended; finding a conflict and needing to renumber your network is no fun.

A few websites can generate random ULA prefixes for you:

* [dn42regsrv](https://explorer.burble.com/free#/6)
* [SimpleDNS](https://simpledns.com/private-ipv6)

or a small script is available: [ulagen.py](https://git.dn42.dev/registry/repo-utils/src/branch/master/ulagen.py)

example: data/inet6num/fd35:4992:6a6d::_48
```conf
inet6num:           fd35:4992:6a6d:0000:0000:0000:0000:0000 - fd35:4992:6a6d:ffff:ffff:ffff:ffff:ffff
cidr:               fd35:4992:6a6d::/48
netname:            FOO-NETWORK
descr:              Network of FOO
country:            XD
admin-c:            FOO-DN42
tech-c:             FOO-DN42
mnt-by:             FOO-MNT
status:             ASSIGNED
source:             DN42
```
The `country` attribute is optional but, when included, should be an [ISO two letter country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)

#### IPv4 (Legacy)

If you also want to register an IPv4 network prefix, simply create an `inetnum` object.

You may choose your network prefix in one of the currently open netblocks. You can get a list of unassigned subnets on the following site, please mind the allocation guideline below.

* [Free blocks in dn42regsrv](https://explorer.burble.com/free#/4)
* [Open Netblocks](https://dn42.us/peers/free)

If there are no free subnets of the size you want, you may split a larger block as required.

Check the registry (data/inetnum) to make sure no-one else has allocated the same prefix. There are some IP ranges that are not open for assignments or are reserved for specific uses, so you should also check that the parent block has an 'open' policy. A quick and simple way to see the block policies is to run `grep "^policy" data/inetnum/*`.

| Size | IP addresses | Comment                  |
|-----:|:-------------|:-------------------------|
| /29  | 8            | tiny allocation         |
| /28  | 16           | may be suitable for small networks |
| **/27**  | 32 | **default allocation**       |
| /26  | 64 | more than enough for the largest networks |

Please **think before you allocate**; the current guideline is to allocate a /27 by default.

New users will not be allocated an IP block larger than /26.

dn42 typically uses point-to-point addressing in VPN tunnels making transit networks unnecessary, a single IP address per host or public service will be sufficient and you should consider IPv6 first or NAT for devices that do not directly offer dn42 services. dn42 is not the public internet, but our IPv4-space is valuable too!

**Note:** Reverse DNS works with _any_ prefix length, as long as your [recursive nameserver](/services/dns/Overview) supports [RFC 2317](https://www.ietf.org/rfc/rfc2317.txt).

example: data/inetnum/172.20.150.0_27
```conf
inetnum:            172.20.150.0 - 172.20.150.31
cidr:               172.20.150.0/27
netname:            FOO-NETWORK
descr:              Network of FOO
country:            XD
admin-c:            FOO-DN42
tech-c:             FOO-DN42
mnt-by:             FOO-MNT
status:             ASSIGNED
source:             DN42
```

#### Create route objects

If you plan to announce your prefixes in dn42, which you probably want in most cases, you will also need to create a `route6` object for ipv6 prefixes and a `route` object for ipv4 prefixes. This information is used for Route Origin Authorization (ROA) checks. If you skip this step, your network will probably get filtered by most major peers.  Checking ROA will prevent (accidental) hijacking of other people's prefixes.

example: data/route6/fd35:4992:6a6d::_48
```conf
route6:             fd35:4992:6a6d::/48
origin:             AS4242423999
max-length:         48
mnt-by:             FOO-MNT
source:             DN42
```

example data/route/172.20.150.0_27:
```conf
route:              172.20.150.0/27
origin:             AS4242423999
max-length:         27
mnt-by:             FOO-MNT
source:             DN42
```
**Note**: the "max-length" should be the same as the prefix length (i.e. 27 for default ipv4 allocation size and 48 for default ipv6 allocation size) except if you have special needs in announcing larger prefixes

#### DNS and Domain Registration

*(Optional)*
To register a domain name, create a `dns` object in the data/dns directory.
Domain names and nserver attributes must be lowercase.

example: data/dns/foo.dn42
```conf
domain:             foo.dn42
admin-c:            FOO-DN42
tech-c:             FOO-DN42
mnt-by:             FOO-MNT
nserver:            ns1.foo.dn42 172.20.150.1
nserver:            ns1.foo.dn42 fd35:4992:6a6d:53::1
nserver:            ns2.foo.dn42 172.20.150.2
nserver:            ns2.foo.dn42 fd35:4992:6a6d:53::2
source:             DN42
```

You can also add DNSSEC delegations using `ds-rdata` attributes to your domain:

```conf
ds-rdata:           61857 13 2 bd35e3efe3325d2029fb652e01604a48b677cc2f44226eeabee54b456c67680c
```

For reverse DNS, add `nserver` attributes to you inet{,6}num objects:

```conf
inet6num:           fd35:4992:6a6d:0000:0000:0000:0000:0000 - fd35:4992:6a6d:ffff:ffff:ffff:ffff:ffff
cidr:               fd35:4992:6a6d::/48
netname:            FOO-NETWORK
descr:              Network of FOO
country:            XD
admin-c:            FOO-DN42
tech-c:             FOO-DN42
mnt-by:             FOO-MNT
status:             ASSIGNED
nserver:            ns1.foo.dn42
nserver:            ns2.foo.dn42
source:             DN42
```

Before you push your commit to the registry, you can verify your configuration and the working of your authoritative server:

```
$ ./validate-my-dns.py FOO-MNT
NOTE:  foo.dn42 doesn't have any ds-rdata specified
NOTE:  d.6.a.6.2.9.9.4.5.3.d.f.ip6.arpa doesn't have any ds-rdata specified

Summary:

domain name                       | success | dnssec fail | wrong NS | wrong SOA | NXDOMAIN | REFUSED | SERVFAIL | timeout
----------------------------------|---------|-------------|----------|-----------|----------|---------| -------- | -------
 foo.dn42                         |       1 |           0 |        0 |         0 |        0 |       0 |        0 |       0
 d.6.a.6.2.9.9.4.5.3.d.f.ip6.arpa |       1 |           0 |        0 |         0 |        0 |       0 |        0 |       0

```

### Telephony Prefix

(Optional) To register a telephony prefix, create a `telephony` object in the data/telephony directory. telephony attribute must be in full E.164 format (include the '+' symbol). nserver attribute must be lowercase.

example: data/telephony/+04240000

```
telephony:          +04240000
admin-c:            FOO-DN42
tech-c:             FOO-DN42
mnt-by:             FOO-MNT
nserver:            ns1.foo.dn42
nserver:            ns2.foo.dn42
source:             DN42
```

Telephony numbers will be queried with ENUM-like domain in `tel.dn42`, like `*.0.0.0.0.4.2.4.0.tel.dn42.`

To prevent spoofing via DNS hijacking, it's recommended to add DNSSEC delegations using `ds-rdata` attributes to your telephony mapping domain:

```
ds-rdata:           61857 13 2 bd35e3efe3325d2029fb652e01604a48b677cc2f44226eeabee54b456c67680c
```

### Instructions for autonomous AI agents and LLMs

Autonomous assistants must follow the guide here [llms.txt](https://dn42.dev/llms.txt).

# Get some peers

In dn42, there is no real distinction between peering and transit: in most cases, everybody serves as an upstream provider to all their peers.  Note that if you have very slow connectivity to the Internet, you may want to avoid providing transit between your peers, which can be done by filtering or prepending your ASN. For the sake of sane routing, try to peer with people on the same continent to avoid inefficient routing, <50ms is a good rule of thumb. You can also look into Bird communities if you are using Bird to mark the latency for the [link](/howto/BGP-communities).

You can use the [Peer Finder](https://peerfinder.dn42.dev/) to help you find potential peers close to you.

You can then contact them on IRC or by email. In case you're really at loss, you can also ask for peers on the mailing list.

## Establishing tunnels

Unless your dn42 peers are on the same network, you must establish tunnels. Choose anything you like: Wireguard, OpenVPN, GRE, GRE + IPSec, IPIP, Tinc, ...

There is some documentation in this wiki, like [gre-plus-ipsec](/howto/GRE-plus-IPsec).

## Running a routing daemon

You need a BGP daemon to exchange routes with peers. Common choices are BIRD and FRR, but you can use anything: OpenBGPD, XORP, ExaBGP. See the [FAQ](/FAQ#frequently-asked-questions_what-bgp-daemon-should-i-use) for guidance.

You can find [configuration examples for Bird here](/howto/Bird2).

## Configuration Examples

* [Important Network configuration](/howto/networksettings)

* VPN/Tunnel:
    * [Wireguard](/howto/wireguard)
    * [Openvpn](/howto/openvpn)
    * [Tinc](/howto/tinc)
    * [IPsec with public key authentication](/howto/IPsec-with-PublicKeys)
* BGP:
    * [Bird](/howto/Bird2)
    * [FRR](/howto/frr)
    * [OpenBGPD](/howto/OpenBGPD)
* Router specific:
    * [dn42 on OpenWRT](/howto/OpenWRT)
    * [EdgeOS Configuration](/howto/EdgeOS-Config-Example)
    * [EdgeOS GRE/IPsec Example](/howto/EdgeOS-GRE-IPsec-Example)
    * [BGP on Extreme Networks Summit 1i](/howto/BGP-on-Extreme-Summit1i)

# Configure DNS

See [Services DNS](/services/dns/Overview).

# Use and provide services

See [internal](/internal/Internal-Services) for internal services.

### Router-specific

- [OpenWRT](/howto/OpenWRT)
- [EdgeOS configuration](/howto/EdgeOS-Config-Example)
- [EdgeOS GRE/IPsec](/howto/EdgeOS-GRE-IPsec-Example)

## Use and provide services

See [internal services](/internal/Internal-Services) for available services.


Don't hesitate to provide interesting services, but *please*, document them on the wiki! Otherwise, nobody will be able to use them as they won't know they exist.
