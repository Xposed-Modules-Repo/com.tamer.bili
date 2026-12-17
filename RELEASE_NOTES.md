## v1.9.18

* **头像 →「我的」在 6.10.0 回到 MainActivityV2 分页内 / The avatar now opens Mine inside the MainActivityV2 pager on 6.10.0**: 隐藏「我的」后点头像原先只能落到 `GeneralActivity` 独立壳（下半页入口点不动）；根因是 6.10.0 上四级派发候选全漂。本版重锚宿主的「按路由切底栏页」动作：`qmv0(String,int,LinkedHashMap,boolean,int)`（`PageRouterAction`）经 `HomeFrameViewModel.A0(y47)` 投递，与宿主自己的头像点击逐位一致，切的是 `a350.a` 底栏选中态，底栏画不画「我的」都照切；同时撤回误判的 `cbi1` 候选（实机派发不动页，它只置顶栏 `isClicked`）。这样「我的」页在宿主 pager 里打开，下半区按钮恢复可用。
  / Tapping the avatar after the Mine-tab hide used to land in the standalone `GeneralActivity` shell whose lower-half entries did not respond, because all four dispatch candidates had drifted on 6.10.0. This release re-anchors the host's own "switch bottom-tab page by route" action: `qmv0(String,int,LinkedHashMap,boolean,int)` (`PageRouterAction`) dispatched through `HomeFrameViewModel.A0(y47)`, matching the host's own avatar click exactly — it flips the `a350.a` bottom-tab selection whether or not the bar draws Mine. The mistaken `cbi1` candidate (it only sets the top-tab `isClicked` flag and never switched pages on device) is removed. Mine now opens inside the host pager and its lower-half entries work again.
* **验证状态 / Verified status**: 荣耀 LDY-AN00 / 宿主 6.10.0 真机（rmMine=true + rmMsg=true）：点顶栏头像 → 日志 `homeux: avatar -> host route action HomeFrameViewModel.A0(qmv0 "bilibili://user_center/mine?bottom_tab_id=我的Bottom")`，仍停在 `MainActivityV2` 并显示「我的」页（底栏 首页/关注 两格）；点下半区「历史记录」进入 `UserPortraitVertexActivity`，可点。
  / On the Honor at host 6.10.0 (rmMine=true, rmMsg=true): tapping the avatar logs `homeux: avatar -> host route action HomeFrameViewModel.A0(qmv0 "bilibili://user_center/mine?bottom_tab_id=我的Bottom")`, stays in `MainActivityV2` showing the Mine page (bar has 首页/关注), and tapping 历史记录 in the lower half opens `UserPortraitVertexActivity`.

## v1.9.16

* **底栏隐藏「我的」在 6.10.0 复活 / The Mine-tab hide works again on 6.10.0**: 根因是 R8 把底栏容器 Compose 函数从 `bottomtab` 包挪成了顶层扁平名 `yy40`（签名形状没变），旧代码按类名候选 + 写死「11 参 / List 在 arg1」去认，认不到就整条渲染级隐藏静默不装。现改为按形状匹配（有 List 参 + Composer 参即挂）、钩子内按发现阶段锁定的元素类认列表，并加一次性诊断：挂上但认不出列表时会把参数实类打出来，漂移不再静默。数据层仍保留「我的」pager 页。
  / Root cause: R8 moved the bottom-tab container composable out of the `bottomtab` package to the flat top-level name `yy40` (same signature shape), and the old code matched it by class-name candidates plus a hardcoded "11 args / List at arg1", so when the name missed the whole render-level leg silently failed to install. It now matches by shape (any method carrying a List param and a Composer param), identifies the list inside the hook by the element class locked during discovery, and logs a one-shot diagnostic with the real argument classes if it ever installs but recognizes nothing — drift is no longer silent. The data layer still keeps the Mine pager page.
* **头像入口维持深链 / The avatar entry stays on the deep link**: 隐藏后点头像走 `bilibili://user_center/mine`，由 exported、真名的 `IntentHandlerActivity` 接住落到 `GeneralActivity`，页面内容完整（等级/大会员/硬币/动态关注粉丝/会员中心/离线缓存/历史/收藏/创作中心/发布/稿件管理/钱包/设置都在），只没有底栏；这与隐藏前一致，不是本版回归。6.10.0 上原生派发四级全灭，重新锚定混淆类不划算，按用户决定维持深链。
  / After the hide, tapping the avatar goes through `bilibili://user_center/mine`, caught by the exported, real-named `IntentHandlerActivity` and landed in `GeneralActivity`: content complete (level, premium, coins, dynamics/follows/fans, membership centre, offline cache, history, favourites, creation centre, upload, draft management, wallet, settings) with no bottom bar — the same as before the hide, not a regression of this release. All four native dispatch levels are dead on 6.10.0 and re-anchoring obfuscated classes is not worth it; per the user's decision the deep link stays.
