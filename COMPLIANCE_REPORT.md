# SamSports Compliance Audit Report

**Audit date:** 1 December 2026
**Previous audits:** 1 November 2026, 1 October 2026, September 2026
**Scope:** `sm-website/src/` (pages, components, layout, i18n, routes, styles)
**Run by:** SamSports Compliance Agent (automated scheduled run)

> **December 2026 re-check:** Only one file under `src/` changed since the November report (`soccer/pages/Predictor/index.js`, edited 24 Nov). It sits in the `soccer/` tree, which is never imported, and it has no violations. **No open item was fixed.** This is the third month in a row with no movement.
>
> What was re-verified this run, line by line:
> - 1.1 to 1.3: `samsports.com` still at `SEO/index.js:16`, `VictoryShareCard/index.js:84`, `Glossary/index.js:161`.
> - 2.1: still 32 `amazonaws.com` URLs in `components/dratauction/index.js`.
> - 3.x: every landing page label (`constants.js:23-33, 61-97`, `index.js:510-516`, `LeaguesTeamsBrowser.js:7-13`, `ArticlesWidget.js:6-9`, `NewsCarousel.js:5`, `CustomWidgets.js:619, 2039`, `useAPIFootball.js:51-66, 589-595`, `LandingHeader.js:88`, `RightSidebar.js:343`), `Fantasy/index.js:41, 66-72, 149, 154, 224, 266-267`, all five Products pages, `PartnerDashboard:1647`, `SportHub:389`, `Squad:47`, `NFLPredictor:262`, `InjuryReport:524`, `MainMenu.js:56`, `CreateLeague.js:51`, `NFLRivals/index.js:41`, `NFLRivals/Rulesbook.js:57`, and the Rulebook lines (`RegularSeasonandPlayoff.js`, `sampointsbreakdown.js:47, 150, 181`, `RoasterInfo.js:355`, `Sammetric.js:87`). All unchanged.
> - 4.x: "League of Rivals" still at `Footer.js:54` and `SportHub/index.js:411`. `DraftChatWidget` default still `'Draft League'` (every caller passes its own name, so it never renders today).
> - 5.x: all 15 CTA arrows still present at the listed lines, including 5.4 and 5.5 (`Fantasy/index.js:236, 270`), now confirmed by hand. `src/components/` and `i18n/translations.js` have zero CTA arrows. `SelectGameLeft` still orphaned. Footer `SPORTS` colour is `#22C55E` (OK). No "Discover SAMSports" button (OK).
> - 6.x: all legal and `/products/*` routes still public, outside `PrivateWrapper`. `/sign-up` still redirects to `/select-game`.
> - Passing checks unchanged: company name is `Samsports.io` in every legal page, only `hello@samsports.io` in user-facing text (`admin@` only in exempt Admin), no AWS in prose, all four EU legal bases at `EUPrivacyRights.js:43-46`, all seven footer legal links, footer country labels.
>
> **Correction to 3.61:** `config/Routes.js` lazy-imports `../pages/PrivacyPolicy` and `../pages/TermsOfService`. The bundler resolves `PrivacyPolicy.js` and `TermsOfService.js` before the folders of the same name, so `PrivacyPolicy/index.js` and `TermsOfService/index.js` are dead code. Of the three title strings in 3.61, only `pages/Contact/index.js:11` is live. Still worth fixing all three (or deleting the two dead folders) so nobody revives the wrong copy.

---

## Summary

| # | Category | Status | Change since Nov |
|---|----------|--------|-------------------|
| 1 | Legal Entity & Contact Info | **FAIL** | No change (3 open) |
| 2 | GDPR & EU Privacy Compliance | **FAIL** | No change (1 open) |
| 3 | Trademarked League Names | **FAIL** | No change (all items open; 3.61 narrowed to 1 live file) |
| 4 | Product Naming | **PASS** (with warnings) | No change |
| 5 | Branding Consistency | **FAIL** | No change (15 open) |
| 6 | Authentication & Access | **PASS** (with one note) | No change |

**Overall compliance score: 2 / 6 categories passing = 33%** (same as November, October and September)

