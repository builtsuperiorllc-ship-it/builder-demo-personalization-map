# Builder Demo Personalization Map (v2, verified against code)

Source: GitHub repo `builtsuperiorllc-ship-it/pool-builder-platform`, branch `main` (only branch), commit `c1ea5d2`. Read read-only on 2026-12-02. This replaces the v1 map, which was inferred from served files.
Files actually read: CLAUDE.md, README.md, TASKS.md, docs/NATIONWIDE.md, docs/SCHEMA_PASS5.md, src/clients/index.ts, src/clients/types.ts, src/clients/athena-pools/config.ts.
NOT read yet: pricing.ts, src/server/contractors/*, ConsultationModal.tsx, src/clients/built-superior/config.ts, src/clients/demo-builder/config.ts, docs/LICENSING.md, PROJECT.md, ROADMAP.md.

## 1. Answers to the open questions from v1

| Question | Verified answer | Source |
| --- | --- | --- |
| How is a builder's config selected? | At build/run time by env var `NEXT_PUBLIC_CLIENT`. Unknown or unset value falls back to `built-superior` (the generic platform demo). One deployment per customer. | `src/clients/index.ts`, CLAUDE.md decision 8 |
| Logo field? | `logo?: { src, width, height, alt, background }`. `background` is the colour the logo image was drawn on. Optional; the text `wordmark` is used if unset. | `src/clients/types.ts` |
| Austin/Texas assumptions? | Mostly not hard-wired. Address lookup is nationwide (Census). Austin sources are optional per-builder entries (`geocoders`, `imagery`). Austin-only extras: trees, patios, lot lines. | docs/NATIONWIDE.md |
| Does the consultation button send anything? | Documented as simulated: "Simulated request, nothing was sent" and "Demo preview complete". Code of the modal itself not read. | docs/SCHEMA_PASS5.md, CLAUDE.md |

v1 correction: v1 said other states "need extra work" for address lookup and imagery. Per NATIONWIDE.md that is wrong for the basics. A 16-place, 14-state test (run by the dev on 2026-11-30, from Austin) found all 16 addresses and USGS imagery at all 16. Not verified by me: that test result itself.

## 2. What the platform already does (plain language)

Homeowner journey in the code today:
1. Enter an address (type-ahead), or pan the map to the house, or upload an overhead photo, or use a sample property.
2. Confirm the yard outline. The app pulls public records: building footprints and elevation nationwide, trees/patios/lot lines Austin only.
3. Get three generated concepts (Essential / Signature / Resort) fitted to the yard, each with a live preliminary price range.
4. Personalize: Guided mode (pick shape, spa, water features, outdoor living, finishes, decking, equipment, lighting; layout re-arranges automatically) or Advanced mode (manual placement).
5. See it as an aerial plan, a 3D orbit view and a first-person walkthrough. Optional "Scan My Backyard": four photos, the proposed design drawn over a photo (prototype; camera position is a guess lined up by eye).
6. Review, save a self-contained plan page, keep up to three versions in the browser, and send a consultation request (simulated).

Asset library per CLAUDE.md/TASKS.md: about 23 pool shapes, 11 spas, water features, in-pool features, 35 outdoor-living/landscaping items, 14 finishes, 12 deck/coping stones.

Honest limits stated in the repo:
- Consultation delivery does not exist. Nothing reaches a builder. Nothing consumes the `project@3` payload yet.
- No share link and no durable storage. Saved versions live only in the homeowner's browser.
- No contractor portal, no database, no lead management.
- Existing-pool renovation mode is not built (engine accepts any outline, no way to import an existing pool).
- Physical iPhone/Android, screen reader and real-photo tests not exercised.
- Pricing figures in sample books are invented.

## 3. Personalization map: what swaps per builder

Mechanism: add folder `src/clients/<id>/` with `config.ts` (+ `pricing.ts`), register in `src/clients/index.ts`, build with `NEXT_PUBLIC_CLIENT=<id>`. Engine and components never name a customer (a rule, enforced by tests).

| Item you asked about | Config field | Status | Notes |
| --- | --- | --- | --- |
| Company name | `name`, `wordmark.primary/secondary`, `party`, `tagline` | Swap now | |
| Logo | `logo {src,width,height,alt,background}` | Swap now | Needs a permitted image file in `public/`. Text wordmark is the fallback. |
| Brand colours | `theme.ink, paper, panel, accent, accentInk, line` | Swap now | Nine theme tokens re-skin the designer; code comment says so. Components must not hardcode brand colours. |
| Fonts, corner radius | `theme.fontDisplay, fontBody, radius` | Swap now | Web fonts would need loading; unverified. |
| Hero / opening image | `opening {image, alt, tone, imageNote}` | Swap now | Rule: a private residential backyard the client owns or has licensed; never another builder's work. `imageNote` is mandatory when it is not their project. |
| State / service area | `serviceArea` (states, cities, ZIPs, office + radius, regional price adjustments), `contact.city`, `contact.serviceAreas`, `mapCenter` | Swap now | Outside area, homeowner sees a notice and may still explore; payload records `insideServiceArea:false`. |
| Maps/imagery for that region | `geocoders`, `imagery` | Swap now | Default to `["census"]` and USGS layers outside Austin. NAIP blank in AK/HI. |
| Supported options (what they build) | `features`, `finishes`, `decks`, `copings`, `equipment`, `custom` | Swap now | This is how to avoid showing options a builder does not offer. |
| Builder's own product photos | `thumbnails` (asset id to URL) | Swap now | Replaces generated thumbnails. |
| Default selections, layout rules, concept tiers | `defaults`, `layout`, `timelines` | Swap now | |
| Pricing | `pricing` (PricingConfig) plus private book in `src/server/contractors/` | Swap, but needs real or clearly sample numbers | Missing prices produce "incomplete" and name what is missing; never invented. Keep "illustrative" until the builder approves. Not yet read in detail. |
| Copy and disclaimer | `copy {designerTitle, designerIntro, cta, estimateLabel, disclaimer}` | Swap now | Keep the "not a quote" disclaimer. |
| Demo banner | `demoNotice` | Swap now | Athena uses "Unofficial concept demonstration, not affiliated with or approved by Athena Pools". |
| Consultation next step | `consultation.nextStep` | Leave unset | Only wording the builder confirmed. Unset makes the review say so. |
| Scan My Backyard | `photos {enabled, retentionDays}` | Swap now | Can be disabled per builder. |
| Builder project examples / portfolio | NO FIELD | Not supported | Closest slots: `opening` image and `thumbnails`. A real portfolio gallery is a new feature. Rule: no fabricated projects or testimonials. |
| Real lead delivery to the builder | NO FEATURE | Not built | TASKS.md: "Real lead delivery (after customer signs)". |
| Contact phone/email | `contact.phone, email` | Swap now | Athena demo shows placeholders ((512) 555-0100, design@example.com). Never ship placeholder contacts on a demo shown as theirs. |

## 4. Gaps for the Built Superior workflow

1. One build per builder, not one app with a switch. Each demo is a separate deployment (Netlify or Vercel), which is repeatable but needs a deploy step and a stable private URL per prospect.
2. Privacy is only `noindex` (README). That is not access control. A demo with a prospect's logo is publicly reachable by anyone with the URL. We need a decision: unguessable URL, password/basic-auth, or accept the risk. Flag for the Commander.
3. Config is TypeScript committed to the repo. Fast for a developer, not for a salesperson. Candidate improvement: a script that generates a client folder from a brand-sheet JSON (name, logo file, hex colours, state, service area, offered features).
4. No builder portfolio slot (see above).
5. Demo is one tenant per env var at build time, so you cannot preview two builders in one running instance.
6. No renovation/existing-pool path.
7. Service area and Athena's area are labelled placeholders; the dev's own TASKS.md says Athena has not confirmed any of it.
8. Athena Pools and Blue Mesa already exist as unofficial tenants in the repo. Athena is "not affiliated with or approved by". That is the precedent for how a pre-approval demo is labelled.

## 5. Repeatable checklist: booked call to checked, branded demo

A. Intake (when the call books)
- [ ] Record: builder legal and trade name, website, state(s)/cities served, build types (gunite/concrete?), attendees and roles, what they said they care about, prior conversation history.
- [ ] Confirm fit: regional, design-led gunite/concrete, repeatable offerings. Note any option they do not offer (fiberglass, vinyl).

B. Brand sheet (permitted assets only)
- [ ] Logo: file from their own site or supplied by them. Record source URL and rights status. If rights unclear, use text wordmark only.
- [ ] Brand colours: sample hex from their site or logo; map to `ink, paper, panel, accent, accentInk, line`. Check accent-on-white contrast is readable.
- [ ] Fonts: use system stack unless a licensed web font is available.
- [ ] Hero image: only a licensed or builder-supplied private residential backyard. Add `imageNote` if not their project.
- [ ] No other builder's work, no fabricated projects or testimonials.

C. Build the tenant
- [ ] Copy `src/clients/athena-pools` to `src/clients/<id>`; edit `config.ts` and `pricing.ts`.
- [ ] Set name, wordmark/logo, tagline, theme, `mapCenter` to their region, `serviceArea`, `contact.city`, `contact.serviceAreas`.
- [ ] Set `geocoders: ["census"]` and an imagery order that covers their state (USGS NAIP then USGS imagery; note AK/HI limits). Remove Austin-only entries unless they are in Austin.
- [ ] Trim `features`, `finishes`, `decks`, `copings`, `equipment` to what they actually offer.
- [ ] Set `demoNotice` to the "unofficial concept demonstration, not approved by <builder>" wording. Use placeholder contact only if clearly labelled; never imply their real phone/email is wired up.
- [ ] Leave `consultation.nextStep` unset. Keep pricing "illustrative" unless the builder approved numbers.
- [ ] Register in `src/clients/index.ts`.

D. Deploy privately
- [ ] Build and deploy with `NEXT_PUBLIC_CLIENT=<id>` to its own project/URL. Confirm noindex. Apply the access decision from gap 2.

E. Pre-call quality gate (run before sending the link)
- [ ] `npm test && npm run typecheck && npm run build` pass (repo's own definition of done).
- [ ] Desktop and 390x844 phone viewport: header shows their logo/wordmark and colours; no "Built Superior" or "Athena" text left anywhere (search the built page).
- [ ] Enter two real addresses in their service area: lookup works, imagery loads, three concepts generate, estimate range shows. Enter one address outside the area: notice appears.
- [ ] Offered options match what they build; no option they do not sell.
- [ ] 3D view and walkthrough open without error (3D may fail gracefully by design).
- [ ] Review screen reads "Simulated request / Demo preview complete". No wording that says "sent" or "received".
- [ ] All disclaimers present: preliminary, illustrative, not a quote.
- [ ] Logo, colours, hero image all have recorded permission/source.
- [ ] Screenshots saved for the handoff packet.

F. Sales handoff packet (one page)
- [ ] Demo link, and access method if protected.
- [ ] Company brief: size, region, style, offerings, website.
- [ ] Attendees, roles, what they care about, conversation history.
- [ ] What is real vs sample (simulated submission, illustrative pricing, no lead delivery, no portfolio, sample/regional data limits).
- [ ] Recommended walkthrough: address in their territory, concept compare, personalization, estimate, saved plan; and the next step to ask for.
- [ ] Known gaps to avoid overclaiming: no renovation, no lead routing yet, Austin-only tree/patio/lot data.

## 6. First test case

Previously proposed Watercolor Pools. No code for it exists; a new folder would be created. Needs the Commander's approval and an asset-rights rule for its logo and photos.

## 7. Decisions needed from the Commander
1. Approve Watercolor Pools (or name another) as first tenant.
2. Rule for logos and photos: only builder-supplied or from their public site with source recorded?
3. Demo access control: unguessable URL, password, or noindex only.
4. Hosting: which Netlify/Vercel account will own the per-builder deployments.
5. Whether to build a brand-sheet-to-config generator script (removes hand-editing of TypeScript).
6. Whether builder portfolio examples are worth a new feature.
