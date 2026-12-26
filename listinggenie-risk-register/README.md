# ListingGenie risk register

Teja Adusumilli · Assessed December 22 to 25, 2026

Working register with score formulas and filters: [ListingGenie Risk Register.xlsx](./ListingGenie%20Risk%20Register.xlsx)

## Executive summary

ListingGenie is a free web app that turns a few property details into MLS-ready listing descriptions for real estate agents. It is a low-risk app: nothing is Critical, no revenue is at stake because the app is free, and every planned fix was built and tested on the live site on December 25, 2026. No open risk is now above Moderate.

**What was fixed and tested**

| Risk | Fix | Score before | Score now |
| --- | --- | --- | --- |
| R-01 Agents lose versions they liked | Every version stays on screen until the tab closes | 12 High | 6 Moderate |
| R-02 Banned wording ends up in listings | Warning on fair housing terms; phone numbers, emails and links removed | 12 High | 8 Moderate |
| R-03 Private details end up in public listings | Warning on words like lockbox, code and divorce | 12 High | 4 Low |
| R-04 False “AI-Powered” claim | All AI wording removed from the site | 9 Moderate | 3 Low |

**What remains**

- R-02 stays Moderate because an agent can override the warning and publish anyway.
- R-05, hosting only on Lovable, is formally accepted and reviewed June 23, 2027, or at the paid launch.
- Follow-up: removing contact details leaves broken wording such as “call or” in the description.

**What would change this picture**

- Launching the paid plan adds accounts, payments and revenue at stake. Reassess before launch.
- Adding a real AI model brings back AI risks, such as invented features. Reassess before launch.

## About the app

ListingGenie is a free web app, currently at propscribe.lovable.app, built with Lovable, that writes property listing descriptions for real estate agents. An agent enters the property address, year built, bedrooms, bathrooms and a few key features, picks which MLS system the listing is for, and picks a tone. The app fills in prewritten templates with those details, adjusting wording for the tone and length for the chosen MLS. It does not use an AI model. The site previously described itself as AI-powered; that wording was removed on December 25, 2026 (see R-04). One founder builds and runs the app.

**Data it handles:** property addresses and details typed in by agents. No sign-in is required, no AI provider receives the text, and as far as the founder can see, nothing is saved once the page closes. It never handles payment card numbers.

**Closed, December 25, 2026: does the hosting platform log what agents type?** No. Test words were entered in every field and every outgoing request was captured while a description was generated. The description is built in the browser. The only requests sent were Lovable’s analytics events, and none contained the typed text, so the hosting platform never receives it.

**Reassessment triggers:** two planned changes bring new risks, so the register must be reassessed before either goes live. Connecting a real AI model brings back AI-related risks. Launching the planned paid model (2 to 3 free generations, then paid) adds accounts and payments.

## Scoring scales

Risks are scored on these scales, set before any risk was rated and sized for a one-person app. Score = likelihood × impact, from 1 to 25. Adapted from NIST SP 800-30.

### Likelihood

| Score | Level | What it means |
| --- | --- | --- |
| 1 | Rare | Less than once in 10 years |
| 2 | Unlikely | Once in 3 to 10 years |
| 3 | Possible | Once in 1 to 3 years |
| 4 | Likely | Once or more a year |
| 5 | Almost certain | Several times a year, or already happening |

### Impact

| Score | Level | What happens to agents and ListingGenie’s reputation |
| --- | --- | --- |
| 1 | Minimal | No agent notices; fixed quietly |
| 2 | Minor | One agent is annoyed and edits the text before posting |
| 3 | Moderate | An agent publishes a flawed description and has to correct it, or posts a bad review |
| 4 | Major | Several agents publish flawed descriptions, or one gets an MLS fine or buyer complaints; word spreads among local agents |
| 5 | Severe | An agent faces a fair housing complaint or legal claim traced to ListingGenie, or the name is damaged before the paid launch |

The app is free, so impact is measured in harm to agents and to ListingGenie’s reputation rather than dollars. A money column gets added when the paid model launches.

### Risk levels

| Score | Level | Required action |
| --- | --- | --- |
| 20 to 25 | Critical | Stop and fix before anything else |
| 12 to 19 | High | Fix within 30 days |
| 6 to 11 | Moderate | Fix within 90 days, or accept it in writing |
| 1 to 5 | Low | Handle as time allows; check once a year |

## Risk register

Five risks were found: three High, two Moderate, none Critical. R-02 to R-04 come from testing the live site with sample inputs on December 23, 2026. The founder owns every risk as the app’s only operator. All four fixes were built and tested on the live site on December 25, 2026, so each fixed risk now sits at its residual score and no open risk is above Moderate.

