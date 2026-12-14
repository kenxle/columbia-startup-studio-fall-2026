# Reddit campaign evidence

Six original screenshots were received November 30 and copied without image changes. The receipt date in each filename is not a claim about its capture timestamp.

| Original evidence | What it establishes |
| --- | --- |
| [Campaign settings](reddit_campaign_settings_received_2026-11-30.png) | Displayed $100 lifetime budget, scheduled dates, objective, app destination, pixel and campaign ID `2641341364389663105` in the address bar. |
| [Targeting and assets](reddit_campaign_targeting_received_2026-11-30.png) | Displayed iOS 14+ targeting, existing-user exclusion, community inputs, asset counts and calls to action. |
| [Audience personas](reddit_audience_personas_received_2026-11-30.png) | Inferred segment shares and CTRs, without a visible report date range. |
| [Associated communities](reddit_audience_communities_nov16-22_received_2026-11-30.png) | Community-associated reach excerpt for November 16–22, not the full scheduled campaign. |
| [Campaign Dashboard](reddit_campaign_delivery_nov22-28_received_2026-11-30.png) | November 22–28 totals: $100 spent, 7,607 impressions, 40 clicks, 0.526% CTR, $2.50 CPC and $13.15 eCPM. Selected row is currently Not delivering; the separate 660-impression row is excluded. |
| [Delivery trend](reddit_campaign_delivery_trend_nov22-28_received_2026-11-30.png) | Matching period totals and dated trend points across November 22–28. No numeric daily totals are visible. |

The [evidence manifest](evidence_received_2026-11-30.json) records original filenames, PNG dimensions, SHA-256 hashes and extracted fields. The [audience transcription](../analytics/reddit_audience_received_2026-11-30.md) explains the visible values and limits. The original November 22 setup JSON remains unchanged; the later manifest supplements it with the newly visible campaign ID.

The first two images are Edit Campaign views with a Save button. They do not establish active status or whether the displayed edit values were saved. No overall impressions, clicks, spend, installs or signup totals are visible in these images.

The two later Dashboard images provide nonzero delivery and spend evidence. The [performance manifest](performance_evidence_received_2026-11-30.json) stores their original hashes and extracted totals. Zheli confirmed that the checked 7,607-impression row is the November 22 campaign. The report timezone and attribution window are not visible. Its current Not delivering status is recorded as shown, without inferring the full reason from clipped text.

## Still needed

- Attributed install and signup counts, with the report timezone and attribution window. They are not visible in the supplied images.
- Signup tracking proof in `analytics/`, and original pre-launch bar/commit evidence if available.
- Full-campaign geographic breakdown if available.

Retain original screenshots or exports with their reporting windows. Keep daily totals separate from cumulative campaign totals. The GA test visit and signup evidence belongs in `analytics/`.