None of the open violations have been fixed. The fastest wins are unchanged: the three `samsports.com` URLs (category 1, three one-line edits) and the product marketing pages (3.21 to 3.30, ten strings in five files). Fixing those two groups plus the 15 CTA arrows would not flip a category on its own except category 1, which would move the score to 3 / 6 = 50%.

---

## 1. Legal Entity & Contact Info: FAIL

### Passed

- No "SamSports, Inc.", "SamSports LLC" or similar anywhere in `src/`.
- Footer copyright reads `© {YEAR} SamSports.io` (`pages/LandingPage/Footer.js:134`).
- Every public contact email is `hello@samsports.io` (PrivacyPolicy, TermsOfService, EUPrivacyRights, CookiePolicy, GDPRCompliance, DataRights, Contact, FAQ, PartnerDashboard, FantasySportsSection, all locale blocks in `i18n/translations.js`). No `dpo@`, `privacy@` or `.com` variants.
- `admin@samsports.io` appears only in `pages/Admin/` (exempt).

### Violations (all carried over from September)

| # | File : line | Issue | Fix |
|---|---|---|---|
| 1.1 | `components/SEO/index.js:16` | `const BASE_URL = 'https://samsports.com'`. Canonical and Open Graph base for every page. | `'https://samsports.io'` |
| 1.2 | `components/VictoryShareCard/index.js:84` | `const shareUrl = 'https://samsports.com'`. Public share link after a win. | `'https://samsports.io'` |
| 1.3 | `pages/Glossary/index.js:161` | `inDefinedTermSet: 'https://samsports.com/glossary'` in JSON-LD. | `'https://samsports.io/glossary'` |

---

## 2. GDPR & EU Privacy Compliance: FAIL

### Violation (carried over)

| # | File : line | Issue | Fix |
|---|---|---|---|
| 2.1 | `components/dratauction/index.js:43-74` | 32 hardcoded AWS S3 image URLs (`samsports.s3.amazonaws.com` and `samsports.s3.us-west-1.amazonaws.com`). Hosting provider of record is DigitalOcean. Live code: imported by `pages/Draft/DraftSpotAuction.js`, mounted at `/draft-spot-auction` (`config/Routes.js:310`, logged-in users). | Move the assets to DigitalOcean Spaces (or the `samsports.io` asset host) and replace the URLs. Short term, put the base URL in one env-driven constant. |

### Passed

- `/eu-privacy` (`Routes.js:404`): all four legal bases present at `EUPrivacyRights.js:43-46`: Consent, Contract Performance, Legitimate Interests, Legal Obligation.
- `/cookies` (`Routes.js:405`), `/gdpr` (`:406`), `/data-rights` (`:407`) all exist.
- Footer legal bar links Terms, Privacy, EU Privacy Rights, Cookie Policy, GDPR Compliance, Data Rights and Contact (`Footer.js:115-127`). All targets resolve.
- `/terms` and `/privacy` are public (`Routes.js:402-403`).
- No prose mention of "AWS" or "Amazon Web Services" anywhere.

---

## 3. Trademarked League Names: FAIL

### 3a. Carried over from September (still open)

Line numbers re-checked today unless noted.

