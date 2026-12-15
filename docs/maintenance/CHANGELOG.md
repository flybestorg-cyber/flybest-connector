# flybest-connector 修改与修复日志

本日志按日期追加。先参考相关历史，再补充新记录；不要删除或改写历史修复理由。

## 2026-10-02 洛杉矶

- [今日行为基线与已发布版本](entries/2026-10-02-release-baseline.md)
- [建立维护记录要求并保存日报](entries/2026-10-02-maintenance-policy.md)

## 2026-10-04 洛杉矶

- [公开文档对齐线上公开工具契约（插件 1.1.5）](entries/2026-10-04-public-docs-live-contract.md)

## 2026-10-05 洛杉矶

- [MCP Registry 补充公开仓库地址，登记版本 1.0.2，README 增加配置和使用入口](entries/2026-10-05-mcp-registry-repository.md)
- [发布补记：公开清单已推送，官方 Registry 1.0.2 已发布并回读 active/latest](entries/2026-10-05-mcp-registry-repository.md#发布结果补记2026-10-05-1831-pdt)

## 2026-10-07 洛杉矶

- [Priced recommendations and booking conversion (1.1.6)](entries/2026-10-07-hotel-skills-conversion.md)
- [Publication receipt: PR merged, version 1.1.6 published, related MCP guidance deployed and health verified](entries/2026-10-07-hotel-skills-conversion.md#publication-and-live-verification--2026-10-07-pdt)

## 2026-10-08 洛杉矶

- [Customer-facing hotel Skill refresh: targeted benefits, booking verification and plugin installation guidance (1.1.7)](entries/2026-10-08-public-hotel-skill-refresh.md)
- [Publication receipt: source 1.1.7 pushed and GitHub main verified; no backend restart](entries/2026-10-08-public-hotel-skill-refresh.md#publication-receipt--2026-10-08-1608-pdt)
- [Claude directory verification: 1.1.7 passed scanning and is Serving after automatic publication](entries/2026-10-08-public-hotel-skill-refresh.md#claude-directory-live-verification--2026-10-08-1614-pdt)

## 2026-10-11 洛杉矶

- [Loyalty wording restored (points and elite nights credited as usual; status benefits on top), per-row benefit-lookup status lines, install link wording (1.1.8)](entries/2026-10-11-loyalty-wording.md)
- Template: added a length target (body about 12 KB; full test inventories and raw logs stay out of records), matching the other two repositories.

## 2026-10-13 洛杉矶

- [README 安装链接从发布者管理页改为公开安装页（三处）](entries/2026-10-13-plugin-install-link.md)
- 推送回执：`e68006f` 已于 2026-10-13 推送到 GitHub main，ls-remote 一致。

## 2026-10-14 洛杉矶

- [README 增加 “Updating”：目录安装自动更新；GitHub marketplace 安装在 Claude Code 里打开自动更新或手动 update 后 `/reload-plugins`。Skill 复查无需改动，版本仍为 1.1.8](entries/2026-10-14-readme-updating.md)
- 推送回执：`9525aa2` 已于 2026-10-14 推送到 GitHub main，ls-remote 一致。
- [Skill/README 1.1.9：付款链接邮箱可选（不给就用注册邮箱，付款人在页面确认或修改）；“价格变了”分已有页面重新同意与铸链被拒没有页面两种情况；付款页约 10 分钟、结果给关闭时间、关了没订没扣马上重开](entries/2026-10-14-booking-wording-1-1-9.md)
- [Skill 1.1.10 “先搜再问”（draft, not published; held with sabre-booking draft/public-search-first-2026-10-14）：任何问酒店/住哪/房价/有没有房当轮就搜，没日期用服务端样例日期并在首行说明；样例结果只用一行问日期和人数，床型/行程/会员等真实日期的第一批报价；样例日期不取 rates、不报总价、不开付款页；description 加“什么时候用”和中文触发词。只能和服务端草稿一起上线](entries/2026-10-14-search-first-draft.md)
- [Review round 1 fixes for the 1.1.10 draft (still draft, not published): sample-answer order with one dates-and-party question and a closing statement, rate lookups only on the traveller's own dates, children/month/priority wording, search-first scope; correction of the earlier 12/12 second-turn claim](entries/2026-10-14-search-first-draft.md#review-round-1-and-fixes--2026-10-15-still-a-draft-not-pushed-not-published)
- [Review round 2 for the 1.1.10 draft (still draft, not published): correction of the round-1 hand-check claim; sample sentence before any itinerary, ask only what is missing, no destination question, no-prices case; stricter re-test 23/24 sample-first, 0/24 booking questions, 0/24 sample-date rate lookups](entries/2026-10-14-search-first-draft.md#review-round-2-and-fixes--2026-10-15-still-a-draft-not-pushed-not-published)
- [Review round 3 for the 1.1.10 draft (record only): round-2 scores restated as automated-check passes (10/12 with the skill, 10/12 server only) with the known ordering deviations listed; no further wording change](entries/2026-10-14-search-first-draft.md#review-round-3--2026-10-15-still-a-draft-not-pushed-not-published)
- [1.1.10 publication receipt: merged as e625609 and pushed to GitHub main; matching service release live 2026-10-15 03:10 UTC; shipped before the ChatGPT app review finished (held update there); Claude directory publication to be confirmed by the owner](entries/2026-10-14-search-first-draft.md#publication-receipt--2026-10-15-032x-utc-2026-10-14-pdt)

## 2026-10-16 洛杉矶

- [Skill/README 1.1.11: Marriott Bonvoy member rates now come back at some Marriott hotels (about 2% under the public rate where measured), marked members-only; the assistant searches again with the traveller's number like at Hilton/Hyatt/IHG/I Prefer; "not available through this connection" removed. Local commit, not pushed, not published; ships with booking-service record 2026-10-16-marriott-y47](entries/2026-10-16-marriott-member-rates.md)
- 推送回执：`540b9ca` 已于 2026-10-16 推送到 GitHub main（1.1.11），ls-remote 一致；对应服务 8f0f717 已于 04:16Z 上线。
- [README：ChatGPT 插件 2026-10-26 已上架，开头与 Connect 一节直接指向插件页；说明 ChatGPT 带同一套实时酒店工具、Skills 只给 Claude；开发者模式自建连接器改为备选；插件包与版本不变](entries/2026-10-26-chatgpt-plugin-published.md)
- [ChatGPT plugin package 1.1.11 draft built from the published 1.1.8 ZIP: skill = repo 1.1.11 with the one client-neutral line, version and release notes; uploaded as draft, not yet submitted](entries/2026-10-26-chatgpt-package-1-1-11.md)
- [ChatGPT package 1.1.11: submitted for review on the owner's go-ahead and approved the same day; Ready to publish, publication left to the owner](entries/2026-10-26-chatgpt-package-1-1-11.md)

## 2026-10-27 (Los Angeles)

- [Skill/README 1.1.12: the "may charge the card at booking" line comes from the rate's live terms and is relayed before sharing a link (deposit/non-refundable flags not needed); after booking, `my_trips`/`my_trip` are checked only for what they return and the total and cancellation terms are the ones accepted on the payment page; README says the ChatGPT plugin bundles the same Skill; next ChatGPT package prepared, not built or uploaded. Local commit, not pushed; ships with booking-service record 2026-10-27-review-fix-g6-tool-text](entries/2026-10-27-live-terms-wording-1-1-12.md)
- 2026-10-27 release receipt: `881f5e9` pushed to main (1.1.12); see [2026-10-27-live-terms-wording-1-1-12](entries/2026-10-27-live-terms-wording-1-1-12.md).

## 2026-11-02 (Los Angeles)

- [Skill/README 1.1.13: when the FlyBest tools are missing from the chat, the Skill gives the one-time Connect + e-mail-code sign-in step instead of "start a new chat"; README no longer assumes Claude prompts for the sign-in](entries/2026-11-02-plugin-connector-signin-1-1-13.md)
- [Skill 1.1.14: while FlyBest is not signed in, every hotel or travel reply starts with a reminder to connect and sign in, and no hotel prices of any kind are given before sign-in; unrelated chats are unaffected](entries/2026-11-02-signin-reminder-1-1-14.md)
- 2026-11-02 release receipt: Claude directory serves v1.1.14 · `3643b55` since 13:48 PST (scan passed, auto-published; 1.1.13 `1f3ec21` was never picked up separately); see [2026-11-02-signin-reminder-1-1-14](entries/2026-11-02-signin-reminder-1-1-14.md).
- [Manifest declares `privacyPolicyUrl` again (https://ai.flybest.org/privacy); validated and installed on Claude Code 2.1.76 and 2.1.316; version unchanged](entries/2026-11-02-privacy-policy-url.md)
- Directory receipt and scanner wording fix: `a2ffc0c` serves with the privacy note cleared; two records no longer name the icon image inside a code span (the directory's `UNREAD_ASSET_REFERENCED` warning); see [2026-11-02-privacy-policy-url](entries/2026-11-02-privacy-policy-url.md).
- 2026-11-02 16:15 PST directory receipt: `67ef49d` serves with the privacy note and the image-reference warning cleared; see [2026-11-02-privacy-policy-url](entries/2026-11-02-privacy-policy-url.md).
- 2026-11-02 18:29 PST: listing icon uploaded in the developer portal (the repository's existing 512×512 image) and waiting for Anthropic review; plugin unchanged; see [2026-11-02-privacy-policy-url](entries/2026-11-02-privacy-policy-url.md).
- [ChatGPT package 1.1.14: the 1.1.14 sign-in reminder with ChatGPT steps (Settings → Apps → Connect); checks passed, approved on submission, published 2026-11-02 about 23:55 PST on the owner's go-ahead](entries/2026-11-02-chatgpt-package-1-1-14.md)
- [Skill 1.1.15: when no rate verifies the family, the service lists the adults' prices; section 4 presents them as adults-only and offers Jay's help for the stay with children](entries/2026-11-05-family-adults-fallback-1-1-15.md)
- [Skill 1.1.16: a tool result can carry a one-time sign-in link in Claude Code-based apps and Codex; relay it, call again after sign-in; lasting option is Connect in Claude settings](entries/2026-11-05-chat-signin-1-1-16.md)
- [Skill 1.1.17: always name the lasting Connect option with a sign-in link; with two FlyBest tool sets use the signed-in one](entries/2026-11-05-signin-connect-hint-1-1-17.md)
- [ChatGPT package 1.1.17: the 1.1.17 skill with ChatGPT wording (no Claude settings steps); published 2026-11-06 about 03:00 PST, replacing 1.1.14](entries/2026-11-06-chatgpt-package-1-1-17.md)
- [Skill 1.1.18: an "Essentials" section first so the key rules survive compaction; CLAUDE.md moved to .claude/ (directory warning)](entries/2026-11-06-skill-essentials-1-1-18.md)
- [Skill 1.1.19: a chat signed in by link gives the confirmation e-mail once (the sign-up address is the default only for a connection made in settings); follows the service fix for review finding L5](entries/2026-11-09-chat-link-email-1-1-19.md)
- [Skill 1.1.20: the trip list covers the current sign-in (a chat signed in by link lists only its own bookings; an empty list is not proof nothing was booked); follows the service fix for review finding TP-01](entries/2026-11-10-trip-list-scope-1-1-20.md)
- [ChatGPT package 1.1.20: the 1.1.20 skill with ChatGPT wording; published 2026-11-10 about 09:22 PST, replacing 1.1.17](entries/2026-11-10-chatgpt-package-1-1-20.md)
- [Skill 1.1.21: the verb the Claude directory's check reads as a password-manager command is reworded in the skill and the records (versions since 1.1.15 are held for a reviewer); no change in behaviour](entries/2026-11-11-directory-hold-wording-1-1-21.md)
- [README: names who runs FlyBest (Jay Yan, Virtuoso advisor; Coastline Travel Advisors with its registration numbers) and links the About page; documentation only, version stays 1.1.21](entries/2026-11-18-readme-who-runs-it.md)
- [Maintainer rules renamed to MAINTAINING.md and `.claude/CLAUDE.md` removed: the Claude directory now refuses files with those names from an organization that is not Verified; documentation only, version stays 1.1.21](entries/2026-11-23-directory-allowed-files.md)
- [Skill 1.1.22: six sentences that restricted the assistant's other tools and sources are reworded (the Claude directory refused `fcf4e3b` for them); before sign-in the assistant may answer from other sources with their origin stated, and FlyBest's own prices still come only from its tools after sign-in](entries/2026-11-23-other-sources-1-1-22.md)
- [Skill/README 1.1.23 (2026-11-29): fourteen items reworded to match the live service's results and the Skill's own detailed rules (search rule in the Essentials, the link whose charge timing was not returned, booked once the hotel confirms, deposit or prepayment, sign-in wording, advisor contact instead of "e-mail the advisor"; six README sentences); old records say "the icon image" and no longer carry inflected forms of the verb rule 6 names; eight records get a dated note on their missing release receipt; no change in behaviour. Working tree only: not merged, the portal's Validate not yet run on the branch](entries/2026-11-29-review-wording-1-1-23.md)

## 2026-12-12 洛杉矶

- [技能与连接说明草稿。有工具先查价，访客额度用完、对话内付款和行程操作按需登录。版本未变，未发布](entries/2026-12-12-guest-search-guidance.md)

## 2026-12-14 洛杉矶

- [插件 1.1.23 草稿：目录简介、12 个关键词、技能描述写用户场景，主页改 /en/ai/ 并补文档、支持、条款链接；并入 12-12 先查价指引。本地校验通过，未推送（12-15：门户 Validate 7 项通过，经 Jay 同意推 main）](entries/2026-12-14-discovery-metadata-1-1-23.md)
