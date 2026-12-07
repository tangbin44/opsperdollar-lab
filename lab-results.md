# OpsPerDollar Article #1 — Lab results (Make side, tang sitting 2026-11-23 evening)

- Make plan: Free, 1,000 credits/month, $0.00 billed (screenshot verified 20:11 JST)
- Credits before start: 0 / 1,000 (usage resets 2026-12-19)
- W1 webhook (LAB-W1): https://hook.us2.make.com/s0vz6h4uwuc1swcb827qan9oj55ianum (received 20:41 JST)
- Sheets (lab Google account opsperdollarlab@gmail.com): w1-leads (101 rows), w2-invoices (101 rows, D1=status added), w3-feed-hits (title/link/published) — all verified via tang's screenshots
- W1 build timer: started ~20:25 JST (step 9), stops at step 16 Save
- W1 BUILD TIME: 1:04:41 (stopwatch photo from tang, stopped at Save ~21:43) — first-time user, includes all friction (Maia detour, CMD-vs-PowerShell, data-structure detection, Slack workspace login hunt, module rename Create a Message -> Send a Message)
- W1 canvas verified complete: Webhook -> [Valid email filter] -> Sheets Add a Row -> Gmail Send an email -> Slack Send a Message (final canvas screenshot 21:44)
- W1 END-TO-END VERIFIED ~21:49 (queued Sarah payload processed after scenario switched ON): (1) w1-leads sheet row appended (Sarah Smith / DataNest / webinar) ✓; (2) hello@ notification email received (from lab Gmail; body fields collapsed onto one line under Raw HTML — cosmetic) ✓; (3) Slack #w1-leads message "New lead:Sarah Smith—DataNest(webinar)" at 21:45 ✓
- W1 100-lead run (sent ~21:50, processed 21:50-21:51): Slack #w1-leads batch messages counted from tang's paste = 95 (+1 Sarah = 96 in channel). Sheet total 197 = 101 original + 1 Sarah + 95 batch rows. Reconciliation: 100 sent - 4 no-email (filtered) - 1 bad-format email without "@" (filtered) = 95 rows; the other two malformed addresses (peter.quinn@ / sam.turner@@) were ACCEPTED by the Gmail step, so Slack also = 95 and no Gmail-step failures expected — differs from the sitting sheet's prediction (~93 Slack / ~3 Gmail errors); History tally still to confirm. The 3 nameless leads (noname1-3) flowed through with empty names, visible as "New lead:—..." in Slack.
- W1 FINAL (scenario page screenshot 22:01): Scenario usage = 389 credits, 146.49 KB data transfer. Reconciliation exact: 95 full runs x4 ops = 380 + 5 filtered runs x1 op = 5 + Sarah full run 4 = 389. Total executions 101 (100 batch + Sarah), 0 errors, 5 stopped by the filter by design. Credits 389 < 600 checkpoint -> proceed to W2. W1 COMPLETE.
- DRIVE FINDING (22:24): lab account My Drive contains ONLY w1-leads + w1-leads.csv. The w2-invoices and w3-feed-hits spreadsheets from prep steps 6-7 were created under a DIFFERENT Google account (browser account switch had not applied to those tabs) — they never existed in the lab Drive, which is why Make's picker showed only w1-leads. Fix in progress: recreate both sheets under the lab account (w3 tonight for W3; w2 re-import tonight to save tomorrow's detour). The stray copies under the other account hold test data only.
- W3 BUILD TIME: 39:24 (stopwatch photo, stopped ~22:47 at first Save; activation then hit a "Sheets module has no connection" warning — an extra unconfigured Sheets module had survived on the canvas; tang deleted the CONFIGURED one by mistake, re-added Sheets between RSS and Slack, filter intact). Total wall time to activation ~50 min incl. the wrong-account spreadsheet rebuild (w3-feed-hits recreated under the lab account: headers title/link/published, tab シート1).
- W3 ACTIVATED: 2026-11-23 22:57 JST (ON time confirmed by tang), schedule Every 15 minutes, status Active (screenshot-verified: RSS -> Sheets w3-feed-hits [Has automation filter] -> Slack #w3-feed). 48h tail due ~2026-11-25 22:58; reminder cron rescheduled to 2026-11-25 22:55 JST.
- TODO tomorrow (2026-11-24 eve, before/with W2): confirm w2-invoices was re-imported under the LAB account (only w3 was verified tonight); if missing, re-import w2-invoices.csv under lab account + add status header in D1, verify A1=amount. Also fix w1-leads A1 back to "name" when convenient.
- W3 scenario ID 7154030. First scheduled check ran at activation: 2026-11-23 22:57:34, Success, 1 operation, 1 credit, 0 hits. W3 scenario usage baseline = 1 credit. Org total at sitting end = 390 (W1 389 + W3 1). SITTING NIGHT 1 CLOSED 23:00. Remaining: W2 + failure test (2026-11-24 eve), W3 48h tail (2026-11-25 ~22:57).

## W2 (2026-11-24 evening, tang's sitting #2)
- W2 BUILD TIME = 35:32 (stopwatch photo 21:49). Scenario "LAB W2 - Invoice Branch": Search Rows (status empty filter, Limit 50) → Router → upper route filter Over 500 (Numeric Greater than, amount pill) → Gmail approval → Update a Row status "On hold - approval needed"; lower route fallback → Gmail auto-sent → Update a Row status "Sent".
- Sitting-sheet correction found live: Make has NO "Watch Rows" module (Zapier term) — Make equivalent = Search Rows; "Maximum number of results" is the "Limit" field. Sheet to be corrected.

## W2 completion (2026-11-24, live-guided session 21:04–22:24)
- RUN 1 (21:51): ERROR — 3 ops / 2 credits. Update a Row failed with BundleValidationError: "Missing value of required parameter 'rowNumber'". Cause: Make's Search Rows output bundles contain ONLY the sheet's columns — the mapped "Row number" item is empty at runtime. Search Rows provides no usable row number.
- FILTER FINDING: the Search Rows filter "status (D) Equal to (empty value)" returned 0–1 bundles across attempts instead of the 100 empty-status rows. Empty-value filtering in Search Rows is unreliable. Fix: filter dropped; single run with Limit 100.
- FIX: helper column E "rownum" (values 2..101) added to w2-invoices; both Update a Row modules remapped Row number → rownum (E).
- RUN 2 (22:08): "Success" — 301 ops / 301 credits — but routing INVALID: the 2nd route's fallback flag was not in effect, so Router routes ran in PARALLEL: 301 = 1 + 50×2 (upper) + 100×2 (lower). Every bundle traversed the lower route; >500 bundles traversed both. 150 emails sent (all to hello@opsperdollar.com, no external harm). Every status ended as "Sent" — the lower route's Update a Row overwrote the upper route's "On hold" (last write wins). LESSON: a Make Router route without the fallback flag is NOT an else-branch.
- RUN 3 (22:21–22:23, after clearing D2:D101 and setting fallback=Yes — panel screenshot-verified before running): SUCCESS, clean split — canvas: route "Over 500" 50 bundles, route "fallback" 50 bundles, 0 errors. Expected 201 ops (History number to confirm). Sheet spot-check (rows 85–101) verified: 1450/999/640/750 rows = "On hold - approval needed"; 149/420 rows = "Sent"; the four amount="TBD" rows = "Sent" (non-numeric amounts silently fail the numeric filter and land in fallback — no error raised); the three negative-amount rows = "Sent"; the three 750 rows with EMPTY vendor routed by amount alone to approval = "On hold". Final tally: 50 On hold / 50 Sent — matches the CSV design (47 good >500 + 3 no-vendor 750 = 50; 43 good ≤500 + 4 TBD + 3 negative = 50).
- W2 scenario credits: 303 (runs 1–2) + run 3 ≈ 201 → ≈504. ORG TOTAL after W2 ≈ 894 / 1,000 (W1 389 + W3 1 + W2 ≈504).
- W2 COMPLETE (routing-valid run 3). Remaining tonight: deliberate-failure test on LAB W1 (steps 39–43). W3 48h tail due 2026-11-25 ~22:57 (reminder 22:55).
- SITTING-SHEET CORRECTIONS QUEUED (apply to make-lab-sitting-sheet.md): (1) "Watch Rows" → Search Rows; "Maximum number of results" = the Limit field. (2) Gmail Body type has NO "Plain text" — use Collection of contents → add Text items. (3) Search Rows emits no row number — a rownum helper column must be added to the sheet BEFORE building Update a Row steps. (4) Router fallback flag must be set and panel-verified before the full run; an unset fallback silently double-processes every bundle.

## Deliberate-failure test (2026-11-24, on LAB W1)
- Setup: deleted the Gmail connection (ID 12493822, used by LAB W1 + LAB W2) via Credentials/Connections page, then sent ONE test lead ("Failure Test" / failure.test@example.com) to the LAB-W1 webhook via PowerShell one-liner. Webhook returned "Accepted".
- RESULT — the failure happened at scenario INITIALIZATION, not mid-flow: the run (22:36:54, Run ID 15b4a52ad2aa4370826c42ff4c00f5…) errored in <1s with **0 operations / 0 credits**. Error text, fully readable: "Cannot initialize the scenario because of the reason 'Scenario validation failed - 1 problem(s) found.' Account 'TAC_12493822' not found in blueprint! Code: BlueprintValidationError".
- Make AUTO-DEACTIVATED the scenario after this error ("Scenario was deactivated by Make…" in History) and emailed the account owner (hello@): "The scenario LAB W1 - Lead Capture has been stopped… Reason: Scenario has been deactivated because of an error… The error requires your intervention. The scenario will remain stopped until you fix the issue." → NO automatic retry/recovery; human intervention is required by design.
- Data fate: the Sheets row was NOT written (no module ever ran), but the payload was NOT lost — it waited in the webhook queue ("There are 1 records waiting in the queue" banner). Contrast with the sitting sheet's expectation (row written, Gmail step fails mid-run): a DELETED connection fails earlier and harder than a mid-run module error.
- Recovery (in progress 22:46): new Gmail connection "Tang's Gmail connection" created in LAB W1's Gmail module (reauthorize-by date updated to 2027-05-23). Remaining: Save + reactivate + observe whether the queued lead processes automatically; also re-point LAB W2's two Gmail modules to the new connection.

## Failure-test recovery — COMPLETE (2026-11-24 22:47)
- New Gmail connection "Tang's Gmail connection" created in LAB W1 (reauthorize-by 2027-05-23); scenario saved and reactivated by tang 22:47.
- On reactivation the QUEUED lead processed AUTOMATICALLY end-to-end: History 2026/11/24 22:47:54 — Success, Instant, 4 operations / 4 credits. Slack #w1-leads received "New lead: Failure Test—TestCo(failure-test)" at 22:47 (screenshot-verified). So: Make does NOT auto-retry a failed run, but instant-webhook payloads wait in the queue and flow once a human repairs the connection and reactivates — zero data loss.
- LAB W1 FINAL scenario usage: 393 credits (389 + 4 recovery run). ORG TOTAL ≈ 898 / 1,000 (W1 393 + W3 1 + W2 ≈504; W2 run-3 exact ops still to confirm from its History — cosmetic).
- MAKE SIDE OF ARTICLE #1 LAB: W1 ✓ / W2 ✓ / failure test ✓. Only remaining Make item: W3 48h tail, due 2026-11-25 ~22:57 (collect hits + switch OFF; reminder cron fires 22:55).
- LEFTOVER (cosmetic): LAB W2's two Gmail modules still reference the deleted connection TAC_12493822 — re-point them to "Tang's Gmail connection" if W2 is ever re-run; not needed for the article data.
- SITTING NIGHT 2 CLOSED 22:49. Tang's hands-on time night 2 ≈ 1h45m (21:04–22:49) — over the <1h estimate; overruns came from the sitting sheet's three errors plus two genuine Make behaviors (no row number in Search Rows output; parallel Router routes without fallback) that only a live run could surface. All are now recorded above and queued as sheet corrections.
- Addendum (22:50): the recovery run's Gmail leg also verified — hello@ received "New lead: Failure Test (TestCo)" from opsperdollarlab@gmail.com with the correct field values (body fields collapsed onto one line under Raw HTML, same cosmetic trait noted in W1). All three endpoints of the queued lead confirmed delivered after reactivation: sheet run (4 ops Success) / email / Slack.

## W3 48h Tail — CLOSED 2026-11-25 23:23 (tang's screenshots)
- Org credits: **898 / 1,000 used, 102 left**; reset 2026-12-19 22:05. Reconciles EXACTLY with the running tally: W1 393 + W2 ~504 + W3 1 = 898.
- **W3 consumed 1 credit TOTAL.** Scenario Usage (last 7 days) = 1 credit / 4.18 KB. The only scheduled execution on record is the first check: 2026-11-23 22:57:34, Success, 1 operation, 1 credit, 0 hits.
- **Finding: although the scenario showed "Active" (toggle ON) the whole 48h, Make executed it only once** — no 15-minute polls followed (would have been ~192 credits). Cause undetermined from the screenshots; the HISTORY tab detail was not captured. Article-grade observation: an "Active" toggle is not proof a Make scenario is actually running — verify by execution history / credit usage.
- Muse-side close-out attempt failed earlier the same night: Make's login Cloudflare Turnstile rejected the automated browser in two environments (7 attempts) — Make is now blocked to Muse on all three paths (API token 401, MCP Cloudflare, web login Turnstile). Tang executed the tail on his own PC after first landing in a NEW empty Make account (sign-up with opsperdollarlab@gmail.com went through despite a validation error banner) and then signing back into the original hello@ account.
- W3 OFF state: dashboard "Active scenarios 1/2" with LAB W1 listed (webhook listening) — consistent with W3 having been toggled off by tang before the screenshot; verbal confirmation requested.
- W3 OFF: confirmed by tang 2026-11-25 23:24. **Make lab is now fully closed** (W1 build+run, W2 build+runs, deliberate-failure test, W3 48h tail — all four items complete). Remaining Make-side data work for Article #1 is complete; next phase = Zapier lab (Muse-run, before the Pro trial expires 2026-12-04), then article + calculator + site, presented to tang for review before publishing.

## Zapier side — START ATTEMPT 2026-11-27 10:00–10:18 JST (Muse browser) — BLOCKED at sign-in code step
- zapier.com reachable, NO Cloudflare block (unlike Make). Login page accepted hello@opsperdollar.com and the shared lab password from Secure Vault — no wrong-password error; flow advanced to the 2FA code step. reCAPTCHA "I'm not a robot" appeared and was solved (green check).
- STOP POINT: page https://zapier.com/app/login, heading "Confirm it's you": "To keep your account safe, enter the code we emailed to h•••@opsperdollar.com to finish signing in on this device." Sign-in code field empty, Continue disabled.
- Why Muse cannot proceed: the code goes to hello@opsperdollar.com, a HOSTINGER mailbox. The login service reads codes only from connected Gmail — Gmail is not connected, and hello@ is not Gmail. No code was guessed, reused, resent, or retried, per the stop rule.
- NOT yet verified (dashboard never reached): account ID 29327851 display, Professional trial status/expiry 2026-12-04, tasks 0/1,000, payment method on file. No spend occurred; no upgrade/pay/card prompt appeared.
- Consequence: W3 (48h RSS polling) NOT started on 2026-11-27; W1/W2/failure test NOT run. Trial deadline unchanged: 2026-12-04.
- Fallback prepared same day: ~/workspace/us-saas-pilot/zapier-lab-sitting-sheet.md (Make sitting-sheet pattern: tang signs in on his own PC — he can read the hello@ code from Hostinger webmail — W3 first, then W1/W2/failure test; W3 must start by 2026-12-01 evening at the latest to finish its 48h tail before the trial expires).
- Results CSV created 2026-11-27: ~/workspace/us-saas-pilot/lab/article-01/results/article-01-results.csv — Make rows transcribed from this file; Zapier rows pending/blocked.

## CORRECTION 2026-11-27 (tang prompted re-check with a troubleshooting guide)
- The earlier line "Make is blocked to Muse on all three paths (API token 401...)" was WRONG about the API path. Re-verified live 2026-11-27 14:20 JST: the helper (~/workspace/custom-connectors/custom.make/bin/make_api.py) uses the correct endpoint https://us2.make.com/api/v2, the correct `Authorization: Token <key>` scheme, and the correct zone (us2, matches the account and the W1 hook.us2 webhook). The response is a JSON API error, NOT a Cloudflare page: HTTP 401 {"detail":"Invalid token header.","code":"SC401"}. Root cause: the API token stored in the connector is itself invalid (wrong string stored, or not the token from Profile → API access, or since revoked/regenerated). Web-login Turnstile and MCP Cloudflare blocks stand as recorded; the REST API path is OPEN pending a valid token.
- Fix in flight: credentials.request_api_access reconnect card for custom.make issued 2026-11-27; tang will paste a fresh token (Profile → API access, scenarios read/run scopes) tonight; Muse re-tests whoami immediately after.

## Zapier 实验室 — 第一阶段完成（2026-11-27 夜，浏览器执行）
- 登录：Zapier 密码通过后卡 hello@ 邮箱验证码；tang 在自己电脑读码（6358 8182）提供后登录成功。账号 hello@opsperdollar.com（id 29327851）。
- Part B 核实：Pro plan 试用，**2026-12-04 到期**；tasks **0 / 1,000**；**无支付方式**（未添加）。
- **W3 已发布 ON：2026-11-27 23:51 JST**（Zap id 387996705）。RSS→Filter(automation)→Sheets(w3-feed-hits)→Slack(#w3-feed)，各步测试成功。**轮询间隔 2 分钟**（对照 Make 侧 48h 仅执行 1 次——Zapier 的 2 分钟轮询下 48h 会跑多少次、空转扣不扣 tasks，是核心对照点）。48h 收尾点：**2026-11-29 23:51 前后**读 history 总运行/成功/tasks、表格命中行、Slack 条数，然后关 OFF。
- W1 草稿建成（Zap id 387997890，未发布）：webhook https://hooks.zapier.com/hooks/catch/29503924/4rou34t/ 。各步以 GET 样本测试成功（Sheets 写 Row 199、Gmail 已发、Slack 已发）。⚠️ 映射现引用 Querystring 字段；批量将以 POST JSON 发送，第二阶段先用 POST 样本重映射再发布。
- Hostinger 结论（查明）：保险库的账户密码有效（hPanel 登录成功）；hello@ 邮箱有独立密码且保险库只存一份 Hostinger 登录，浏览器取不到邮箱密码——今后读码靠 tang 自己电脑读信提供（已跑通一次）。

### Zapier W1 批量结果（2026-11-28 00:13–00:17 JST 发送并核实）
- 发送经过：首轮脚本被服务重启打断（仅发出 11 条，经 history 核对止于 CSV 第 11 行 William Kelly）；余下 89 条续发，其中 17 条客户端报「连接被对方关闭无响应」——**经 history 核对，这 17 条实际全部到达**（Zapier 已收下、只是 HTTP 响应被切断）。教训：以 Zap history 为准，不以客户端响应为准。
- **最终数字：100 次运行，95 成功，5 被过滤，0 错误**（与 Make W1 的 95/100 完全一致）。
- **Tasks 消耗：285 / 1,000**（95 次成功 × 3 个动作步；被过滤的运行 0 tasks——计费规则实测）。
- 表格核对：w1-leads 批次行 201–295 共 95 行连续无缺，末行 Sam Turner。
- W1 发布：2026-11-28 00:12 JST（POST 正文字段映射，v1）。

### Zapier W2 完成（2026-11-28 02:00 JST 运行，02:10 关停）
- 最终结构（单 Zap，id 388000336，v2）：Schedule(Every Hour) → Looping From Numbers(2–101) → Sheets Get Row by ID → Paths：A（amount>500）→ Gmail 审批 + Update Row「On hold - approval needed」；Fallback（UI 确认 otherwise）→ Gmail + Update Row「Sent」。
- ⭐ v1 失败发现（文章级）：用 Get Many Spreadsheet Rows 的 line items 喂 Looping，**只迭代了 1 次**——整列值被逗号拼成一封邮件、Update Row 因 Row="2,3,…,101" 报 INVALID_ARGUMENT。改用「数字循环 + Get Row by ID 逐行取数」才正常。这是 Zapier 与 Make（Search Rows 直接逐 bundle 输出）的真实差异。
- 结果：100 次迭代全成功；表格 D 列 **On hold 50 / Sent 50**，与 Make 有效跑完全一致；边界全对（TBD→Sent、负数→Sent、500→Sent、501→On hold、无 vendor 的 750→On hold）。
- Tasks：W2 共 302（v1 错误跑 2 + v2 300=100×3）；账户累计 **587 / 1,000**。
- 附带：v1 的 fallback 曾向 hello@ 发出 1 封拼接着全部 vendor 的邮件（无害实验噪声）；执行员一度在 tangbin44 账号下的同名副本表格里填过 rownum 公式——与 Zapier 连接无关、未被使用，真表无影响（同名文件跨账号是本实验室反复出现的坑，Make 侧也发生过）。

### Zapier 故意失败测试（2026-11-28 02:12–02:21 JST）
- 设置：删除 W1 使用的 Gmail 连接（opsperdollarlab@gmail.com）后，向 W1 webhook 发 1 条 Failure Test 线索。
- 失败形态（与 Make 完全不同）：**运行中途失败**——第 4 步 Gmail 报错「Authorization email missing for Gmail.」；第 3 步 Sheets 行**已写入**；⭐ 第 5 步 Slack 在 Gmail 失败后**仍然执行并发送成功**（Zapier 的错误不阻断下游步骤，运行整体标记 Errored）。失败运行消耗 2 tasks（Sheets+Slack 两个成功动作；报错步不计费）。
- Zap **未被自动停用**（仍 ON；Make 是自动停用+邮件通知主人）。Zapier 界面无专门错误通知横幅，Autoreplay 为 OFF。
- 恢复第一步（02:20）：重新连接 Gmail 成功（免密，Google 会话尚在），但新连接显示「Zaps 0」——**不会自动绑回 Zap 的步骤**；对失败运行点 Replay 后仍报同一错误（步骤仍指向已删除的旧连接），又多写 1 行 Sheets、1 条 Slack，邮件仍 0。
- 待完成的恢复第二步：在 W1 编辑器里把 Gmail 步骤改指新连接 → 再 Replay → 验证邮件发出。恢复路径结论方向：Zapier = 重连 + 编辑器改绑 + 手动重放，三步缺一不可（对比 Make：修复连接+重新激活后队列数据自动补跑）。

### Zapier 失败测试恢复 — 完成（2026-11-28 02:25 JST）
- 在 W1 编辑器把 Gmail 步骤改指新连接（02dba4ef…），测试发送成功，发布 v2；对原失败运行 Replay → **Successful**，邮件于 02:25:41 发出（主题「New lead: Failure Test (TestCo)」）。
- ⭐ 恢复路径定论：Zapier 需要三步人工操作（重连 → 编辑器改绑 → 手动 Replay），少一步都不通；Make 是「修复连接+重新激活后队列自动补跑」。这是文章里错误恢复一节的核心对照。
- 账户最终用量：**594 / 1,000 tasks**（W1 285 + W2 302 + 失败测试及恢复 7；W3 还在跑，命中时每条 +2 tasks，11-29 23:55 收尾封账）。
- **Zapier 实验室封账（除 W3 尾巴）**：W1 ✓（95/100，与 Make 一致）/ W2 ✓（50/50，与 Make 一致）/ 失败测试 ✓。下一步：文章 #1 + 成本计算器 + 站点修改，先给 tang 过目再发布（review gate 不变）。

## Zapier W3 48h 收尾（2026-11-29 23:55 计划，实际核查 2026-11-29 23:56–2026-11-30 00:05 JST，浏览器执行）
- Zapier 登录：hello@opsperdollar.com 已登录，未卡邮箱验证码。Pro trial 还剩 4 天，2026-12-04 到期。
- W3 Zap「LAB W3 - RSS Automation」(id 387996705)：2026-11-27 23:51 JST 发布 ON，RSS 轮询间隔 2 分钟（任务给定参数；编辑器视图未单独以文字显示该间隔）。
- Zap History（筛选 W3，Last 30 days）：页面显示 "No results found" — 总运行 0、成功 0、被过滤 0、错误 0，W3 消耗 tasks = 0。
- 账户 Plan tasks 总用量：594 / 1,000（与 2026-11-28 封账数完全一致，W3 期间零增长）。Task usage 明细：W2 302 + W1 292 = 594，W3 未出现在列表；11-27 与 11-29 均显示 "No tasks"，594 全部发生在 11-28。
- Slack 对照：opd-lab #w3-feed 中 W3/Zapier 消息 = 1 条，时间为 2026-11-27 23:51:04，内容 "RSS hit: Superhuman Docs (formerly Coda) vs. Notion: Which is best? [2026]" — 与 W3 发布时刻和编辑器样本/测试数据完全一致，未出现在 Zap History / Task Usage 中，判定为发布/测试时的一次发送，不计入 48h 正式运行历史。此为三处数字不一致点，如实记录：History 0 vs Slack 1。
- Sheets 对照（未完全核实）：Zap 第 3 步连接账号为 opsperdollarlab@gmail.com、表 w3-feed-hits / シート1，但该实验室 Google 账号保存密码被 Google 拒绝（"パスワードが正しくありません"），无法登录核实其行数。辅助证据：tangbin44@gmail.com 账号下同名表 w3-feed-hits（id 1P8Sfnk13s0CE4kKBIalwrvI_I46Ooi7i6UMgE-msRPY）只有表头、数据行 0 — 该表不等于 Zap 目标表，仅作旁证，与 History 0 / tasks 0 的结论方向一致。
- 命中结论：48h 正式运行命中 = 0 条（History 0 次运行）；若把发布测试的 Slack 1 条算入，则表面命中 1 条，但它不产生 History 记录也不扣 tasks。
- W3 关停：已于 2026-11-30 约 00:03 JST 在编辑器关 OFF，刷新后仍为 OFF（开关灰色、文案变为 "Turn Zap on" 未勾选、Run 按钮变灰），已确认。
- 对照点结论：Zapier 的 2 分钟轮询在 48h 内没有产生任何计费运行 — 空轮询（无新 RSS 条目）不生成 Zap run、不扣 tasks；只有新条目触发时才会计为运行并按动作步扣 tasks（W1 实测：被过滤 0 tasks、成功按动作步计）。
- 与 Make 侧 W3 对照：Make 侧 48h 名义 Active 只实际执行 1 次、共 1 credit、0 命中；Zapier 侧 48h 正式执行 0 次、0 tasks、0 命中（另有 1 条发布测试 Slack 消息）— 两边 RSS 源在观察期内都没有真正的新命中，差别在 Make 的那 1 次是激活时的首检，Zapier 连首检都不计入 History。

## W4/W5 — 2026-12-03（Zapier 侧完成；Make 侧顺延）

### 前置状态（决定 Make 侧顺延的证据）
- Make Core 购买任务 make-core-upgrade-2026-12-03（09:52–10:01 JST）未买成：make.com 登录页 Cloudflare Turnstile 在两个浏览器环境合计 9 次均 Verification failed，未登录、未下单、未扣款。组织仍为 Free、剩 102 credits（2026-11-25 封账数）。Make API 令牌仍 401（2026-12-03 本任务复测 whoami/orgs 均 HTTP 401 Invalid token header；新令牌约 tang 今晚本人在自己电脑生成）。
- 按任务规定：Make 侧不在 102 credits 里硬跑全量，顺延至 Core 升级完成后补跑（同一输入文件已备好，见下）。下文 Make 数字凡未实测者均明确标注「推算」。
- Zapier 侧基线（2026-12-03 11:03 JST 结算页核实）：Pro Trial，2026-12-04 到期；tasks 594 / 1,000（剩 406）；无支付方式。本轮零新花费、未绑卡、未升级。

### 测试输入（两家共用，已存档）
- W4：~/workspace/us-saas-pilot/lab/article-02/payloads/w4-bad-data.csv / .json — 50 条：35 条正常 + 15 条预埋缺陷（必填缺失 3：W4-36/37/38；类型错误 2：39/40；重复 3：41/42/43；超长 2：44/45；非法邮箱 3：46 无@、47 双@@、48 缺域名；非法日期 2：49=2026-13-40、50=32/01/2026）。
- W5：~/workspace/us-saas-pilot/lab/article-02/payloads/w5-multistep.csv / .json — 30 条订单（金额高段 15 条 $610–890、低段 15 条 $120–400）。

### W4 坏数据处理 — Zapier 实测（Zap LAB W4 - Bad Data, id 388462247；2026-12-03 11:02–12:13 JST 浏览器执行+核对）
- 结构：Catch Hook → Filter（ALL：email Contains @；name Exists；signup_date Contains 2026-）→ Sheets Create Row（新表 w4-valid，id 1MLIRruNTqYzOemg4Z9ocvbd3yh1oWq2uJZ840Je0ZbA）。
- 结果：History 50 runs = Successful 45 / Filtered 5 / Errored 0。客户端发送时 5 条报「连接被对方关闭」，经 History 核对全部到达（与 W1 的 17 条同款教训一致：以 History 为准）。
- ⭐ 一条坏记录不拖停整批：50 条逐条独立处理，0 错误，坏记录只影响自己。
- 被拦 5 条（全部逐条打开核实）：36（name 空→条件2）、37（email 空→条件1）、38（date 空→条件3）、46（email 无@→条件1）、50（32/01/2026 不含「2026-」→条件3）。
- ⭐ 漏网 10 条（缺陷检出率只有 5/15 = 33%）：类型错误 39/40、重复 41/42/43、超长 44/45、双@@ 47、缺域名 48、假日期 2026-13-40（49）全部通过 Filter 并写入 w4-valid 表——Zapier 内置 Filter 只能做粗粒度文本条件，查不了类型、重复、长度与真实日期合法性；要抓这些必须另加 Lookup/Formatter/Code 步（都会增加搭建与计费复杂度）。合格表 45 行中 10 行是脏数据（污染率 22%），35 条真正常记录全部通过、无误杀。
- 失败可定位性：Filtered 运行在 History 里可凭运行数据中的 ID/email 逐条定位；展开可见具体哪条 Filter 条件未过（如 W4-50 显示「32/01/2026 contains 2026-」未通过），但提示文案本身只有一句通用的 "This filter successfully stopped your run."——定位靠人工翻运行数据，没有结构化的失败清单/失败原因表（失败记录不落表，只留在 History）。
- 失败计费：Filtered 运行 0 tasks；成功运行 1 task/条（仅 Sheets 动作步计费）。W4 合计 45 tasks。失败条目本身零计费，但漏网脏数据与正常记录同价（1 task/条）——计费上「坏数据不贵，漏检才贵」。
- 表格核对：w4-valid 共 46 数据行 = 样本测试行 1（W4-01，编辑器 Test step，不计 tasks）+ 批量成功 45 行。小缺口：W4-39 的 amount 在表格视图显示截断（TRD…），未逐字核实，不影响缺陷清单结论。

### W5 多步流程计费 — Zapier 实测（Zap LAB W5 - Multi-step, id 388462609；同日执行）
- 结构（12 步，无替换）：Catch Hook → Formatter Text Titlecase → Formatter Date/Time Format → Paths（A：amount_usd > 499；Fallback）→ 每条路径：Sheets Lookup Row（w5-customers，不存在则创建）→ Sheets Create Row（w5-orders，branch=high/low）→ Slack Send Message（新建频道 #w5-orders, C0CP0CE503U）。
- 结果：History 30 runs = Successful 30 / Errored 0；分支 high 15 / low 15，与设计完全一致；w5-orders 批量 30 行齐全，w5-customers 30 位客户各 1 行无重复（Lookup 命中不重复建行，实测）；Slack 批量 30 条全达（频道列表虚拟化曾使 2 条看似缺失，经频道内搜索逐条证实）。
- ⭐ 计费：每条执行 3 tasks（Lookup 1 + 写 orders 1 + Slack 1）；Formatter×2、Paths、Filter 等内置步全部免费。配置 12 步只按 3 个应用动作步计费——「最烧量的是应用动作步，三步等价（各 1 task），内置步零计费」。W5 合计 90 tasks。
- 账户封账：729 / 1,000 tasks（594 基线 + W4 45 + W5 90 = 729，与 History 的 Task usage 明细逐项吻合：W1 292 含失败测试 7、W2 302、W4 45、W5 90）。两 Zap 已于 12:13 JST 关闭 OFF（试用到期前处理完毕）。

### 每 1,000 次执行成本外推（价格口径 = 2026-12-02 已核实官方档位，见文章 #1 草稿 pricing 注）
- W5 型流程（多步）每月 1,000 次执行：
  - Zapier（实测 3 tasks/次 → 3,000 tasks/月）：Professional 2,000 档不够，须上 10,000 tasks 档 = $89/月（年付）／约 $133.50/月（月付推算）。
  - Make（⚠️ 推算、非实测）：按 W1 实测的 Make 计费规则（每个实际执行的模块 1 credit、被 Filter 停住只算已执行模块）估同构场景 ≈ 6 credits/次 → 6,000 credits/月，装进 Core 10,000 credits = $10.59/月（月付）／$9（年付）。待 Core 升级后实测复核。
- W4 型流程（单动作写表）每月 1,000 条记录：
  - Zapier（实测）：通过率 90% → 约 900 tasks/月，装进 Professional 2,000 档 = $49/月（年付）；被过滤的 100 条零计费。
  - Make（⚠️ 推算）：同构场景通过条 2 credits、被拦条 1 credit → 约 1,900 credits/1,000 条，装进 Core $10.59/月。待实测复核。
- 结论方向（文章 #2 素材）：步数本身不决定账单，决定账单的是「应用动作步数 × 档位单价」；同一条 W5 流 Zapier 月成本约为 Make 推算值的 8 倍以上（$89 vs $10.59，年付/月付口径差异已注明），且 Zapier 的内置步免费使「流程画得多复杂」与账单脱钩、Make 则每个执行模块都计费——两种计费哲学在 W4/W5 都得到实测/推算对照（Make 侧待补实测后才可定稿）。

### 状态
- Zapier 侧 W4 ✓ / W5 ✓（试用 2026-12-04 到期前完成并关停）。
- Make 侧 W4/W5 顺延：等 tang 今晚完成 Core 升级（本人设备过 Turnstile）后，用同一 payloads 补跑，结果追加本章节并把上面两处「推算」换成实测。
- 文章 #2 素材：Zapier 半边已就绪；Make 半边待补跑。全文等 tang 点头再写。

## W4/W5 Make 半场补跑 + Core 首月冲刺（2026-12-04，for-muse org，API 执行）

### 前置状态（已核实）
- for-muse org（id 9809509，zone us2.make.com）：**Core 已生效**——API 回读 license：serviceName/productName = Core，operations 10,000/月，transfer 5 GB，billingPeriod month，isPaidSelfServePlan true，lastReset 2026-12-03，**nextReset 2027-01-03**。冲刺前 org 用量 = 0（全新 org；本任务探针场景先消耗 2 ops）。
- 执行路径：Make REST API v2 + helper（whoami/orgs/teams/scenarios/get-scenario/create-scenario/raw 全部实测可用，含 PATCH scheduling、start/stop、logs 分页读数）。场景全部建在 for-muse 的 team 3564912，未在老 org 9686379 新建任何场景。
- 口径说明（重要）：Make 侧没有现成的 Google Sheets/Slack 连接（连接需 OAuth，API 建不了），故动作步用 Make 内置 Tools（Set Variable）等价替代 Sheets 写入/Lookup/通知步——模块数与计费口径与 Zapier 侧同构（Zapier 侧 W4 = 1 个应用动作步、W5 = 3 个应用动作步），差异在文中注明。Make 的计费单位是「每个实际执行的模块 1 credit」，与替代模块种类无关（W1 实测规则）。

### W4 坏数据处理 — Make 实测（场景 LAB W4 - Bad Data (Make Core)，id 7299728；同一 payloads/w4-bad-data，50 条逐条 webhook）
- 结构：Custom Webhook → Filter（ALL：email Contains @；name Exists；signup_date Contains 2026-）→ Set Variable（等价写表步）。
- 结果：**50 次执行全 SUCCESS，0 错误；总 95 operations；数据传输 9,218 B；执行时长合计 6,239 ms（平均 125 ms/条）**。
- 计费分布（logs 逐条核对）：通过 45 条 × 2 ops + 被拦 5 条 × 1 op = 95。被拦 5 条与 Zapier 侧**逐条一致**（36 缺名、37 缺邮箱、38 缺日期、46 无@、50 日期不含 2026-）。
- 漏网 10 条与 Zapier 侧完全相同（类型错误 2、重复 3、超长 2、双@@、缺域名、假日期 2026-13-40）：两家的内置 Filter 都只能做粗粒度条件，检出率同为 5/15 = 33%——这是「过滤器能力上限」的跨平台实测结论，不是某一家的问题。
- 每 1,000 条外推（Make 实测）：通过 900×2 + 被拦 100×1 = **1,900 credits**，装进 Core 10,000 = $10.59/月（月付）。此前「推算」已被实测证实（1,900/1,000 条，一字不差）。

### W5 多步流程计费 — Make 实测（场景 LAB W5 - Multi-step v2 (Make Core)，id 7299847；同一 payloads/w5-multistep，30 条）
- 结构：Webhook → Set Variable ×2（等价 Formatter ×2）→ Router：高段路线（amount > 499）3 步（Lookup/写单/通知等价步）、低段路线（amount < 500）3 步。
- 结果：**30 次执行全 SUCCESS；总 180 operations = 每条恰好 6 credits；传输 9,330 B（311 B/条）；时长合计 3,841 ms（平均 128 ms/条）**。分支分布由构建验证保证（见下方算子事故），每条恰好走一条路线。
- 与 Zapier 对照：Zapier 每条 3 tasks（只按应用动作步计费，Formatter/Paths 免费）；Make 每条 6 credits（**每个执行到的模块都计费**，含等价 Formatter 的 2 步与 Webhook 触发步）。此前推算的「≈6 credits/次」实测证实。
- 每 1,000 次执行外推（双边实测）：Make 6,000 credits → Core $10.59/月（月付）/$9（年付）；Zapier 3,000 tasks → Professional 10,000 tasks 档 $89/月（年付）。同构流程月成本比 ≈ 8.4×（口径：Make 月付 vs Zapier 年付，与此前文章口径一致并注明）。

### ⭐ 本轮事故与发现（文章级，已全部复现/定位）
1. **无效过滤算子静默失效**：低段路线最初用了算子名 number:smaller——Make 不报错、场景照常 SUCCESS，但该路线**永远不执行**（W5 v1：高段 15 条 6 ops、低段 15 条只有 3 ops；W6 v1 同样 250/250 分裂）。换成正确算子 number:less 后两段均为 6 ops（对照实验：交换路线顺序不改变结果，排除路由顺序因素；number:less-or-equal 同样静默失效，正确名应为 number:greaterorequal/lessorequal 一系）。教训：Make 的 Filter 算子名写错 = 无声吞掉整条分支，只能靠 ops 分布异常发现——与 W2「Router 未设 fallback 静默双跑」同属「静默型配置错误」家族。
2. **API 蓝图校验与运行期校验是两回事**：HTTP 模块（http:ActionSendData v3）蓝图能过创建校验，但运行期 BundleValidationError（参数缺失从 7 个修到 4 个仍未清零，API 不返回缺失字段名）；RSS 原生模块名在 API 蓝图校验下不可用（多个候选名均 Module not found）。W7 因此改用内置 Feeder 轮询（见 W7 节），调度可靠性这一核心问题不受影响。
3. **客户端发送成功数不可信（跨平台复现）**：W4 客户端报 39/47、W5 25/30、W6 390–399/500，但 Make logs 显示全部到达（50/30/500 次执行齐全）——与 Zapier W1 的 17 条同款现象：以平台 History/logs 为准，不以客户端响应为准。

## W6 大批量吞吐（2026-12-04 执行）

### Make 侧（场景 LAB W6 - Bulk 500 v2 (Make Core)，id 7299850；输入 payloads/w6-bulk-500.csv/.json，500 条订单，高低段各 250）
- 与 W5 完全同构的流程（Webhook → Formatter 等价 ×2 → Router 双路线各 3 步），输入放大到 500 条逐条 webhook 发送（10 并发，客户端发送耗时 47.0 秒）。
- 结果：**500 次执行全 SUCCESS，0 错误；总 operations 3,000（每条恰好 6 credits，ops 分布 = {6: 500} 无一例外）；数据传输 159,000 B（318 B/条）；执行时长合计 65,140 ms（平均 130 ms/条）**。
- 单条平均成本：6 credits/条 + 318 B 传输/条。Core 10,000 credits 按此流程 ≈ 可跑 1,666 条/月；执行时长 130 ms/条，离 Core 单次执行 40 分钟上限有四个数量级余量——瓶颈是 credits 总量，不是速度。
- 口径差异注明：Make 侧 500 条为逐条独立执行（与 Zapier 逐条 run 同口径）；客户端并发 10 仅影响墙钟发送时间，不影响计费。

### Zapier 侧 50 条小样（Zap LAB W5 - Multi-step，id 388462609；输入 W6Z-01..50，高低段各 25）
- 试用状态纠正（2026-12-04 10:38–10:46 JST 仪表盘实测）：**Pro Trial 并未在 2026-12-04 到期——页面显示还剩 29 天、2027-01-03 结束，tasks 已重置为 0/1,000**。此前记录的「2026-12-04 到期、729/1,000」是上一试用周期的数据；以本次仪表盘为准（原因未在页面注明，不臆测）。
- 执行方式：浏览器无法 POST，改由脚本向该 Zap 的 Catch Hook 逐条 POST 50 条（全部 HTTP 200），Zap 由浏览器侧开启/关停并读 History。
- 结果（2026-12-04 10:49–10:55 JST 浏览器读 History 核实）：**50 次运行全 Successful，0 Errored、0 Filtered；每条 3 tasks，合计 150 tasks**（抽查 W6Z-49 运行详情：Path A 已跑、Fallback 未跑，载荷一致）。50 条在约 5 秒内全部触发（10:49:48–10:49:53）。账户当前周期 Plan tasks = **150 / 1,000**（本周期此前为 0）；近 30 天总计 879 tasks 与各 Zap 明细吻合（W1 292 + W2 302 + W4 45 + W5 240 = 879）。Zap 已于 10:55 JST 关 OFF 并在列表页确认。
- W6 双边对照小结：同构流程单条成本 Make 6 credits vs Zapier 3 tasks——但计费单位购买力不同：Core 10,000 credits = $10.59/月（月付），Zapier 3 tasks/条在 1,000 条/月时需 3,000 tasks 档位（Professional 10,000 tasks $89/月年付）。批量下两边均零错误、计费严格线性（Make ops 分布 {6: 500} 无一例外；Zapier 50 条恒 3 tasks）。Zapier 侧未显示传输量指标（平台不提供），此项只有 Make 有数（318 B/条）。

### org 用量对账（2026-12-04 冲刺后，API 回读）
- for-muse org 累计：operations 5,715 / 10,000，transfer 324,202 B，未用 operations 4,285，下次重置 2027-01-03。Active 场景仅 W7 一个。
- 其中正式测试（W4 95 + W5 v2 180 + W6 v2 3,000）= 3,275 ops；其余 ≈2,440 ops 为探针/对照实验/失效 v1 跑批（W5 v1 135+对照 9、W6 v1 2,250、算子对照与 W7 试错约 46）——失效跑批本身产出了「静默算子」这条文章级发现。

## W7 调度可靠性复测 — 已启动（2026-12-04 10:48 JST）
- 背景：W3 异常——场景显示 Active 却 48 小时只执行 1 次（老 org，2026-11-23 激活）。
- 本轮设置（逐项核对）：新 org for-muse、新场景 **LAB W7 - Schedule Reliability (15m poll)，id 7299862**；调度 scheduling = {type: indefinitely, interval: 900}（= 每 15 分钟），经 API PATCH/start 后回读确认 **isActive = true**；流程 = 内置 Feeder（携带 feed URL https://hnrss.org/newest?q=automation 的轮询束）→ Set Variable，共 2 ops/次。改用 Feeder 的原因见上「发现 2」：RSS/HTTP 模块无法经 API 蓝图正确配置；W7 要测的是「Active 场景是否真按 15 分钟执行」这一调度问题，与抓取模块种类无关。
- 启动证据：创建 2026-12-04T01:48:27Z（10:48 JST）；首次定时执行已 SUCCESS（2 ops，120 ms）；回读 **nextExec = 2026-12-04T02:03:28Z**（恰为 +15 分钟）。场景保持 Active 不关停。
- 观察期：72 小时（至 2026-12-07 约 10:48 JST），预期执行 ≈ 288 次、≈576 ops（org 余额 4,285 足够）。判定由 2026-12-07 专门任务读 logs：实际执行次数 vs 预期 288、间隔分布、有无静默停摆。

### W7 判定 — 调度可靠，异常未复现（2026-12-07 11:15 JST，只读核查）
- 核查方式：Make REST API v2（helper whoami = Tang Bin / hello@opsperdollar.com）回读场景 7299862 并分页拉取全部 logs（292 条记录 = 290 条 EXECUTION_END + 创建 modify/start 各 1 条）；原始 logs 存档于 goal hidden_files/w7-logs-2026-12-07.json。场景回读：isActive = true、scheduling interval = 900 秒、nextExec = 2026-12-07T02:18:28Z（判定时刻的下一个 15 分钟点），核查全程未改任何设置。
- ⭐ 72 小时窗口实数（2026-12-04T01:48:27Z → 2026-12-07T01:48:27Z）：**实际执行恰好 288 次，与理论值 288 完全一致；288 次全部 SUCCESS、0 错误；每次恒定 2 operations，总计 576 operations / 576 credits**（centicredits 合计与 ops 逐条吻合）；数据传输合计约 53.9 KB（每次 187 B）。
- 间隔分布：相邻执行间隔最小 14.16 分钟、最大 15.83 分钟、平均 15.00 分钟；无一次间隔偏离 15 分钟超过 1 分钟——无静默停摆、无漏跑、无补跑堆积。
- 命中情况：本场景为 Feeder → Set Variable 的调度探针，每次执行 ops 恒为 2、不随 feed 内容变化，logs 不区分「命中新条目 / 空轮询」——W7 测的是调度本身，命中数不适用（与启动节的口径一致）。
- 窗口外延续：判定读数时（至 2026-12-07T02:03:29Z）已累计 290 次执行（含窗口后 2 次），节奏仍在继续。
- ⭐ 判定结论：**调度可靠。** 在 for-muse org + Core 计划 + 正确调度设置下，Make 按 15 分钟节奏真实运行满 72 小时，W3 的「Active 却 48 小时只跑 1 次」异常**未复现**。与 W3 的差异变量（新 org、Core 计划、经 API 回读确认的 scheduling 设置）哪一项是原异常的成因，本轮无法隔离判定——此点明确标注为未定论，不臆测；文章口径只能写「复测未复现」，不能写「已找到 W3 原因」。
- 场景处置：本任务只读，W7 场景判定后仍保持 Active 继续运行（是否关停留待后续任务/冲刺安排决定）。

## Core 首月冲刺矩阵（W6–W10）
窗口：Core 首月 2026-12-03 → 2027-01-02（org nextReset 2027-01-03）。总预算 10,000 credits，本冲刺日已用 5,715（含失效跑批），余 4,285 供 W7 观察期（≈576）与 W8–W10（预估合计 ≤2,500）使用，留有余量。

| 项 | 测什么 | 输入规模 | 看哪些指标 | 排期 | 喂给哪篇/哪一档 |
|---|---|---|---|---|---|
| W6 大批量吞吐 | 同构多步流程在批量下的计费线性度、稳定性、单条成本 | Make 500 条 / Zapier 50 条小样 | 总 ops/tasks、传输量、执行时长、单条平均成本、错误数、ops 分布是否恒定 | 2026-12-04（已执行） | 文章 #2「批量成本」节；计算器「多步流程」档的实测单价（Make 6 credits/条、Zapier 3 tasks/条） |
| W7 调度可靠性复测 | Active 场景是否真按 15 分钟调度执行（复测 W3 的 48h 只跑 1 次异常） | 1 个轮询场景 × 72 小时 | 实际执行次数 vs 预期 ≈288、间隔分布、静默停摆有无、空轮询计费（2 ops/次） | 2026-12-04 启动 → 2026-12-07 判定 | 文章 #2「调度可信度」节；计算器不涉及（定性结论） |
| W8 失败恢复二轮（中途失败 + DLQ） | 流程中段模块失败时的数据去向：Make 的 Incomplete Executions/DLQ 捕获与重放 vs Zapier 的 Errored + Autoreplay | 双边各 20 条，其中 5 条预埋中段必失败数据 | 失败是否落 DLQ/可重放、重放后是否补齐、失败计费、上游数据是否丢失 | 2026-12-08 | 文章 #2「错误恢复」节（承接 W1/W2 失败测试）；计算器「可靠性」注释 |
| W9 数据传输量 | 大 payload 下的传输计费与上限余量（Core transfer 5 GB/月） | 100 条 × 约 10 KB 文本 + 单条约 100 KB payload，双边同量 | 每条传输字节、ops 是否随 payload 变化、接近上限的行为 | 2026-12-11 | 计算器「数据传输」维度；文章 #3 素材 |
| W10 长链与分支深度 | 模块数/嵌套分支增加时 ops 的线性度与单次执行时长上限（Core 40 分钟）余量 | 20+ 模块长链 + 双层 Router，50 条 | ops/条随链长变化、单次时长、超时/截断行为 | 2026-12-15 | 文章 #3「复杂流程成本」节；计算器「复杂流程」档 |
| 收尾 | 全月对账与结论定稿（实测替换全部推算） | — | org 最终用量、每档单价复核 | 2026-12-16 → 12-20 之间完成 | 文章 #2/#3 定稿素材；计算器全档实测化 |

- 费用纪律执行情况：只用了已购 Core 的 10,000 credits；Zapier 侧未升级、未绑卡、零新花费。
