# Archive proofreading handover

Last updated: 2026-12-24

## 2023 link and image integrity audit — initial checkpoint

- Audited the Markdown structure of `2023.md`: 822 ordinary link occurrences (728 distinct destinations) and 686 image embeds (684 distinct image URLs).
- Found two Wikipedia destinations containing unbalanced literal parentheses in their Markdown URLs. Percent-encoded the affected characters without changing either destination. The first repair was committed as `ee2ae9ec36a7b36084031ba1783367aee1d3233a`; a remaining parenthesis in the Prosecutor’s Office Day URL was corrected in `e2233a9e6daca775c08c408a6af542276fce9c83`. A follow-up scan found no unclosed Markdown link destinations.
- At the start of the audit, twelve distinct image URLs used the older `bucketeer-…s3.amazonaws.com` host; all twelve returned HTTP 403. Four corresponding objects were then verified on `substack-post-media.s3.amazonaws.com` with HTTP 200 and their URLs were updated in commit `5f9b7157906c4b23c6e9d77e54917481dfe494fe`. Eight old-host image URLs remain unverified on the newer host; do not change them until checked.
- The other 672 distinct image URLs use `substack-post-media.s3.amazonaws.com`; spot checks returned HTTP 200. The remaining image URLs have not yet been individually checked.
- A small sample of external links was checked. The 67th Mechanized Brigade, Orange Revolution and Prosecutor’s Office Day Wikipedia targets resolve. A Reuters target returned 401 and a Washington Post target timed out; these are access/checker limitations, not proof of broken links.
- This is an initial, partial integrity audit, not a full verification of all 728 link destinations or 684 image URLs. No factual claims, quotations or image content were changed.


## Latest archive checkpoint — December 24, 2026

- Archive-wide editorial consistency pass: the annual files and editorial documents were checked for the established transliteration and naming rules. Visible text now uses -y rather than -yi, except **Kryvyi Rih** and the acronym **FYI**. References to the Ukrainian president use **Z**. URLs were left unchanged.
- Sentence-level proofreading is complete for 2019–2025 and for all published entries in `2026.md` through December 24, 2026 (latest entry: Day 1765). Days 1–1738 were not re-proofread in this session; the new entries after the November 27 checkpoint were reviewed and corrected. This does not constitute an independent factual or source-link audit.

- Day 1738, “The doors are closing” (`2026-11-27`) was proofread on December 2, 2026. Corrections were limited to grammar, punctuation, consistency and clarity; the author's voice, argument, factual claims, links and media embeds were preserved. No independent fact-check or source-link audit was performed.
- The entry's structural checks remain: 272 dated entries and 272 H2 post headings; Day 1737 immediately precedes Day 1738; the entry is at EOF; final newline is present.
- Annual-file structural QC and Markdown normalization are complete for all eight files, `2019.md`–`2026.md`. The cross-file audit recorded 1,502 entries before this append; Day 1738 brings the total to 1,503.
- The legacy footnote apparatus and endnote sections were removed from the annual archive Markdown files on December 24, 2026; ordinary hyperlinks in retained post text were preserved. Commit: `2b5caf1271fb9d692be6eadb222389c52d14426b`. The remaining archive-wide work is a separate link/image integrity audit.
- Commit: `32014ac53014e8c984a11c04799a5d906b7cb275` — Proofread Day 1738 in 2026 archive.

