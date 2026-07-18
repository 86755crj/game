# 《钢铁暴龙 VS 僵尸》三大改造 · 总设计规格书 v1.0
> 总设计：Fable 5 ｜ 施工：Opus ｜ 目标文件：/Users/crj/projects/game/index.html（单文件HTML5 Canvas，3829行，vanilla JS，60fps）
> 玩家是小朋友：视觉要炫、操作要简单、提示要直白。所有新增文案用中文。

## 0. 施工纪律（每个实现Agent必读）
1. 动手前先 Read 本规格书全文 + 你负责区域的现有代码（按锚点行号，行号是改造前基线，前一阶段可能已使行号偏移，以函数名定位为准）。
2. 严格遵循现有代码惯例（§1.3 patterns）。禁止重构无关代码、禁止改美术风格、禁止引入外部依赖/图片/库——保持单文件纯手绘Canvas。
3. 完工后必须依次通过：语法门 + 冒烟门（§6），然后 `git add -A && git commit`（消息格式见§6.3）。门不过不许提交，自己修到过为止。
4. 禁改清单：现有12种武器行为、TOTAL_WAVES=10、胜负流程、现有按键（a/d/w/space/k/j/q/m/1-0）。

## 1. 现状地图（侦察结论，直接采信）
### 1.1 核心架构
- 画布 W=960 H=540，GROUND=460，固定屏无卷轴，player.x夹取[20,940]。
- player 单一全局对象，reset()（约768-791行）整体重建；hp/maxHp=100。
- 主循环 loop()（约3750行）：update顺序 player→bullets→空袭/陨石队列→projectiles→drones→allies→planes→enemies→boss→particles→supplies→wave；draw顺序 bg→supplies→zombie→boss→player→drones→allies→planes→bullets→projectiles→laser→particles。
- 输入：keys{}状态表 + mouseDown/mouseX；触屏 .tbtn[data-key]。J/鼠标=开火，K=冲刺（12帧无敌，CD60），W/空格=跳（vy=-14，重力0.6）。
- 实体模式：全局数组 + updateXxx/drawXxx 配对 + 每帧filter剔除；友方子弹 bullets.push({..., fromPlayer:true}) 自动命中僵尸和Boss（updateBullets/explodeAt 已接 onZombieKilled/onBossKilled）。
- 索敌：findNearestTarget(x,y) 遍历 enemies+boss。
- 音效：WebAudio程序化合成 sfxXxx()；持续音用 startXxxSound/stopXxxSound 配对，endGame/切状态必须stop。
- 已知坑：①僵尸近战对玩家/盟军是**每帧结算无无敌帧**（z.dmg×60/秒），数值极敏感；②Boss近战有30帧invuln门控；③有无人机时近战伤害×0.25，硬编码两处（僵尸段+Boss段）；④planes[]是模块级全局但reset()漏清——**本次顺手修复：reset()里 planes.length=0**；⑤数字键1-0全占满。

### 1.2 敌方基线数值（改造前）
- 僵尸6种 hp/speed/dmg：normal 55/0.6/0.4，shield 320/0.35/0.5，sword 90/1.0/0.9，mech 520/0.32/1.3，runner 50/2.2/0.7，cyborg 500/0.75/1.0。盟军受僵尸接触：每帧 -z.dmg*0.6。
- BOSS_TYPES 10档：hp 600/950/1400/1900/2800/4500/6500/8500/11000/16000；dmg 1.0→5.0；仅近战+跳扑（jumpCD 200+rand*100，距玩家<250触发）。
- 波次：waveTotal=5+wave*2；onScreenLimit=8+wave；spawnTimer=max(25,80-wave*6)。
- 友方DPS基线：加特林≈210；现有3人小队≈125。

### 1.3 新代码必须遵循的模式
实体=plain object入全局数组；update末尾filter；draw用ctx.save/translate/scale(facing,1)/restore；粒子 particles.push({x,y,vx,vy,life,color,size})；击杀必走 onZombieKilled/onBossKilled；新增全局数组必须在 reset() 清空；新增player字段必须在 reset() 的player字面量里初始化。

