# 2026-11-29 Skill/README 1.1.23: wording matched to the live service's results and to the Skill's own detailed rules

- Record ID: 2026-11-29-review-wording-1-1-23
- Date and time zone: 2026-11-29, America/Los_Angeles
- Source: a review of the Skill and README against the live service on 2026-11-29.
- Related records (consulted): [2026-11-23-other-sources-1-1-22](2026-11-23-other-sources-1-1-22.md) (previous version; its sentences are not touched), [2026-11-23-directory-allowed-files](2026-11-23-directory-allowed-files.md) (rule 7, the icon image), [2026-11-11-directory-hold-wording-1-1-21](2026-11-11-directory-hold-wording-1-1-21.md) (rule 6, Validate before merging), [2026-11-06-skill-essentials-1-1-18](2026-11-06-skill-essentials-1-1-18.md) (what the Essentials section is for), [2026-11-05-chat-signin-1-1-16](2026-11-05-chat-signin-1-1-16.md) (sign-in link in a tool result), [2026-10-27-live-terms-wording-1-1-12](2026-10-27-live-terms-wording-1-1-12.md) (charge line from live terms), [2026-10-14-booking-wording-1-1-9](2026-10-14-booking-wording-1-1-9.md) (payment-page window), [2026-10-04-public-docs-live-contract](2026-10-04-public-docs-live-contract.md) (fixed Virtuoso sentence, not touched).
- Affected files: `skills/flybest-hotels/SKILL.md` (eight items, nine places), `README.md` (six sentences), `.claude-plugin/plugin.json` and `lhm.plugin.json` (1.1.22 → 1.1.23), the change log and four earlier records (wording only), eight earlier records (one dated note each). `server.json` (1.0.2) is versioned separately and is unchanged.

## Problem and cause

The review read each sentence against what the service returns today and against the Skill's own detailed sections. Fourteen items (eight in the Skill, six in the README) said something slightly different from the result or rule they summarise. The service itself is unchanged.

Skill:

1. Essentials, search rule. Before: "Any hotel question gets `sabre_hotel_search` in the same turn." After: "A question about where to stay, hotel prices or availability gets `sabre_hotel_search` in the same turn (a question only about an identified hotel's facilities, photos or check-in times uses `sabre_hotel_content`; an existing booking uses `my_trips` / `my_trip`)." The detailed rule further down already made these two exceptions; the short form was broader than the rule it restates.
2. Essentials and §5, a link whose terms are missing. Before: "when it says the payment terms were not returned, do not share the link until the advisor has verified them". After: "when it says the charge timing was not returned (the payment terms are unverified), do not share the link until the advisor has verified them". The tool result's words are "charge timing was not returned, so the payment terms are unverified and this link is not ready to share until the advisor verifies and discloses them"; the Skill named a sentence the result does not contain.
3. §5, the payment page. Before: "the booking is made when they submit." After: "the booking request goes to the hotel when they submit, and it is booked once the hotel confirms." The old sentence contradicted the Essentials ("nothing is booked until the page is submitted and the hotel confirms").
4. §3, budget. Before: "When that row is non-refundable or takes a deposit,". After: "When that row is non-refundable or takes a deposit or prepayment,". The service's rule names both.
5. §4, direct family booking. Two parentheticals removed: "(what the tool description calls `direct_family_bookable`)" and "(its `family_occupancy`)". No public tool description uses those names. The quoted result sentences stay.
6. Not signed in, Claude Code. Before: "In Claude Code, run `/mcp` and authenticate `plugin:flybest-hotels:flybest`." After: "In Claude Code, run `/mcp` and check that `plugin:flybest-hotels:flybest` is connected (authenticate there if it asks)." Since 2026-11-05 a Claude Code chat signs in through a link in the first tool result (record 1.1.16), so `/mcp` may show nothing waiting. This sentence is for the case where the tools are missing.
7. §9, expired authentication. Before: "complete Claude's sign-in or authorization prompt". After: "complete the sign-in or authorization prompt of the app they are using". The same Skill ships in the ChatGPT plugin.
8. §9, what the tools cannot do. Before: "e-mail the advisor from the result or jay@flybest.org with the booking reference." After: "give the traveller the advisor contact from the result (jay@flybest.org if none is supplied) and the booking reference to quote. … A message to the advisor follows §6: draft it if useful, and send it only when the traveller explicitly asks and an authorized messaging tool is available." The old sentence could be read as telling the assistant to send an e-mail; §6 already says when a message is sent.

README:

