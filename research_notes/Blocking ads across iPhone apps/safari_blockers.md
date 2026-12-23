# Strongest ad blocking in Safari on iPhone (as of 23 December 2026)

**How to read the evidence tags**
- **[P]** primary file read directly today (source code, repository docs, registry data).
- **[S]** seen only in a search-engine summary; the page itself was not opened. This session's network blocked apps.apple.com, adguard.com, adblock-tester.com, easylist.to, pgl.yoyo.org and oisd.nl. Every App Store price and iOS requirement below is [S], so confirm on the phone before relying on it.
- **[M]** measured by this researcher today from downloaded list files.

## How do the App Store blockers compare (strength, YouTube, price, privacy, iOS version, independent tests)?

### Takeaway
No trustworthy independent head-to-head test was found, so any ranking is a judgement from architecture and documentation. For a non-technical user without a Mac, uBlock Origin Lite (free, no servers contacted, very actively updated) is the best-supported single pick; AdGuard is the best-supported alternative if the same app should also do DNS blocking in other apps (Premium). None can promise ad-free YouTube.

### Cited Findings

**Comparison table (prices US unless stated)**

| App | Price | iOS needed | How it blocks | Privacy evidence |
|---|---|---|---|---|
| uBlock Origin Lite | Free [S] ([listing](https://apps.apple.com/app/ublock-origin-lite/id6745342698)) | Conflicting: 18.0 / 18.5 in search summaries [S]; manifest needs Safari 18.6+ [P] ([manifest](https://raw.githubusercontent.com/gorhill/uBlock/master/platform/mv3/safari/manifest.json)) | Safari Web Extension (declarative rules + CSS/JS injection) [P] | "never makes network requests to any remote servers" [P] ([FAQ](https://github.com/uBlockOrigin/uBOL-home/wiki/Frequently-asked-questions-(FAQ))) |
| AdGuard (free) | Free [S] | iOS 13+ [P] ([KB](https://github.com/AdguardTeam/KnowledgeBase/blob/master/docs/adguard-for-ios/installation.md)); KB may lag the store | Six content blockers [P] ([KB](https://github.com/AdguardTeam/KnowledgeBase/blob/master/docs/adguard-for-ios/features/safari-protection.md)) | Web extension needs page access, "doesn't use it for any purpose other than blocking ads" (vendor claim) [P] ([KB](https://github.com/AdguardTeam/KnowledgeBase/blob/master/docs/adguard-for-ios/web-extension.md)) |
| AdGuard Premium | Conflicting [S]: $0.99/mo, $4.99/yr, $12.99 lifetime in one listing; lifetime $8.99 or $5.99 in others ([listing](https://apps.apple.com/app/adguard-ad-blocker-privacy/id1047223162)) | same | Adds DNS protection, advanced rules, custom + security filters [P] ([free vs full](https://github.com/AdguardTeam/KnowledgeBase/blob/master/docs/adguard-for-ios/features/free-vs-full.md)) | same |
| Wipr 2 | $4.99 one-time, optional tips [S] ([listing](https://apps.apple.com/us/app/wipr-2/id1662217862)) | 17.0+ [S] | Content blockers plus "Wipr Extra" extension [S] | Not verified |
| 1Blocker | $2.99/mo, $14.99/yr, $39.99 lifetime, 2-week trial [S] ([vendor](https://support.1blocker.com/en/articles/9311943-1blocker-premium)); free tier allows one category at a time, per a review blog [S] ([itechguides](https://www.itechguides.com/best-ad-blockers-for-iphone-and-ipad-in-2026/)) | Not found | Content blockers (extension details not verified) | Not verified |
| Ghostery | Free, optional donations as in-app purchases [S] ([listing](https://apps.apple.com/app/ghostery-privacy-ad-blocker/id6504861501)) | 18.7+ [S] ([vendor](https://www.ghostery.com/blog/how-to-block-ads-iphone-ipad)) | Safari extension [S] | Not verified |
| AdBlock Pro | Free download; premium about $9.99/yr with 7-day trial (Mozambique storefront); 39.99 EUR lifetime (Serbian storefront) [S] ([listing](https://apps.apple.com/app/id1018301773)) | Not found | Safari only [S] | Not verified |

**uBlock Origin Lite details**
- Default rules include uBlock's own filters, EasyList, EasyPrivacy and Peter Lowe's list. [P] — [uBOL README](https://github.com/uBlockOrigin/uBOL-home)
- The Safari build dropped some lists from its default rulesets in March 2026 (release 2026.322.1735), so Safari defaults can be thinner than the README says. [P] — [changelog](https://github.com/uBlockOrigin/uBOL-home/blob/main/CHANGELOG.md)
- Generic cosmetic filtering (hiding leftover ad boxes) is off by default; it needs filtering mode "Complete". Default ruleset is about 17K rules. [P] — [FAQ](https://github.com/uBlockOrigin/uBOL-home/wiki/Frequently-asked-questions-(FAQ))
- Author says it is less effective than full uBlock Origin against sites that fight ad blockers. [P] — [FAQ](https://github.com/uBlockOrigin/uBOL-home/wiki/Frequently-asked-questions-(FAQ))
- Filters update only when the app updates; author advises against running another content blocker alongside. [P] — [FAQ](https://github.com/uBlockOrigin/uBOL-home/wiki/Frequently-asked-questions-(FAQ))
- Actively maintained: package commits on 18 and 23 December 2026. [P] — [repo](https://github.com/uBlockOrigin/uBOL-home). App Store release timing was not checked.
- Setup trap: one guide found the extension greyed out until Screen Time's Content & Privacy Restrictions was turned off (2025). [S] — [Gigazine](https://gigazine.net/gsc_news/en/20250806-ublock-origin-lite)

**AdGuard details**
- More lists is not better: many filters enabled at once "reduces the quality of ad blocking". [P] — [KB](https://github.com/AdguardTeam/KnowledgeBase/blob/master/docs/adguard-for-ios/features/safari-protection.md)
- "Advanced protection" (rules for complex ads) is Premium only, so the free version is weaker on hard sites. [P] — [free vs full](https://github.com/AdguardTeam/KnowledgeBase/blob/master/docs/adguard-for-ios/features/free-vs-full.md)

**YouTube in Safari**
- AdGuard calls scriptlets and extended CSS "absolutely irreplaceable" for cases such as YouTube pre-roll ads; plain content blockers cannot run them. [P] — [KB](https://github.com/AdguardTeam/KnowledgeBase/blob/master/docs/adguard-for-ios/web-extension.md)
- AdGuard says YouTube is moving to server-side insertion, where the ad is part of the video stream. Undated in results. [S] — [AdGuard blog](https://adguard.com/en/blog/youtube-server-side-ad-insertion.html)
- uBOL: one 2025 test on iOS 18.6 reported no YouTube ads [S] ([comss.ru](https://www.comss.ru/page.php?id=17199)); a guide says it usually works in Optimal/Complete but can lapse until the next update [S] ([gHacks](https://www.ghacks.net/2025/08/05/ublock-origin-lite-for-safari-released-for-ios-ipados-and-macos/)); competitor Ghostery says it is unreliable [S] ([Ghostery](https://www.ghostery.com/blog/ublock-origin-not-working-on-youtube)).
- Wipr 2: store reviews say it reduces but does not stop YouTube ads [S] ([listing](https://apps.apple.com/us/app/wipr-2/id1662217862)). AdBlock Pro's listing claims YouTube blocking in Safari; vendor claim only [S] ([listing](https://apps.apple.com/app/id1018301773)).

**Independent tests**
- Only affiliate, vendor or single-tester material surfaced. Example: a claim of AdGuard 100/100 and 1Blocker 77/100 on test pages. Test-page scores are not real-site measurements. [S] — summary of results including [techqe](https://techqe.com/what-ad-blocker-actually-works-on-safari-top-5-picks-for-2026/) and [Magic Lasso](https://www.magiclasso.co/insights/best-safari-ad-blockers/) (a competing vendor); exact page for the scores not confirmed.
- An Alibaba "lifetips" page cites an "ETH Zürich audit" and WebPageTest figures that could not be verified. Do not use. — [page](https://lifetips.alibaba.com/tech-efficiency/the-ios-ad-blockers-that-speed-up-your-browsing-the-mos)

### Inferences
- Recommend uBOL first on iOS 18.6+, set to Complete and allowed on all websites. If the phone is older, AdGuard free is the fallback.
- Choose one Safari blocker, not several.
- If the user wants one app for Safari and other apps, AdGuard Premium is the documented fit.

### Gaps
- Live App Store prices, privacy labels, ratings and iOS minimums (site blocked).
- Current (late 2026) YouTube results for any app.
- iOS minimum for 1Blocker and AdBlock Pro; privacy details for Wipr, 1Blocker, Ghostery and AdBlock Pro.

## What are the technical limits of WebKit content blockers, and what do Safari Web Extensions add?

### Takeaway
The hard limit is 150,000 rules per content blocker; several blockers can ship in one app. The homemade blocker uses about 200 rules, so capacity is not its problem: coverage and missing rule types are.

### Cited Findings
**Rule limits**
- WebKit rejects the whole list above 150,000 rules (`maxRuleCount = 150000`, error "Too many rules in JSON array"). [P] — [ContentExtensionParser.cpp](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/contentextensions/ContentExtensionParser.cpp)
- It was 50K before iOS 15. [P] — [AdGuard KB](https://github.com/AdguardTeam/KnowledgeBase/blob/master/docs/adguard-for-ios/features/safari-protection.md)
- AdGuard ships six content blockers on iOS, so multiple extensions per app is established practice. [P] — [same KB](https://github.com/AdguardTeam/KnowledgeBase/blob/master/docs/adguard-for-ios/features/safari-protection.md)
- Failures can happen under the cap: a developer reported reload failure above 45K rules on an iPhone 12, iOS 18. Single report. [S] — [Apple forum](https://developer.apple.com/forums/thread/774008)

**Rule format (current WebKit main; newer items may need recent iOS)** [P]
- Actions: `block`, `block-cookies`, `css-display-none`, `ignore-previous-rules`, `ignore-following-rules`, `make-https`, plus `redirect`, `modify-headers` and `notify` in the engine. — [parser](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/contentextensions/ContentExtensionParser.cpp)
- Triggers: `url-filter`, `resource-type`, `load-type`, `load-context`, `request-method`, and one of `if-domain`, `unless-domain`, `if-top-url`, `unless-top-url`, `if-frame-url`, `unless-frame-url`. More than one condition is an error. — [parser](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/contentextensions/ContentExtensionParser.cpp)
- `if-frame-url` and `$method` conversion are used only for Safari 26+. — [SafariConverterLib](https://github.com/AdguardTeam/SafariConverterLib)
- Resource types include `document`, `image`, `style-sheet`, `script`, `font`, `raw`, `fetch`, `websocket`, `media`, `popup`, `ping`, `other`. — [ResourceLoadInfo.cpp](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/loader/ResourceLoadInfo.cpp)
- Domains in conditions must be lowercase ASCII (punycode). One malformed rule fails the entire list; an invalid CSS selector is merely skipped. — [parser](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/contentextensions/ContentExtensionParser.cpp)

**Regex limits** [P] — [URLFilterParser.cpp](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/contentextensions/URLFilterParser.cpp)
- Allowed: literals, `.`, character ranges, plain groups, `?` `*` `+`, `^` at start, `$` at end.
- Rejected: `|` alternation, `{n,m}` counts, `\d`/`\w` style classes, `\b`, lookarounds, backreferences, non-ASCII.

**What Safari Web Extensions add**
- Scriptlets, script rules and extended CSS can be applied only through an extension's JavaScript, not through content blocker JSON. [P] — [SafariConverterLib](https://github.com/AdguardTeam/SafariConverterLib)
- Safari scripts may run later than the page's own scripts, which weakens scriptlets. [P] — [SafariConverterLib](https://github.com/AdguardTeam/SafariConverterLib)
- WebKit's Web Extension limits: 100 static rulesets, 50 enabled, 30,000 dynamic + session rules. [P] — [WebExtensionConstants.h](https://github.com/WebKit/WebKit/blob/main/Source/WebKit/Shared/Extensions/WebExtensionConstants.h)
- Apple forum: extension declarative rules are translated to content blocker rules under the same 150,000 limit. [S] — [Apple forum](https://developer.apple.com/forums/thread/756931)
- Cost: broad page access. uBOL asks for `<all_urls>`. [P] — [manifest](https://raw.githubusercontent.com/gorhill/uBlock/master/platform/mv3/safari/manifest.json) A pure content blocker needs none.

**State of the homemade blocker (local files, read only)** [M]
- `ad-blocker/ContentBlocker/filters.json` has 166 domains, a few URL filters, and cosmetic selectors; deployment target is iOS 16.0; one content blocker extension.
- `RuleBuilder.swift` applies `third-party` to every network rule. Its domain pattern `^[a-z]+://([^/:]+\.)?domain[/:]` fits the regex subset. The allowlist is a final `ignore-previous-rules`, which is the correct order.
- Installing it needs a Mac with Xcode; with a free Apple account it stops opening after 7 days (its own README).

### Inferences
- Adding about 50K to 70K domain rules fits in one extension. Splitting into separate ads / privacy / cosmetic extensions would lower the reload-failure risk, but each extension then needs its own copy of the allowlist rule. (Isolation between extensions was not confirmed in a source.)
- Validate lists in CI by compiling with WebKit; the repo's existing WebKitGTK test is suited to this, though it does not prove an iPhone's memory limits.

### Gaps
- No source for a maximum number of content blocker extensions per app.
- Whether third-party Safari content blockers may use `redirect` / `modify-headers` (present in the engine, not confirmed for apps).
- Safe rule count on older iPhones.

## Which filter lists can be bundled, under what licences, and what do these require in a public GitHub repository?

### Takeaway
EasyList/EasyPrivacy are the easiest strong choice (GPLv3+ or CC BY-SA 3.0+, your pick). HaGeZi, OISD and AdGuard are GPLv3. Avoid bundling Peter Lowe's list: it is labelled non-commercial with a custom licence.

### Cited Findings

| List | Licence | Size today | Fit |
|---|---|---|---|
| EasyList | GPLv3+ **or** CC BY-SA 3.0+ [S] ([licence page](https://easylist.to/pages/licence.html)); same dual licence in uBlock's table [P] ([wiki](https://github.com/uBlockOrigin/uBlock-issues/wiki/Filter-list-licenses)) | ~84.8K lines [M] | Best general ad list; needs conversion |
| EasyList ad-server file only | same | 49,979 simple domain rules [M] ([file](https://github.com/easylist/easylist/blob/master/easylist/easylist_adservers.txt)) | Trivial to convert; under the cap |
| EasyPrivacy | same dual licence [S/P] | ~57.6K lines [M] | Trackers; needs conversion |
| HaGeZi Light / Pro mini | GPL-3.0 [P] ([LICENSE](https://github.com/hagezi/dns-blocklists/blob/main/LICENSE)) | 103,208 / 123,919 domains [P] | Plain domains; under the cap but heavy |
| OISD small | GPL-3.0 [P] ([LICENSE](https://github.com/sjhgvr/oisd/blob/main/LICENSE)) | 69,593 [P] | Plain domains, motto "Block. Don't break." |
| AdGuard Base (and Mobile Ads) | GPL-3.0 [P] ([LICENSE](https://github.com/AdguardTeam/AdguardFilters/blob/master/LICENSE)) | not counted | Needs SafariConverterLib |
| Peter Lowe | "McRae GPL", non-commercial [P: uBlock wiki] ([wiki](https://github.com/uBlockOrigin/uBlock-issues/wiki/Filter-list-licenses)); a third-party repo suggests WTFPL, which conflicts [S] | 3,580 [P] ([copy](https://github.com/uBlockOrigin/uAssets/blob/master/thirdparties/pgl.yoyo.org/as/serverlist)) | Small and clean, but licence risk |

- EasyList attribution wording: credit "The EasyList authors (https://easylist.to/)" as the source; externally hosted files referenced by the repo may have other terms. [S] — [Chromium's copy](https://chromium.googlesource.com/chromium/src/+/refs/tags/92.0.4515.46/third_party/subresource-filter-ruleset/LICENSE)
- FSF's licensing manager noted it is unclear whether such data files are copyrightable at all, and urged caution. [P] — [quoted in uBlock wiki](https://github.com/uBlockOrigin/uBlock-issues/wiki/Filter-list-licenses)
- HaGeZi calls Pro mini its version for browser/mobile blockers and Light the no-admin, low-breakage one. [P] — [list headers](https://github.com/hagezi/dns-blocklists)
- HaGeZi Multi lists remove domains covered through CNAME; browser blockers do not follow CNAMEs, so some domains slip through. Pick one tier only. [P] — [FAQ](https://github.com/hagezi/dns-blocklists/blob/main/FAQ.md)

**Overlap measured today** [M] (parent-domain matching; counts of domains, not of ads seen)
- The homemade 166 domains cover 86 of 49,979 EasyList ad servers (0.2%), 158 of 3,580 Peter Lowe entries (4.4%), 7,198 of 123,919 HaGeZi Pro mini entries (5.8%) and 171 of 69,593 OISD small entries (0.2%).
- In reverse, 134 of the 166 are already in HaGeZi Pro mini, 125 in Peter Lowe, 89 in OISD small and 80 in the EasyList ad-server file. Keep the hand-picked set and add to it; do not replace it.
- HaGeZi Pro mini written as WebKit JSON is about 17.5 MB.

### Inferences
- What the licences mean in practice (reading of the licences, not legal advice):
  - GPLv3 list: keep the copyright/licence notices, include the GPLv3 text, mark that the file was modified and when, and publish the source form plus the conversion script. A public repo already does most of this.
  - CC BY-SA option (EasyList): credit the authors, link the licence, state changes, and license the converted list under the same terms.
  - Put list data in its own folder with a LICENSE and NOTICE. If GPL data is compiled into the app, the simplest safe course is to license the whole app GPLv3.
- Domain counts exaggerate the gap: the 166 are major networks that carry a large share of ads, while EasyList's 50K includes many short-lived pop-up domains.
- Best next step: homemade 166 + EasyList ad servers + EasyPrivacy, plus EasyList's generic and site-specific hiding rules (13,682 lines in the [general hide file](https://github.com/easylist/easylist/blob/master/easylist/easylist_general_hide.txt) [M]).

### Gaps
- Peter Lowe's actual licence text (site blocked).
- Whether distributing GPLv3 data through the App Store is a problem was not researched; it does not affect a personal Xcode install.

## What tools convert lists to WebKit JSON, and are they maintained?

### Takeaway
AdGuard's SafariConverterLib is the maintained standard. For domain-only lists no converter is needed: a short script producing the project's existing pattern is enough. No official npm package of ready WebKit JSON from EasyList was found.

### Cited Findings
- **SafariConverterLib** (Swift, GPL-3.0): v4.3.4 on 10 December 2026, commits on 22 December 2026. Has a command-line `ConverterTool convert` and outputs both Safari JSON and "advanced rules" for an extension. [P] — [repo](https://github.com/AdguardTeam/SafariConverterLib)
  - Not supported: `$csp`, `$redirect`, `$removeparam`, `$replace`, `$cookie` and others. [P] — [README](https://github.com/AdguardTeam/SafariConverterLib)
  - The author's [safari-blocker demo](https://github.com/ameshkov/safari-blocker) shows full integration. [P: linked from README]
- **npm / PyPI packages** [P, registry data]

| Package | Version, date | Licence | Contents |
|---|---|---|---|
| [@adguard/dnr-rulesets](https://www.npmjs.com/package/@adguard/dnr-rulesets) | 7.0.20261221004221, 21 Dec 2026 | GPL-3.0 | AdGuard lists as Chrome-style DNR rules, ~381 MB unpacked; not WebKit JSON |
| [@adguard/tsurlfilter](https://www.npmjs.com/package/@adguard/tsurlfilter) | 7.0.1, 11 Dec 2026 | GPL-3.0 | Rule engine |
| [@eyeo/filterlists](https://www.npmjs.com/package/@eyeo/filterlists) | 1.0.112, 21 Dec 2026 | GPL-3.0 | Raw list text, files named by ID |
| [@ghostery/adblocker](https://www.npmjs.com/package/@ghostery/adblocker) | 2.20.3, 28 Oct 2026 | MPL-2.0 | Rule engine |
| [very-good-adblock](https://www.npmjs.com/package/very-good-adblock) | 0.4.2, 29 Nov 2026 | MIT | Ready WebKit JSON (3 network lists, ~29K rules) plus YouTube scripts; first published 2 Nov 2026 |
| [@gorhill/ubo-core](https://www.npmjs.com/package/@gorhill/ubo-core) | 0.1.30, Oct 2024 | GPL-3.0 | uBlock engine; stale |
| [braveblock](https://pypi.org/project/braveblock/) | 0.5.1, Feb 2024 | MIT | PyPI matcher only |
| [adblockparser](https://pypi.org/project/adblockparser/) / [abp-blocklist-parser](https://pypi.org/project/abp-blocklist-parser/) | 2016 / 2020 | MIT / GPLv3 | Abandoned parsers |

### Inferences
- Lists can be pulled at build time straight from raw.githubusercontent.com (worked in this session), avoiding npm.
- Treat very-good-adblock with caution: under two months old, single author, and the origin of its rule data was not checked. If derived from EasyList, an MIT label would not remove EasyList's terms.
- A scheduled job that refetches, converts, tests and commits lists would fix staleness, but the installed app still needs a rebuild unless it downloads lists itself.

### Gaps
- Whether ConverterTool builds on Linux was not tested; the README and Package.swift do not state it.

## What does combining a DNS blocker with a Safari content blocker add?

### Takeaway
They cover different gaps: DNS reaches other apps and hidden (CNAME) trackers; the content blocker handles same-domain ads and empty ad boxes in Safari. Using one of each is worthwhile; neither fixes ads inside the YouTube app.

### Cited Findings
- HaGeZi: DNS only works when the ad has its own domain. YouTube, Spotify, Twitch and Facebook serve ads from the same domains as content, and no DNS list can work around it. [P] — [FAQ section 6](https://github.com/hagezi/dns-blocklists/blob/main/FAQ.md)
- HaGeZi recommends running both: a browser blocker can remove ads served from the same domain. [P] — [FAQ](https://github.com/hagezi/dns-blocklists/blob/main/FAQ.md)
- DNS filters generally check the whole CNAME chain and catch cloaked trackers; browser blockers mostly cannot. [P] — [FAQ section 12](https://github.com/hagezi/dns-blocklists/blob/main/FAQ.md)
- uBOL confirms no declarative-rule engine supports CNAME uncloaking. [P] — [uBOL FAQ](https://github.com/uBlockOrigin/uBOL-home/wiki/Frequently-asked-questions-(FAQ))
- AdGuard's DNS protection covers all apps and browsers, not just Safari (Premium). [P] — [KB](https://github.com/AdguardTeam/KnowledgeBase/blob/master/docs/adguard-for-ios/features/free-vs-full.md)
- Independent research on DNS-only blocking is mixed: four DNS lists on smart TVs were found ineffective at fully stopping ads and tracking (2019, TVs not phones). [S] — [arXiv 1911.03447](https://arxiv.org/pdf/1911.03447)

### Inferences

| Ad type | DNS only | Safari blocker only | Both |
|---|---|---|---|
| Third-party ads in Safari | Yes, blank boxes may remain | Yes | Yes |
| Same-domain ads in Safari | No | Often | Often |
| CNAME-cloaked trackers | Often | Mostly no | Often |
| Ads in other apps from ad networks | Often | No | Often |
| YouTube / Instagram / Facebook app ads | No | No | No |

- uBOL's advice against a second blocker is about browser content blockers; HaGeZi explicitly recommends DNS plus a browser blocker.

### Gaps
- No study measuring both methods together on iPhone was found.
