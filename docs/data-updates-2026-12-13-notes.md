# Data updates, 13 Dec 2026

Branch `data/updates-2026-12-13`, from `main` `af34690`. One hand-made data
change (DHA–PPQ's Nigeria register figures) and two source-registry
corrections, in one commit. It answers the seven watch and scan issues open
on 13 Dec 2026.

Status: merged as #167 and published to the data repository on 13 Dec 2026
(section 9).

# 1. What each open issue needed

| Issue | Verdict |
| --- | --- |
| #164 NAFDAC watch, 4 Dec | **Change made** (section 2). |
| #166 TMDA watch, 4 Dec | No figure changes. The extract date on the stage moves to 4 Dec. |
| #165 Regulatory watch, 4 Dec | No change. |
| #160 Trial watch, 16 Nov | No change. |
| #161 Trial watch, 23 Nov | No change. |
| #134 Monthly scan, November | Partly done (section 4). Stays open. |
| #163 Monthly scan, December | Partly done (section 4). Stays open. |

- **#166 (TMDA).** The four "NEW" and four "GONE" lines are the same four
  Guilin certificates (TZ 14 H 0310, TZ 17 H 0252, TZ 18 H 0201-PRV,
  TZ 18 H 0202). The register filled in their strength, which was empty on
  3 Nov, and now names Guilin as registrant (was Shanghai Fosun). The watcher
  keys a row on certificate, brand name and strength
  (`scripts/fetch-tmda.js:133`), so a filled-in strength reads as one row gone
  and one new. The 8 certificates, their status, issue and expiry dates are
  the same in both extracts. Tanzania stays 8 presentations from three
  manufacturers.
- **#165 (Regulatory).** Both lines are on WHO's vector-control list: Barcelo,
  a larvicide, prequalified 20 Nov 2026, and Bistar 10WP, an indoor residual
  spray, no longer listed. The dashboard tracks four medicines and no
  vector-control product. The medicines list and the EMA table did not change.
- **#160 and #161 (Trials).** NCT07246525 (preventive treatment in school-age
  children, UCSF; now recruiting, completion Nov 2029) and NCT05788094
  (*P. vivax*, Shoklo Malaria Research Unit; no longer recruiting, completion
  26 Dec 2026). Neither trial is cited in `data/products.js` or
  `data/sources.js`, and neither bears on a stage of DHA–PPQ, which completed
  R&D long ago. The watch reports of 30 Nov and 7 Dec found no changes.

# 2. DHA–PPQ: Nigeria's register figures (#164)

## The numbers

Counted from `sourcing/staging/nafdac_registrations.csv`, which the fetcher
writes with its own matching and de-duplication. The same count on the
3 Nov version of that file gives 46 / 23 / 23, the figures the dashboard
showed. Counted again on the live register on 13 Dec 2026, with the fetcher's
query and matching: 43 / 23 / 20, the same as the 4 Dec extract.

| | 3 Nov 2026 | 4 Dec 2026 |
| --- | --- | --- |
| Presentations | 46 | 43 |
| Active | 23 | 23 |
| Inactive | 23 | 0 |
| "Ongoing Renewal" | 0 | 20 |

- **The register stopped using "Inactive".** All 18 entries that were Inactive
  on 3 Nov and are still returned now read "Ongoing Renewal". No entry reads
  Inactive, in the DHA–PPQ rows or in the other piperaquine rows the query
  returns.
- Kinotem Tablets (B4-0860) and Kinotem Powder for Oral Suspension (B4-3882)
  expired on 1 Dec 2026 and went Active → "Ongoing Renewal". That is what an
  expiry did before too, under the old word: Upxin and Fanexin went
  Active → Inactive when they expired on 27 Oct.
- 17 of the 20 are past their expiry date. The other three (P-Alaxin TS
  B4-8892, Zomal TS A11-100074 and one Zomal Tablet entry A11-100075) have
  expiry dates in 2030 and 2031; they were Inactive on 3 Nov as well.
- Five entries are no longer returned: Pymal Tablets (B4-2199), Aquart
  Tablets (C4-1135) and Amosinin Tablets (C4-1156), which expired in
  November 2025; and the expired earlier entries of Coaxin Tablets (B4-8578)
  and D-Artepp 80 mg/640 mg Tablets (C4-1229), whose renewed registrations
  are still listed as Active.
- Two entries are new and Active: Viskart-P Tablet (A4-7394, approved
  30 Jun 2026) and a second Zomal Tablet entry (A11-100075, approved
  26 Aug 2026). Active stays 23: two in, the two Kinotem out.

## Decisions