* **验证状态 / Verified status**: 荣耀 LDY-AN00 / 宿主 6.10.0 真机：日志 `render filter hook ok -> yy40.a(...)` 与 `render hides mine tab (bar 3->2, data keeps 2)`；截图底栏只剩 首页/关注（消息、我的均不可见），首页高亮与 feed 正常，返回干净，无 FATAL/ANR。
  / On the Honor at host 6.10.0: the log shows `render filter hook ok -> yy40.a(...)` and `render hides mine tab (bar 3->2, data keeps 2)`; the screenshot shows the bar reduced to 首页/关注 (消息 and 我的 both invisible), home highlight and feed normal, clean back navigation, no FATAL/ANR.

## v1.9.15

* **两个竖屏开关在界面上互斥置灰 / The two portrait switches are now mutually exclusive in the UI**: 「禁止竖屏播放器」开着时，「首页竖屏视频强制竖屏播放」与「竖屏」角标两项置灰不可点（标题变浅灰、开关变灰），关掉前者即恢复。运行时本来就是它让位，界面现在把这件事说出来。
  / With 「No portrait player」 on, the force-portrait and portrait-badge switches grey out and become unclickable; turning it off restores them. The runtime already let those two lose — the UI now says so.
* **禁竖屏在 6.10.0 上为何像没生效 / Why 「No portrait player」 looks inert on 6.10.0**: 它没坏——代码自 v1.9.13 未动、分发上它优先于强制竖屏；是这台宿主的服务端一条 `bilibili://story/` 路由都没下发（全量采集日志 0 次改写、39 条探针 0 条 story），首页 6 张卡点进去 6/6 都落横屏详情页、0 次进竖屏播放器。无东西可改，空转无害。
  / Not broken — unchanged since v1.9.13 and preferred by the dispatch; this host's server simply delivers no `bilibili://story/` routes (zero rewrites in the whole captured log, zero story routes in 39 probes), and all six tapped feed cards landed in the landscape detail page. It has nothing to rewrite, so idling is harmless.
* **验证状态 / Verified status**: 荣耀 LDY-AN00 / 宿主 6.10.0 真机 A/B：「禁止竖屏播放器」开着时两项 `enabled=false`（截图确认标题浅灰、开关灰），关掉后两项 `enabled=true`；「头像进竖屏模式」按设计独立、未跟着置灰。
  / Device A/B on the Honor at host 6.10.0: with 「No portrait player」 on both read `enabled=false` (screenshot confirms the greyed title and switch), with it off both read `enabled=true`. 「Avatar opens portrait mode」 stays independent by design.

## v1.9.14

* **竖屏播放（三项，默认全关）/ Portrait playback (three switches, all off)**: 顶栏头像可改为进宿主的竖屏播放器（而不是「我的」）；首页竖屏稿件可强制走竖屏播放器、横屏稿件一律不动；被改写的卡可补回「竖屏」角标。竖屏判据取封面裁剪段真实宽高，其次播放器宽高，再次 story 标记，判不出来就不改写。
  / The avatar can open the host's story player instead of Mine; portrait feed cards can be forced into it while landscape cards are left alone; rewritten cards can get the "portrait" label back. Portrait is decided from the cover's real crop size, then the player dimensions, then story markers — no verdict means no rewrite.
* **验证状态 / Verified status**: 6.10.0 上 5 次冷启动实测：判据真正生效的是第 2 级播放器宽高——一批 11 张卡里改写 0~3 张竖屏稿、横屏一律不动；第 1 级封面裁剪段在 39 条探针行上**全部**读不到值，第 4 级 story 标记因宿主把那个图标放在 `goto_icon` 而非 `story_card_icon` 而**结构性打不响**；角标本宿主 `found=false`，如实空转；头像种子实测为「拿第一张 video 卡的 id 合成」那一级。**仍未验**：点头像是否真进竖屏页、能否上下滑，以及合成 id 是否被竖屏页接受。
  / Five cold starts on 6.10.0 measured the verdict levels: **level 2, the player dimensions, is what actually operates** — of the 11 cards in a batch, 0-3 portrait ones are rewritten while every landscape card is left alone. Level 1 (cover crop) reads nothing on all 39 probe lines, and level 4 (story markers) **cannot fire by construction** because this host carries that icon under `goto_icon` rather than `story_card_icon`. The badge reports `found=false` here and honestly no-ops, and the avatar seed is now measured rather than inferred to come from synthesising the first video card's id. **Still unverified**: whether tapping the avatar really opens the story player and swipes, i.e. whether that synthesised id is accepted.