| # | File : line | Current | Fix |
|---|---|---|---|
| 3.1-3.5 | `pages/LandingPage/constants.js:61, 70, 79, 88, 97` | STANDINGS_CONFIGS labels: Premier League, La Liga, Bundesliga, Serie A, Ligue 1 | England, Spain, Germany, Italy, France |
| 3.6 | `pages/LandingPage/constants.js:23-33` | SOCCER_LEAGUES names incl. Champions League, Premier League, La Liga, Bundesliga, Serie A, Ligue 1, Ekstraklasa (reach the live ticker) | Country names; `Europe (CL)` |
| 3.7-3.9 | `pages/LandingPage/index.js:513, 515, 516` | Ticker abbreviation map keeps `'La Liga'`, `'Serie A'`, `'Ligue 1'` as-is | Spain, Italy, France |
| 3.10 | `pages/LandingPage/LeaguesTeamsBrowser.js:7-12` | League chips: Premier League, La Liga, Bundesliga, Serie A, Ligue 1, Ekstraklasa | Country names |
| 3.11 | `pages/LandingPage/ArticlesWidget.js:6-8` | Article badge labels incl. Champions League | Country names; `Europe (CL)` |
| 3.12 | `pages/LandingPage/NewsCarousel.js:5` | Fallback slide `'Premier League 2025/26, Live Scores & Standings'` | `'England 2025/26, ...'` |
| 3.13 | `pages/LandingPage/CustomWidgets.js:619` | `<ZoneLegend label="Champions League" />` | `Europe (CL)` |
| 3.14 | `pages/LandingPage/CustomWidgets.js:2039` (was 2024) | Inline "Champions League" zone legend | `Europe (CL)` |
| 3.15 | `pages/LandingPage/hooks/useAPIFootball.js:589-595` | `AF_ID_TO_NAME` feeds standings heading | Country names; `Europe (CL)` |
| 3.16 | `pages/LandingPage/hooks/useAPIFootball.js:51-63` | `AF_LEAGUES` names reach the ticker | Country names |
| 3.17 | `pages/LandingPage/LandingHeader.js:88` | Dropdown `NFL Fantasy` | `American Football Fantasy` |
| 3.18 | `pages/Fantasy/index.js:41` | "Run a club across the Premier League, LaLiga, Serie A..." | "...across England, Spain, Italy..." |
| 3.19 | `pages/Fantasy/index.js:66-72` | COMPS names incl. Champions League, Ekstraklasa | Country names; `Europe (CL)` |
| 3.20 | `pages/Fantasy/index.js:266-267` | "Premier League, La Liga, Serie A, Bundesliga, Ligue 1 and Ekstraklasa" | "England, Spain, Italy, Germany, France and Poland" |
| 3.21 | `pages/Products/CLFantasyPage.js:8` | Headline "Champions League Fantasy..." | "CL Fantasy. Real Knockouts, Real Stakes." |
| 3.22 | `pages/Products/CLFantasyPage.js:26` | "all 36 Champions League clubs" | "all 36 CL clubs" |
| 3.23 | `pages/Products/RivalsPage.js:20` | "American Football (NFL) and Soccer" | Drop "(NFL)" |
| 3.24 | `pages/Products/DraftLeaguesPage.js:9` | "real NFL and soccer contracts" | "real American Football and soccer contracts" |
| 3.25 | `pages/Products/DraftLeaguesPage.js:11` | Stat label "NFL Players" | "American Football Players" |
| 3.26 | `pages/Products/DraftLeaguesPage.js:18` | "just like an NFL front office" | "just like a pro front office" |
| 3.27 | `pages/Products/SAMMetricPage.js:64` | "across NFL and Soccer" | "across American Football and Soccer" |
| 3.28 | `pages/Products/SAMMetricPage.js:120` | "NFL scoring covers 12 position types" | "American Football scoring covers..." |
| 3.29 | `pages/Products/PredictorPage.js:9` | "across NFL and soccer fixtures" | "across American Football and soccer fixtures" |
| 3.30 | `pages/Products/PredictorPage.js:26` | "Browse upcoming NFL and soccer fixtures" | "Browse upcoming American Football and soccer fixtures" |
| 3.31 | `pages/PartnerDashboard/index.js:1647` | Placeholder "e.g. Premier League Draft Night" | "e.g. England Draft Night" |
| 3.32 | `pages/NFLRivals/Rulesbook.js:57` | "all active NFL players" | "all active American Football players" |
| 3.33 | `pages/SportHub/index.js:389` | Stat label `'NFL Leagues'` | `'American Football Leagues'` |
| 3.34 | `pages/Squad/index.js:47` | Column label `'NFL Team'` | `'Team'` |
| 3.35-3.39 | `pages/Rulebook/RegularSeasonandPlayoff.js:203, 272, 293-295, 302, 306, 340` | "NFL rookie wage scale", "NFL schedule mirrored", "NFL playoffs" etc. | See fix note below |
| 3.40-3.41 | `pages/Rulebook/sampointsbreakdown.js:47, 150, 181` | "Rookie Wage Scale (NFL-Based)", "NFL rookie wage scale" | See fix note below |
| 3.42 | `pages/Rulebook/RoasterInfo.js:355` | "the NFL's dead money" | "real-world dead money" |
| 3.43 | `pages/Rulebook/Sammetric.js:87` | "NFL franchise tag updates" | "real-world franchise tag updates" |

