# KUNYUK × Seedance 2.5 · 28s 居酒屋动作喜剧 — 成品提示词包

> 用途：直接粘贴到支持 **Seedance 2.5（seedance_2.5）** 的生成端（Dreamina / 即梦 / 火山方舟 Seedance 入口等）出片。
> 本会话的视频生成入口需 Dola Plus 订阅，当前账号无法直接出片，因此交付可复用的英文提示词成品 + 分镜表。

---

## 0. 生成参数（所有版本通用）

| 参数 | 值 |
|---|---|
| model_version | `seedance_2.5`（强制，不要切 2.0_fast） |
| ratio | `16:9`（横屏） |
| duration | `28`（模型原生支持 5–30s；若工具层仍只放 15s，则拆 15s + 续写 13s 两段） |
| 参考图 | `Character Sheet Kunyuk Baper Black TShirt.jpg` 作为 image_to_video 首图参考 |
| 风格关键词 | dark warm tungsten light / 35mm film grain / handheld / live-action comedy |

**两个原始分镜问题已在本包统一处理：**
1. 主角统一命名为 **KUNYUK**（原文中混用的 "ACEL" 全部替换）。
2. 角色外观提供两版锁定块：**A. 参考图猴子版（推荐，原文写明“100%锁定角色参考图”）**；**B. 文字女性版**。出片前二选一，不要混用。

---

## 1. 角色锁定块（二选一，英文）

### Version A — 参考图猴子版（推荐）

```
Lock the lead character exactly from the reference character sheet: an
anthropomorphic macaque monkey named KUNYUK. Realistic short-brown fur,
wrinkled realistic monkey face, curled handlebar mustache, small spiky
topknot tuft on the head, long tail, barefoot. Outfit locked from the
sheet: black short-sleeve T-shirt printed with gold "ECLICK MEDIA",
yellow shorts printed with SpongeBob SquarePants faces. Small, slightly
hunched comedic posture; realistic live-action fur and skin texture,
no cartoon rendering.
```

### Version B — 文字女性版（不使用参考图外观时）

```
Lead character KUNYUK, a petite 155cm young woman, chin-length dark-brown
short bob slightly messy and damp, bare-faced natural skin with visible
pores, wearing a cream-white pleated square-neck puff-sleeve mini dress,
a thin black scarf with small white polka dots, barefoot throughout.
Natural drunk state: relaxed slack facial muscles, flat relaxed cheeks,
loosely parted jaw, heavy half-lidded unfocused watery eyes, natural
flushed red on cheeks and nose bridge with faint sweat.
```

---

## 2. 主提示词 · 动作喜剧版（Version A 外观 + 完整分镜）

> 用法：模型参数按第 0 节填写；以下整段作为 prompt。`⚠ RISK` 标注的枪/刀/击晕段落若被平台风控拦截，整段删除对应镜头，改用第 3 节安全版。