1. Example prompts. Before: "you get a one-time payment link; the booking is made when you submit it." After: "you get a one-time payment link; you submit it and the hotel confirms the booking."
2. How booking works, step 2. Before: "if it closes before you pay, nothing is booked or charged, and the assistant can make a new one." After: "if it closes before you submit it, nothing is booked or charged, and the assistant can make a new one. If you did submit it, ask the assistant to check your bookings before asking for a new page." A rate paid at the hotel takes no payment on the page, and a submitted page may have booked.
3. Tools-only connection in Claude Code. Before: "Use `/mcp`, pick `flybest`, and sign in as above." After: "The first hotel lookup gives a sign-in link, as above; if `/mcp` shows `flybest` waiting for authentication, sign in there."
4. Family example. Before: "and Jay arranges the family stay;". After: "and the assistant gives you Jay's contact to arrange the family stay (nothing is sent on your behalf unless you ask);".
5. Why book through FlyBest. Before: "you can see and cancel it from the assistant under the same sign-in". After: "you can see it and ask to cancel it from the assistant under the same sign-in", with one added sentence: "A cancellation whose fee the tool cannot verify goes to the advisor."
6. Who runs this. Before: "you do not pay more for booking through it." After: "you pay the hotel's own rate and no booking fee." This is the service's own sentence.

Records (wording only, no fact changed):

- Two earlier records (2026-10-08, 2026-11-02 sign-in reminder) named the icon by its file name; they now say "the icon image" (rule 7).
- The change log's 1.1.12 line and two earlier records (1.1.9, 1.1.17) still carried inflected forms of the verb rule 6 names, used for handing a value on; the 1.1.21 sweep searched for the bare verb only. They now read "is relayed", "sets" and "relaying".
- Eight records (1.1.15, 1.1.16, 1.1.17, 1.1.18, 1.1.19, 1.1.21, the 2026-11-18 README record, 1.1.22) promised a receipt "after release" that was never appended. Each now ends with one line dated 2026-11-29 that says so and names the later record in this repository that states what happened to that version. No receipt is reconstructed. For 1.1.22 no later record here mentions the directory's formal check; the note gives only the outcome stated in the booking-service record of the same day.

## Change and reason

- Wording only. Each sentence now says what the tool result, the service's instructions or the Skill's detailed section already said.
- Essentials: the 1.1.18 record pins no wording. Its one constraint is that the section sits inside the part of the file that survives compaction (about the first 5,000 tokens). The section now ends at about 7,200 characters of the file (6,900 before), well inside. The 1.1.18 review fix stays: a link whose payment terms are missing is not shared until the advisor has verified them.
- Kept: prices only from tool results, the family verification rules, consent on the payment page, the card-number rule, cancellation preview and consent, the unknown-outcome rules, the sign-in reminder and the 1.1.22 sentences about other sources.
- Version 1.1.23 in both manifests, because installed copies receive changed Skill text only with a new version.

## Customer experience and compatibility

A traveller should notice nothing in behaviour: no tool, parameter or rule changes, only wording. Older installed versions keep working. The ChatGPT package is a separate upload and is not rebuilt; it keeps the 1.1.20 text. Skill item 7 makes that sentence client-neutral in this repository, so the next ChatGPT package no longer needs its own edit of it.

## Verification

- A whole-word search for the verb rule 6 names, over every tracked file: nothing. A search for its inflected forms: only older uses in the sense of a check succeeding, none in a line written for this change (one 2026-11-02 line whose icon file name was replaced keeps such a word from then).
- The icon's file name appears in no Markdown file.
- Both JSON manifests parse and read 1.1.23; `server.json` and the marketplace manifest are untouched.
- `claude plugin validate .` (Claude Code 2.1.332): nothing to report. That command says itself that it does not run the directory's safety scan or policy review.
- The booking service's cross-repository contract tests (four test files, 142 tests) were run against this working tree with the service code unchanged. Before the change all 142 succeeded. With the change 141 succeeded and one failed: the assertion that pins the plugin version at 1.1.22. No test pins a sentence changed here.
- The full diff was read through once more against the list above.
- Not verified: the developer portal's Validate, the Claude directory's check, a real model following the new wording in a live chat, and the ChatGPT package.

## Version and release status

- Changed in the working tree of branch `claude/code-review-summary-0rntql`. Not merged.
- The developer portal's Validate has NOT been run on this branch: it cannot be run from the session that made the change. It must be run and cleared before merging, as MAINTAINING.md rule 6 requires.
- Not submitted to the Claude directory or to ChatGPT.
- No service restart or backend deployment; this repository has no runtime.
- Related commit: see this record's Git commit, once made. Later status is to be appended here by date.

## Remaining limits and next steps

- The booking service's contract test pins the plugin version at 1.1.22. It has to move to 1.1.23 in that repository, with that repository's own record, before or together with the merge.
- Looked at and deliberately left unchanged:
  - the README sentence that the ChatGPT plugin "carries the same live hotel tools and server instructions as the Claude connector": it cannot be verified from this repository;
  - the Virtuoso wording in the Skill and the README: the website's relabel of 2026-11-28 deliberately left the connector's text alone, and the fixed sentence of record 2026-10-04-public-docs-live-contract stays verbatim.
- Not on the review's list and left as it is: the README comparison table's "After booking" cell keeps the short form "See and cancel the bookings made under the same sign-in".
- The service's detailed instructions still use the older short form for the submit step ("the booking is made when they submit"), while its core rules and the payment-link tool description already name the hotel's confirmation. Aligning that sentence is a service-side change.
- The directory's policy review runs only at its formal check; a clean Validate does not prove the version clears it (record 2026-11-23-other-sources-1-1-22).