- Appended **Day 1738, “The doors are closing”** to the end of `2026.md`, dated `2026-11-27`.
- The entry follows the normalized annual-file structure: H2 post title, ISO date, italic Day metadata, image embeds, converted video/audio embeds, body text, and post-ending separator.
- The supplied prose was preserved. The relative Substack label “20 hours ago” was not carried over; the archive uses calendar dates. The two image variants were retained as clickable image embeds. The YouTube and SoundCloud players were represented as links, consistent with the archive's Markdown format.
- Commit: `b22d7645b229f090f2d50e03014de6730ea2b99a` — [Append Day 1738: The doors are closing](https://github.com/abdymok/archive_project/commit/b22d7645b229f090f2d50e03014de6730ea2b99a).
- Verified after commit: `2026.md` now contains 272 dated entries and 272 H2 post headings; Day 1737 remains immediately before Day 1738; the new entry is at EOF; final newline is present.
- Annual Markdown normalization is complete for all eight files, `2019.md`–`2026.md`. The cross-file audit recorded 1,502 entries before this append, each with a matching heading and chronological date order. The new 2026 entry brings the total to 1,503.
- The annual-file structural QC is complete. A separate legacy footnote-anchor/link-integrity investigation remains unresolved; do not make a global footnote rewrite until the GitHub rendering convention is established.
- Repository root contains ten Markdown files: the eight annual archives, `thestory.md`, and this `PROOFREADING_STATUS.md`.



## 2026 completion checkpoint — December 24, 2026

- Sentence-level proofreading is complete for all published entries in `2026.md` through the latest entry, Day 1765 (“The stories we tell”), dated December 24, 2026. The previously completed material through Day 1738 was not repeated.
- The December 24 pass covered the entries dated November 30–December 24 (Day 1741 onward, including the published “ish” entries). Corrections were limited to clear grammar, punctuation, idiom, redundancy and one apparent photo-date typo. The author's voice, arguments, quotations, factual claims, links and image embeds were preserved.
- Corrections include: a photo caption year corrected from 2027 to 2026; a missing comma after an introductory clause; a faulty “working visit” preposition; clarification of a pronoun referring to a percentage; “hundreds of hundreds” to “hundreds upon hundreds”; removal of a redundant “in Ukraine”; and small date/ledger phrasing fixes.
- One item remains for author confirmation: the photo caption in Day 1762 (“No one asked”, December 21) credits a photograph to December 31, 2026, a future date relative to the post. It was deliberately left unchanged rather than guessed at.
- The separate factual/source-link integrity audit remains outstanding. Do not describe it as completed by this proofreading pass.
- Commit: `1d94872673a357b2ee8d3a1747699d6de0da6793` — Finish proofreading 2026 entries through December 24.

## 2025 proofreading checkpoint — December 24, 2026

- Re-read the current `2025.md` end to end and corrected 46 clear grammatical, spelling, punctuation, usage and Markdown errors. The author's voice and argument were preserved; no broad stylistic rewrite was made.
- Verified the resulting file has 280 Day headings and 280 matching ISO date lines, from Day 1044 / January 2, 2025 through Day 1406 / December 30, 2025. The file ends with a newline.
- Commit: `4538423fd799ad3a951532b57bb21c74f911b021` — Proofread 2025 entries and correct grammar and editorial errors.
- Current `2025.md` content SHA: `2083ed8388a93e84bc28d468a1e559f3a7d67ea5`.
- This was a sentence-level proofreading pass, not an independent factual, quotation, source-link or image-integrity audit. The unresolved items already listed under the 2025 handover remain for author/source review; the archive-wide link/image audit is still outstanding.

## Historical handover (superseded)

Previous handover notes retained for history.

Last updated: 2026-11-27

## Current checkpoint

- Repository: `abdymok/archive_project`
- Branch: `main`
- `2024.md` sentence-level proofreading is complete from January 1 through December 31. The earlier January–June discrepancy was reconciled against GitHub history; no re-proofreading is needed. Current file: `2025.md`, proofread through December 12, 2025. Next starting date: December 13.
- `2024.md` has now been proofread from the user's reported prior stopping point (October 10) through December 31. The user's latest handover supplied the prior work log: July passages finalized, July 24–29 edited, August reviewed and polished, late summer corrected, September polished and proofread, and October edits reviewed through October 10.
- October 11–December 31 edits were saved in separate checkpoint commits. Each commit message records the next starting date. Commits:
  - `1145a779b05f296b2a6323bc6fc5d8595b2e3314` — through October 16; next October 17.
  - `4932173bfaaa6ddd0620bc38bb51504565845acd` — through October 23; next October 24.
  - `49acb5d537fa9cc32c196e037821279cf38f122b` — through October 31; next November 1.
  - `af8203a2cbfb0aee3c5f7771321778f177e22c7e` — through November 8; next November 11.
  - `805f33959454ff6e516ab06a2e2b52e9ebd8b4b7` — through November 15; next November 16.
  - `9350826b52de77f0e311edc7207b0a169b4c8930` — through November 22; next November 23.
  - `4c411156596295cf771b34d4512d06a8403a1941` — through November 28; next November 29.
  - `256e151377c553005bd0f36576b27f9fe922e349` — through December 5; next December 6.
  - `5063194a387d64f50e78bc9407e0f2f9f46ec96a` — through December 13; next December 16.
  - `4a102b3878be8d29d94f0e73e3debe37a488adc7` — through December 17; next December 18.
  - `1021e0128e794e265ea564a33a496b80c8b4495b` — through December 31; next January 2025.
  - `f953c1dc4dbb0795e06c2216b830f76a55c2291f` — final 2024 cleanup.
- Calendar gaps above reflect gaps in dated archive entries, not skipped proofreading.
- Reconciliation completed November 27: the `2024.md` path history contains an opening January proofreading commit, a January 8–15 checkpoint, additional January checkpoints, and successive date-specific checkpoints across February, March, April, May, June and early July. The history then continues through July–December. This confirms the older line-480 / January 1–14 status note was stale. January–June are already covered and must not be re-proofread.

## 2024 unresolved items

- A sentence in the December 16 entry is visibly truncated: “I don’t think I would have been able psychologically fit enough to be in a tac”. Do not invent the missing ending. Check the original source or ask the user before repairing it.
- A December 27 sentence needs author review for meaning and grammar: “For a new feature, from misery to depression, over to Dnipro, a five-hour drive southeast of Kyiv, where *esprit de corps* are cherry-picked quotes illustrated by Ed’s snaps, all of which are spectacularly muddy.” Do not silently rewrite its intended meaning.
- A few quotations and factual/source attributions were left intact rather than silently altered. The separate source/link verification pass remains outstanding.
- Preserve the author's voice, arguments, historical content and tone. Continue flagging uncertain factual, source and attribution issues.

## 2025 progress

- Sentence-level proofreading has begun. January 2–24 was reviewed and corrected in commit `930b26770e5749846202ac889aa70db98e3fcbb5`; next January 25. January 25–31 was reviewed and corrected in commit `c406a23f73d10868cd8d009502a244f2b9c514ff`; next February 1.
- The file contains 280 posts and approximately 14,195 lines. Earlier commits in the file history cover initial archive normalization, malformed-link repairs, Z normalization, and scattered typo/duplicate-word fixes. Do not assume those commits represent a complete sentence-level pass; this session is establishing dated proofreading checkpoints.
- The March 3 entry says the term “coalition of the willing” was applied to the US-led Multi-National Force in Iraq “during 1993.” This appears to be a possible date error (likely 2003), but it is left for source/author confirmation rather than silently changed.
- A March 20 entry says “I enjoyed this article from The New York Times” but links to a BBC article about a ceasefire, not an NYT article about Donald Trump Jr. in Serbia. Flag for the separate link-integrity pass; do not silently replace the target.
- The June 9 entry identifies Dubno Air Base as being in Poltava region. Dubno is generally associated with Rivne region; verify the intended site/location before changing the text.
- A June 19 footnote cites a Kiel Institute report with the date June 16, 2026, although the surrounding entry is dated June 19, 2025. Verify the source date during the fact/link pass.
- Additional likely link/reference mismatches found during the May 14–27 pass: a “Day 1125” link points to the Day 1124 URL; another “Day 1125” reference points to the Day 1123 URL; and a “Day 1175” reference is paired with a March 13, 2025 date even though Day 1175 appears in the archive as May 13. Verify during the separate link-integrity pass.
- An October 8 sentence reads: “I am from Millwood—not Norwood—New York and only nominally.” It appears truncated or incomplete; left for author clarification.
- A sentence in the January 17 entry is syntactically unclear: “I took a day off from scowling and screaming at MAGA stars who continue to spawn in order to luxuriate in Scott’s appearance before the US Senate Finance Committee (that I want to work hard on at least one equality vs equity problem I am interested in).” Leave for author review rather than guessing at its intended meaning.

## 2023 progress

- Sentence-level proofreading is complete for all of `2023.md`, from the January entries through December 29. The file ends at line 10,001.
- Corrections were saved incrementally in multiple commits. Recent commits include `c4b8162bb30bff71b09a3a754cf0ee0b177deb60`, `d2c613e6058cbf8bca5a8d32608f1e9a65bde0d1`, `c768c8e459319bbaff3101ce381613fd2c12233e`, `e7db657c9e7d9bf0344ab4e92d34afa3bc9de0a8`, `9b44cc30416635b88d160161ca180e21686cf4fb`, `4acadc5b7e02930dbbaec8ea55ab295e4b9e4ede`, `2ba2e501b72752ed8df77c36652bca6ab985dfe6`, and `5a83655714e43ba25f8ae973cc9489b0f5f120fb`.
- The separate link/image integrity pass remains outstanding.

## 2022 progress

- October–December sentence-level proofreading is complete; January–September was previously reviewed. Do not repeat those passes.
- The separate link/image integrity pass remains outstanding.

## Next work

1. Sentence-level proofreading is complete for all annual files through the latest published entry in `2026.md` (December 24, 2026). Do not repeat completed proofreading.
2. Record each checkpoint in its own GitHub commit, with the next starting date in the commit message.
3. Update this handover after each meaningful checkpoint so work is not repeated.
4. Complete link and image integrity checks for `2022.md`, `2023.md`, `2024.md`, `2025.md` and `2026.md`.
5. Produce a final report with files/sections completed, saved commits, link/image results, and unresolved items.

## Editing rules

- Preserve the author's voice, arguments, historical content and tone. Make clear spelling, grammar, punctuation, sentence-level and Markdown corrections.
- Flag uncertain substantive or source issues instead of changing facts by guesswork.
- Preserve working links and image embeds; verify them as a separate integrity task.
- Case-sensitive Z substitutions have already been completed (821 substitutions); do not rerun them. Original lowercase `ze`, `Z`, or `Z` becomes `z`; original uppercase `Ze`, `Z`, or `Z` becomes `Z`. Apply the same case rule to `Ze!Team` / `ze!team`. No period after Z unless sentence-ending.
- Avoid Ukrainian transliteration endings `-ii` and `-yi` where the established preferred form uses a simplified spelling (e.g. Solomiansky, Darnytsky).
- Do not repeat completed structural/count/date checks or the completed Z-substitution pass.

## 2023–2024 link and image integrity audit — December 24 checkpoint

- Resumed the 2023 image check. The eight remaining legacy-host image URLs are unchanged. Lytical reports its daily allowance of 50 checks has been used; the web reader cannot inspect binary image URLs, and the runtime cannot resolve external hosts. No replacement was guessed or applied. Recheck these eight corresponding `substack-post-media.s3.amazonaws.com` objects after the checker quota resets.
- Began the 2024 integrity inventory. A balanced-parenthesis Markdown destination scan found 1,204 ordinary link occurrences (1,045 distinct destinations) and 979 image embeds (975 distinct image URLs).
- Four distinct 2024 image URLs still use the legacy `bucketeer-…s3.amazonaws.com` host. These are the same two objects also present in 2023 (the 256×256 and 250×250 PNGs) plus two additional objects (the 1220×839 PNG and 667×261 PNG). They remain unchanged pending status checks on the corresponding modern-host objects.
- This is an inventory checkpoint only. No 2024 links or images have been modified or verified in this pass; the external link audit and image status checks remain outstanding.

- For resumption: the eight remaining 2023 legacy-host occurrences are on lines 62, 86, 111, 769, 847, 1665, 1671, 2534, 4916 and 5682 (ten occurrences across eight distinct URLs; repeated logo/avatar embeds account for the extra occurrences). The four 2024 legacy-host occurrences are on lines 2007, 3344, 5455, 9601 and 11743 (five occurrences across four distinct URLs).

## Link/image audit continuation — December 24, 2026

- Attempted to resume all ten outstanding modern-host image checks (eight distinct objects referenced by `2023.md`, plus two additional objects referenced by `2024.md`). Lytical still reports its 50-check daily quota exhausted. A direct runtime HEAD request also failed at DNS resolution, so it provides no evidence about object availability. No image URLs were changed.
- Ran a balanced-parenthesis Markdown destination scan on the current `2023.md` and `2024.md`. Both files have zero unclosed Markdown link destinations and zero destinations containing embedded newlines.
- Corrected parser-based inventory (the earlier initial inventory above used a less reliable extraction method and its link/image split and distinct counts should not be relied on): `2023.md` has 817 ordinary link occurrences (724 distinct destinations) and 697 image embeds (695 distinct image URLs); `2024.md` has 1,204 ordinary link occurrences (1,045 distinct destinations) and 979 image embeds (975 distinct image URLs).
- Legacy-host image inventory remains: eight distinct URLs in `2023.md` (ten embed occurrences) and four distinct URLs in `2024.md` (five embed occurrences). Two of the 2024 URLs are also present in 2023; two are additional. All remain unchanged pending reliable checks.
- This structural scan does not establish that external links or image objects resolve. Full link and image status verification remains outstanding.

## Scope decision — December 24, 2026

- The user has explicitly said not to spend further time on legacy image URLs or external link destinations. Stop the legacy-image migration checks and external destination verification; do not resume them unless the user asks.
- The remaining integrity-audit items are intentionally left unresolved/deferred. Do not present them as verified or broken.
- The useful Markdown structural checks already completed for `2023.md` and `2024.md` remain recorded above. No further work is required on the legacy image URLs or external destinations under the current scope.