```
Live-action Japanese yakuza-comedy cinema, 16:9 widescreen, 28 seconds.
Lock KUNYUK exactly from the reference sheet: anthropomorphic macaque
monkey, realistic brown fur, wrinkled monkey face, curled handlebar
mustache, spiky topknot tuft, long tail, barefoot, black T-shirt with
gold "ECLICK MEDIA" print, yellow SpongeBob-face print shorts.

SCENE: dim, smoky traditional Japanese tatami izakaya. Yellow-brown
plaster walls, three vertical paper menu boards upper-right, one red
paper lantern, a warm bare tungsten bulb hanging low, low wooden
tables, dark blue floor cushions, wooden-lattice white-paper shoji
doors. Dark high-contrast warm tungsten light, visible 35mm film
grain, sharp handheld camera with dynamic motion blur, slow push-ins
and quick whip pans.

PROPS (keep identical in every shot): one tall slender cylindrical
clear glass highball filled with ice cubes and amber whiskey; one
shiny silver short dagger with a 12cm triangular blade. VILLAINS: six
yakuza in dark suits — burly bald man; bearded man in gray turtleneck;
tall thin slicked-hair gunman in black; buzz-cut man in black suit,
white shirt, black tie; silver-haired boss in black three-piece suit.

0-3s: Eye-level medium close-up, handheld slow push-in, smoke drifting.
Far left edge a hand holds a black pistol aiming in [RISK]; far right
edge a hand grips the silver dagger aiming at seated KUNYUK [RISK].
She chews grilled yakitori slowly with relaxed drunk expression, drops
the skewer stick into a white ashtray; close-up of a slow swallow;
lips slightly parted, mutters "Urusai"; raises the clear cylindrical
glass to drink.

3-6s: Low-angle side full shot, low wooden table on the right, lantern
and menus behind. KUNYUK tilts her head back and drinks; the
gray-turtleneck bearded man shoves her shoulder; the bald man closes
in behind. In one continuous side angle she tumbles backward onto the
tatami, bare legs flying up, yet her right hand keeps the glass
perfectly upright with no spill; she springs back up and sets the
glass on the table; front medium-wide shot: she stands feet apart
behind the table, bald man left and bearded man right in fighting
stances.

6-8.5s: Symmetric eye-level medium shot. Bald man and bearded man
throw repeated punches; KUNYUK sways like a drunkard, tilting and
ducking two waves; third wave both fists smash together in front of
her face; both men clutch their hands howling "Aittee!" while she
stands unfazed, deadpan.

9-11s: Low-angle rear-side medium shot. The slicked-hair gunman aims
his pistol [RISK]; KUNYUK drops low, spins barefoot in a fast turn and
roundhouse-kicks the pistol flying [RISK]; it spins and hits his
forehead; he falls flat dazed.

11.5-14s: Tight handheld side close-up with speed ramp. The buzz-cut
man thrusts the silver dagger [RISK]; slow motion: shiny blade passes
millimeters from her nose as she leans back with half-closed drunk
eyes; snap back to high speed, her hand flicks up and bats the dagger
away; quick insert: the dagger drops vertically and stabs into the
wooden table beside the glass [RISK], rattling.

14.5-16.5s: Rough fast handheld tracking shot. She ducks a punch,
grabs a dark blue cushion with both hands, swings it and smashes it
into the buzz-cut man's face with heavy motion blur; he staggers
backward through the lattice-paper shoji door, wood and paper
splashing apart, tumbling into the warmly lit corridor.

17-19.5s: Eye-level medium close-up. The silver-haired boss extends a
black pistol centimeters from her face and fires a warning shot to
the left, white smoke drifting across her forehead; she doesn't
blink [RISK]; she rams her forehead hard into his face; he falls
backward dazed; she returns to a relaxed drunk look.

20-28s: High-angle top-down wide shot: barefoot KUNYUK stands among
the six dazed yakuza, dagger stuck in the table beside the glass; one
groans "Tte... bakemono ka...". She lazily picks up the half-full
cylindrical iced glass. Eye-level extreme close-up, broken shoji
blurred behind: she tilts her head back and drinks with loud
swallowing gulps and clinking ice; sets down the glass, sighs
"Haaa...", sways, turns left into a bright drunken laugh, raises the
empty glass and calls cheerfully in Japanese:
"Ojisan! Kocchi mou ippai!"

NEGATIVE: two pistols, dual-wielded guns, handled beer mugs or
tankards, any glass with a handle, pouting lips, puffed cheeks,
O-shaped mouth, samurai sword or long blade, shoes or sneakers,
denim jacket, bright flat studio lighting, plastic-looking skin,
obvious cartoon CGI rendering, flawless makeup.
```

---

## 3. 安全版提示词 · 独酌氛围（无武器 / 无酒精 / 对应你选的方向 2）

> 适用于平台风控严格、或只想保留 KUNYUK + 居酒屋氛围的情况。饮品改为热绿茶，情绪为慵懒治愈。

```
Cozy healing live-action Japanese late-night dining room, 16:9
widescreen, 28 seconds, peaceful heartwarming mood. Lock KUNYUK
exactly from the reference sheet: anthropomorphic macaque monkey,
realistic brown fur, wrinkled monkey face, curled handlebar
mustache, spiky topknot tuft, long tail, barefoot, black T-shirt
with gold "ECLICK MEDIA" print, yellow SpongeBob-face print shorts.
Erase the white sheet background and place her in the room.

SETTING: warm tatami room, yellow-brown plaster walls, three
vertical paper menu boards upper-right, one glowing red paper
lantern, soft warm tungsten bulb overhead, low wooden table, dark
blue floor cushions, white-paper lattice shoji door blurred in
background. Gentle handheld camera with slow push-ins, soft warm
35mm film grain, quiet sleepy cozy atmosphere; no other people.

0-7s: Slow push-in toward the low wooden table. KUNYUK sits relaxed
on a blue cushion, shoulders soft, eyes gently narrowed in a warm
little smile. On the table: a small plate of grilled skewers, a
tiny ceramic dish, one tall clear cylindrical glass of hot green
tea with soft steam rising.

7-14s: Eye-level medium shot. She picks up a skewer, nibbles
contentedly, sets the stick aside, wraps both hands around the
warm glass; steam curls upward.

14-21s: Medium close-up. She lifts the glass with both hands,
takes a slow small sip of hot tea, lowers it with a soft contented
sigh, blinks slowly, turns toward the glowing red lantern with a
gentle cozy smile.

21-28s: Slow camera drift around the table. She rests one cheek
on a hand, gazes around the warm room dreamily, raises the glass in
a cheerful little toast toward the lantern, chuckles softly, warm
smile under the red lantern glow, gentle fade-out.

STYLE: realistic live-action fur and skin, natural warm tungsten
color grade, quiet slice-of-life documentary feel. Avoid flat
bright studio light, plastic-looking skin, cartoon CGI rendering,
footwear, and cup handles.
```