| ID | Risk | Score (L × I) | Decision | Response | Residual after fix | Owner | Review by |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R-01 | **Cause:** Nothing is saved, so agents can’t see or compare earlier versions. **Event:** An agent loses a version they liked and publishes a weaker one, or gives up and writes it by hand. **Result:** Agents publish weaker listings and stop using ListingGenie before the paid launch. | 4 × 3 = 12 (High) | Mitigate | Keep every version on screen until the tab closes, so the agent can pick the best one. Nothing stored on the computer or sent to a server. | 2 × 3 = 6 (Moderate), achieved | Founder | Closed December 25, 2026 |
| R-02 | **Cause:** The free-text boxes are copied into the description with no checks. **Event:** An agent types fair housing language (“perfect for young families,” “walk to church”) or a phone number, and it appears in the description. **Result:** The MLS flags or fines the listing, or in the worst case a fair housing complaint is traced back to ListingGenie. | 3 × 4 = 12 (High) | Mitigate | Block or flag protected-class terms, phone numbers, emails and website links before generating | 2 × 4 = 8 (Moderate), achieved | Founder | Closed December 25, 2026 |
| R-03 | **Cause:** The free-text boxes are copied into the description with no checks. **Event:** An agent pastes showing notes, such as a lockbox code or “seller relocating after divorce,” and publishes them. **Result:** The home’s security and the seller’s privacy are exposed in a public listing. | 3 × 4 = 12 (High) | Mitigate | Warn before generating when the text contains words like lockbox, code, gate, alarm, divorce or vacant | 1 × 4 = 4 (Low), achieved | Founder | Closed December 25, 2026 |
| R-04 | **Cause:** The site title and the results disclaimer say “AI” but the app uses templates. **Event:** Agents or a reviewer notice the claim is false. **Result:** Lost trust in ListingGenie, and a possible deceptive-advertising issue with the FTC. | 3 × 3 = 9 (Moderate) | Mitigate | Remove “AI” from the page title and the disclaimer until a real AI model is added | 1 × 3 = 3 (Low), achieved | Founder | Closed December 25, 2026 |
| R-05 | **Cause:** The site runs only on Lovable’s free hosting. **Event:** A Lovable outage or plan change takes the site offline. **Result:** Agents can’t generate descriptions until it’s back. | 3 × 2 = 6 (Moderate) | Accept | Formally accepted; see the acceptance record below | Not applicable: accepted as is | Founder | Review June 23, 2027 |

**Scoring notes**

- **R-01:** Likelihood 4 because it happens about twice a year, which fits “once or more a year” better than “several times a year.” Impact 3 because the agent publishes a flawed description or posts a bad review, which matches the Moderate definition.
- **R-02:** Scored on the more frequent outcome, an MLS flag or fine (3 × 4 = 12, High), on a reviewer’s recommendation. The worst case, a fair housing complaint traced to ListingGenie, scores 2 × 5 = 10. Where two credible outcomes score differently, the register records the higher score.
- **R-03:** Testing showed a lockbox code and a divorce note copied straight into the description. Likelihood 3 because agents sometimes paste showing notes; impact 4 because a published lockbox code puts a home at risk.
- **R-04:** Testing confirmed “AI-Powered” in the page title and “AI-generated” in the results disclaimer. Impact 3 because the likely harm is lost trust and bad reviews; FTC action is unlikely at this size.
- **R-05:** Impact 2 because an outage only means a few hours without the tool; no data is lost because none is stored.

**Decision notes**

- **R-01:** Mitigated rather than accepted or avoided, because both would leave agents losing versions. Residual likelihood drops to 2 because agents can pick the best version on screen. Control test once built: generate several versions, close the tab, and confirm nothing remains in browser storage and no request sent the text to a server. Tested on the live site December 25, 2026: two versions stayed on screen with a Copy button each, browser storage was empty, no request carried the typed text, and refreshing cleared the versions. Closed.
- **R-02 and R-03:** One input check covers both, so both share the January 22, 2027 date: scan the free-text boxes before generating and warn on banned or sensitive words. Residual likelihood for R-02 drops to 2, not 1, because an agent can ignore a warning about wording they don’t think is a problem. R-03 drops to 1 because almost no agent will publish a lockbox code once warned. Control test: enter “perfect for young families,” a phone number and “lockbox code 1234,” and confirm each is flagged. Tested on the live site December 25, 2026: the warning flagged “families,” “lockbox” and “code”; after Continue anyway, the phone number and email were removed with a notice. Both closed. Follow-up: removing contact details leaves broken wording such as “call or” in the description.
- **R-04:** A few minutes’ change, so it is due right away. Residual likelihood drops to 1 because the false claim is gone. Control test: load the site and confirm “AI” no longer appears anywhere, including the page title, the disclaimer, the page text and the search and link-preview descriptions. Retested December 25, 2026: title and disclaimer fixed; “AI-Powered Listing Descriptions” still on the page and “with AI” still in the search and link-preview descriptions. Fixed and retested on the live site the same day after publishing: no mention of “AI” in the page title, page text, disclaimer, or search and link-preview descriptions. Closed December 25, 2026.
- **Verified on December 23 and 25, 2026:** nothing was stored in the browser, no cookie held listing data (the only cookie, first seen December 25, is the hosting platform’s deployment cookie), and descriptions were generated on the page with no typed text sent to any server.

## Risk acceptance record: R-05

The founder accepted R-05 (the site going offline during a Lovable outage) on December 23, 2026. It scores 6, Moderate, and no users pay yet, so an outage costs agents some inconvenience but costs ListingGenie no revenue.

| Field | Record |
| --- | --- |
| Risk | R-05: a Lovable outage or plan change takes ListingGenie offline |
| Score at acceptance | 3 × 2 = 6 (Moderate) |
| Accepted by | Founder and sole operator |
| Date accepted | December 23, 2026 |
| Why it is accepted | Backup hosting is not worth the time or money yet. No users are paying, so an outage loses no revenue; it inconveniences agents for a few hours and nothing more. |
| Controls already in place | Nothing is stored, so an outage loses no user data and the site works again as soon as Lovable recovers |
| Conditions that end the acceptance | The paid plan launches, an outage lasts more than a day, or there are more than two outages in one quarter |
| Next review | June 23, 2027, or at the paid launch, whichever comes first |
