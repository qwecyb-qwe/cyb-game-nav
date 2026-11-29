# CLANG! 哐当 · 拆机联机试炼场 V2

单文件网页 FPS（约 720 KB，无任何外部请求、内置 three.js r150）。印刷废土风沿用 clangclang.top 的纸张 / 网点 / 硬阴影语言，玩法是"波次生存 + 卡牌改装 + 军械换装"。

---

## 1. 文件清单

| 文件 | 说明 |
|---|---|
| `CLANG-v2.html` | 游戏本体，单文件。双击即玩，丢到任何静态托管即可（Cloudflare Pages / GitHub Pages / 对象存储）。 |
| `relay-server.js` | 联机中继，Node + `ws`，房间内广播。不含权威结算。 |
| `build/src/*` | 源码分片：`content.js`（45 枪 + 73 卡 + 程序化枪模）、`game-a.js`（渲染/场景/玩家/输入）、`game-b.js`（战斗/敌人/卡牌/HUD/菜单/联机）、`style.css`、`index.html` |
| `build/build.py` | 一键打包：`python3 build/build.py` → 生成 `CLANG-v2.html` |

改内容只要改 `build/src`，再跑一次 `build.py` 即可，不需要联网。

---

## 2. 怎么玩

**电脑**：WASD 移动 · 鼠标转向 · 左键射击 · 右键瞄准 · Shift 疾跑 · 空格跳 · R 换弹 · 1–4 换枪 · 滚轮换枪 · Esc 暂停
**手机**：左摇杆移动 · 右摇杆/右半屏拖视角 · 开火 / 瞄准 / 换弹 / 跳 / 疾跑 / 换枪 · 竖屏会提示横屏

流程：主菜单 → 出击（部署页）→ 清一波 → 三选一改装卡 → 下一波更强。护甲打穿后核心暴露，核心伤害 3 倍起（卡牌还能继续叠）。

---

## 3. 联机怎么用

### 一键联机（已配置官方中继）

1. 主菜单 → 出击 → 模式选 **联机 ONLINE (WS)**，房间号随便填（如 `SCRAP-01`）
2. 中继地址留空即可，游戏会自动读取同目录 `net.json` 里的 `ws` 地址
3. 点 **开始试炼**，HUD 顶部出现绿点「联机 · N 名同伴」
4. 把「邀请链接」发给同伴：点开即自动填好房间和中继，再点开始就在同一局里

链接形如：
`https://qwecyb-qwe.github.io/cyb-game-nav/clang-v2/?room=SCRAP-01&relay=wss%3A%2F%2F...`

> 当前 `net.json` 指向的是**临时中继**（云主机 + Cloudflare 隧道），云主机关机就会失效。失效时游戏会提示「连接失败 · 重试中」，最多重连 4 次后退回单机，不会卡住。

### 换成你自己的中继（三选一）

**A. 最省事：Cloudflare Worker（免费额度够用）**

```bash
npm i -g wrangler && wrangler login
wrangler deploy relay-worker.js          # 仓库里 clang-v2/relay-worker.js
# 得到 https://clang-relay.xxx.workers.dev
```

游戏里填 `wss://clang-relay.xxx.workers.dev/ws?room=SCRAP-01`，或把 `net.json` 的 `ws` 改成它。

**B. 自己一台 VPS / 家里电脑：**

```bash
npm i ws && node relay-server.js        # 默认 :8080
# 公网访问请加 TLS（nginx 反代 / caddy），再用 wss://
```

**C. 不用服务端：同一台机器多标签页**

模式选 `LOCAL`，用 BroadcastChannel，开两个标签页就能对着打，适合调试。

### 协议

```
{t:"join",room,sid}                  // 进场，服务端回 peers 名单
{t:"st",  room,sid,x,y,z,ry,g}       // 12Hz 位置/朝向/当前枪
{t:"shot",room,sid,ox,oy,oz,dx,dy,dz,g}
{t:"kill",room,sid,k}
{t:"wave",room,sid,wave}
{t:"bye", room,sid}
```

服务端只做房间内转发 + 名单。**目前是客户端各自刷怪、共享房间**：你能看到同伴的位置、枪口火线、进出房间，但敌人不是同一批（还没做主机权威）。等你把后端给我，把这层换成「服务端算波次和命中、客户端只发输入收快照」，协议字段不用动，改 `netSend / netHandle` 两处即可。

## 4. 内容规模

**60 把枪**，全部按真实弹药与真实射速建模：

- 突击步枪 / 卡宾：M4A1、HK416、AK-47、AK-74M、SCAR-L、G36C、AUG、FAMAS、AS VAL、QBZ-191、AK-12、G3A3、FAL、M16A4、L85A2、AN-94、MCX SPEAR、QBZ-95
- 冲锋枪：MP5、MP7、P90、UMP45、Vector、PP-19、MPX、Uzi、MP5SD、Honey Badger、Scorpion、MAC-10、MP9
- 霰弹：R870、Mossberg 590、SPAS-12、KSG、M1014、AA-12、Saiga-12
- 狙击 / 精确射手：AWM、M24、M82、SVD、TAC-50、SV-98、M110、SKS、MK14
- 机枪：M249、PKM、RPK-16、MG42、M60
- 手枪：Glock 17/18、M1911、Deagle、USP、P226、Rhino、Judge

**95 张卡**，17 个效果键：`dmg rate mag reload spread hp regen regenDelay speed core ads healKill scoreKill recoil crit pierce lifesteal`。稀有度权重 7:4:2.4:1.1，同卡最多叠 3 层。