---

## 2. 功能A：📻 万人大军（对讲机战略召唤）【阶段1实现】
> 与现有 allies 武器（3人小队）**完全独立并存**，不改动 fireAllies。

### 2.1 触发与状态
- 新热键 **R**（keydown直触，不占武器槽不需选中）。触屏加一个 .tbtn（📻 大军）。
- 全局状态：`armyActive`(bool)、`armyPool`(初始 **10000**，剩余总兵力)、`army[]`(在场单位)、`armyElitesSpawned`(bool)。全部进 reset() 清零/复位。
- 首次按R：armyActive=true → 播集结音效 sfxArmyHorn()（新写，参考sfxRadio风格：无线电滴答+号角上扬音）+ 屏幕顶部大字提示「📻 一万大军听令，全军出击！！」（复用现有波次大字提示的画法，显示~120帧）+ 立即入场3名精英盾兵 + 枪兵开始流式增援。**一局只能激活一次**，激活后持续到 armyPool 耗尽；R再按无效果（弹小提示「大军已在战场！」/耗尽后「弟兄们已全部阵亡…」，画在画布上方，60帧）。

### 2.2 兵种
**精英盾兵 ×3（只此3人，阵亡不补）**：
- hp/maxHp **2500**，头顶名牌「盾一」「盾二」「盾三」+ 小血条（复用盟军血条画法）。
- 行为：以速度1.2走向最近敌人，贴近后顶住（站在敌人与枪兵群之间当肉盾），无攻击。
- 外观：比普通枪兵高大~1.35倍，塔盾+头盔+背旗（旗面写「暴」字），可参考 drawShieldAlly 的画法风格但重画更威武的版本 drawArmyShield(a)。

**枪兵（其余9997人）**：
- 单兵 hp **40**，步枪射击：子弹 dmg **6**、速度14、寿命55、fromPlayer:true、加 `tracer:'army'` 字段（drawBullets里对该字段画细橙色曳光弹，与玩家金色子弹区分）。
- 射速：fireCD **48帧**，**入场时CD随机错相**（fireCD=rand*48）避免万枪齐射同帧爆子弹池。
- 行为：从左右屏幕边缘小跑入场（速度1.8~2.4随机），向最近敌人推进，与敌保持80~140px距离站定射击（各自随机保持距离，形成散兵线）；无敌人时在玩家两侧列队小幅巡逻。
- 外观：小个子士兵（高约玩家一半），钢盔+步枪，2帧走路摆腿（walkPhase），**绘制≤15个canvas操作/人**（性能红线）；开火时枪口1帧闪光。阵亡：4个粒子+从army剔除。

### 2.3 流式增援与限流（性能红线）
- 同屏活体枪兵上限 **ARMY_CAP=120**（不含3盾兵）。
- armyActive 且 armyPool>0 且 在场枪兵<ARMY_CAP：每 **5帧** 从左右边缘各入场1人（即~24人/秒），每入场1人 armyPool--。
- HUD：顶栏加「⚔️ 大军 9,873」计数元素（armyPool+在场数，千分位逗号），未激活时显示「📻 按R召唤大军」，耗尽后显示「⚔️ 大军 全员阵亡」。
- 性能纪律：枪兵只在 fireCD≤0 时调一次 findNearestTarget；死亡粒子≤4个；禁止每兵每帧独立音效（集体入场只播1次号角，之后每60帧若有兵开火播1次很轻的合奏枪声 sfxArmyVolley，音量≤0.05）。

### 2.4 承伤
- 僵尸接触枪兵/盾兵：沿用现有盟军规则（判定|dx|<30&&|dy|<50，每帧 hp -= z.dmg*0.6）。updateEnemies 里把僵尸对 player.team 的接触检查扩展为也扫 army[]（注意：这段是 O(僵尸×army)≈30×123，可接受，别再嵌套更深循环）。
- Boss新技能会成建制杀伤枪兵（见§4），这是 armyPool 的主要消耗——设计意图，别"保护"士兵。