**Rulebook fix note:** use "American Football" where it names the sport, and "the professional league" or "real-world" where it names the organisation.

### 3b. Withdrawn from September (false positives)

| Sept # | File : line | Reason |
|---|---|---|
| 3.44 | `pages/Rulebook/FranchiseTag.js:25, 43` | "NFL FRANCHISE TAG VALUES (Official)" is inside a `/* */` code comment above a data constant. Not rendered. |
| 3.45 | `pages/Rulebook/samPositiontab.js:206` | "2025 NFL Franchise Tag Percentages" is a code comment. Not rendered. |

### 3c. New this run (not in the September report)

Some of these may have existed last month in directories flagged as "representative, not exhaustive". All are rendered text.

| # | File : line | Current | Fix |
|---|---|---|---|
| 3.46 | `pages/LandingPage/RightSidebar.js:343` | Landing sidebar widget heading "🏥 NFL INJURY REPORT" | "🏥 AMERICAN FOOTBALL INJURY REPORT" (or "INJURY REPORT") |
| 3.47 | `pages/LandingPage/LeaguesTeamsBrowser.js:13` | League chip `name: 'NFL'` | `'American Football'` |
| 3.48 | `pages/LandingPage/ArticlesWidget.js:9` | Article badge `nfl: 'NFL'` | `'American Football'` |
| 3.49 | `pages/Fantasy/index.js:149` | Section title "NFL fantasy tools" | "American Football fantasy tools" |
| 3.50 | `pages/Fantasy/index.js:154` | Tool card "NFL Predictor" (product name is "Predictor") | "Predictor" |
| 3.51 | `pages/Fantasy/index.js:224` | Card eyebrow "NFL" | "AMERICAN FOOTBALL" |
| 3.52 | `pages/NFLPredictor/index.js:262, 265` | Page title "NFL Predictor", subtitle "Predict real NFL game outcomes" | "Predictor"; "Predict real American Football game outcomes" |
| 3.53 | `pages/NFLPredictor/index.js:305, 407` | "Loading NFL schedule...", "NFL Predictor Leaderboard" | "Loading schedule...", "Predictor Leaderboard" |
| 3.54 | `pages/InjuryReport/index.js:524` | Public page H1 "NFL Injury Report" | "American Football Injury Report" |
| 3.55 | `pages/InjuryReport/index.js:791` | "weekly NFL schedule" | "weekly schedule" |
| 3.56 | `pages/NFLRivals/index.js:41` | Splash "The Ultimate NFL Fantasy Competition" (not the product name) | "The Ultimate American Football Fantasy Competition" |
| 3.57 | `pages/NFLRivals/NFLRivalsSidebar.js:41` | Tour text "Search NFL players" | "Search players" |
| 3.58 | `pages/NFLRivals/Rulesbook.js:62, 67, 82` | "all 32 NFL teams", "real NFL contract data", "the NFL regular season" | "all 32 pro teams", "real contract data", "the regular season" |
| 3.59 | `pages/PlayerValues/KeepTradeCut.js:220`; `pages/PlayerValues/SPVPanel.js:108` | Stat label "NFL experience"; "hasn't taken an NFL snap" | "Pro experience"; "hasn't taken a pro snap" |
| 3.60 | `layout/MainMenu.js:56`; `components/modal/CreateLeague.js:51, 398` | "Predict real NFL results"; "Pick one real NFL team", "32 real NFL clubs" | "real American Football results"; "one real pro team", "32 real pro clubs" |
| 3.61 | `pages/Contact/index.js:11`, `pages/TermsOfService/index.js:11`, `pages/PrivacyPolicy/index.js:11` | Browser tab title set to "SAM Sports, Fantasy NFL League" on unmount | "SamSports.io, Fantasy American Football" (also fixes the "SAM Sports" spelling) |

### Correctly exempt (no action)

- API ID maps and comments: `LandingPage/ApiSportsWidgets.js:39-49`, `CustomWidgets.js:336, 2393`, `hooks/useAPIFootball.js` ID comments, `hooks/useESPNData.js`, `hooks/useGNewsData.js:132-133` (search queries, never shown).
- `Footer.js:134` non-affiliation disclaimer ("not affiliated with the NFL, UEFA..."). Keep as is.
- "NFL Rivals" / "NFL RIVALS" product-name uses (e.g. `NFLRivals/index.js:216`, `NFLRivalsInvite.js:63, 88`, `AICoach.js:419`).
- `i18n/translations.js`: zero trademark hits.
- All of `pages/Admin/` and `services/adminService.js`.

