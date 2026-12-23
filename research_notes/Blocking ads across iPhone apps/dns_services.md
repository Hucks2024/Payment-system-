# Encrypted DNS services for ad blocking in all iPhone apps via an iOS profile (state at 23 December 2026)

Evidence labels: **[read]** = the source text was opened and read. **[search]** = seen only as a search-tool summary; the page itself was blocked by this session's network policy, so treat as needing a check. No resolver could be queried live from this session: endpoint lists are documented, not tested.

## Which services are still operating, and how do they compare?

### Takeaway
Mullvad's public DNS (closed 2 Nov 2026) and dns0.eu are gone, and Quad9 does not block ads. The realistic no-account choices are AdGuard public DNS and Control D's free resolvers, particularly the HaGeZi ones. NextDNS, Control D paid and AdGuard private DNS need an account; NextDNS free silently stops filtering after 300,000 queries a month.

### Cited Findings

| Service | Status | Ad blocking / lists | Cost and limit | Logging / jurisdiction |
|---|---|---|---|---|
| AdGuard public DNS | Operating | AdGuard DNS filter (own composite) | Free, no account, no monthly cap found | Aggregate stats plus 24 h database of requested domains; Cyprus |
| AdGuard private DNS | Operating | Choice of lists, incl. HaGeZi Normal to Ultimate | Free 300k queries/mo; Personal about $2.49/mo [search] | Per-account logs |
| Control D free | Operating | p2 (malware + ads) or HaGeZi Light to Ultimate; OISD also reported | Free, no account | Free resolvers reported to retain nothing; company Canadian (background knowledge, not checked) |
| Control D paid | Operating | Custom, HaGeZi | $3/mo or $30/yr; $6/mo or $60/yr [search] | Account logs |
| NextDNS | Operating | Choice of many lists | Free to 300k/mo; $1.99/mo or $19.90/yr [search] | User-set retention, can be disabled |
| Mullvad public DNS | **Shut 2 Nov 2026** | n/a | n/a | n/a |
| dns0.eu | **Shut** | n/a | n/a | n/a |
| Quad9 | Operating, except France | Malware only, no ads | Free | No IPs recorded; Swiss foundation |
| DNS4EU "noads" | Operating | Ads + malware; list undisclosed in sources seen | Free | IPs anonymised before logging [search]; Czech-led, EU co-funded |
| HaGeZi DNS | Operating | HaGeZi Pro + TIF | Free, rate-limited | No per-client query log; one private person, servers in Germany/Finland |

