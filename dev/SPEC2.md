# 《钢铁暴龙 VS 僵尸》增补规格 v2.0：贴身盾卫 + 机枪兵僵尸
> 总设计：Fable 5 ｜ 施工：Opus ｜ 目标：/Users/crj/projects/game/index.html（当前 HEAD=1b3fdc7，约4950行）
> 前置：先 Read 主规格书 /private/tmp/claude-501/-Users-crj/3c59d14c-44cc-4d11-9204-e7e69773860e/scratchpad/SPEC.md 的 §0施工纪律/§1现状地图/§5集成清单/§6验收门——全部继续生效。冒烟门改用 smoke_v3.html（同目录）。
> 设计意图：这是一对攻防组合——机枪兵僵尸用远程扫射克制玩家和万人大军；盾卫用塔盾格挡克制机枪弹。互相成就对方的存在感。

## 1. 新技能：🛡️ 贴身盾卫（按 F 召唤）
### 1.1 状态与触发
- 全局 `guard`(null或对象) + `guardCD`(帧计数) + `guardBlocks`(累计格挡数，进__debug)。全部进 reset()。
- **F 键**直触（keydown 边沿，参考 R/E 的写法）+ 触屏 .tbtn（🛡️）。守卫存活时再按：画布顶提示「盾卫已在身边！」60帧（复用 armyTip 机制或同款）。
- 召唤：guardCD≤0 且无guard → 从屏幕边缘跑步入场到位（~30帧），sfxGuardSummon()（新写：金属铠甲铿锵+短号，参考sfxArmyHorn风格但更轻）。开局 guardCD=0（就绪）。
- 阵亡：盾牌碎裂特效（8~10个银色粒子）+ 提示「盾卫倒下了！」，guardCD=**2700帧(45s)**。

### 1.2 行为
- hp/maxHp **800**，无时限，头顶小血条（复用盟军血条画法）。
- 站位：每帧目标位 = 玩家与最近敌人（findNearestTarget）连线上、距玩家 **38px** 的一侧；无敌人时站 player.x+player.facing*38。lerp 追随（速度上限5，跟得上玩家跑动）。面朝最近敌人。
- **格挡（核心）**：enemyShots 中 type==='mg' 的子弹进入盾面矩形（|bx-guard.x|<22 且 |by-(guard.y-30)|<32，即盾牌覆盖躯干高度）→ 子弹销毁、guard.hp-=**6**、guardBlocks++、2~3个火花粒子、sfxGuardBlock()（短促金属"铿"，**节流：每6帧最多播1次**）。岩浆弹(type lava/默认)**不可格挡**——抛物线从头顶落，盾防不了炮（设计意图，注释里写明）。
- 承伤（与现有地面友军一致）：僵尸接触每帧 -z.dmg*0.6；Boss践踏 -70；岩浆AoE -45。在 updateEnemies 的接触扫描和 bossStomp/enemyExplodeAt 的结算名单里把 guard 加进去。
- hp≤0 → 死亡流程（§1.1）。

### 1.3 外观与层级
- 比大军枪兵高大（约玩家0.8倍高）：钢盔+红缨、银亮塔盾（盾面画一个绿色小恐龙徽记，呼应主角）、格挡时盾面短暂亮白1帧。走路2帧摆腿。预算≤25个canvas操作（只有1个，画得起，但别用shadowBlur/filter）。
- updateGuard() 挂 updateArmy() 之后；drawGuard() 挂 **drawPlayer() 之后**（盾卫在主角身前一层）。
- HUD：技能栏加「🛡️ F」位，三态（就绪亮色/冷却灰+秒数/在场「护驾中」），参考 shipHud 实现（注意吸取教训：状态判定顺序要先判在场再判冷却，别出现「离场期间显示就绪」类 bug）。

