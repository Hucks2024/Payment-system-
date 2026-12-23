# Hide most iPhone ads without a Mac

**No app, setting or profile can hide every advert in every iPhone app.** You can still remove many of them for free, without a Mac, by doing two things. Install the homemade DNS profile, which refuses connections to known advertising servers across your apps, and add uBlock Origin Lite, a free App Store blocker for Safari. Keep AdGuard's free public DNS as the service behind the profile. In a live test from this session on 23 December 2026, its server blocked 10 of the 11 ad and tracker addresses tried and let ordinary sites through. That shows the server works, but the profile itself has not been tested on an iPhone. Ads in YouTube, Instagram, Facebook, TikTok and Spotify will mostly remain, because they come from the same servers as the content. For those, use the website in Safari or pay for an ad-free plan. The homemade Safari app needs a Mac to install, so the most useful improvements are to the profile and its instructions.

*Claims marked **[check]** come only from search summaries, because this session could not open the original pages. Confirm them, especially prices, before relying on them.*

## Three free steps do most of the work

| Step | What to do | What it covers |
|---|---|---|
| 1. Install the profile | Open the profile file on the iPhone and allow the download. **Within 8 minutes**, open Settings, tap Profile Downloaded, then Install. | Ads from separate ad servers, in most apps, on Wi-Fi and mobile data |
| 2. Add a Safari blocker | Install uBlock Origin Lite from the App Store. Turn it on in Safari's extension settings, allow it on all websites and choose "Complete" mode. | Ads and empty ad boxes on websites in Safari |
| 3. Use websites for the worst apps | Open YouTube or social sites in Safari instead of their apps. | Some ads that step 1 cannot reach |