新增三种机制，这轮才做进去：

- **crit 暴击**：概率触发 2 倍伤害，命中冒青色火花、额外 +10 分，上限 60%
- **pierce 穿透**：一发子弹可连续穿过 1~3 个目标，每穿一层伤害保留 72%
- **lifesteal 吸血**：造成伤害按百分比回血，上限 40%

## 5. 已验证 / 未验证

**已跑通（headless Chromium + SwiftShader，实际截图核对）**
- 启动无报错，45 枪 / 73 卡全部注册成功
- 主菜单 → 部署 → 开始，HUD 正常
- 开火扣弹、命中掉血、击杀加分、清波后弹出三选一、选卡后属性生效、进入下一波
- 军械库切枪、卡牌库、部署页、触屏布局（390×844 竖屏 + 844×390 横屏）
- 联机：起 `relay-server.js` 后两个客户端互相看见对方 sid 并生成远端模型

**未验证 / 局限**
- 软件渲染只有 5 fps，**真机 GPU 帧率没有实测**，第一次上手机建议先切中/低画质看帧率
- 敌人 AI 是最简的"追 + 定点射击 + 简易避障"，没有掩体寻路、没有动画骨骼
- 联机是中继转发，不是权威服务端：位置和命中在客户端算，作弊只靠自觉
- 没有账号、没有存档云同步、没有匹配服；`localStorage` 只存最高波次和设置

---


## 7. 场景：直接把原站的模型搬进来了

不是照着名字自己搭，而是从原站编译包（`assets/index-WwWq61wR.js`）里把运行时场景整棵导出：

- 在本地副本里把渲染器检测那行正则置空，让软件渲染能跑起来；在 `gw` 造场景的构造函数上挂 `window.__ORIGROOT`。
- 起本地服务、headless 跑完建场，遍历 root 拿到 **177 个网格 / 142,404 三角面 / 154,660 顶点**，逐网格记下世界矩阵与材质颜色。
- 顶点用 int16 量化（每网格 min/max 归一化）、索引 uint32，gzip 后 768 KB、base64 1.02 MB，内嵌进单文件 HTML（`window.__SCENE_B64`）。
- 游戏启动后用 `DecompressionStream('gzip')` 解压、还原几何、按原材质色（9 档灰阶 `#939393 #adadad #cbcbcb #5a5a5a #3e3e3e #d9d9d9 #8f8f8f #262626 #f2f2f2`）建 Lambert 材质，颜色压到 0.74 倍以适配我们的曝光。
- 原站分区坐标也是从包里取的：A `(0,0,0)` 高 34.5、B `(-34,-29)`、C `(36,32)`、D `(-37,30)`、E `(31,-3.6,-29)`，边界 ±50，出生点 `(0,.04,42)`。刷怪点据此生成并自动剔除落在碰撞盒里的点。
- 碰撞不是手写：把每个三角形转世界坐标，只取「胸口高度 1.1–2.2m 之间确实有竖直面」的三角形落进 1.5m 栅格，再合并成矩形，得到 28 个碰撞盒（`meta.cols`）。
- 程序化那套五分区保留作为兜底：导入失败（比如浏览器不支持 DecompressionStream）时自动回退，不白屏。


## 7.5 按作者原话重做的部分

作者的公开介绍（three.js forum, 2026-11-07）：*"First-person wave shooter on a 100×100 m scrapyard map · Comic-print monochrome look · 4 weapons, 30 stages + endless, 6 bosses, card upgrades · Procedural music/SFX, sandstorm and signal-zone events"*。据此改：

- **4 把枪**（不再 60 把）：Glock 17 / MP5A5 / 雷明顿 870 / G43（`ARSENAL` 白名单，军械库只展示这 4 把）。
- **30 关 + 无尽**：`LEVEL_MAX = 30`，第 31 关起 HUD 显示「无尽 N」，敌人与 Boss 继续按关数成长。
- **6 个 Boss**：屠宰机 / 督军 / 攻城锤 / 巢母 / 轰鸣者 / 未完工的机器，每 5 关一个（5/10/15/20/25/30），无尽后循环并保留各自的攻略提示文案。
- **6 种特殊关卡**：沙尘暴（雾密度 ×3、能见度低）、封锁区（只从一个方向刷怪）、精英潮（精英占比拉高）、限时清场（倒计时，超时扣 24 血）、双倍补给（刷怪 ×1.4、击杀回 5 血）、信号区（出半径 26m 光幕持续掉血）。
- **事件与 Boss 都有独立 HUD**：顶部事件条 + BOSS 名条与血条（`#evChip` / `#bossBar`）。
- **联机单独入口**：主菜单第 01 项「联机 CO-OP · ONLINE」进部署页（模式/房间号/wss 中继/邀请链接），「出击」直接单机开局。
- 卡牌仍是 95 张（作者所说 "card upgrades that change how you play"）。

## 8. 两件事必须说清楚

1. **"比肩 3A" 做不到。** 3A 是几百人 × 几年 × 几千万美元的资产管线。现在这版是把"方向对不对、手感顺不顺、完成度高不高"做扎实的高完成度原型——能玩、能联机、能上手机、能改。
2. **你贴的 `ghp_...` 令牌请立刻去 GitHub → Settings → Developer settings → Personal access tokens 撤销。** 它等于仓库写权限，已经出现在聊天记录里；以后只放服务端环境变量，永远不要进前端。`sb_publishable_...` 是客户端可公开的 publishable key，安全性取决于 Supabase 的 RLS 策略。