### Dead code (no exposure today)

- `pages/LandingPage/CommunitySection.js:28` ("NFL General Manager" testimonial). Still not imported anywhere.
- `soccer/pages/Quiz/index.js:21-26` (Premier League, La Liga, Serie A, Bundesliga, Ligue 1, NFL labels) and `:409` (`Next Question →`). `soccer/SoccerRoutes.js` is never imported, so these are unreachable. Fix or delete before reviving.

---

## 4. Product Naming: PASS (with warnings)

### Passed

- No user-facing "Draft Leagues". Product page eyebrow, footer (`Footer.js:56`) and How It Works all say "Dynasty Fantasy". The only text hit, `Glossary/index.js:47`, is "redraft leagues" (a different term).
- SAM Rivals, CL Fantasy, Dynasty Fantasy, Predictor, SAM Metric and SamPoints all in use.

### Warnings (carried over)

| # | File : line | Issue | Recommendation |
|---|---|---|---|
| 4.1 | `Footer.js:54`, `SportHub/index.js:411`, `NFLRivals/Rulesbook.js:56-57, 164` | "League of Rivals" vs approved "SAM Rivals" | Standardise on "SAM Rivals", or add "League of Rivals" to the approved list |
| 4.2 | `config/Routes.js:380` | Slug `/products/draft-leagues` for Dynasty Fantasy | Optional: add `/products/dynasty-fantasy` and redirect |
| 4.3 | `components/DraftChatWidget/index.js:11` | Default `leagueName = 'Draft League'` | Change to `'League'` |
| 4.4 (new) | `pages/Fantasy/index.js:154`, `pages/NFLPredictor/index.js:262, 407` | "NFL Predictor" used as a product name; approved name is "Predictor" | Covered by 3.50, 3.52, 3.53 |

---

## 5. Branding Consistency: FAIL

### Violations: arrows in CTA text

| # | File : line | CTA text | Status |
|---|---|---|---|
| 5.1 | `pages/Fantasy/index.js:141` | `Play now →` | Open |
| 5.2 | `pages/Fantasy/index.js:168` | `Open →` | Open |
| 5.3 | `pages/Fantasy/index.js:203` | `Enter Rivals →` | Open |
| 5.4 | `pages/Fantasy/index.js:236` | `Rank players →` | Open |
| 5.5 | `pages/Fantasy/index.js:270` | `Rank players →` | Open |
| 5.6 | `pages/Fantasy/index.js:316` | `Mock this →` | Open |
| 5.7 | `pages/NFLRivals/TrophyCabinet.js:296` | `View Season History →` | Open |
| 5.8 | `pages/NFLRivals/TrophyCabinet.js:330` | `View All Trophies →` | Open |
| 5.9 | `pages/SportHub/index.js:305` | `{p.cta} →` | Open |
| 5.10 | `pages/TeamTrade/NewTrade.js:1545` | `View all tips →` | Open |
| 5.11 | `pages/TeamTrade/NewTrade.js:1580` | `View All Rules →` | Open |
| 5.12 | `pages/TeamTrade/NewTrade.js:1694` | `View All →` | Open |
| 5.13 | `pages/OnboardingWizard/index.js:581` (was 545) | `Launch Front Office →` | Open |
| 5.14 | `pages/PlayerValues/KeepTradeCut.js:284` | `Next three →` | Open |
| 5.15 | `pages/LandingPage/RightSidebar.js:351` | `All →` button in the injury widget | **New** |

**Fix:** remove `→` from the label. If the visual cue matters, put it in a sibling `<span aria-hidden="true">` or a CSS `::after`.

**Borderline, low priority:**
- `pages/SportHub/index.js:404`: standalone decorative `<span>→</span>`. Add `aria-hidden="true"`.
- `pages/NflDashboard/index.js:292`: icon-only scroll button whose content is `→`, with `aria-label="More quick actions"`. Icon, not CTA text, so not counted. Consider an SVG chevron.

### Passed