The install window and steps come from a maintained collection of similar profiles, which also notes that Stolen Device Protection may require you to be in a familiar location ([encrypted-dns](https://github.com/paulmillr/encrypted-dns)). The iPhone will label the profile "Not Signed". That is expected for a homemade file, but only install one from a source you trust.

**uBlock Origin Lite is the best-supported Safari choice.** It is free [check] ([App Store](https://apps.apple.com/app/ublock-origin-lite/id6745342698)), and its makers say it never contacts a remote server. "Complete" mode matters because hiding leftover ad boxes is off by default ([FAQ](https://github.com/uBlockOrigin/uBOL-home/wiki/Frequently-asked-questions-(FAQ))). It needs Safari 18.6 or later ([manifest](https://raw.githubusercontent.com/gorhill/uBlock/master/platform/mv3/safari/manifest.json)). On an older iPhone, use AdGuard's free app, whose documentation lists iOS 13 or later ([AdGuard](https://github.com/AdguardTeam/KnowledgeBase/blob/master/docs/adguard-for-ios/installation.md)). This ranking is a judgement from how the apps work. No trustworthy independent comparison was found.

Run one Safari blocker, not several: uBlock Origin Lite's author advises against running another content blocker beside it ([FAQ](https://github.com/uBlockOrigin/uBOL-home/wiki/Frequently-asked-questions-(FAQ))). Pairing it with the DNS profile is different, and a leading blocklist author recommends that combination ([HaGeZi](https://github.com/hagezi/dns-blocklists/blob/main/FAQ.md)).

### If ads persist or something breaks

On iOS 27, first turn off Settings > Wi-Fi > Connectivity Assist. It can retry a blocked request over mobile data, letting the ad through. AdGuard documents this for its own app ([AdGuard](https://github.com/AdguardTeam/KnowledgeBase/blob/master/docs/adguard-for-ios/solving-problems/how-to-fix-ad-blocking-in-apps-ios-27.md)). Whether it affects a plain profile is unconfirmed, so treat this as a precaution.

A VPN bypasses the profile, as does Chrome when its "Use secure DNS" setting is on ([encrypted-dns](https://github.com/paulmillr/encrypted-dns)). Sources conflict on iCloud Private Relay, so test with it off if Safari still shows ads. If an app or a hotel Wi-Fi sign-in page fails, change the DNS choice under Settings > General > VPN, DNS & Device Management > DNS. That is quicker than deleting the profile.

## The biggest apps need a website or a payment

A DNS blocker works like a phone book with some numbers removed. It can refuse a whole server, but cannot pick the advert out of what a server sends. **YouTube, Spotify and Facebook send ads and content from the same addresses**, and no DNS list can work around that ([HaGeZi](https://github.com/hagezi/dns-blocklists/blob/main/FAQ.md)). Instagram is reported to work the same way [check] ([AdGuard](https://adguard.com/en/support/adguard_for_ios/doesnt_block_ads/in_apps.html)), as is TikTok [check] ([Adblock Tester](https://adblock-tester.com/ad-blockers/why-cant-my-ad-blocker-block-all-ads/)). Ads in these apps do not mean the profile is broken.

Watching YouTube in Safari is the best free workaround, though not a permanent one. uBlock Origin Lite reportedly blocks its ads most of the time, with lapses when YouTube changes [check] ([gHacks](https://www.ghacks.net/2025/08/05/ublock-origin-lite-for-safari-released-for-ios-ipados-and-macos/)). YouTube can also stitch the ad into the video itself, and AdGuard says there is "no foolproof remedy" for that [check] ([AdGuard](https://adguard.com/en/blog/youtube-server-side-ad-insertion.html)). Evidence for social media websites is thin.

Paying is the only method designed to work inside the official apps, and "ad-free" often has exceptions. **Every price below needs a check.**

| Service | Monthly price found [check] | Ads that remain [check] |
|---|---|---|
| YouTube Premium | US $15.99 ([9to5Google](https://9to5google.com/2026/04/10/youtube-premium-us-price-hike/?extended-comments=1)); see the app for other countries | Creators' own sponsorships (our inference) |
| YouTube Premium Lite | US $8.99 ([heise](https://heise.de/-11253010)) | Music, Shorts, search and browsing ([Google](https://blog.google/intl/en-au/products/connect-communicate/introducing-premium-lite/)) |
| Facebook and Instagram | UK £2.99 on the web, £3.99 in the iPhone app, at the 2025 launch ([Meta](https://about.fb.com/news/2025/09/facebook-and-instagram-to-offer-subscription-for-no-ads-in-the-uk/)) | Creators' own promotions (our inference) |
| TikTok Ad-Free | UK £3.99, age 18 or over ([TikTok](https://newsroom.tiktok.com/introducing-tiktok-ad-free-more-choices-for-how-you-experience-ads?lang=en-GB)) | Creators' #ad posts ([IBTimes UK](https://www.ibtimes.co.uk/tiktok-ad-free-subscription-uk-1796544)) |
| Spotify Premium | UK £12.99 ([Music Business Worldwide](https://www.musicbusinessworldwide.com/spotify-raises-uk-and-switzerland-premium-prices-again-as-analysts-see-us-hike-by-early-2026/)); US $12.99 ([MacRumors](https://www.macrumors.com/2026/01/15/spotify-increasing-subscription-prices/)) | Podcast ads ([Spotify Community](https://community.spotify.com/t5/Content-Questions/Receive-different-ads/td-p/5518960)) |

Pay for the one app whose ads bother you most, and compare the website price with the in-app price first. No Meta or TikTok ad-free plan was found for the US.

Turning off personalised ads is worthwhile for privacy but is not a blocker. Apple says its own setting may not reduce the number of ads [check] ([Apple](https://support.apple.com/en-us/105131)).

## AdGuard stays the default; the profile needs small fixes

**Do not switch DNS provider in search of a dramatic gain.** AdGuard needs no account, and no monthly cap was found. A check of 57 hand-picked advertising and analytics addresses found 45 on AdGuard's list and 48 on HaGeZi Normal, its closest alternative. That sample is small and measures list contents, not adverts seen on a phone ([AdGuard list](https://github.com/AdguardTeam/AdGuardSDNSFilter), [HaGeZi lists](https://github.com/hagezi/dns-blocklists)).

Several well-known alternatives are poor defaults. Mullvad's public service shut on 2 November 2026 ([Mullvad](https://github.com/mullvad/dns-blocklists)). Quad9 targets malware, not ads ([encrypted-dns](https://github.com/paulmillr/encrypted-dns)). NextDNS's free plan stops filtering after 300,000 lookups in a month, so ads would return without warning ([Privacy Guides](https://github.com/privacyguides/privacyguides.org/blob/main/docs/dns.md)).

The trade-off is trust. AdGuard sees the names of the servers your phone looks up, though not the pages or messages themselves. It keeps a database of requested domains from the last 24 hours ([Privacy Guides](https://github.com/privacyguides/privacyguides.org/blob/main/docs/dns.md)).

### Changes to make to the profile

The current file already has the essentials right: an encrypted connection, the correct AdGuard address and all four of its documented server numbers ([AdGuard provider list](https://github.com/AdguardTeam/KnowledgeBaseDNS/blob/master/docs/general/dns-providers.md)). These improvements are listed in priority order.

| Priority | Change | Why |
|---|---|---|
| 1 | Test on a real iPhone, on Wi-Fi and mobile data, in several ad-heavy apps with the profile on and off | This is the largest unknown |
| 2 | Add `PayloadScope` set to `System` at the top level | One report says a similar profile failed on iOS 27 without it [check] ([node64](https://github.com/ipv64net/node64/issues/60)) |
| 3 | Expand the instructions: the 8-minute window, Connectivity Assist, VPNs, and the DNS menu as an off switch | These are the likeliest points of failure for a non-technical user |
| 4 | Offer a second profile using Control D's HaGeZi Normal service | It gives a fallback of similar strength if AdGuard fails ([addresses](https://github.com/hagezi/dns-blocklists)); test it before release |
| 5 | Prepare an iOS 27 version in Apple's new format | Apple has deprecated the current format ([Apple](https://github.com/apple/device-management/blob/release/CHANGES.md)); its replacement can be installed locally ([schema](https://github.com/apple/device-management/blob/release/declarative/declarations/configurations/network.dns-settings.yaml)) |

Two settings should stay out. `ProhibitDisablement` works only on managed devices, while `AllowFailover` could send lookups to an unfiltered service ([Apple schema](https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.dnsSettings.managed.yaml)). An exception for public Wi-Fi sign-in pages is technically possible, but the reports conflict, so add one only if phone testing shows a problem.

## The homemade Safari app needs more lists, and a Mac

**Without a Mac, skip the homemade Safari app and use uBlock Origin Lite.** The homemade app must be installed through Xcode, and with a free Apple account it stops opening after seven days. An automated build check confirms that the code compiles. It does not produce an app you can install.

If the project continues, its weakness is coverage. It blocks 166 hand-picked domains, while WebKit, Safari's engine, accepts up to **150,000 rules per blocker** ([WebKit](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/contentextensions/ContentExtensionParser.cpp)). EasyList's ad-server file alone holds 49,979 simple domain rules ([EasyList](https://github.com/easylist/easylist/blob/master/easylist/easylist_adservers.txt)). That gap overstates the difference in practice, because the 166 are mostly major networks.

The best next step is to keep those domains and add EasyList's ad servers, EasyPrivacy's trackers and EasyList's rules for hiding ad boxes. A short script can convert plain domain lists. AdGuard's maintained [SafariConverterLib](https://github.com/AdguardTeam/SafariConverterLib) handles the more complex rules. Splitting ads, trackers and hiding rules into separate extensions should reduce the risk of one oversized list failing to load, but each would need its own copy of the "allowed sites" rule.

The automated check should also load the finished lists in WebKit, because one malformed rule rejects a whole list ([WebKit](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/contentextensions/ContentExtensionParser.cpp)). The project already has a suitable test, but the build check does not run it. A scheduled job could refresh the lists, although the installed app would still need rebuilding.

Licensing needs care in a public project. EasyList can be used under GPLv3 or CC BY-SA, with credit and notices. Leave out Peter Lowe's list, which is labelled non-commercial ([licence table](https://github.com/uBlockOrigin/uBlock-issues/wiki/Filter-list-licenses)).

Even a much larger list would not match uBlock Origin Lite on difficult sites. Plain content blockers cannot run the page scripts that AdGuard calls "absolutely irreplaceable" for cases such as YouTube's pre-roll ads ([AdGuard](https://github.com/AdguardTeam/KnowledgeBase/blob/master/docs/adguard-for-ios/web-extension.md)). Matching that would mean building a full Safari web extension, duplicating a free tool.

## Two "block everything" shortcuts cost too much

**Avoid modified "ad-free" copies of popular apps.** You would be signing in through software altered by a stranger, who could capture your password. Such copies also miss official security updates. Netcraft reported malware in about 5% of the iOS apps it sampled from third-party marketplaces [check] ([Netcraft](https://www.netcraft.com/blog/apple-dma-app-store-malware-review)). That covers those marketplaces generally, not modified apps alone, and comes from a security vendor.

Also refuse any blocker that asks you to install and fully trust a "root certificate". Whoever controls that certificate can read encrypted traffic [check] ([EFF](https://www.eff.org/deeplinks/2019/02/powerful-permissions-wimpy-warnings)), potentially including passwords and banking. **The homemade profile does not install a certificate**, and it should stay that way.

## Conclusion

The homemade project is most valuable where the App Store offers less: a free, readable, account-free profile that works across apps. In Safari it competes with a stronger free tool that installs without a Mac. Effort should therefore go into proving and maintaining the profile first.

The next useful evidence is a short before-and-after test on one iPhone, not more list comparisons. If ads disappear from games and news apps but remain in YouTube and Instagram, the profile is doing all that this method can do.
