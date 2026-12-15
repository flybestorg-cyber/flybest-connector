# 2026-12-14 插件 1.1.23 草稿：目录简介、关键词、技能描述和目录链接，并入 12-12 的先查价指引

- 记录 ID：2026-12-14-discovery-metadata-1-1-23
- 日期与时区：2026-12-14 晚，America/Los_Angeles
- 关联旧记录或修复：在 `2026-12-12-guest-search-guidance.md`（提交 `253bfa2`，原记录写「仅本地草稿，未提交」，提交是在那之后）之上继续，并入 `2026-11-29-review-wording-1-1-23.md`（PR #3）；保留 `2026-11-23-other-sources-1-1-22.md` 的规矩：不写限制其他工具和来源、也不写偏向本插件的句子。
- 影响仓库、文件和用户入口：`.claude-plugin/plugin.json`（版本、简介、关键词、主页、documentationUrl、supportUrl、termsOfServiceUrl）、`lhm.plugin.json`（只改版本号）、`skills/flybest-hotels/SKILL.md` 的 description。入口：Claude 插件目录的列表页、对话内推荐、技能何时加载。

## 问题与根因
- Jay 12-14 要让找 AI 旅行工具的人能找到并装上插件。Claude 目录后台（数据到 12-13）：近 30 天新装 352 次，「Claude.ai 对话中推荐」占 40.6%，插件页 30.4%，Cowork 浏览 18.5%；目录排名 #898。对话中推荐和插件页看的就是名称、简介、关键词和技能描述。
- 1.1.22 的简介写的是工具和技能怎么运作（"Live hotel search and booking tools with Skills for comparing…"），没有用户找酒店时会说的话：trip、luxury hotels、travel advisor、早餐、酒店额度。关键词 7 个，没有 hotel/hotel-search/luxury-hotels/travel-advisor/hotel-rates。主页指向 GitHub 仓库，目录里的「文档」「支持」链接为空。
- 技能描述的后半段是「每次回复都提醒去连接登录」，12-12 草稿已改成「有工具先查价」，但还没发布。

## 修改方法与原因
- 简介（221 字符）：先说用户能做什么（为行程查找和预订酒店，比较奢华酒店的公开价和旅行顾问价），再说看到什么（总价、取消条款、顾问专享礼遇如双人早餐或酒店额度），最后「免费使用」。礼遇叫法按网站规矩写 Advisor Exclusive Benefits，不写成 Virtuoso 的；不提佣金、Coastline 或 Sabre。
- 关键词 12 个（Astra 6.3 建议）：只加产品真能做的词，不加机票、行程规划之类，也不拿 Virtuoso 当关键词。保留 sabre、mcp。
- 主页改为 https://flybest.org/en/ai/（安装说明页），新增 documentationUrl（同页 #how）、supportUrl（同页，有 jay@flybest.org 和「E-mail Jay」）、termsOfServiceUrl（ai.flybest.org/terms，200）。四个字段都在官方清单说明里，标注为「只供 Anthropic 目录读取，Claude Code 不读」。仓库链接不变。
- 技能描述：开头改成用户场景（查找、比较、预订酒店；实时空房和价格、房型、取消条款、顾问专享礼遇；付款页；查看或取消自己的预订），保留中文触发词和「需要住处的行程规划」，加「luxury hotels」；后半段沿用 12-12 草稿的先查价、部分客户端登录前有免费查询、没有工具时说明怎么连接。官方插件文档写明 Claude 按技能描述决定何时加载，所以写用户会说的话。
- 并入 11-29 的 1.1.23 措辞草稿（PR #3，`53cca66`，此前因目录扣留有意没合并）：技能和 README 按线上服务结果改的十四处照收；与 12-12 先查价指引冲突的两处以 12-12 为准，只取它更准确的说法（Claude Code 里 `/mcp` 是「看是否已连接，要求时再认证」；认证过期是「你正在用的应用」的登录提示，不只是 Claude 的）。README 末节的经营者说明保留 11-18 Jay 批准的原句（you do not pay more for booking through it），不采用草稿的改写。
- Astra 6.3 只读复审（12-15）：可以放行。按它的两条记录改了技能描述：「有工具先查价」改成「FlyBest 查价只在工具要求时才请对方登录」，免得被读成偏向本插件；「查看或取消客人的预订」改成「当前登录下的 FlyBest 预订」，与对话链接登录只看本次登录的订单一致。它另记的 README、技能正文里 1.1.22 遗留的品牌和佣金说法，不在这一版处理。
- 不改的：名称（目录展示名在门户里，不随清单走）、图标（门户里显示 Expired，存量图标要在门户重新上传，见 11-02 的记录）、技能正文（12-12 草稿原样）。

## 用户体验与兼容性
- 列表页和对话中推荐卡上的文字更像用户的需求；装好之后，有工具时先查价、不再先要求登录（12-12 草稿的效果）。
- 已安装的用户在新版本发布后自动拿到；连接、登录、订单不受影响。

## 验证
- `claude plugin validate .`（Claude Code 2.1.333）：通过，"These checks found nothing to report"。目录另外的安全扫描和政策审核要推送后才跑。
- 用词自查：没有「不要用别的工具/来源」「优先用本插件」类句子；没有 1.1.21 记录里会被目录误读的那个英文动词；没有反引号包裹的图片文件名。
- 链接：ai.flybest.org/terms、/privacy、flybest.org/en/ai/ 均 200；/en/ai/ 上有 id="how"。

## 版本与发布状态
- 分支 `release/1.1.23-discovery-20261214`（工作树 `/home/jay/projects/flybest-connector-wt-1123`），仅本地提交，未推送、未在门户 Validate、未发布。
- 推送到 main 会触发目录重新扫描（可能再被扣留），要 Jay 同意后再做；做之前先在门户对这个分支跑 Validate。
- 2026-12-15 更新：Jay 同意「先在门户里 Validate，再推」。分支推到 GitHub（不是 main）后，门户 Submit new → Plugin bundle → Validate（只点 Validate，没点 Next）：`release/1.1.23-discovery-20261214 @ 10b252f`，7 项检查全部通过，结果栏写有 4 条警告。四条警告都是 plugin.json 里只给目录读的字段（documentationUrl、privacyPolicyUrl、supportUrl、termsOfServiceUrl），页面每条都写「No action needed」。另有三条提示：图标没放在 .claude-plugin 下（门户里图标另行处理，见上一节）、图标图片没被当代码读、这个仓库已在提交列表里。访问检查那一行说 GitHub 没及时回答，属于临时情况。随后把本记录和这条回执一起推到 main；目录正式检查的结果另行回填。

## 剩余边界与后续事项
- 门户里的图标过期、插件与独立连接器配对，要 Jay 在门户里操作或同意后再操作。
- 简介和描述对「对话中推荐」的权重没有公开说明；发布后从第一个完整 UTC 日起看后台「Suggested in chat」安装数和 7 天复用率，与 12-13 之前的数字比。
- ChatGPT 那边的名称、简介和对话开场白是另一套提交，不在这个仓库里。