### 2.5 绘制层级与循环挂点
- updateArmy() 插在 updateAllies() 之后；drawArmy() 插在 drawBoss() 之后、drawPlayer() 之前（士兵在主角身后一层）。

---

## 3. 功能B：🚀 可驾驶飞船（召唤登船亲自开）【阶段2实现】
### 3.1 状态机
全局 `ship`(null或对象) + `player.piloting`(bool，进player字面量) + `shipCD`(全局冷却计数)。ship.state: 'arriving' → 'landing' → 'piloted' → （'ejecting'销毁/离场）。全部进 reset()。

- **按 E 召唤**（shipCD≤0 且无ship时）：sfxShipSummon()（新写：低鸣上扫+反重力嗡嗡，参考sfxAirforce风格）→ 飞船从屏幕上方边缘飞入（arriving，~40帧），悬停降落到玩家身旁（landing，落到 y=GROUND-40，喷尘粒子）→ **自动登船**：player.piloting=true，暴龙本体不再绘制/不再受控（视觉上主角进了驾驶舱）。
- **驾驶（piloted）**：
  - W/↑感觉=W升，S降，A/D左右；速度6，惯性缓动（vx,vy各自lerp，手感像悬浮艇）；活动范围 x∈[40,W-40]，y∈[130, GROUND-30]。
  - **J=双管激光**：每4帧一发×双管（左右管交替），子弹dmg **20**、速度18、蓝白色（bullets池，fromPlayer:true，加 tracer:'ship'画成蓝色光弹）≈300DPS。
  - **K=下投炸弹**：CD 45帧，炸弹走 projectiles 池（重力下落），落地/命中 explodeAt(x,y,90,**120**)，橙色蘑菇云。piloted期间K不再触发冲刺（updatePlayer开头按 piloting 分流，整段走飞船逻辑）。
  - 船体HP **500**，船顶小血条；持续时间 **1500帧(25s)**，剩余时间画成船侧能量条。
  - 登船期间玩家本体无敌：僵尸近战段与Boss近战段（含无人机mul两处硬编码附近）都要加 piloting 分支→伤害改扣 ship.hp（僵尸每帧接触扣 z.dmg*0.5，仅当飞船低飞 ship.y>GROUND-120 时会被够到；Boss近战同理但走Boss原invuln门控逻辑，扣 dmg*12）。Boss远程弹（§4）是打飞船的主力。
  - 屏幕提示（登船时显示150帧）：「🚀 WASD飞行 · J激光 · K投弹 · E跳伞」。
- **结束**（任一条件）：E再按=主动跳伞 / ship.hp≤0=爆炸(大爆炸粒子+震屏) / 时间耗尽=自动跳伞。跳伞：player出现在船位置正下方带降落小动画（vy缓降），piloting=false，ship离场（拉升飞出屏幕）或爆毁，shipCD=**2400帧(40s)**。
- endGame() 里若在piloting要正确收尾（停引擎音、piloting=false）。引擎音：startShipEngine/stopShipEngine 持续音配对（低频嗡鸣，参考startLaserSound结构），登船start、任何结束路径stop——列举所有结束路径逐一检查。

### 3.2 外观（给小朋友的炫）
银灰+酒红涂装的武装炮艇：前部玻璃驾驶舱**画出钢铁暴龙的头部剪影在里面**（绿色眼睛发光），两侧短翼各挂一门激光炮，底部反重力喷口蓝色离子焰（粒子），机身随移动方向小幅倾斜(rotate ±0.15)。约40~60个canvas操作（只有1艘，画得起）。
- updateShip() 插在 updatePlanes() 之后；drawShip() 插在 drawPlanes() 之后（顶层附近，不被遮挡）。
- HUD：顶栏技能位「🚀 E」：就绪=亮色，冷却=灰+剩余秒数，驾驶中=「驾驶中」。触屏加 .tbtn（🚀）。