- Mullvad [read]: "Our public encrypted DNS servers were shut down on November 2, 2026", and its .mobileconfig files no longer work. Its adblock/base/extended/all endpoints must not be used. — [mullvad/dns-blocklists](https://github.com/mullvad/dns-blocklists). Blocking inside the Mullvad VPN continues, using OISD small, AdGuard, and some HaGeZi lists. — [same](https://github.com/mullvad/dns-blocklists)
- dns0.eu [search]: discontinued for lack of funds; it pointed users to DNS4EU or NextDNS. — [Techzine](https://www.techzine.eu/news/privacy-compliance/135590/dns0-eu-shuts-down-due-to-lack-of-funds)
- Quad9 [read]: provides phishing/spyware protection and no censoring component. — [AdGuard provider list](https://github.com/AdguardTeam/KnowledgeBaseDNS/blob/master/docs/general/dns-providers.md). A maintained profile collection tags it *malware* only. — [paulmillr/encrypted-dns](https://github.com/paulmillr/encrypted-dns). It stopped serving France on 24 Nov 2026 [search]. — [TorrentFreak](https://torrentfreak.com/quad9-exits-france-as-expired-piracy-order-lingers-at-google-and-isps/)
- DNS4EU [read]: the variant is described as hiding "website and in-app ads". — [AdGuard provider list](https://github.com/AdguardTeam/KnowledgeBaseDNS/blob/master/docs/general/dns-providers.md). One site claims it has been off in France since 24 Nov 2026 [search, uncorroborated]. — [edv-donner](https://edv-donner.de/en/knowledge/public-dns-servers-compared/)
- AdGuard's public servers use the AdGuard DNS filter, built from AdGuard Base, Tracking Protection, Mobile Ads, EasyList and EasyPrivacy [read]. — [AdGuardSDNSFilter](https://github.com/AdguardTeam/AdGuardSDNSFilter)
- AdGuard logging [read]: aggregate metrics and "the database of domains requested within the last 24 hours". Control D: "Free resolvers do not retain any data". — [Privacy Guides source](https://github.com/privacyguides/privacyguides.org/blob/main/docs/dns.md)
- AdGuard jurisdiction [search]: Adguard Software Limited, Limassol, Cyprus; founded in Moscow in 2009. — [Wikipedia](https://en.wikipedia.org/wiki/AdGuard). The paulmillr profile labels the AdGuard server location as Russia [read], which conflicts. — [profile](https://github.com/paulmillr/encrypted-dns/blob/master/profiles/adguard-default-https.mobileconfig)
- NextDNS [read]: after 300,000 queries in a month "all filtering, logging, and other account-based functionality are disabled" but DNS keeps resolving. Logging is on by default with an account and can be turned off. — [Privacy Guides source](https://github.com/privacyguides/privacyguides.org/blob/main/docs/dns.md). Price [search]. — [bitdoze review](https://www.bitdoze.com/nextdns-review/)
- NextDNS's no-account public resolvers are non-filtering, so they are useless for ads [read]. — [AdGuard provider list](https://github.com/AdguardTeam/KnowledgeBaseDNS/blob/master/docs/general/dns-providers.md)
- Control D prices [search, vendor page]. — [Control D pricing guide](https://controld.com/blog/control-d-pricing-guide/). AdGuard private price [search, secondary]. — [dnsbenchmark.app](https://dnsbenchmark.app/blog/adguard-dns-vs-nextdns-vs-controld-2026/)
- **Breakage** (HaGeZi's own ratings, not measured rates) [read]: Light minimal, Normal low, Pro low to moderate, Pro++ moderate, Ultimate high. Normal is "the default for unattended setups with no admin around to unblock things"; Pro is for setups with someone nearby who can unblock. — [HaGeZi FAQ](https://github.com/hagezi/dns-blocklists/blob/main/FAQ.md)

### Inferences
- NextDNS free is a poor silent default: ads would come back mid-month with no visible fault on the phone.
- With no-account resolvers the owner cannot allowlist one broken domain. The only fix is to switch the profile off or use a milder one, which favours AdGuard or HaGeZi Normal over Pro++/Ultimate.
- HaGeZi DNS and similar one-person services are good quality but fragile as a default for someone non-technical. Two well-known free services closing shows this risk is real.

### Gaps
- Provider sites (AdGuard, Control D, NextDNS, DNS4EU, Quad9, Mullvad, OISD) were not reachable, so prices, privacy policies and uptime were not confirmed at source.
- No reliable app-by-app breakage data was found for any provider.

## What are the exact DoH URLs and bootstrap IPs for no-account options?

### Takeaway
The current AdGuard URL is correct. The best documented alternative is Control D's HaGeZi set, which publishes both DoH URLs and four IPs per tier.

### Cited Findings

| Option | DoH URL | DoT name | IPv4 | IPv6 |
|---|---|---|---|---|
| AdGuard default | `https://dns.adguard-dns.com/dns-query` | `dns.adguard-dns.com` | 94.140.14.14, 94.140.15.15 | 2a10:50c0::ad1:ff, 2a10:50c0::ad2:ff |
| AdGuard family | `https://family.adguard-dns.com/dns-query` | `family.adguard-dns.com` | 94.140.14.15, 94.140.15.16 | 2a10:50c0::bad1:ff, 2a10:50c0::bad2:ff |
| Control D p2 (malware + ads) | `https://freedns.controld.com/p2` | `p2.freedns.controld.com` | 76.76.2.2 | not listed in source |
| Control D HaGeZi Light | `https://freedns.controld.com/x-hagezi-light` | `x-hagezi-light.freedns.controld.com` | 76.76.2.37, 76.76.10.37 | 2606:1a40::37, 2606:1a40:1::37 |
| Control D HaGeZi Normal | `https://freedns.controld.com/x-hagezi-normal` | `x-hagezi-normal.freedns.controld.com` | 76.76.2.40, 76.76.10.40 | 2606:1a40::40, 2606:1a40:1::40 |
| Control D HaGeZi Pro | `https://freedns.controld.com/x-hagezi-pro` | `x-hagezi-pro.freedns.controld.com` | 76.76.2.41, 76.76.10.41 | 2606:1a40::41, 2606:1a40:1::41 |
| Control D HaGeZi Pro++ | `https://freedns.controld.com/x-hagezi-proplus` | `x-hagezi-proplus.freedns.controld.com` | 76.76.2.42, 76.76.10.42 | 2606:1a40::42, 2606:1a40:1::42 |
| DNS4EU ads + malware | `https://noads.joindns4.eu/dns-query` | `noads.joindns4.eu` | 86.54.11.13, 86.54.11.213 | 2a13:1001::86:54:11:13, 2a13:1001::86:54:11:213 |
| HaGeZi DNS (Nuremberg, Pro + TIF) | `https://wurzn.hagezi.org/dns-query` | `wurzn.hagezi.org` | 159.69.155.94 | 2a01:4f8:1c1c:d363::1 |

- AdGuard, Control D p2 and DNS4EU rows [read]. — [AdGuard provider list](https://github.com/AdguardTeam/KnowledgeBaseDNS/blob/master/docs/general/dns-providers.md)
- Control D HaGeZi and HaGeZi DNS rows [read]. — [HaGeZi README](https://github.com/hagezi/dns-blocklists)
- A third-party AdGuard profile with these same four IPs in `ServerAddresses` exists, but uses the older hostname `dns.adguard.com` [read]. — [paulmillr profile](https://github.com/paulmillr/encrypted-dns/blob/master/profiles/adguard-default-https.mobileconfig)
- Without `ServerAddresses`, the device first looks up the resolver's hostname over unencrypted DNS [read]. — [paulmillr/encrypted-dns](https://github.com/paulmillr/encrypted-dns)

### Inferences
- Include all listed IPv4 and IPv6 addresses in `ServerAddresses`; the IPv6 entries matter on IPv6-only cellular networks.

### Gaps
- The Control D HaGeZi table comes from the list author, not a Control D page. Its Do53 IPs are assumed to serve DoH too; confirm by installing on a phone.
- Control D's OISD endpoint was only seen in a search summary (76.76.2.32, "OISD Full"), with no confirmed DoH URL. Do not ship it unverified.

## What do independent tests say about blocking strength?

### Takeaway
No rigorous independent head-to-head was found. A small list comparison run for these notes puts AdGuard's filter and HaGeZi Normal close together on mobile ad networks, with HaGeZi Pro ahead mainly on trackers and analytics.

### Cited Findings
- **Own check, 23 Dec 2026 (list contents only, not live resolvers).** 57 hand-picked ad, attribution and analytics hostnames common in mobile apps were matched against the current published lists. Listed: AdGuard DNS filter 45, HaGeZi Light 48, Normal 48, Pro 52, Pro++ 55. — [AdGuard filter](https://github.com/AdguardTeam/AdGuardSDNSFilter/tree/gh-pages/Filters), [HaGeZi lists](https://github.com/hagezi/dns-blocklists)
  - All five covered the tested Google (doubleclick/syndication), AppLovin, Unity, Vungle, InMobi, Chartboost, Pangle, Mintegral and `an.facebook.com` hosts.
  - Only HaGeZi Light/Normal and up had `ironsrc.mobi`, `ads.tiktok.com`, `ads.yahoo.com` and `api2.amplitude.com`. Only AdGuard and Pro++ had `c.amazon-adsystem.com`.
  - Pro added `events.appsflyersdk.com`, Firebase logging, Bugsnag and Sentry, which are analytics or crash reporting and do not show ads.
  - Weak evidence: small, unweighted, chosen by the researcher; exceptions and CNAME handling can change live results.
- Privacy Guides forum benchmark [search]: AdGuard DNS 79/100 on d3ward and 64/100 on adblock-tester; Control D Free beat its paid version. About 2.5 years old, web test pages rather than iPhone apps. — [thread](https://discuss.privacyguides.net/t/adblock-dns-blocklist-testing/18077)
- A roundup gives NextDNS "up to 96%", Control D about 94%, AdGuard about 92% with no method [search]. **Do not use.** — [WebsiteGeek](https://websitegeek.net/top-10-best-dns-servers-2026/)
- An arXiv re-measurement reported HaGeZi Pro++ flagged 118 (4.6%) of popular domains versus 0.2% to 0.9% for malware-focused filters [search]. The comparison is with malware filters, not other ad blockers. — [arXiv 2612.34034](https://arxiv.org/html/2612.34034)
- An arXiv study of Android games reported that ad-blocking DNS reduced total traffic but had inconsistent results for privacy-relevant data [search; Android, not iPhone]. — [arXiv 2610.39730](https://arxiv.org/pdf/2610.39730)

### Inferences
- Switching from AdGuard to HaGeZi Normal would probably change visible in-app ads only slightly. Pro gives more tracker blocking at a somewhat higher risk of breakage.

### Gaps
- No independent test of iPhone in-app ads by resolver was found. A phone test with several ad-heavy apps is the only way to settle it.

## How do iOS DNS profiles behave?

### Takeaway
A manually installed, unsupervised profile works on Wi-Fi and cellular for all domains, with DoH or DoT. Apple deprecated this payload in iOS 27 but defines a locally installable replacement. VPNs, Private Relay, captive portals and iOS 27's Connectivity Assist are the main ways it fails.

### Cited Findings
- **Install** [read]: iOS 14+, `supervised: false`, `allowmanualinstall: true`. Manual installs also apply to cellular; MDM installs apply only to managed Wi-Fi. — [Apple payload schema](https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.dnsSettings.managed.yaml)
- **Unsigned** [search]: iOS warns the profile is unsigned but it still works. — [upset.dev](https://upset.dev/dns-profile-generator). Unsigned versions are also distributed by the paulmillr project [read]. — [paulmillr/encrypted-dns](https://github.com/paulmillr/encrypted-dns)
- **Install steps** [read]: open in Safari, tap Allow, then within 8 minutes use Settings > Profile Downloaded > Install. Stolen Device Protection may require a familiar location. Choose the active DNS under Settings > General > VPN, DNS & Device Management > DNS. — [paulmillr/encrypted-dns](https://github.com/paulmillr/encrypted-dns)
- **Protocols** [read]: `DNSProtocol` is `HTTPS` (needs `ServerURL`) or `TLS` (needs `ServerName`). — [Apple schema](https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.dnsSettings.managed.yaml). HTTPS is preferable because DoT's port 853 is easy to block. — [paulmillr/encrypted-dns](https://github.com/paulmillr/encrypted-dns)
- **Scope** [read]: with no `SupplementalMatchDomains`, all domains use the server; with no `OnDemandRules`, it always applies. — [Apple schema](https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.dnsSettings.managed.yaml)
- **`ProhibitDisablement`** is supervised-only [read]. — [Apple schema](https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.dnsSettings.managed.yaml). A user had to delete this key to install [search]. — [Privacy Guides thread](https://discuss.privacyguides.net/t/ios-dns-profile-private-dns-icloud-private-relay-domains-not-blocked/32894)
- **`AllowFailover`** (iOS 26+, default false): if true, iOS may fall back to the default system resolver [read]. — [Apple schema](https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.dnsSettings.managed.yaml)
- **OnDemandRules** [read]: Connect, Disconnect or EvaluateConnection, matched on SSID, interface type, DNS server address, search domain or a URL probe. EvaluateConnection supports per-domain `NeverConnect` exceptions. — [Apple schema](https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.dnsSettings.managed.yaml)
- **iOS 27 deprecation** [read]: Apple lists the payload as deprecated in 27.0. No removal date was found. — [Apple CHANGES.md](https://github.com/apple/device-management/blob/release/CHANGES.md)
- **Replacement** [read]: `com.apple.configuration.network.dns-settings` (iOS 27+) allows `local` enrollment, and local installs apply to all networks. — [Apple declaration schema](https://github.com/apple/device-management/blob/release/declarative/declarations/configurations/network.dns-settings.yaml). It can be wrapped in a user-installed `com.apple.declarations` profile without MDM. — [Apple declarations payload](https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.declarations.yaml)
- **iOS 27 install failure** [search, single report]: another project's DNS profile failed on iOS 27 until top-level `PayloadScope` = `System` was proposed as the fix. — [node64 issue 60](https://github.com/ipv64net/node64/issues/60)
- **Connectivity Assist, iOS 27** (renamed Wi-Fi Assist) [read]: iOS can treat a blocked lookup on Wi-Fi as a failure and retry it over cellular, letting ads through. AdGuard documents this for its app's split-tunnel mode and says its *Native* mode, where iOS itself holds the DNS server, "can reduce the possibility" of diversion. Fix: Settings > Wi-Fi > Connectivity Assist off. — [AdGuard KB source](https://github.com/AdguardTeam/KnowledgeBase/blob/master/docs/adguard-for-ios/solving-problems/how-to-fix-ad-blocking-in-apps-ios-27.md)
- **VPN** [read]: VPNs skip the profile's DNS; AdGuard also says native DNS "does not work while a VPN is active". — [paulmillr/encrypted-dns](https://github.com/paulmillr/encrypted-dns); [AdGuard KB source](https://github.com/AdguardTeam/KnowledgeBase/blob/master/docs/adguard-for-ios/solving-problems/how-to-fix-ad-blocking-in-apps-ios-27.md)
- **Private Relay: sources conflict.** Apple's 2021 overview says custom encrypted DNS from a profile is used instead of Relay's ODoH [search]. — [Apple PDF](https://www.apple.com/icloud/docs/iCloud_Private_Relay_Overview_Dec2021.pdf). dns0.eu's docs and users reported Safari resolving blocked domains with Relay on [search]. — [dns0.eu](https://docs.dns0.eu/known-issues/icloud-private-relay); [Privacy Guides thread](https://discuss.privacyguides.net/t/ios-dns-profile-private-dns-icloud-private-relay-domains-not-blocked/32894)
- **Captive portals: sources conflict.** Sign-in pages are said to skip encrypted DNS [read]. — [paulmillr/encrypted-dns](https://github.com/paulmillr/encrypted-dns). Blokada reported its DoH profile stopped the "Sign in to network" sheet and fixed it by sending Apple's probe hosts to system DNS [search]. — [Blokada PR 1275](https://github.com/blokadaorg/blokada/pull/1275)
- **iOS 26 reports** [search, unconfirmed by Apple]: very slow or failed DNS on cellular in 26.0/26.0.1 with NextDNS and other encrypted DNS providers. — [NextDNS forum](https://help.nextdns.io/t/g9y1rn4?r=60ygk0x). A Mullvad issue is titled "Unable to install DNS profile on iOS 26" (contents not read). — [issue 19](https://github.com/mullvad/encrypted-dns-profiles/issues/19)

### Inferences
- Suggested settings: DoH; all four IPs; `PayloadScope` System; no `ProhibitDisablement`; leave `AllowFailover` false, since failover would use an unfiltered resolver.
- An EvaluateConnection rule with `NeverConnect` for `captive.apple.com` is a reasonable captive-portal safeguard, but one NextDNS user reported blank portals again after an iOS update, so test it. — [NextDNS forum](https://help.nextdns.io/t/m1hb2v4/captive-portal-workaround-using-nextdns-apple-profile) [search]
- Keep the current payload for now for iOS 14 to 27 compatibility, and plan a second declaration-based profile for iOS 27+.

### Gaps
- Whether Connectivity Assist affects a plain DNS profile was not confirmed either way. Advise turning it off as a precaution.
- No Apple statement was found on the iOS 26 cellular reports, and no iOS 18-specific bug was found.
- No real-device evidence was found for the new declaration installed locally.

## Can apps bypass system DNS, and what can DNS never block?

### Takeaway
Yes. Apps with their own encrypted DNS or a VPN can bypass it, and no DNS service can remove ads served from the same domains as the content. "All adverts in all apps" is not achievable with any provider here.

### Cited Findings
- Encrypted DNS profiles are skipped by the App Store, Chrome with "Use secure DNS" on, Firefox in some regions, VPNs, Private Relay and Personal Hotspot clients [read]. — [paulmillr/encrypted-dns](https://github.com/paulmillr/encrypted-dns)
- AdGuard's support material says YouTube, Instagram, Facebook and Twitter apps load ads from their main domains, so these cannot be blocked by DNS [search]. — [AdGuard in-app ads FAQ](https://adguard.com/en/support/adguard_for_ios/doesnt_block_ads/in_apps.html)
- `graph.facebook.com` was not blocked by any of the five lists in the check above, consistent with AdGuard's explanation that blocking it would break Facebook [search]. — [AdGuard blog](https://adguard.com/blog/apple-url-filter-system-wide-filtering-api.html)
- HaGeZi publishes a list of more than 15,000 encrypted-DNS, VPN, Tor and proxy hosts to hinder bypassing [read]. It is not part of the no-account Control D endpoints listed above. — [HaGeZi README](https://github.com/hagezi/dns-blocklists)

### Inferences
- **Default:** keep AdGuard public DNS. It is operating, has no account or cap found, the URL and four IPs are documented by the vendor, and its coverage of major mobile ad networks is close to HaGeZi Normal.
- **Optional alternative:** Control D HaGeZi Normal (similar strength, reported no retention on free resolvers), or HaGeZi Pro as a "stronger" profile for someone with help on hand. This is a judgement call, not a measured win for either.
- **Avoid:** Mullvad and dns0.eu (closed), Quad9 (no ad blocking), NextDNS free as an unattended default (cap), Pro++/Ultimate (breakage).

### Gaps
- No systematic data was found on how many iPhone apps use their own DNS.
