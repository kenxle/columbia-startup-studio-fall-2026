# Did the waitlist signup retain the campaign link?

**AstraPath · December 19, 2026 · New York**  
[One-page report](utm-retest-dec19.pdf) · [Events sent](dec19-05-sent-hits.jpg)

Yes. The confirmation page ended in `?from=home`. Its signup event still showed the tagged homepage under **Page Referrer**. That field lets us match the signup to the link we opened. It cannot establish how GA4 credited the session.

## Two checks on the live site

We opened a tagged URL directly, entered a test address and clicked **Open AstraPath in Milstein** after the confirmation appeared. We repeated the sequence with a new test address and the English Tag Assistant interface. The five captures here show the second run. Each column below counts actions within one connected run.

| Campaign label | Tagged landing | Waitlist signup | Milstein click |
| --- | ---: | ---: | ---: |
| `pola_astrapath_qa_20261219` | 1 | 1 | 1 |
| `pola_astrapath_qa_20261219_en` | 1 | 1 | 1 |

Both runs used the original source, medium and content. We supplied those values ourselves. We counted only connected runs that we could inspect. An earlier attempt without a visible confirmation is outside this table.

`https://astrapath-indoornav.netlify.app/?utm_source=meta&utm_medium=paid&utm_campaign=pola_astrapath_qa_20261219_en&utm_content=ad1`

## Reading the screenshots

1. [Landing page view](dec19-01-landing.jpg) shows the four UTM fields in Page Location. Tag Assistant appended the debug parameter.
2. [Waitlist confirmation](dec19-02-confirmation.jpg) shows the success message and the link to the Milstein planner.
3. [Signup details](dec19-03-waitlist.jpg) show `sign_up`, `ep.method=waitlist` and `ep.signup_page=home`. This distinguishes the form from the planner’s automatic browser registration.
4. [Milstein click](dec19-04-milstein.jpg) shows the destination `https://astrapath-milstein.fly.dev/`. We stopped counting at the click. We could not verify a route preview.
5. [Hits Sent](dec19-05-sent-hits.jpg) lists the newest event first. The two page views cover the landing and the confirmation. The generic click and the named `open_app` describe a single action.

![Google Tag Assistant summary for the English repeat](dec19-05-sent-hits.jpg)

## Decision

The browser sent the expected events to `G-T6NKRMZNNS`. Netlify storage and GA4 session attribution remain unverified. Exclude both QA campaigns from acquisition reporting. The [December 4 check](README.md) also falls outside the [December 5–12 paid experiment](../../hw9-ad-result-and-cold-start/ad-result-screenshots/README.md).