- **"have lapsed (registrations not being maintained, itself an underuse
  signal)" is removed.** The stage now reads: 43 presentations, of which 23
  are active and 20 are listed as "Ongoing Renewal", the register's status,
  first seen in the 4 Dec 2026 extract, for entries it listed as Inactive
  before; 17 of the 20 are past their expiry date. Rejected: keeping
  "lapsed". On 16 Nov "lapsed" was defined as the register's status Inactive,
  and that status no longer exists. The register now says these registrations
  are being renewed, which is the opposite of "not being maintained", so the
  dashboard would be asserting something its source contradicts. Also
  rejected: "20 are being renewed" as a plain statement. The label arrived on
  every Inactive entry at once, including ones a year past expiry, so it may
  be a renamed status and not 20 renewal applications; the register does not
  say which. The sentence therefore quotes the label and gives the one fact
  that can be counted, the expiry dates. **This removes an interpretive claim
  from a partner-facing page and is the owner's call to confirm or reverse.**
- **The milestone "Register detail: Tanzania and Nigeria" is updated too.** It
  still gave the 31 Aug figures (10; 47, 25, 22) with the date "Extracts
  31 Aug 2026"; the 16 Nov change updated the stage and not this line, and
  its notes do not say that was deliberate. It now gives 8; 43, 23 and 20
  "Ongoing Renewal", dated 4 Dec 2026. Rejected: leaving it, because the page
  would show three different Nigeria totals.
- **A hand-made change, not proposals**, for the reason recorded on 16 Nov: a
  proposal replaces the stage's `sources` with one source, and this stage
  cites 21.
- **Old changelog lines are history and are left as they were.**
- **The map is unchanged.** Nigeria and Tanzania still register DHA–PPQ.
- ASPY's Nigeria detail (granules B4-9425, Active) is unchanged in the
  extract.

# 3. Source registry (`data/sources.js`)

- **`who-guidelines`: the current version is 10 September 2026, not
  13 August 2025.** Found during the monthly scan (the scan has no watcher for
  this). WHO's publication record, read on 13 Dec 2026, gives "WHO guidelines
  for malaria", 10 September 2026, WHO Reference Number 10.2471/B09879,
  494 pages, replacing the 13 August 2025 version. It lists four updated
  recommendations: intermittent preventive treatment in HIV-positive pregnant
  women; single-dose primaquine for transmission blocking; a new formulation
  of artemether-lumefantrine for children under 5 kg; and three-dose versus
  four-dose vaccination schedules. None is a treatment recommendation for one
  of the four medicines, so no stage changes. **Not verified:** the full text.
  WHO's PDF refused automated requests (403) and MAGICapp's page needs a
  browser, so "no change for the four medicines" rests on WHO's own summary of
  what changed. The first item may concern DHA–PPQ as prevention in pregnancy;
  the dashboard tracks treatment, but a person should read that
  recommendation.
- The MAGICapp guideline number changed with the version (11661; it was
  10462), and `GET /api/v1/guidelines/10462` still answers with the 2025
  name. A watcher that polls a fixed number would never see a new version; it
  has to read the list.
- **`nafdac`:** the status change is recorded in `findings`; `checked` is
  13 Dec 2026.

No changelog line for the registry corrections: no stage, date or figure of a
medicine changes.

# 4. Monthly scans (#134, #163)

Done on 13 Dec 2026:

- Regulatory, trial and register watches: reviewed, above.
- WHO Guidelines for malaria: new version found, above.
- Novartis: nothing after the 10 Nov 2026 release. No Swissmedic or US FDA
  decision on ganaplacide–lumefantrine was found (search of novartis.com,
  mmv.org, swissmedic.ch and fda.gov). GanLum stays In progress.
- MMV, Shin Poong (Pyramax) and MORU (FD-TACT): a web search found nothing
  dated November or December 2026. A search that finds nothing is weak
  evidence; the newsrooms were not read page by page.

Not done, still for a person: the WHO PQ Expression of Interest list (the
search returned only the 23rd invitation, so the 24th cited on the dashboard
was not re-read), the Global Fund PQR export, the country survey, and the
quarterly brief if due.

# 5. Checked on the branch

- Verify block: byte-identical regeneration; `validate-data.js` 0 errors,
  1 warning (`treatment policy`, GUF); synthetic 0/0; preview built; country
  names cover all 252; `test-build-rbm-messages.js` 68 passed;
  `test-copy-rbm-messages.js` 35 passed.
- `test-build-dataset.js` without flags reports stale text on purpose
  (`i18n/content.en.json` is rebuilt by the translate bot after the merge);
  with `--allow-stale`, as CI runs it, 58 passed, 0 failed.
- No NUL bytes and no CR in the two data files.
- Not rendered in a browser.

