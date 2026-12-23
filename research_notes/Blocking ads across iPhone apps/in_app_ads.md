# Ads that DNS blocking cannot stop in iPhone apps (state at 23 December 2026)

**Read first: evidence limits.** The session's network policy blocked every direct page fetch attempted (help.x.com, adguard.com, macrumors.com, thenextweb.com, bdnews24.com, newsroom.tiktok.com). All findings come from search-result extracts of the linked pages, not full-page reads. Quotes and prices need a check on the live page before publication. Confidence tags: [High] official page extract or several consistent outlets; [Medium] one reputable outlet; [Low] blog, aggregator, forum or conflicting. Nothing was tested on a device.

## Why does DNS blocking not work for each app's ads?

### Takeaway
DNS filtering can only allow or refuse a whole hostname. These apps deliver ads from the same servers as the content, so blocking the ad also breaks the app. YouTube server-side insertion goes further, merging the ad into the video stream so that even browser blockers struggle.

### Cited Findings
**General**
- DNS blockers see only domain names: they can block a domain or allow it, nothing finer. — [Pi-hole forum](https://discourse.pi-hole.net/t/why-doesnt-pi-hole-block-youtube-ads/49784) [Medium: community, technically uncontroversial]
- AdGuard says the only system-wide way to block ads on iOS is DNS filtering. — [AdGuard KB](https://adguard.com/kb/adguard-for-ios/solving-problems/system-wide-filtering) [High for AdGuard's product]
- AdGuard says iOS gives few ways to block ads outside Safari; its fallback advice is to open the service in Safari. — [AdGuard support](https://adguard.com/en/support/adguard_for_ios/doesnt_block_ads/in_apps.html) [High]
- Separate, fixable issue: on iOS 27, Connectivity Assist can repeat a blocked DNS request over mobile data, bypassing AdGuard's split tunnel. The log still shows a block while the ad loads. Fix: Settings > Wi-Fi > Connectivity Assist off. This restores ordinary DNS blocking; it does not fix first-party ads. — [AdGuard KB](https://adguard.com/kb/adguard-for-ios/solving-problems/how-to-fix-ad-blocking-in-apps-ios-27/) [High]

**YouTube**
- Ads and videos share domains, so Pi-hole can block both or neither. — [Pi-hole forum](https://discourse.pi-hole.net/t/so-youtube-ads-cant-really-be-blocked-properly-with-pi-hole/34986) [Medium]
- Server-side ad insertion combines ad and video into one continuous stream on YouTube's servers. AdGuard says there is "no foolproof remedy". — [AdGuard blog](https://adguard.com/en/blog/youtube-server-side-ad-insertion.html) [High for the mechanism; extent of rollout in late 2026 unverified]

**Instagram and Facebook**
- Ads come from the same servers as posts, with no separate ad domain. — [Adblock Tester](https://adblock-tester.com/ad-blockers/why-cant-my-ad-blocker-block-all-ads/) [Medium]
- A user who blocked Instagram ad addresses found normal posts stopped loading. — [Pi-hole forum](https://discourse.pi-hole.net/t/instagram-blocking-sponzored-ads/30771) [Low: one user]

**TikTok**
- The same explainer says ads in the Facebook, Instagram and TikTok apps cannot be effectively blocked with a normal ad blocker. — [Adblock Tester](https://adblock-tester.com/ad-blockers/why-cant-my-ad-blocker-block-all-ads/) [Medium]

**Spotify**
- AdGuard reports that ads on iOS play whether DNS filtering is on or off, because audio comes from Spotify's own domain. — [AdGuard blog](https://adguard.com/en/blog/how-to-block-ads-on-spotify-every-method-that-works.html) [High]
- Another guide says DNS services can be tried but are unreliable. — [Adblock Tester](https://adblock-tester.com/ad-blockers/?p=838) [Low]

### Inferences
- X promoted posts and Reddit promoted posts are feed items, so the same first-party logic very probably applies. No source specific to those two apps was found.
- DNS blocking still helps with third-party ad networks in games, news and utility apps. Failure in these big apps does not mean it is misconfigured.

### Gaps
- No platform documentation confirming serving architecture for TikTok, X or Reddit.
- No reliable figure for how much YouTube traffic uses server-side insertion.

## What official ad-free options exist, at what price and where?

### Takeaway
Paying is the only method that works inside the official apps by design, but "ad-free" varies. Meta's plan is UK/EU, TikTok's plan is UK only in the evidence found, and YouTube Lite, X Premium and even Spotify Premium leave some ads.

### Cited Findings
| Service | UK | EU | US | Ads that remain |
|---|---|---|---|---|
| YouTube Premium (individual) | £12.99 [Low-Medium] | Varies; €15.99 in Spain and Netherlands [Medium] | $15.99 [High] | Creator sponsorships (inference) |
| YouTube Premium Lite | £7.99 [Low-Medium] | Germany €7.99 [Medium, one source] | $8.99 [High] | Music, Shorts, search and browse |
| Meta no-ads | £2.99 web / £3.99 iOS (launch price) | €5.99 web / €7.99 iOS (Nov 2024 price) | None found | Creator promotions (inference) |
| TikTok Ad-Free | £3.99, 18+ | None found | None found | Creator #ad posts |
| X Premium | £8 web [Low] | Not found | $8 web [High] | About half of timeline ads, plus other areas |
| X Premium+ | £31 web [Low] | Not found | $40 web [High] | Occasional ads in replies and Explore |
| Reddit Premium | Not found | Denmark 55 kr (App Store) | $5.99 web-type price; $6.99 App Store [Medium] | None documented |
| Spotify Premium (individual) | £12.99 [High, Oct 2025] | €11.99 Italy and Spain, €8.99 Portugal [Medium, 2025] | $12.99 [High] | Podcast ads |

All prices are per month.

**YouTube**
- US individual rose to $15.99, reported from April 2026, applying to existing members around June. — [9to5Google](https://9to5google.com/2026/04/10/youtube-premium-us-price-hike/?extended-comments=1); [gHacks](https://www.ghacks.net/2026/06/07/youtube-premium-raises-us-prices-again-individual-plan-now-15-99-per-month/) [High]
- US Lite rose from $7.99 to $8.99. — [heise](https://heise.de/-11253010) [High]
- Lite: ads "may appear on music content, Shorts, and when you search or browse". — [Google blog](https://blog.google/intl/en-au/products/connect-communicate/introducing-premium-lite/) [High; launch-era text]
- Lite later gained background play and downloads. — [Stuff](https://www.stuff.tv/news/good-news-youtubes-cheaper-premium-lite-now-blocks-most-ads-and-finally-adds-downloads-and-background-play/) [Medium]
- UK £12.99 individual, £19.99 family, checked 14 May 2026. — [World Price Index](https://worldpriceindex.org/subscriptions/youtube-premium/united-kingdom) [Low: the same page has an obvious error, "£199"]
- UK Lite £7.99. — [Delivered Social](https://deliveredsocial.com/youtube-premium-lite/) [Low-Medium: several blogs agree]
- CONFLICT: one site claims the UK rose in June 2026 to £15.99 individual, £26.99 family and £8.99 Lite, from £13.99, £22.99 and £7.99. — [TechSputIt](https://techsputit.com/youtube-premium-price-hike-in-the-uk-what-you-need-to-know/) [Low: before and after figures match the US dollar prices, so this looks like US news with a £ sign]
- Coverage of the August 2026 European round said no new UK price was confirmed. — [RouteNote](https://routenote.com/radar/youtube-premium-price-increase-2026-new-prices-confirmed-across-europe-and-other-regions/) [Medium]
- Individual plan rose from €13.99 to €15.99 in places such as Spain and the Netherlands, billed from 23 September 2026. — [Gadget Review](https://www.gadgetreview.com/youtube-premium-raises-prices-again-in-europe-and-singapore-heres-what-youll-pay-now); [9to5Google](https://9to5google.com/2026/08/21/youtube-premium-price-hike-europe-other-regions/) [Medium]
- France was not in the round as of 21 August 2026. — [MacGeneration](https://www.macg.co/services/2026/08/les-tarifs-de-youtube-premium-commencent-augmenter-en-europe-mais-pas-encore-en-france-310513) [Medium]
- German Lite rose from €5.99 to €7.99 on 11 June 2026. — [PPC Land](https://ppc.land/youtube-premium-prices-jump-in-germany-lite-climbs-a-steep-33/) [Medium: one source]

**Instagram and Facebook**
- UK subscription announced September 2025: £2.99 web, £3.99 iOS and Android. Meta said it followed ICO guidance and engagement. — [Meta](https://about.fb.com/news/2025/09/facebook-and-instagram-to-offer-subscription-for-no-ads-in-the-uk/) [High for launch; late-2026 price not rechecked]
- Each extra linked account costs £2 web or £3 mobile. — [Engadget](https://www.engadget.com/big-tech/meta-announces-paid-subscriptions-for-both-instagram-and-facebook-in-the-uk-140913304.html) [Medium: figure appeared in the combined extract]
- EU price was cut in November 2024 to €5.99 web and €7.99 mobile; extra accounts €4 or €5. — [CNBC](https://www.cnbc.com/2024/11/12/meta-slashes-eu-facebook-instagram-subscription-fees-by-40percent.html); [Engadget](https://www.engadget.com/big-tech/meta-cuts-the-price-of-its-ad-free-plan-by-40-percent-in-a-bid-to-sate-eu-regulators-174926790.html) [High for 2024; no later change found]
- EU users also have a free "less personalised ads" choice, revised January 2026 after the Commission's €200 million fine. That changes targeting, not whether ads show. — [Mockingbird](https://mockingbird.digital/blog/meta-less-personalised-ads-eu); [TechRepublic](https://www.techrepublic.com/article/meta-less-personalised-ads-eu/) [Medium]
- Do not confuse with "Facebook Plus / Instagram Plus" (2026), which are feature tiers; the extract does not describe them as ad-free. — [bdnews24](https://bdnews24.com/technology/f43831da9040) [Medium]

**TikTok**
- TikTok Ad-Free announced 11 May 2026: £3.99, UK accounts aged 18+, gradual rollout. Subscribers' data is not used for ad targeting. — [TikTok newsroom](https://newsroom.tiktok.com/introducing-tiktok-ad-free-more-choices-for-how-you-experience-ads?lang=en-GB) [High]
- Creator sponsored posts tagged #ad remain. — [IBTimes UK](https://www.ibtimes.co.uk/tiktok-ad-free-subscription-uk-1796544) [Medium]
- Free UK users can no longer fully opt out of personalised ads. One report gave 11 November 2026 as the deadline to choose. — [Social Media Today](https://www.socialmediatoday.com/news/tiktok-launches-ad-free-offering-in-uk/819920/); [IBTimes UK](https://www.ibtimes.co.uk/tiktok-ad-free-subscription-uk-1796544) [Medium: exact attribution between outlets not confirmed]

**X**
- US web: Basic from $3, Premium from $8, Premium+ from $40. — [X FAQ](https://help.x.com/en/using-x/x-premium-faq) [High]
- Premium: about 50% fewer ads in For You and Following only. Not reduced on profiles, replies, Explore or trends. Premium+: ad-free timelines, occasional ads in replies and Explore. — [X Help](https://help.x.com/en/using-x/x-premium) [High; one current extract omitted the 50% figure]
- UK web £3, £8 and £31 as of October 2026; app-store prices differ and web is cheaper. — [Lilach Bullock](https://www.lilachbullock.com/x-premium-price/) [Low: third-party blog]
- A post by X's Grok bot describes newer combined X/Grok tiers and calls the above "legacy". — [Grok on X](https://x.com/grok/status/2119122939895275998) [Low: chatbot output; check the sign-up page]

**Reddit**
- $5.99 a month or $49.99 a year. — [ContextBolt](https://contextbolt.com/blog/reddit-premium-vs-free/) [Medium: third party]
- App Store in-app price $6.99 monthly, $59.99 annual; the listing describes an ads-free experience. — [App Store](https://apps.apple.com/us/app/reddit/id1064216828?uo=2) [Medium: extract may be old]

**Spotify**
- US individual rose from $11.99 to $12.99 from February 2026. — [MacRumors](https://www.macrumors.com/2026/01/15/spotify-increasing-subscription-prices/) [High]
- UK individual rose from £11.99 to £12.99, announced October 2025. — [Music Business Worldwide](https://www.musicbusinessworldwide.com/spotify-raises-uk-and-switzerland-premium-prices-again-as-analysts-see-us-hike-by-early-2026/) [High; no later change found]
- A Spotify community moderator says podcast ads continue on Premium. — [Spotify Community](https://community.spotify.com/t5/Content-Questions/Receive-different-ads/td-p/5518960) [Medium: old post]

### Inferences
- Subscribe on the web, then sign in to the app: Meta (UK £1, EU €2 less) and Reddit (about $1 less) show a clear saving over in-app purchase, and X says pricing varies by store.
- No tier removes creators' own sponsorship segments or #ad posts.
- For a UK user, Meta plus TikTok bought at the cheapest listed prices costs about £6.98 a month; adding YouTube Premium and Spotify brings it to about £32.96, if the uncertain YouTube price holds.

### Gaps
- Official UK YouTube prices (Premium and Lite), EU Lite prices outside Germany, current Meta prices, UK/EU Reddit prices, and UK/EU iOS prices for X were not confirmed.
- No evidence of a Meta or TikTok ad-free plan in the US, but this is absence of evidence from general searches.

## Does the website in Safari with a blocker, or Brave, remove these ads?

### Takeaway
Yes, often, and this is the best free route, but it gives up the native app and is not permanent. YouTube on mobile Safari has the strongest reports; social feeds have thinner, mixed evidence.

### Cited Findings
**YouTube**
- AdGuard recommends watching in Safari with its extensions on, or using Share > Block YouTube Ads from the app. — [AdGuard KB](https://adguard.com/kb/adguard-for-ios/solving-problems/block-youtube-ads/) [High that the feature exists; effectiveness is vendor claim]
- AdGuard also says YouTube serves ad clips almost like normal videos and that Safari content blocking is severely limited. — [AdGuard blog](https://adguard.com/en/blog/youtube-ads-in-safari-explained.html) [High]
- May 2025 report: ads returned on desktop Safari but were still all blocked on iPhone's mobile YouTube. — [AdGuard GitHub](https://github.com/AdguardTeam/AdguardFilters/issues/206500) [Low-Medium: one dated report]
- Forum users disagree: one saw no ads for over a year on iPhone and iPad; another says no extension worked on desktop Safari. — [MacRumors forum](https://forums.macrumors.com/threads/does-adguard-or-other-ad-blocker-for-safari-block-youtube-ads-these-days.2429942/) [Low]
- uBlock Origin Lite supports iOS 18+ with Safari 18.6+, and is reported to usually block YouTube ads in optimal or complete mode, with lapses after YouTube changes. — [gHacks](https://www.ghacks.net/2025/08/05/ublock-origin-lite-for-safari-released-for-ios-ipados-and-macos/) [Medium: requirements; effectiveness wording came from a combined extract]
- DuckDuckGo's browser gained YouTube ad blocking on iPhone in July 2026, using uBlock Origin-derived lists plus its own rules. — [MacRumors](https://www.macrumors.com/2026/07/09/duckduckgo-browser-blocks-youtube-ads/) [High]

**Brave for iOS**
- Brave advertises YouTube ad blocking, background play and iOS-only playlists. — [Brave](https://brave.com/youtube-ad-blocker/) [High for claim]
- Brave says its iOS version is constrained by WKWebView, uses a smaller "Slim List", and cannot use all its techniques. — [Brave wiki](https://github.com/brave/brave-browser/wiki/Blocking-goals-and-policy) [High; page date unknown]
- Users report breakage, such as missing comments and descriptions with script blocking on. — [Brave Community](https://community.brave.app/t/confirmation-youtube-interface-missing-due-to-shields-script-blocking-on-ios/651822) [Low]

**Facebook, Instagram, Reddit, X**
- SocialFocus (Safari extension) offers hiding of feed elements. User reviews say "Hide Sponsored Posts" works, but one says Instagram suggested posts are not hidden. — [App Store](https://apps.apple.com/app/id1661093205) [Low-Medium]
- MindShield covers YouTube, Facebook, Twitter, Instagram and Reddit distractions in Safari. — [App Store](https://apps.apple.com/us/app/mindshield/id1660218371) [Medium for coverage; ad removal not tested]

**Spotify**
- Safari blockers do not reach the native app. The web player in Safari or Brave is described as only a partial workaround on iOS. — [Adblock Tester](https://adblock-tester.com/ad-blockers/?p=838); [Blockify](https://getblockify.com/blog/how-to-block-ads-on-spotify/) [Low: vendor content]
- AdGuard warns that blocking ads in the web player violates Spotify's terms. — [AdGuard blog](https://adguard.com/en/blog/how-to-block-ads-on-spotify-every-method-that-works.html) [Medium: secondary account of the terms]

### Inferences
- Practical setup: use one capable blocker, sign in on the website, add it to the Home Screen, and remove or stop opening the native app so links do not switch to it.
- Pure content-blocker apps are weaker than Safari web extensions for in-feed ads, since hiding a "Sponsored" post generally needs page scripts.

### Gaps
- No controlled late-2026 test of any blocker on these sites. No reliable evidence for TikTok's website or for Wipr or 1Blocker on social feeds.

## Can HTTPS-filtering or local VPN apps remove in-app ads?

### Takeaway
AdGuard for iOS (including Pro) is a Safari-plus-DNS tool, not an HTTPS filter for apps. Surge and Quantumult X can decrypt some app traffic with a trusted root certificate, but results are fragile, pinned apps resist, and the security cost is too high to recommend to ordinary users.

### Cited Findings
- AdGuard states system-wide blocking on iOS is DNS only. Its founder says DNS does not show full URLs, and URL-level blocking on iOS has been Safari only. — [AdGuard KB](https://adguard.com/kb/adguard-for-ios/solving-problems/system-wide-filtering); [AdGuard interview](https://adguard.com/en/blog/techlore-interviews-afds-andrey-meshkov-breaks-down-apples-new-system-wide-filtering-api.html) [High]
- AdGuard's HTTPS-filtering documentation (certificate installed so that youtube.com or facebook.com can be filtered) is general product documentation, not an iOS app feature. Apps that do not trust the certificate are not filtered. — [AdGuard KB](https://kb.adguard.com/general/https-filtering) [High for the trust limit; the iOS exclusion follows from the previous bullet]
- Apple's iOS 26 URL-filter framework (NEURLFilter) may allow system-wide URL filtering without a root certificate; AdGuard's founder expected to use it, for paying users. — [AdGuard interview](https://adguard.com/en/blog/techlore-interviews-afds-andrey-meshkov-breaks-down-apples-new-system-wide-filtering-api.html); [Apple forum](https://developer.apple.com/forums/thread/844103) [Medium: shipped status unverified]
- Quantumult X is on the App Store. A community configuration describes generating and fully trusting its own certificate and includes YouTube ad rules, warning that they may need manual adjustment. — [App Store](https://apps.apple.com/app/id1443988620); [Profiles4limbo summary](https://www.sourcepulse.org/projects/1536593) [Low-Medium]
- Modifying YouTube's decrypted app responses has been demonstrated on Apple TV using a trusted certificate. This shows feasibility, not reliability on iPhone. — [Korben](https://korben.info/en/blocking-youtube-ads-apple-tv-one-byte.html) [Medium]
- A Privaxy user said most Google apps pin certificates but YouTube on iOS did not appear to, and still saw pre-roll ads. — [Privaxy GitHub](https://www.github.com/Barre/privaxy/issues/96) [Low: one dated anecdote]
- Standard interception tools have limited support for QUIC. — [NDSS MADWeb 2026 paper](https://www.ndss-symposium.org/wp-content/uploads/madweb2026-24.pdf) [High]
- In 2017 Apple told a developer it would no longer accept VPN or root-certificate ad blockers that work in other apps. — [MacRumors](https://macrumors.com/2017/07/14/apple-ad-blocking-app-crackdown) [High historically; dated]
- Current guideline 5.4 lets approved content-blocking providers use the VPN API and requires VPN apps to come from organisations. — [Apple guidelines](https://developer.apple.com/app-store/review/guidelines/) [High]

**Root certificate risk**
- iOS does not trust a manually installed root for SSL/TLS until the user turns on full trust in Settings > General > About > Certificate Trust Settings. — [Apple](https://support.apple.com/102390) [High]
- The owner of a trusted root certificate can read encrypted traffic, which users may not realise. — [EFF](https://www.eff.org/deeplinks/2019/02/powerful-permissions-wimpy-warnings) [High; 2019]
- Apple previously removed App Store apps that installed root certificates because they could expose traffic. — [PCWorld](https://www.pcworld.com/article/2991011/security/apple-removes-apps-from-store-that-could-spy-on-your-data-traffic.html) [High; 2015]

### Inferences
- Pinning means an app accepts only its expected certificate or key. A pinned app will fail to connect or must be excluded from decryption, so its ads stay.
- Main exposures: a leaked or shared certificate key, a malicious downloaded profile or remote rule script, and interception of passwords, messages and banking. A key generated on the device is less risky than one supplied by someone else, but remote scripts still see decrypted data.
- Anyone who installed such a certificate and no longer needs it should turn off its trust and delete the profile.

### Gaps
- No current source on pinning in Instagram, Facebook, TikTok, X, Reddit or Spotify for iOS. Do not state per-app pinning as fact.
- No source was found on Surge's effectiveness against in-app ads, and no NCSC or CERT advisory specific to this use.

## What are the risks of sideloaded modified apps?

### Takeaway
Not recommended. Modified apps combine malware exposure, account loss and terms breaches, and can stop working when a signing certificate is revoked.

### Cited Findings
- Netcraft found malware in around 5% of sampled iOS apps on third-party marketplaces, and over 1,000 apps impersonating brands including YouTube, Instagram, Facebook and Spotify. — [Netcraft](https://www.netcraft.com/blog/apple-dma-app-store-malware-review) [Medium: pre-DMA stores, security vendor]
- Apple's threat analysis argues sideloading raises malware risk. — [Apple PDF](https://www.apple.com/privacy/docs/Building_a_Trusted_Ecosystem_for_Millions_of_Apps_A_Threat_Analysis_of_Sideloading.pdf) [Medium: Apple has a commercial interest]
- Intego says sideloaded apps can carry malware, especially pirated, cracked or modified ones. — [Intego](https://www.intego.com/mac-security-blog/?p=105439) [Medium]
- Pirated apps have been distributed by misusing Apple enterprise certificates; Spotify has cited its terms against tools that block ads. — [Khaleej Times](https://www.khaleejtimes.com/business/pwned-software-pirates-use-apple-tech-to-put-hacked-apps-on-iphones?amp=1) [Medium; dated, about 2019]

### Inferences
- The user signs in to a modified app with real credentials, so its author could capture the password or session.
- Modified apps miss official security updates until someone rebuilds them.
- EU alternative marketplaces are a legal distribution route, but do not make a modified copy of YouTube or Spotify authorised.

### Gaps
- No reliable data on how often accounts are banned. Claims of bans "within days" came from low-quality sites and should not be repeated.

## Which iOS and account settings reduce ad targeting?

### Takeaway
Settings change which ads appear and how much data is used. They do not remove ads.

### Cited Findings
**iPhone**
- Settings > Privacy & Security > Apple Advertising > Personalised Ads off. This covers App Store, Apple News and Stocks; Apple says it may not reduce the number of ads. — [Apple](https://support.apple.com/en-us/105131) [High]
- App Tracking Transparency requires apps to ask before tracking across other companies' apps and sites. — [Apple privacy](https://www.apple.com/privacy/control/) [High]
- The feature remains in Europe, but from a 16 September 2026 notice only an alternative prompt is available for apps distributed in Germany, France, Italy, Poland and Romania. — [Apple Developer](https://developer.apple.com/news/?id=idsft9ai) [High]
- Germany's regulator closed its case in August 2026 after Apple agreed to change the prompt wording. — [MacRumors](https://macrumors.com/2026/08/17/apple-app-tracking-transparency-changes-germany) [High]

**Per app**
- YouTube: My Ad Center can turn personalised ads off for the Google account across signed-in devices. — [Google](https://support.google.com/My-Ad-Center-Help/answer/12155656?hl=en); [YouTube Help](https://support.google.com/youtube/answer/9487666?hl=en) [High]
- Instagram and Facebook: Accounts Center > Ad preferences, including activity from ad partners. — [Proton](https://proton.me/blog/turn-off-meta-personalized-ads) [Medium]
- TikTok: free users can adjust ad preferences in Settings, but UK free users cannot fully opt out. — [TikTok newsroom](https://newsroom.tiktok.com/introducing-tiktok-ad-free-more-choices-for-how-you-experience-ads?lang=en-GB); [Social Media Today](https://www.socialmediatoday.com/news/tiktok-launches-ad-free-offering-in-uk/819920/) [Medium]
- X: Settings and privacy > Privacy and safety > Ads preferences. — [Total Defense](https://www.totaldefense.com/?p=18776) [Low: menu path from a secondary source]
- Reddit: removed the opt-out for personalisation based on on-platform activity in 2023, outside select countries. — [Social Media Today](https://www.socialmediatoday.com/news/reddit-removes-the-option-to-opt-out-of-ad-personalization-based-on-in-app/695109/); [Search Engine Land](https://searchengineland.com/?p=432666) [Medium; dated; country exception is from background knowledge, not the extract]
- Spotify: Account Privacy page > Tailored Ads off. Spotify says this does not decrease the number of ads. — [Spotify](https://support.spotify.com/us/article/data-rights-and-privacy-settings/) [High]

### Inferences
- "Allow Apps to Request to Track" can be switched off once under Privacy & Security > Tracking, which denies all requests (menu path from background knowledge). It does not stop a platform using activity inside its own app.

### Gaps
- Current menu names for TikTok, X and Reddit could not be checked against official help pages.
