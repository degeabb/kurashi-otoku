# Weekly Threads post template (manual scheduling)

Used since 2026-12-10 (Q4 Grassroots). Posts are scheduled by hand in the Threads app, 20:00 JST.
Validate each post before scheduling: `.venv/bin/python -c "import sys; sys.path.insert(0,'social'); from post_threads import prepare_text; print(len(prepare_text(open('post.txt').read())))"`
(adds/keeps #PR, ≤500 chars, site link required, blocks confidential reward terms).

## Post structure

```
#PR <hook: one line naming the reader's problem>
<2–4 short lines or ・bullets with concrete, verified facts>
<disclosure if the link leads to the referral guide: "I'm a Rakuten Group employee; the guide uses my referral link">
<UTM link>
```

Rules: one practical topic per post; facts only from `social/content.yaml` or the live site;
show trade-offs; never state the operator's reward details; JA and EN alternate.

## UTM convention (needed to compare SNS vs organic search in GA4)

```
?utm_source=threads&utm_medium=social&utm_campaign=q4_grassroots&utm_content=<topic>
```

- `utm_source`: threads | x | instagram
- `utm_medium`: always `social`
- `utm_campaign`: `q4_grassroots` (until 2026-12-24), then `<yyyy>q<n>_sns`
- `utm_content`: short topic slug, e.g. `prep`, `unlimited_price`, `speed`, `roaming10gb`
- Put `#anchor` AFTER the query string.

## Where to read results (GA4)

Reports → Engagement → Events → `affiliate_click` (key event), add dimension
**Session source / medium** (threads / social vs google / organic) and **Page language** /
**CTA location** (custom dimensions registered 2026-11-18).

## Topic backlog

1. What to prepare before applying for a SIM in Japan (posted first, `prep`)
2. Unlimited plan prices: Rakuten ¥3,278 vs big three ¥7,788–¥8,448 (`unlimited_price`)
3. Measured speeds: download vs upload (`speed`)
4. Overseas roaming 10GB/month from Dec 2026 (`roaming10gb`)
5. Two referral conditions people miss (`conditions`)
6. Light-use plans: IIJmio 5GB ¥950, LINEMO 3GB ¥990 (`light_plans`)
7. Creating a Rakuten ID (`rakuten_id`)
