# Open TODOs

## SEO / Analytics (2026-07-04 — see decisions/008)
- [x] Fix broken Pages deploy (added `.nojekyll`; Jekyll build was erroring silently)
- [x] Complete hreflang across all languages + x-default
- [x] noindex on credit-cards redirect stubs
- [x] Per-language OG share images + twitter cards (all 41 pages)
- [x] JSON-LD: Organization/WebSite/BreadcrumbList/Article
- [x] **GA4** — installed site-wide (`G-Z2WT21RFVT`) on all 41 real pages 2026-07-19;
      gtag.js placed after `<meta charset>`, redirect stubs excluded
      (privacy policy already references Google Analytics)
- [x] **Google Search Console** — URL-prefix property auto-verified via Google Analytics
      + sitemap.xml submitted 2026-07-19 (see decisions/009)
- [x] **Social promo + AI post system** — draft-generation MVP built 2026-07-19 in `social/`
      (X/Threads/Instagram, 7 langs, draft→manual-post; see decisions/010). Needs user's
      `ANTHROPIC_API_KEY` to run for real.
  - [x] Phase 2 auto-post pipeline built (social/post_threads.py + 2 workflows), then PAUSED 2026-11-30:
        owner chose manual scheduling in the Threads app (no Meta developer account / Facebook login).
        Workflows disabled in GitHub; re-enable per social/THREADS_SETUP.md if that changes.
  - [ ] Weekly: Claude drafts 7 posts (ja/en alternating, #PR first line), owner schedules them in Threads at 20:00 JST
  - [ ] Proper 1080×1080 Instagram images (currently reuses 1200×630 OG cards)
- [ ] Regenerate OG images if branding/taglines change (gen script: scratchpad/make_og.py)

## Legal / accuracy (2026-11-17, see decisions/012)
- [x] Unsupported superlatives on SIM page (国内最安クラス, 業界最安, 最速, 国内最高水準, "best choice") replaced with
      checkable facts (price vs docomo/au/SoftBank, ¥/GB, measured Mbps) in 7 langs
- [x] vi SIM page: stale prices fixed (¥3.168, ¥7.315, ¥7.238, ¥9.625 — missed earlier because vi uses '.' separators)
- [x] Privacy §2 (7 langs): button-click tracking disclosed + Google partner-sites link + GA opt-out add-on; last-updated Nov 2026
- [ ] Note: price-replacement scripts must also match vi '.' thousands separators

- [x] Speed comparison (SIM page, speed tab, 7 langs): bar chart of みんなのネット回線速度 average download + ping
      for all 10 carriers (retrieved 2026-11-17, sources linked: /speeds/mobile_major_carrier/services and
      /speeds/mvno/services); "Fastest Speed" ranking re-ordered to match the data.
  - [ ] Refresh speed data quarterly (values are user-submitted averages and drift); Opensignal blocks automated
        fetching — check its Japan report manually if an independent second source is wanted

## UX (2026-11-17)
- [x] Referral guide: apply button inside step 1; sticky bar + floating banner on all 14 guide pages
- [x] Referral guide: "Before you start" checklist, screenshots capped at 400px (tap to enlarge, width/height set), collapsible FAQ
- [x] GA4 `affiliate_click` event (assets/track.js, 43 pages) with `cta_location` (sticky_bar / float_banner /
      guide_step / guide_bottom / sim_plan_card / top_banner / inline) + `page_lang`
  - [x] `affiliate_click` marked as a GA4 key event (2026-11-18)
  - [x] `cta_location` registered as event-scoped custom dimension "CTA location" (2026-11-18)
  - [x] `page_lang` registered as event-scoped custom dimension "Page language" (2026-11-18)
- [x] Less text (2026-11-17): referral steps 4/5/8 → emoji bullet lists; SIM "Which SIM" cards get icons
      (💰📶💬🪙🏪🌏); FAQs on SIM (7 langs) + credit-cards are tap-to-open
- [ ] **Stale claim**: SIM page coverage section/FAQ say Tokyo subway coverage "complete by July 2026 (予定)" and
      "as of March 2026" — it's past July; re-check Rakuten's current subway status and update (7 langs)
- [ ] Points timeline graphic (login month → months 4/5/6) on referral guide
- [x] Homepage title/meta "¥100,000+/year" → "up to ¥63,984/year" to match the page (7 langs, 2026-11-17)
- [ ] SIM page "March 2026" label → "Prices checked Nov 2026 · speed data Mar 2026"
- [ ] Language suggestion bar (no auto-redirect); dropdown switcher on mobile
- [ ] Verify all pages on a real phone (headless screenshots can't go below ~500px)

## High Priority
- [x] Fix referral guide inaccuracies — done 2026-06-22 (see decisions/006, 007)
  - [x] Re-contract eligibility for previously-cancelled users (decisions/006)
  - [x] Point distribution timeline → months 4-6 (decisions/007)
  - [x] Rakuten Link 10-sec call requirement added (decisions/007)
  - [ ] Point amounts are only in the banner IMAGE — new-line amount now outdated (see 'Banner is outdated' below)
  - [x] Clarify it's Rakuten Group employee referral; only referrer must be an employee, referee can be anyone (2026-06-22)
- [x] Make application entry obvious — banner CTA + floating side banner (decisions/006)
- [x] Referral guide rewritten from the APPLICANT's side with 7 real screenshots, 7 langs (2026-11-17).
      Owner applied via own employee referral link; personal data replaced with dummies + blurred/pixelated.
      Masked sources: guide_screenshots/referee-flow/ ; web images: assets/guides/referee-0*.webp
  - [x] Plan selection screenshot added (JA: referee-04a-plan-ja.webp, others: EN UI referee-04a-plan.webp); step order fixed to
        match checkout (本人確認 → 電話番号 → 受け取り・お支払い)
- [x] Fix password requirement in registration guide — done 2026-11-14, all 7 langs (decisions/011)

## Medium Priority
- [x] Complete zh-cn language (homepage, SIM page, credit cards redirect) — done 2026-11-14 via OpenCC from zh-tw (decisions/011)
  - [ ] Optional: native-speaker polish of zh-cn home/SIM wording
- [x] Add 简中 button to lang-switcher + zh-cn hreflang on all home/SIM pages (2026-11-14)
- [x] vi referral guide diacritics restored (2026-11-17)
- [x] Referral guide aligned with official campaign rules (code 2162, page dated 2026-11-06), 7 langs (2026-11-17):
      2nd+ line & re-contract eligible (max 5 lines), referee can't be a Rakuten employee, login via referral URL
      (or within 7 days after applying), Link call deadline counted from referral login, points 期間限定 6 months,
      amounts 14,000 MNP / 13,000 other shown in referee card
- [ ] JA credit-cards page: lang-switcher buttons have no links (decorative); 简中 not added there
- [x] Sitemap: privacy/about pages added, all 7 langs (2026-11-17)
- [ ] Burmese (my) guide-card copy on homepage written 2026-11-14 — have a native speaker check
- [x] **Cloudflare Email Routing** — done 2026-11-17: contact@japanmobilesim.com → owner's Gmail (rule Active; MX route1-3.mx.cloudflare.net + SPF verified). Catch-all disabled (drop).
  - [ ] Optional: "Send mail as" contact@ from Gmail (needs SMTP relay) so replies don't expose personal address
- [ ] Verify au/SoftBank prices periodically (IIJmio 5GB ¥950 confirmed correct by user 2026-06-22)
  - 2026-11-14 web check → updated SIM pages (7 langs): docomo MAX ¥7,315→¥8,448, au MAX+ ¥7,238→¥7,788,
    Rakuten shown at regular price ¥1,078~/¥3,278 (family-discount ¥3,168 noted), ahamo shown at new
    Dec 1 2026 tiers (40GB ¥3,135 / 60GB ¥4,125 / 120GB ¥5,115) with "¥2,970 until Nov 30" note
  - [x] After 2026-12-01: drop the ahamo "until Nov 30" note (done 2026-12-04)
  - [x] Rakuten overseas data 2GB → 10GB/month (campaign 3503 from 2026-12-01, end date TBD; 2GB counts
        toward plan usage) on 7 SIM pages, 2026-12-04. Re-check monthly: if the campaign ends, revert to 2GB.
  - 2026-11-17 official-page check (mineo.jp, uqwimax.jp, softbank.jp): My Soku ¥990 is max 1.5 Mbps (was 3);
    UQ con ¥2,948→¥2,728 (Tokutoku 2 w/ discounts); SoftBank con replaced (PayToku Unlimited closed to new
    sign-ups 2026-06-01) with Teigaku Unlimited ¥8,008. My Pita / Comicomi Value / Tokutoku 2 / PayToku2 confirmed.
- [ ] **Banner is outdated**: official page (campaign 2162, checked 2026-11-17) says applications from 2026-09-17 get
      MNP 14,000 (5k/5k/4k) / new line **13,000** (5k/4k/4k); Turbo 7,000 unchanged. Banner images still show 11,000.
      JA pages: replaced 2026-11-17 with official creative `assets/rakuten-campaign-banner-ja.webp` (14,000/13,000).
      Non-JA pages: replaced 2026-11-17 with official EN creative `assets/rakuten-campaign-banner-en.webp`.
- [ ] Bump "情報は2026年3月時点" disclaimers to current once speed-ranking data is re-measured
- [ ] Verify guide accuracy periodically (Rakuten may change their registration flow)

## Low Priority
- [ ] Embed QR code somewhere on the site (currently just a generated asset)
- [x] Add guide cards section to non-JA/EN homepages — done 2026-11-14
- [ ] Consider adding more guide topics (e.g., Rakuten Card application, MNP transfer)