## 2. 新僵尸：🔫 机枪兵僵尸（mgunner）
### 2.1 数值（终值——现 T 表已是 ×1.5hp/×1.4dmg 后的时代，直接写这些数）
- hp **330** / speed **0.5** / 近战dmg **0.7**（走位到脸上时仍会抓咬）/ score **4** / 颜色调暗绿+军绿破布。
- 出场：**第4波起**。wave===4 的 pool 加 1 个 T.mgunner；wave≥5 的通用 pool 加 2 个。给 spawnZombie 生成的实体加 `kind` 字段（新老僵尸统一加，mgunner 靠它识别与计数）。
### 2.2 AI（在 updateEnemies 内按 kind 分支）
- 距玩家水平 >**320** 或垂直脱离射线：以 speed 前进（复用现有移动）。
- ≤320：站定进入射击循环——**5发点射，发间隔6帧 → 装弹100帧 → 循环**。若玩家水平距离拉开 >380 则收枪继续前进。
- 子弹：push 进 enemyShots，`{type:'mg', x: z.x+朝向*20, y: z.y-26, vx: 朝目标方向*7 加 ±0.06rad 散布, vy: 同散布垂直分量, life:140}`。无重力直线飞行。
- 开火表现：枪口1帧闪光；sfxMgBurst()（新写：5连短促哒哒声，参考sfxGatling但更低哑，**节流：全场每20帧最多1次**）。
### 2.3 机枪弹结算（updateEnemyShots 内按 type 分支；lava 原逻辑不动）
命中判定顺序（先挡后伤）：
1. **盾卫格挡**（§1.2）→ 销毁。
2. 玩家（!piloting，|dx|<24 && |dy-(player.y-24)|<30）：player.invuln≤0 → hp -= **3**×mul（mul沿用无人机0.25减伤），**不置invuln**（离散小伤害，连中自担）；命中即销毁，hp≤0→endGame(false)。
3. 飞船（piloting，与ship距离<30）：ship.hp-=**8**，销毁，ship.hp≤0→destroyShip()。
4. 大军枪兵/盾兵/player.team 成员（|dx|<16 && |dy|<40）：-**10**/发，销毁。
5. 出界/life尽 → 剔除。
- 绘制（drawEnemyShots 分支）：病绿色细曳光弹（3×2px，#7fff5a 系），**不用 shadowBlur**（同屏可能几十发）。
### 2.4 平衡自检（评审要复核）
- 对玩家：满中一轮点射 15×mul，跳跃/走位可整轮闪掉，2只同屏≈14DPS期望 ✅ 有压力不致命。
- 对大军：4发掉一个枪兵（40hp）——远程割草正是「反大军」定位 ✅；盾卫在玩家身前只护玩家，护不了整个军阵（设计意图）。
- 盾卫耐久：800/6≈133发格挡 + 近战磨损，一场Boss战大约耗尽一名 ✅ 45s冷却节奏成立。
- mgunner hp330：加特林(210DPS)约1.6s点掉一只，army集火更快 ✅ 不是肉盾。

## 3. 集成清单（完工自查）
1. reset()：guard=null、guardCD=0、guardBlocks=0（enemyShots已有清理）。
2. loop挂点：updateGuard/drawGuard 按§1.3；mgunner 逻辑全在既有 updateEnemies/updateEnemyShots 内分支，无新挂点。
3. HUD 🛡️F 三态 + 触屏 tbtn（参考现有 🚀/📻 两个的 DOM+绑定写法）。
4. __debug 增补：guard:!!guard、guardHp、guardBlocks、mg: enemies按kind统计的机枪兵数。
5. 新增测试钩子：`window.__spawn = (kind) => { started && !gameOver && <强制生成一只指定kind僵尸从右边缘入场>; }`（冒烟门依赖它注入mgunner；≤5行，生产无副作用）。
6. onZombieKilled 对 mgunner 正常掉分掉补给（kind只影响AI/绘制，不动连锁）。
7. 音效全走 masterGain 链路；两个新音效都要节流。

## 4. 验收门
- 语法门：同主规格 §6.1。
- 冒烟门：改用 **smoke_v3.html**（同目录，已就位）：R大军→F盾卫→E登船→__spawn注入2只mgunner→跳伞→地面混战。要求 SMOKE_OK 且 SMOKE_GUARD 行 guard=true、SMOKE_MG 行 mg≥1；guardBlocks 打印仅供参考不作硬门。
- 提交：`git add -A && git commit -m "feat(v2): 🛡️贴身盾卫 + 🔫机枪兵僵尸"`，**禁止push**。