### 3.3 与现有系统互斥
- piloting 期间：数字键/Q切武器无效（吞掉输入即可）、不触发地面武器开火、player.drones照常环绕船体（跟随ship坐标）没时间做就让无人机原逻辑跟player坐标（player坐标piloting时同步=ship坐标，这样一切"跟随player"的东西自然成立——**推荐此做法：piloting时每帧 player.x=ship.x, player.y=ship.y**，僵尸会聚到船下方，索敌/AI全部自然工作）。
- 采用上述同步方案后，僵尸近战判|dy|<50自然够不到高飞的船——但仍要加 piloting 分支把"扣player.hp"改为"扣ship.hp"（低飞时会重叠）。冲刺/跳跃逻辑在piloting分支里整段跳过。

---

## 4. 功能C：敌方全面强化（双方平衡）【阶段3实现】
> 平衡目标：①不召大军不上船的"裸打"前3波仍可玩（小朋友能上手）；②大军+飞船全开时火力≈210(玩家)+960(120枪兵×8DPS)+300(飞船)≈1500DPS，Boss必须撑15秒以上还能反杀成建制枪兵；③敌方小兵更凶但不至于秒杀玩家。

### 4.1 数值表（直接照抄）
| 项 | 旧 | 新 |
|---|---|---|
| 全部Boss hp | 600…16000 | **×3**（1800…48000） |
| 全部Boss dmg | 1.0…5.0 | **×1.5**（有30帧invuln门控，安全） |
| 僵尸6种 dmg | 0.4…1.3 | **×1.4**（每帧结算，别超这个倍率！） |
| 僵尸6种 hp | 50…520 | **×1.5** |
| 大军激活时 onScreenLimit | 8+wave | **(8+wave)+12** |
| 大军激活时 spawnTimer重置 | max(25,80-w*6) | **max(15, (80-w*6)*0.6)** |
| 大军激活时 waveTotal | 5+wave*2 | 当波一次性 **+15**（枪声引来尸群！激活瞬间若在spawning/fighting，追加；此后每波startWave直接算入） |

### 4.2 Boss新技能①：🔥 岩浆弹幕（第3波起所有Boss）
- 每 **240帧**（attackCD复用或新计时器）朝玩家/飞船现位置抛射 **3发** 岩浆弹（间隔15帧连发），抛物线（有重力0.35），带火焰粒子尾迹。
- 新建 `enemyShots[]` 数组+updateEnemyShots/drawEnemyShots（**别混进projectiles**，那个池子的结算是打敌人的）。reset()清空。
- 落地或命中时小爆炸（半径70，红橙粒子）：新函数 enemyExplodeAt(cx,cy,radius)——对玩家：在半径内且player.invuln≤0 → hp-=**8**、invuln=20（piloting则改扣ship.hp **60**）；对army枪兵：半径内每人 -**45**（枪兵40hp直接阵亡）；对盾兵 -45；对player.team同样-45。**不伤僵尸不伤Boss**。
- 若 piloting（船在天上），岩浆弹瞄准 ship 坐标（因player坐标已同步，天然实现）——这是Boss打飞船的主要手段，弹道要能到达高空（初速度按目标位置解算，简化：vx=(tx-x)/60, vy=(ty-y)/60-0.35*30）。

### 4.3 Boss新技能②：💥 震地践踏（所有Boss，专克大军）
- 触发条件：Boss落地状态 且 半径250内 army 单位≥**6** 且 stompCD≤0。
- 表现：Boss跃起小跳→砸地，震屏shake=14，地面冲击波环扩散（复用shockwave粒子模式），黄土粒子。
- 结算（半径 **230**，仅地面单位）：army枪兵每人 -**70**（基本团灭近身枪兵）；盾兵 -70；player.team成员 -70；玩家若在地面(!piloting且y≥GROUND-10)且invuln≤0 → hp-=**12**、invuln=30（**跳起来可以躲**，这是给小朋友的反制技巧）；飞船低飞 ship.y>GROUND-120 → ship.hp-=40。
- stompCD=**360帧(6s)**，出场时stompCD=180（给玩家反应时间）。
- 提示：第一次触发前30帧Boss脚下画红圈警告闪烁。