---

## 4. 分镜表（动作喜剧版 · 时间码 / 镜头 / 动作 / 台词·音效）

| 时间码 | 镜头 | 动作 | 台词 / 音效 |
|---|---|---|---|
| 00:00–00:03 | 平视中近景，手持缓慢推进；切 3/4 大特写 | 左右前景枪与匕首对准；KUNYUK 嚼烤串、丢签入烟灰缸、举杯 | “Urusai”；咀嚼、吞咽声 |
| 00:03.2–00:05.7 | 低角度侧面全身长镜头；切正面矮桌后中广角 | 仰头饮酒；被推仰面后滚、双腿翘起、杯子竖直不洒；弹起放回杯；起身站位 | 吞咽咕咚声；衣物摩擦声 |
| 00:06–00:08.5 | 对称平视中景 | 醉拳式侧偏、低头连躲两波重拳；第三波双拳对撞；两人惨叫捧手，她面无表情 | “Aittee!”；双拳对撞闷响 |
| 00:09–00:11 | 低角度斜后中景 | 低身旋身回旋后踢，手枪旋转飞出砸中油头男额头倒地 | 踢击风声、砸头闷响 |
| 00:11.5–00:14 | 贴身手持侧面中近景，变速升格；快切桌面特写 | 慢动作刀锋擦鼻尖；高速上撩拍飞匕首；匕首垂直扎入木桌震颤 | 拍刀脆响、扎桌“咚”声 |
| 00:14.5–00:16.5 | 极速粗粝手持跟拍 | 抓深蓝坐垫抡圆砸脸，人腾空撞碎推拉门跌入走廊 | 坐垫重击、碎纸木屑声 |
| 00:17–00:19.5 | 平视中近景 | 老大枪口近前向左开枪白烟掠过；她睁眼、铁头功撞面门，老大倒地；恢复醉态 | 近距枪响、铁头闷响 |
| 00:20–00:28 | 高角度俯拍全屋；切平视大特写 | 站在六名倒地者中间，弯腰拿起半空冰杯；仰头畅饮、放杯长叹、晃头大笑举杯 | “Tte… bakemono ka…”；咕咚吞咽、冰块碰撞；“Haaa…”；“おじさん！こっちもう一杯！” |

**音频设计（后期叠加，模型不保证生成）**：三味线 + 太鼓打击乐（慢动作抽离低频、00:20 骤停）；拟音按上表逐条贴；日语台词可后期配音。

---

## 5. 使用说明与现实限制

1. **单条生成 = 一段连续镜头**：模型无法在一次生成内完成 20+ 次硬切、精确口型与配乐；主提示词按“连续叙事 + 时间码提示”组织，出片时以核心场面（饮酒—醉拳—结尾干杯）为主。
2. **若 duration 28 被工具层拒绝**：先生成 0–15s 段，再用“从上一镜头无缝续接、保持相同角色与灯光风格”的续写提示生成 13s 段，后期拼接。
3. **风控处理顺序**：先跑主提示词；枪/刀镜头被拦 → 删除 `⚠ RISK` 句段重跑；仍被拦 → 整体换第 3 节安全版。
4. **音频**：视频模型通常不出三味线配乐与精准日语口型；建议成片后在剪辑软件叠加 BGM、拟音与台词配音。
5. **角色一致性**：务必以角色表作为 image_to_video 首图；多段生成时每段都带同一张参考图。

## 6. 提示词结构说明（prompt-generator 框架）

- 视频模型采用 **Subject + Action + Scene + Camera + Lighting/Mood + Style** 主结构，叙事段用 **时间码分节（0–7s / 7–14s / …）** 强化时序控制。
- 负面约束集中在结尾一段，避免在正向描述中被误读。
- 占位符：`[Version A / Version B]` 角色块二选一；其余参数已填实，无需再替换。

> (Note: Contains AI-generated content from Doubao.)