# 2026-11-05 Skill 1.1.17: always name the lasting Connect option; prefer a signed-in FlyBest connection

- Record ID: 2026-11-05-signin-connect-hint-1-1-17
- Date and time zone: 2026-11-05, America/Los_Angeles
- Related records: [2026-11-05-chat-signin-1-1-16](2026-11-05-chat-signin-1-1-16.md); service side: sabre-booking record `2026-11-05-signin-connect-hint`.
- Affected files: `skills/flybest-hotels/SKILL.md` (sign-in bullets), `README.md` (Claude Code first use), `.claude-plugin/plugin.json` and `lhm.plugin.json` (1.1.16 → 1.1.17).

## Problem and cause

The owner asked whether travellers are sure to be told to connect FlyBest once (so every chat is signed in) rather than signing in per chat. The in-chat link only signs in one chat. A second gap: someone who already connected FlyBest in Claude's settings and also has the plugin sees two sets of FlyBest tools in Claude Code-based apps; if the assistant picked the plugin's set, it would relay a sign-in link although the person is signed in.

## Change and reason

- The sign-in bullet now says, in Claude apps signed in with a Claude account, to always add the lasting option (Customize → Connectors → FlyBest → Connect, same e-mail) when relaying a link. It is scoped (review): that connection does not sign in Codex or a Claude Code session that uses an API key; there each chat signs in with its link. README says the same.
- New bullet: with two sets of FlyBest tools, use the set that returns results; no sign-in link while the other set is signed in.
- The service's tool result, public instructions and the sign-in page say the same (service record).

## Customer experience and compatibility

Travellers see the lasting option in the chat, on the sign-in page before the code and on the success page. People already connected are not asked to sign in again. No tool or booking behaviour changes.

## Verification

Real Claude Code (Haiku and Sonnet) against production on 2026-11-05, asked in Chinese for Paris hotels without any instruction to quote: both replies included the sign-in link and the Customize → Connectors → FlyBest → Connect option. Service tests in the sabre-booking record.

## Release status

- Push and directory receipt: appended after release.
- 2026-11-06: Claude directory holds 1.1.15–1.1.17 under the policy rule "Uses a credential from the user's machine" (on `.claude-plugin/plugin.json`, which declares only the HTTP MCP URL; a warning on every version until 2026-11-03, a hold since); 1.1.14 keeps serving. On the owner's go-ahead a note asking a reviewer to clear the hold was e-mailed to the directory team.

2026-11-29: no push or release receipt was written here at the time; the line dated 2026-11-06 above is this record's only directory note. Later records in this repository state what happened to 1.1.17: ChatGPT package 1.1.17 was published 2026-11-06 ([2026-11-06-chatgpt-package-1-1-17](2026-11-06-chatgpt-package-1-1-17.md)); on 2026-11-11 the Claude directory still held 1.1.15 to 1.1.20 and the note to the directory team had no answer from a person ([2026-11-11-directory-hold-wording-1-1-21](2026-11-11-directory-hold-wording-1-1-21.md)); on 2026-11-23 the directory's live version was still 1.1.14 ([2026-11-23-other-sources-1-1-22](2026-11-23-other-sources-1-1-22.md)).
