---
title: "Using OPNsense with Jonaz"
date: 2025-11-06
author: "Theodoros Orfanidis"
tags: ["ipv6", "opnsense", "jonaz", "networking", "how-to"]
draft: false
---

I recently switched to [Jonaz](https://www.jonaz.nl/). As most Dutch ISPs, they
offer free choice of router. You need to contact support to switch their
modem/router to bridge mode and then you're ready to go. I've been using my own
hardware with [OPNsense](https://opnsense.org/), which has been a great
experience, so the plan was to continue using it with Jonaz. IPv4 came up
instantly, but IPv6... not so much.

[For the TL;DR, look at the end of the post.](#tldr-settings-for-jonas--opnsense)

## The setup & the problem

The installer connected the modem to the fiber and my existing router to the
first LAN port. This meant I could still use the internet, although behind a
double NAT.

I configured the WAN interface to use DHCP for IPv4 and sent an email to Jonaz
support to enable bridge mode. I quickly got IPv4 connectivity, so it was time
to tackle IPv6. After enabling IPv6 and setting the WAN interface to use DHCPv6,
I noticed I only received a GUA on the WAN interface. IPv6 pings from the router
to the WAN interface worked fine, as expected, but there was no prefix assigned,
so the LAN side only received ULA addresses.

After a bit of searching on the internet, I found people suggesting to play with
the options "Request prefix only" and "Send prefix hint" on the WAN interface.
The first option actually worked and I got a prefix assigned to the WAN
interface. The LAN side finally got IPv6 GUAs. But I still couldn't access the
IPv6 internet. A v6 ping would fail with `Destination unreachable: Source
address failed ingress/egress policy`.

## The discovery process

I spent a lot of time trying to figure out what was going on. I pasted logs into
ChatGPT and asked it to analyze the logs and provide suggestions. That didn't
completely solve the problem, but gave me some hints.

First finding was that there were 3 upstream DHCPv6 servers: one responding with
IA_NA (a single IPv6 address), and the other two handing out a prefix. My
enabling of "Request prefix only" basically ignored the DHCPv6 IA_NA response
and processed only one of the IA_PD responses.

Another finding was, when toggling the "Request prefix only" option, the default
IPv6 route was different when the WAN was getting an IPv6 address via DHCPv6
(but no prefix), than when I was only getting a prefix.

Additionally, I discovered a hidden SSID being broadcasted in the 5GHz band,
which I hadn't seen before. A quick look at the modem LEDs confirmed that the
5GHz band was enabled. 

I always try to assign a static private IP to my WAN interface, so I can access
the modem's web interface. So I went into the modem's settings and there I
confirmed that the 5GHz WiFi band was enabled, although the 2.4GHz band was
disabled. In addition to this, the mesh WiFi setting was also enabled. Then I
realized that the support agent mentioned that I should disable the WiFi on
their modem, but I didn't pay attention to it, as I expected that would happen
automatically when they enabled bridge mode.

Then I also checked the LAN IPv6 settings and there it was: DHCPv6 server and
Router Advertisement were both enabled:

![Modem IPv6 settings — DHCPv6 and RA enabled](zte-ipv6.png)

## The fix

Disabling the DHCPv6 server and Router Advertisement on the LAN configuration
fixed the issue. I also disabled all WiFi options to reduce any interference
with my own access points. Then a quick reset on WAN & LAN on OPNsense and
everything worked as expected:

1. The WAN interface got a IPv6 address and an IPv6 prefix.
2. The LAN interface and all connected devices also got a IPv6 address.
3. Clients finally had full IPv6 connectivity!

## TL;DR settings for Jonas & OPNsense

1. Disable WiFi, DHCPv6 and RA on the ISP modem
2. Configure WAN on OPNsense to DHCP (IPv4) and DHCPv6 (IPv6)
3. Configure DHCPv6 client on OPNsense to a /56 prefix delegation
4. Configure LAN on OPNsense to Static IPv4 (should be already configured) and Track Interface (IPv6)
5. Set the parent interface to WAN on the Track IPv6 interface section.
6. Optional set "Assign prefix ID" to any value, but 0 works fine if you don't have any VLANs to assign IPv6 addresses.
7. Everything should work now. You can test this at https://test-ipv6.run/