* **致谢 / Credit**: 感谢 @1812z 提出 [PR #17](https://github.com/mengwuzhuanshou/BiliTamer/pull/17)，竖屏播放器投递、四级判据与种子桥的思路全部采纳；其「manifest 里没有 exported 通用中转」一条在 6.10.0 上被 `cmd package query-activities` 测伪，投递改为以路由解析为主路、显式组件名为兜底，细节见 PITFALLS #61。
  / Thanks to @1812z for [PR #17](https://github.com/mengwuzhuanshou/BiliTamer/pull/17); its story-player delivery, four-level verdict and seed bridge are all kept. Its claim that no exported `bilibili://` relay exists was disproved on 6.10.0 by `cmd package query-activities`, so delivery now leads with the route resolver and falls back to the explicit component — see PITFALLS #61.

## v1.9.13

* **进主页底栏不再干等两三秒 / Bottom bar settles with the first screen instead of 2-3 s in**: 底栏删 tab 与 khome 模型发现原先各排一个盲等的一次性定时器（3000ms / 首探 2500ms）——钩子本身在 `onPackageReady` 就装好了，晚的是我们自己排的表；现改为事件驱动，VM 构造返回即同步探一次，未就绪才按 500ms×60 补试。荣耀 6.10.0 实测（基线 1.9.12 八次冷启动 vs 修后 1.9.14 五次）：`filter armed` 由 +2513~2538ms 降至 **+510~517ms**，底栏真正变化由 +3092~7974ms 降至 **+540~581ms**。
  / The tab-removal and khome legs used to sit on blind one-shot timers (3000 ms / first probe at 2500 ms) although the hooks are installed in `onPackageReady`; both are now event-driven — probe synchronously when the view model constructor returns, retrying every 500 ms up to 30 s only if the list is genuinely unpublished. Measured on the Honor device at host 6.10.0 (eight baseline cold starts on 1.9.12 against five on 1.9.14): arming drops from +2513~2538 ms to **+510~517 ms**, and the bar actually changes from +3092~7974 ms to **+540~581 ms**.
* **致谢 / Credit**: 感谢 @tale12 提出 [PR #16](https://github.com/mengwuzhuanshou/BiliTamer/pull/16)，指出「晚的不是钩子，是我们自己排的定时器」，其事件化首探、fragment 就绪门、模型字段「不存在 vs 还没填」三处改动全部采纳。因 PR 基线是 v1.9.10 而 `HomeUxHooks` 已在 v1.9.11/12 为 6.9.0 重锚，未合 patch，改按本仓既有写法（`api.postDelayed` + 计数封顶 + 放弃即告警，与 ip/home/dm 三族同一把尺）重新实现。
  / Thanks to @tale12 for [PR #16](https://github.com/mengwuzhuanshou/BiliTamer/pull/16), which identified that the delay came from our own timers rather than from late hooks; its synchronous first probe, fragment-readiness gate and "field absent vs not yet filled" distinction are all kept. The patch was not merged (its base is v1.9.10 while `HomeUxHooks` was re-anchored for 6.9.0 in v1.9.11/12); it was reimplemented in this repo's existing idiom.

## v1.9.12

* **视频内弹幕误伤修复 / In-video danmaku no longer trimmed**: 6.9.0 写点的服务族自判只过了「家族」这道门，没走拦截器入口的同一把尺 `isArmedCall`——viewunite 族的 `ViewProgress`/`AIRelateAsync` 因此绕过「仅 View 武装」的方法门被改写身份，服务端按国内端把弹幕池裁空。现在写点自判与入口判定共用 `isArmedCall`；真机 A/B：旧包评论视频弹幕全灭，本版恢复，原有净化开关不回退。
  / The write-point self-scope now uses the same `isArmedCall` gate as the interceptor entry; `ViewProgress`/`AIRelateAsync` of the viewunite family are no longer identity-rewritten, so the server stops trimming the danmaku pool. Device A/B: danmaku gone with the old build, back with this one.
* **评论区 IP 属地全场景复测 / Comment IP location re-verified end-to-end**: 热门/按时间/翻页、楼中楼、动态详情、空间页、冷启动首条视频首屏评论逐项真机复测，IP 属地均正常显示，日志「scoped rewrite armed」与「grpc bin header rewritten」同毫秒配对；REST 读评论列表在 6.9.0 已不存在（列表全走 gRPC），写类接口不在定域改写范围。本环境未复现「偶尔不显示」，残余概率按 README 既有口径归服务端策略。
  / Verified on device across hot/time sort, pagination, reply threads, dynamic detail, space page and cold-start first comment; arming and rewriting pair in the same millisecond. Comment list reads are gRPC-only on 6.9.0. The reported intermittent absence was not reproducible in this environment; per README it remains a server-policy matter.
* **首页不自动刷新对齐国内版双层实现 / No auto-refresh now mirrors the domestic two-layer design**: 第一层挂宿主原生 `PegasusAutoRefreshMode`——getter 恒返回 `MODE_USER_CLOSE`、吞掉配置回写（国内 9.22.0 同一机制，国际版 6.9.0 同架构 `ma61`/`ka61`）；第二层保留 `PegasusViewModel` 桥拦截 `FLUSH_ON_BACK_PRESS`/`AUTO_BACK_*`（仅已有内容时，空状态放行以免回收后首屏空白）。真机验收：首页按返回不刷新，下拉/切 tab 照常刷新；本账号服务端未下发自动刷新阈值时第一层处于休眠，实际生效为第二层。
  / Layer 1 hooks the native mode service to `MODE_USER_CLOSE`; layer 2 keeps the view-model bridge veto for back-press/auto-back flushes with an empty-state guard. Back press no longer reloads the feed; pull-down and tab switches still refresh. When the server sends no auto-refresh thresholds the first layer stays dormant and the veto layer does the work.

## v1.9.11

* **6.9.0 全量重挂锚 / Re-anchored across 6.9.0**: feed 解析三件套、首页布局与不自动刷新、听完守卫、直播后台门、解码与 fnval 锚点全部按角色/形状重新定位（6.9.0 混淆名整体扁平化，不再认类名），真机验收 feed 刷新/加载更多批批 firing、各改写腿 ok 行齐备。
* **评论/空间页 IP 属地限定改写在 6.9.0 复活 / Scoped IP rewrite works on 6.9.0 again**: moss 二进制头提供者改成了 suspend 协程，写点落在一元 RPC 同步窗 resume 之后且跨线程，旧 ThreadLocal scope 标记过不去⇒armed 却恒不 rewritten；现在写点拿自持描述符自解析服务族自判，评论 reply v1/v2 与 View/Player 的 fired 与 rewritten 同毫秒配对验收（330→331 / 302→303 字节）。
* **REST 参数腿兜底挂基类 / REST params leg falls back to the base class**: okretro 参数基类在 6.9.0 改名且 intercept 移进基类，原子类独查找法静默空转；参数改写兜底挂基类 addCommonParam(Map)，定域改认拦截器腿记下的 URL ThreadLocal，空间页/评论 REST 的 map 改写不再悬空。

## v1.9.10

* **6.8.0 全量重挂锚 / Re-anchored across 6.8.0**: 宿主 6.8.0 上五处漂移锚点重新定位——头像进「我的」的路由/选中动作（`KK1.g`/`KK1.c`）、fnval 位（`JQ1.a`）、默认音轨构建（`MediaResource.G(int,int)`，杜比/无损字段改按类型声明序认）、听完守卫（`UQ1.m`）、直播后台播放门（`XX.e$b/$c.o1`）。
* **头像入口与历史记录修复 / Avatar entry & history fixed**: 隐藏「我的」后点头像不再落深链独立壳（壳内路由未激活导致按钮全失效、历史页空白原地跳转），改走真实 tab 选中总线，真机验证我的页按钮与历史条目起播均正常。

## v1.9.9

* **视频弹幕回来了 / In-video danmaku is back**: 上一版把详情页那一族整族换成国内身份，服务端就在
  回包里按国内端裁剪弹幕池，视频里的弹幕整片没了。现在这一族只武装 `View` 一个方法（`AIRelateAsync`
  与 `ViewProgress` 里有一个是那条裁剪的触发点），取流那族照常全武装。真机三格同跑：弹幕满屏、
  已知锁区稿件照常打开并出画面、评论区 IP 属地照旧。
  / The previous release armed the whole detail-page family with the domestic identity, so the server
  started trimming the danmaku pool for that client and in-video danmaku disappeared. Only `View` is
  armed there now (one of `AIRelateAsync` / `ViewProgress` is what triggers the trim) while the playurl
  family keeps its full scope. Verified on device in three places at once: danmaku back, the known
  region-locked video still opens and plays, comment IP locations unchanged.

## v1.9.8

* **这一页同时覆盖 1.9.4–1.9.7 / This page also covers 1.9.4–1.9.7**: 那四版只在测试机上滚过、没有单独发布，
  内容一并随本版出：国际版 6.7.1 全量重挂锚、历史记录服务进身份改写名单、详情页广告族新增一个开关，
  外加两处工程收尾（删掉已漂移的直播门控探针；构建入口先清空 class 输出目录，被删掉的匿名内部类不再进包）。
* **6.7.1 全量重新挂锚 / Re-anchored across 6.7.1**: 离线缓存的取流地址跟着换到下载器实现类的两个 enqueue
  首参（原先挂的 `onStartCommand` 与 spec 构造器在 6.7.1 上一次都不再走），直播后台播放门、首页推荐卡族与
  不自动刷新入口、fnval 位、听完守卫改按角色验收，各功能开关的开／关两腿（含总闸基线）真机各跑一遍；
  底栏隐藏「我的」在 6.7.1 的渲染层锚点也修了漂移。
* **历史记录不再整条标「稿件失效」/ The history service joined the rewrite scope**: `svc=History` 之前没进
  定域改写名单，真机开／关两腿各跑一遍，关掉后失效标记立刻回来。
* **详情页广告族归到一个开关 / The detail-page ad family is now one switch**: 播放器下方商品卡改挂在
  `CM.hasCmUnderPlayer()` 的返回值上（原先挂的两处回包回调在 6.7.1 上根本收不到稿件详情），同一条开关
  也管简介区楼层广告与「视频提及」里的游戏推广卡（只摘 `MENTION_TYPE_GAME`，UP 自己的课程／充电链接不动）。
* **配置投递修三处 / Three config-delivery fixes**: 宿主回前台就重读文件通道（不必再等冷启动）、应用成功后
  回一条投递回执让界面把「已保存」和「宿主真的用上了」分开说、conf 路径改按当前用户区与宿主包名拼——
  应用分身／安全文件夹／工作资料里「改了不生效、给了 root 也没用」正是这第三处造成的。
* **root/shell 兜底换了落点并加了两道锁 / The root/shell fallback moved and got two locks**: KSU 域在宿主
  files 能删不能建，原来那份兜底等于没有，现在先落 `/data/local/tmp`（写完切回前台即生效，非 root 也能
  `adb push`）；正因为那里世界可写，读侧要求 `conf_key` 防伪键、且只在没有可信副本压得住它时才采纳，
  兜底成败也一并挂进设置页状态行并写 logcat。

## v1.9.3

* **官方下发的地址不再被扔掉 / The URLs Bilibili handed out are no longer discarded**: 国内档原先按
  「国内节点表」筛选 playurl 下发的地址，真机一次播放下发的 cosov（41 条流）与 akamai（12 条流）
  两条全被丢弃，候选于是 100% 变成「拿海外签名问大陆节点」，其中三个大陆镜像在本机连 DNS 记录都没有；
  现在任何模式都保留下发原址，并让它们排在换节点派生的地址之前。/ Mainland mode no longer drops the
  delivered URLs; they stay at the head of every candidate list.
* **本机连不上的节点跨进程记账，只降级不删候选 / Nodes this machine cannot reach are remembered — demoted, never deleted**:
  基线里 19 条 `out=0 disk=0 net=0` 全来自「DNS 查不到名字 / 连接被拒」这类链路侧失败，旧写法只在进程内退避，
  每次起播重新撞一遍同样的死节点（首字节 max 2962 ms）；现在同一网络里攒够两次就把它挪到队尾，账本落在宿主
  files 目录、以本机网络身份为键（被动读一次网卡，不监听、不轮询），十分钟 TTL 自愈，
  节点交付过字节立刻销账；播放器中途挂断的那几次连不上也照样记账，不再白撞。/ Two link-side failures move a
  node to the tail, keyed by the machine's own network identity so a network change invalidates the ledger on its
  own; candidates are only re-ordered, never removed.
* **两个进程记的账现在真的会相加 / The two processes now add up to the same count**: 落盘前那趟读盘合并按「谁的
  时刻新听谁的整笔」覆盖，另一个进程较小的计数会把刚写下的降级进度顶回去，两次失败因此永远凑不齐门槛；现在
  「叫不应」和「空转」各按自己最新的一笔合并。/ Each counter merges by its own timestamp, so a later process
  continues the other's count instead of overwriting it.
* **拨通了不吭声也算节点的问题 / A node that takes the call but never answers is charged too**: 首字节超时原先
  只在进程内退避，每次起播照样重新撞一遍那个不吭声的地址；现在同一网络里三次这样的空转同样把它挪到队尾。
  4xx 与 416 不进这本账——缺一个文件不该让整台机器在所有视频里被降级。/ Three zero-byte idle tries demote a node
  as well, while HTTP errors stay out of the ledger.
* **重连不再把退避记忆清零 / A reconnect no longer wipes the backoff memory**: 解析器原先按「路径＋签名」缓存，
  而播放器每重连一次就把整套 query 重签，于是几乎每次重连都新建一个解析器，刚学到的退避与封禁跟着旧的一起被
  淘汰；现在按文件路径复用同一个解析器，只把拨号用的签名换成刚下发的。/ Resolvers are cached by file path now,
  so backoff survives reconnects while the signature used for dialling is refreshed.
* **412/429 之后三十秒内每条流只走一条连接 / A 412 or 429 drops every stream to one connection for 30 s**:
  限速信号说的是这台机器的总请求速率，不是某条地址的错，按节点退避只换掉被拒的那一条、其余七路照样撞，
  一次被拒容易放大成整批重连（界面上的 0 KB）；现在降速窗内窗口收成一块、探路与对冲都暂停，只降并发、不关加速。
  / The limit is charged globally for 30 s: the window collapses to one piece and probing/hedging pause, while
  acceleration itself stays on.
* **一批稿件在国际版又能看了 / A batch of videos is watchable again**: 「视频不见了哦」不是 IP 区域封锁
  （同一手机同一网络的其它客户端能播、PC 网页也能看），而是服务端按 `mobi_app` 裁剪这批稿件的下发；现在取稿件
  与取播放信息这两处（`bilibili.app.viewunite.v1` / `bilibili.app.playerunite.v1`）沿用 IP 属地那一份身份声明，
  定域到这两个服务，不开全局档。/ The detail and play-info RPCs now carry the same domestic identity the
  IP-label feature already uses, scoped to those two services rather than switching on global mode.

## v1.9.2

* **起播卡 0 KB/s 的两条根因都收掉了 / Both causes of the 0 KB/s startup stall are fixed**: 一是代理
  同时在流的上限只有 12，而真机播放器的并行 range 连接会冲到 13，一被打满就 503 拒客，播放器并不
  优雅回落而是整批拆连重连、重连又叠在没排干的旧连接上再次越过上限，形成「0 KB、偶尔跳 2 KB、隔几秒
  才自愈」的正反馈——上限提到 64，真正的上游并发本就由下载器的并发闸把关，这里只兜底防泄漏；二是节点
  空响应的封禁在进程内永不过期，宿主主进程连跑两天会把可用节点越缩越少直到代理被饿死（只有强停重启才
  恢复），现在给每次 strike 记时间戳、按 120 秒时效惰性淘汰，长命进程能自愈。/ The stream cap of 12
  tripped the player's own reconnect loop (raised to 64), and empty-reply node bans never expired
  in-process (now a 120 s strike TTL).
* **干净卡片偶尔仍吃掉上传者名字 / Clean cards no longer drop the uploader name**: 带角标那代小卡的
  底部名字行读的是 `desc` 而不是 `args.up_name`，服务端把名字放进 up_name、把这一行让给角标时 desc
  是空的，只清角标文字会让这行既无角标也无名字；现在清完角标把 up_name 回填进 desc，名字落回它本来
  的槽位。/ The badged card's name row reads `desc`, not `args.up_name`; after clearing the badge we
  now backfill `desc` from `up_name` so the name returns.

## v1.9.1

* **干净卡片不再把上传者名字一起清掉 / Clean cards keep the uploader name**: 「推荐理由」那族数据原先
  整对象置 null，而宿主把这个对象同时当作「名字行要不要渲染」的信号，于是标签和名字一起消失；现在
  保留对象、只清里面的文字与配色，实机开启轮 6/6 张卡名字都在、屏上「××万点赞」这类标签一条不剩。
  / The reason-tag object doubled as the host's signal to draw the name row, so nulling it removed the
  name too; now only its text and colors are cleared.
* **投递失败看得见 / A failed config delivery is now visible**: 设置页原先在拉起宿主**之前**就显示
  「已保存，正在拉起」，拉起被 ROM 拦下时用户读到的是「开关不生效」；现在这一步的失败原因直接印在
  状态行和 Toast 上，并给出一条不依赖模块拉起的手动重挂路径（彻底退出 B 站再打开一次）。同一轮
  顺手删掉了首页那组早已用完的反编译探针，它每次启动打几十行、恰好把那行供人自查的 `confSrc=`
  冲出日志。/ Save no longer claims a delivery it did not complete; the reason and a manual fallback
  are shown, and the spent home-screen RE probe that drowned the self-check line is gone.
* **配置代次单调化 / Config generation is now monotonic**: 保存代次从「取当前时刻」改为
  「取当前时刻与已有最大代次 + 1 的较大者」，系统时钟回拨（换机、恢复备份、手动改时间）不会再让此后
  每一次保存都被宿主判成陈旧配置而永久丢弃。/ Generation is `max(now, last+1)`, so a clock set
  backwards can no longer make every later save look stale to the host.

## v1.9.0

* **起播不再先跑一趟探路 / Startup no longer waits for a probe round trip**: v1.8.0 把「问 1 个字节」的探路
  串在起播请求之前，首字节成了两段往返相加，候选全黑时还要把探路预算等满；现在第一条候选立刻开流、
  探路只在旁边问「还有谁活着、文件多大」（桌面回归 631→306 ms、929→5 ms）。剩下的快慢就看节点给字节有多快。
  / The first candidate now streams immediately while probing runs alongside it, so startup pays one
  round trip instead of two.
* **新增两个开关 / Two new switches**: 「关闭大卡片」（`feed_no_large_card`，按卡片类型名移除
  占满整屏宽度的轮播卡/大封面卡/内联播放卡，双列小卡一张不动；实测它与「只展示 UGC」重叠，
  但那条会连直播卡和广告卡一起删，这条只管大卡）与「干掉云视听小电视」
  （`player_no_activity_meta`，清空弹幕回包里的 `activity_meta` 活动浮层素材，移植自 MBGA）；
  均出厂默认关。/ A big-card remover keyed on card type, and a switch clearing the dm reply's
  `activity_meta` activity-overlay payload; both off by default.
* **「干掉云视听小电视」只证到清空、未证到界面消失 / clearing proven, disappearance not**:
  挂点、命中、清空三步有实机日志，而浮层从屏上消失要在活动期拿同一稿件肉眼 A/B，本版不声称已证。
  / The hook fires and clears a real payload; the visual removal still needs an on-device A/B.

## v1.8.0

> **需要先卸载旧版 / Uninstall the old version first**: 本版换了签名密钥，从 1.7.x 及更早版本原地升级
> 会被系统拒绝（`INSTALL_FAILED_UPDATE_INCOMPATIBLE`）；请先卸载再安装，卸载会清掉模块自己保存的开关
> 设置，装好后重新勾一遍。 / This build is signed with a new key, so updating in place is rejected —
> uninstall first, then install.

* **首页推荐流清洗三项（移植自 MBGA）/ Three home-feed cleanup switches**: 只展示 UGC（官方合集、活动、
  直播等 `cardGoto≠av` 的整卡移除）、干净的视频卡片（去推荐理由与竖屏角标，UP 主入口沿用宿主自己的名字行）、
  禁止竖屏播放器（卡片自带的竖屏路由改写为横屏播放页路由）；三项都会改变首页内容，出厂默认关，
  设置里各自独立可逆。 / UGC-only feed, clean video cards (no reason row, no portrait badge) and a
  no-portrait-player switch — all three off by default.
* **起播不再卡在 0 KB / Startup no longer stalls at 0 KB**: 首字节不再等「一整块 256 KiB 先下完再吐」，
  改成先用 1 个字节问出哪个节点还活着、然后在一条连接上边收边吐（每口 ≤64 KiB）；同时并发的多条播放流
  不再互相抢光并发许可。 / The first byte no longer waits for a fully buffered piece, and concurrent
  playbacks no longer starve each other on the shared concurrency permits.
* **拖回看过的区间不再重新加载 / Seeking back no longer re-downloads**: 块清单原先只在连接关闭时落盘，
  而长视频的播放轨是一条十几分钟不关闭的连接——中途进程被杀就「字节在盘上、清单却不存在」，整条视频重下；
  现在每 8 MiB 落一次，实机重开同一条视频的读数是 `disk=1207864 net=0`。 / The block index is now
  flushed every 8 MiB instead of only at connection close, so already-cached ranges are served from disk.


## v1.7.14

* **首页直播板块解锁 / Home live channel unlocked**: 国际版服务端按身份把顶栏「直播」那一格裁掉了，
  模块在「标题」与「页面」共用的那个收口处把它补回去，追加在末尾所以既有页的下标一个都不动，
  点「直播」进的就是直播流 / The server drops the live tab from the home top bar for the intl
  identity; the module re-adds it at the single funnel that feeds both the titles and the pager
  pages, appended last so existing page indices stay untouched.
* **点头像进「我的」修好 / Avatar now opens the Mine page**: 6.6.0 起底栏点击不走旧动作总线，
  模块改为直接投宿主自己那发「按深链切底栏页」的动作（匹配键从宿主下发的那格数据里现读，
  6.3.0–6.6.0 四版候选都在 apk 里逐个对读过），此前头像点开落到「动态」的那次几何错位一并修掉 /
  On 6.6.0 the bottom-bar click no longer goes through the old action bus, so the module now
  dispatches the host's own route-to-tab action; the earlier mis-tap that landed on the dynamic
  feed is fixed too.
* **评论区/主页 IP 属地 6.6.0 复核 + 自检日志改用真键名 / IP location re-verified on 6.6.0**:
  功能开/关各跑一轮实机对照（关闭时两个不同视频的属地标签都消失，开启时评论区与空间页正常显示属地），
  启动自检行现在打印 conf 的真实键名（`ip_location_enabled=` 而不是 `ip=`）/ On-device A/B on 6.6.0
  confirms the rewrite chain still delivers `location`, and the startup self-check line now prints
  the real conf key names so the log can't be copied into a conf file as a wrong key.


## v1.7.13

> 本版含未单独发布的 v1.7.12；1.7.11 及以下直接覆盖安装。
> Supersedes the never-published v1.7.12 — install directly over 1.7.11 or below.

* **适配国际版 6.6.0（9130300）/ Adapted to host 6.6.0**: 混淆锚点整族换名，每个落点都按「形状+角色」
  在 dex 里重定位、装机一行日志验收：fnval `kJ1.a`→`aK1.a`、听模式完成监听 `CE1.f`→`lK1.j`、
  feed 解析入口 `request.g`→`request.h`、直播后台门 `HX.c$b.q1()`→`JX.b$b.m1()`、
  gRPC 身份描述符族 `kr1.*`→`xr1.*`。旧名多数已被 R8 复用成无关类，故候选一律过形状校验；
  同时删掉 6.5.0 起就已断死的三条身份兜底链（`ip1.h` 标记、`mq0.a/oq0.a`、`kr1.a/up1.a`）。
  / Anchors renamed as a whole family on 6.6.0; each re-located by shape+role and confirmed on
  device, dead legacy fallbacks removed.
* **多 CDN 加速的两处修复 / Accelerator: hole-in-stream and frozen-picture fixes**: 节点把**中段**
  子块截短时，旧代码仍跳到「计划」的下一个起点，响应体留下空洞（真机：播到中段花屏，拖一下进度条才好）；
  起播后某子块彻底失败时直接向上抛异常，而代理开口后抛异常等于把流砍尾（画面定格、进度条照走）。
  两处现在都「交付到事实边界，再从断点单连接续传到末尾」；候选全被退避挡光时兜底通道退回地址全集。
  桌面回归先复现两处错再修好，967 项断言全过。
  / A truncated middle piece used to leave a gap (mid-video artifacts) and a failed piece cut the
  stream off; both now resume from the real boundary on one connection.
* **首页不自动刷新拦对类型 / Home no-auto-refresh now vetoes the right flush**: 6.6.0 真正会发的自动
  刷新是 `FLUSH_ON_BACK_PRESS`（停在首页 tab 按返回键 → 整屏换推荐流），旧名单只拦 `AUTO_BACK_*`
  等于没拦。真机同一动作两侧各跑一次：关 → 首页 5 条标题全换（0 重合）；开 → `auto refresh blocked`
  且 5/5 与基线一致；手动下拉不受影响。名单维持显式四条（宿主的 `isUserRequest()` 会把双击 tab、
  底部刷新按钮误判成非用户请求）。机制与取证订正见 PITFALLS #35。
  / On 6.6.0 the flush that actually fires is `FLUSH_ON_BACK_PRESS`; verified on device by an A/B
  on the same gesture (off: feed fully replaced — on: blocked, titles identical).