# 6. After the merge

1. The translate bot runs by itself. Check that `i18n/translations.json` has
   French and Portuguese for the new stage sentence, the milestone label and
   the changelog line, and that "Ongoing Renewal" stays in English inside the
   quotation marks, since it is the register's own word.
2. Publish by hand: Actions, "Publish to RBM data repo", with a reason, dry
   run first.
3. Close #164 and #166 once published; #160, #161 and #165 can be closed now.

# 7. Left alone, found on the way

- **The TMDA watcher reports a filled-in field as a registration gone and a
  new one** (#166). Keying on the certificate number alone would report it as
  a field change. The NAFDAC watcher keys on number and product name
  (`scripts/fetch-nafdac.js:148`), so a renamed product would read the same
  way there.
- **Nothing watches the WHO guidelines version**, Swissmedic or the US FDA.
- The README of the data repository (its source is `public-data/README.md`
  here) still gives the `codebyjackson.github.io/launch-data-test` addresses;
  the Pages site of the repository this pipeline publishes to is
  `quantum-sage-technologies.github.io/unitaid-launch-data`.

# 8. After the merge: the translation of the register's label

Branch `fix/ongoing-renewal-translation`, from `main` `dcc775f`. One commit,
`i18n/translations.json` only. Status: merged as #170 on 13 Dec 2026, before
the publish.

#167 was merged on 13 Dec 2026 and the translate bot ran. Step 1 of section 6
found what it warned about, and one thing worse:

| Text | The bot wrote | Problem |
| --- | --- | --- |
| Stage sentence, pt | 20 estão listadas como "Renovação Contínua" | The register's own word, in quotation marks, translated; and it means "continuous renewal". |
| Stage sentence, fr | 20 sont en cours de « renouvellement » | States as fact what the English only quotes as a label. |
| Milestone, fr and pt | "20 en cours de renouvellement." / 20 em "Renovação Contínua" | The same. |
| Changelog line, fr | dont 23 actives et 20 renouvelées | **Wrong:** "20 renewed". The English says the register shows them as being renewed. |

**The change.** French and Portuguese now keep "Ongoing Renewal" in English
inside the quotation marks, followed by a gloss in brackets ("renouvellement
en cours", "renovação em andamento"), since the label alone tells a French or
Portuguese reader nothing. The French changelog line is rewritten on the
pattern of the 16 Nov line. The Portuguese changelog line was right and is
unchanged.

**Rejected: adding "Ongoing Renewal" to `PROTECT` in
`scripts/translate-strings.js`.** That list is for the project's own
vocabulary; this is one register's status word in three strings. Edited by
hand in `i18n/translations.json`, as #155 did. The entries are keyed on the
English text, so the bot does not overwrite them unless the English changes.

**Not checked by a French or Portuguese speaker.** The edits are small and
follow wording already in the file, but they are mine, not the translators'.

**Checked.** `test-build-dataset.js` 58 passed with no flag (the content file
is current again); `build-locale-pages.js` all checks passed;
`test-build-rbm-messages.js` 68 passed; validator 0 errors, 1 warning.

Publish after this is merged, not before: a publish from `main` as it stands
would send the bot's wording to RBM.

# 9. Published, 13 Dec 2026

- Merged: #167 (data), then #170 (French and Portuguese wording).
- Published by hand with "Publish to RBM data repo": data repository commit
  `4ffad1f`. The dry run listed 7 changes for RBM's readers, the ones in
  sections 2 and 3. All three language files were read back from GitHub Pages
  after the build: the new Nigeria sentence, "last updated" 13 Dec 2026, and
  "Ongoing Renewal" in English in French and Portuguese.
- Watch issues #160, #161, #164, #165 and #166 are closed with a note each.
  The monthly scans #134 and #163 stay open with a progress comment.

**The publish failed twice first, and will again.** The organisation now
refuses fine-grained personal access tokens that live longer than 90 days.
The token in `DATA_REPO_TOKEN` was one, so the first run failed at the
checkout of the data repository. Its replacement (Contents read and write on
the data repository only, 90 days) had to be approved by an organisation
owner; until it was, it could read the public repository, so a dry run
passed, but the push was refused with 403. A dry run therefore does not prove
that the token can write. The token expires 90 days after 13 Dec 2026: renew
it before then, or the publish fails at the push.

**Previews.** The `preview` check failed on all four pull requests of
13 Dec at "Fetch the preview project's settings" (last success 24 Nov).
`VERCEL_TOKEN`, `VERCEL_ORG_ID` and `VERCEL_PROJECT_ID` were set again on
13 Dec; the pull request that carries this section is the first test of them.