- **Old NFL branding:** `pages/SelectGame/SelectGameLeft.js` still exists but nothing imports it. Not reachable. Recommend deleting it (and `SelectGameRight.js`).
- **Footer logo colour:** `.ls-footer-logo-sports` has `color: #22C55E` (`styles/pages/landing.css:3198`), applied to `SPORTS` at `Footer.js:30`.
- **"Discover SAMSports" button:** gone. Only a removal comment at `LandingPage/index.js:794`.
- **Permitted arrows:** code comments; sample data (`DashboardTour/index.js:172`); iOS instructions (`EnablePushPrompt/index.js:51`); date ranges (`NFLRivals/index.js:57`, `SportHub/index.js:50`); bracket (`Postseason/PlayoffBracket.js:134`); value transitions (`Comissioner/index.js:1374, 5206`); decorative elements (`LeaguePointsTransfer.js:218`, `Stadium/index.js:270, 929, 937`); trend icon (`WarRoom/Predictions.js:411-414`); Admin panel text.
- `i18n/translations.js`: zero arrows.

---

## 6. Authentication & Access: PASS (with one note)

`PrivateWrapper` block spans `config/Routes.js:274-340`. All routes below are outside it. `<L>` (`Routes.js:207`) is a plain `Suspense` wrapper with no auth logic.

| Route | Line | Public |
|---|---|---|
| `/terms`, `/privacy`, `/eu-privacy`, `/cookies`, `/gdpr`, `/data-rights` | 402-407 | ✓ |
| `/contact`, `/faq`, `/glossary` | 408-410 | ✓ |
| `/products/*` (7 routes) | 378-384 | ✓ |

### Note (carried over)

| # | File : line | Observation |
|---|---|---|
| 6.1 | `config/Routes.js:373` | `/sign-up` redirects to `/select-game`, not `/signup`. `/signup` itself redirects to `/select-game` (`:424`), so users end up in the same place with one less hop. For strict rule conformance, change line 373 to `<Navigate to='/signup' replace />`. |

---

## Recommended priority

1. **Fix the three `samsports.com` URLs** (1.1 to 1.3). One-line changes; 1.1 affects every page's SEO canonical.
2. **Fix the product marketing pages** (3.21 to 3.30). Ten strings in five files.
3. **Fix the landing page labels** (3.1 to 3.17, 3.46 to 3.48). Most of it is in `LandingPage/constants.js`, `LeaguesTeamsBrowser.js` and `ArticlesWidget.js`.
4. **Strip arrows from CTAs** (5.1 to 5.15). Fifteen mechanical edits; six are in `pages/Fantasy/index.js`.
5. **Rename "NFL Predictor" to "Predictor"** and fix the public Injury Report heading (3.50 to 3.54).
6. **Start the S3 asset migration** (2.1). Longest lead time.
7. **Rulebook and NFLRivals copy** (3.32, 3.35 to 3.43, 3.56 to 3.58).
8. **Remaining surfaces** (3.18 to 3.20, 3.31, 3.33, 3.34, 3.59 to 3.61).
9. **Resolve "League of Rivals" vs "SAM Rivals"** (4.1).
10. **Delete dead code:** `SelectGameLeft.js`, `SelectGameRight.js`, `CommunitySection.js`, and the unused `soccer/` routes if they're not coming back.

## Method and limitations

- Pattern scan of `src/` with ripgrep, then each hit was read in context to separate rendered text from comments, API keys and exempt files.
- Every September finding was re-checked; line numbers that moved are marked.
- Sibling projects (`sm-website copy/`, `sam_soccer_website/`, `backoffice-frontend/`, mobile app) are out of scope.
- `pages/NFLRivals/`, `pages/InjuryReport/` and `pages/Squad/` contain many more "NFL" occurrences in comments and logs. The rendered ones found are listed above, but a dedicated pass on those directories is still advised before calling category 3 clear.
- December run: full grep pass over `src/` for every rule, a check of which files changed since the November report (only one, in unreachable `soccer/`), then line-by-line re-confirmation of the open items listed in the banner at the top.

### Data-hygiene note (outside the rules, carried over)

`components/ReportBugButton/index.js:7` and `pages/Admin/AdminPanel.jsx` reference a personal email address as the bug-report destination. Not rendered to users, but worth moving to a team inbox.