### 4.4 平衡自检算术（评审Agent要复核的账）
- 波10末日王：48000hp ÷ 1500DPS ≈ 32s（跳扑脱火力+践踏灭兵后更久）✅撑得住。
- 裸打波1Boss：1800hp ÷ 335DPS ≈ 5.4s ✅可玩。
- 僵尸normal打玩家：0.56/帧=33.6/s，接触3秒死人——但有击退位移+走位，且波次难度本来前低后高 ✅；mech 1.82/帧=109/s，重甲近身必须躲 ⚠️合理（重甲本来就该怕）。
- 枪兵存活：normal接触 0.336/帧→40hp撑2s；岩浆弹/践踏成建制清兵 → armyPool 每场Boss战估耗300~800人，10波打完万人军团约剩一半，HUD计数肉眼可见下降 ✅有代入感。

---

## 5. 全局集成清单（每阶段完工自查）
1. reset()：armyActive/armyPool=10000/army=[]/armyElitesSpawned、ship=null/player.piloting=false/shipCD=0、enemyShots=[]、**planes.length=0（顺手修的旧bug）**、新增计时器归零。
2. endGame()：stopShipEngine()（若在响）；大军/飞船状态无需清（reset管），但持续音必须停。
3. loop() update/draw挂点按§2.5/§3.2；enemyShots的update挂在updateBoss之后、draw挂在drawProjectiles之后。
4. HUD：大军计数、🚀E技能位、📻R技能位（就绪/冷却/激活三态）；触屏两个新tbtn。
5. 调试钩子（冒烟测试依赖，必须加）：`window.__debug = () => ({zombies: enemies.length, armyAlive: army.length, armyPool, piloting: player.piloting, ship: !!ship, shipHp: ship?ship.hp:null, bossHp: boss?boss.hp:null, playerHp: player.hp, bullets: bullets.length, wave})`（变量名以实际代码为准）。
6. 新音效全走现有WebAudio惯例，masterGain链路，持续音必须有stop配对。

## 6. 验收门（不过不许commit）
### 6.1 语法门
```bash
cd /Users/crj/projects/game && python3 -c "
import re
h = open('index.html', encoding='utf-8').read()
scripts = re.findall(r'<script[^>]*>(.*?)</script>', h, re.S)
open('/private/tmp/claude-501/-Users-crj/3c59d14c-44cc-4d11-9204-e7e69773860e/scratchpad/game_js.js','w',encoding='utf-8').write('\n;\n'.join(scripts))
print(f'{len(scripts)} script blocks extracted')
" && node --check /private/tmp/claude-501/-Users-crj/3c59d14c-44cc-4d11-9204-e7e69773860e/scratchpad/game_js.js && echo SYNTAX_OK
```
### 6.2 冒烟门
```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu --no-first-run --allow-file-access-from-files --autoplay-policy=no-user-gesture-required --enable-logging=stderr --v=0 --virtual-time-budget=25000 --timeout=60000 "file:///private/tmp/claude-501/-Users-crj/3c59d14c-44cc-4d11-9204-e7e69773860e/scratchpad/smoke_v2.html" 2>&1 | grep -E "SMOKE"
```
要求输出含 `SMOKE_OK`。阶段1后要求 armyAlive>30 且 armyPool<10000；阶段2后追加 piloting=true 检查；阶段3后追加 enemyShots 无报错。smoke_v2.html 已就位，若它检查的字段名与你实现不符，以__debug契约（§5.5）为准改实现，不许反过来改测试预期值。
### 6.3 提交格式
`git add -A && git commit -m "feat(阶段N): <一句话>"`，正文列本阶段改动要点。**禁止push**（总设计终审后统一push）。

## 7. 各阶段范围
- **阶段1**：§2 万人大军 + §5集成项(1,3,4,5中army相关+planes修复+__debug先建含army字段)。
- **阶段2**：§3 飞船 + §5集成项(ship相关+__debug补ship字段)。**不要动阶段1的成果**，只在其上叠加。
- **阶段3**：§4 全部数值调整+Boss两个新技能+enemyShots + __debug补bossHp等。同样只叠加。
