# 倒计时页面数据流梳理与风险分析

## 一、页面概览

倒计时页面（`pages/countdown/index`）是应用首页，承担以下核心功能：

1. **夜班阶段自动判断** — 根据当前小时数划分夜班阶段
2. **三个倒计时并行计算** — 下班、日出、家人醒来
3. **打卡交互与连续天数维护** — 夜班打卡 + 连续天数展示
4. **成就预览筛选** — 从全局成就数据中筛选展示
5. **鼓励语随机切换** — 页面显示/下拉刷新时随机切换

---

## 二、数据流全景图

```
┌─────────────────────────────────────────────────────────────────┐
│                     Zustand 全局状态 (useAppStore)                │
│                                                                 │
│  currentStage: 'mid'          ← 从未被倒计时页面写入            │
│  stageLabels: { early/mid/late/pre_sleep → 中文名 }              │
│  workStartTime: '22:00'       ← 未被倒计时页面消费              │
│  workEndTime: '08:00'         ← 未被倒计时页面消费              │
│  setCurrentStage()            ← 从未被调用                       │
│  setWorkTime()                ← 从未被调用                       │
└──────────────┬──────────────────────────────────────────────────┘
               │ 仅消费 stageLabels
               ▼
┌─────────────────────────────────────────────────────────────────┐
│                   倒计时页面本地状态 (CountdownPage)              │
│                                                                 │
│  currentTime: string          ← 1秒轮询更新 dayjs().format()    │
│  currentStage: NightShiftStage ← 本地状态，未同步到 Store        │
│  isCheckedIn: boolean         ← 打卡标记，无持久化               │
│  checkinStreak: number        ← 连续天数，硬编码初始值7，无持久化 │
│  encouragement: {emoji, text} ← 随机选取                        │
└───────┬─────────────┬──────────────────┬────────────────────────┘
        │             │                  │
        ▼             ▼                  ▼
   CountdownCard×3  打卡区域         成就预览区域
   (各自独立定时器)  (handleCheckin)  (筛选链路)
```

---

## 三、Zustand 全局状态分析

### 3.1 Store 定义

文件：`src/store/useAppStore.ts`

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `currentStage` | `NightShiftStage` | `'mid'` | 当前夜班阶段 |
| `stageLabels` | `Record<NightShiftStage, string>` | 四阶段中文名 | 阶段标签映射 |
| `workStartTime` | `string` | `'22:00'` | 上班时间 |
| `workEndTime` | `string` | `'08:00'` | 下班时间 |
| `setCurrentStage` | function | — | 设置阶段（从未被调用） |
| `setWorkTime` | function | — | 设置上下班时间（从未被调用） |

### 3.2 关键问题：Store 与页面状态断裂

倒计时页面仅消费了 `stageLabels`，但存在以下断裂：

1. **`currentStage` 双份存储**：Store 中有 `currentStage`（默认 `'mid'`，从未更新），页面本地也有一个 `currentStage`（由 `determineStage()` 每秒更新）。两者互不关联，Store 的 `setCurrentStage()` 从未被调用。

2. **`workStartTime` / `workEndTime` 完全未消费**：Store 定义了上下班时间，但倒计时页面的三个目标时间（08:00、05:30、07:00）全部硬编码在 `countdownItems` 数组中，未读取 Store 的 `workEndTime`。

3. **数据流方向错误**：正确的数据流应该是 Store 持有唯一真相源 → 页面消费 Store 数据；实际是页面自行计算后丢弃，Store 始终为默认值。

---

## 四、页面本地状态分析

### 4.1 currentTime（当前时间）

```typescript
const [currentTime, setCurrentTime] = useState(dayjs().format('YYYY-MM-DD HH:mm:ss'));
```

- **更新机制**：`setInterval` 每 1000ms 调用 `setCurrentTime(dayjs().format('YYYY-MM-DD HH:mm:ss'))`
- **依赖方**：仅用于页面顶部展示，不参与任何计算逻辑
- **问题**：`currentTime` 的更新会触发页面 re-render，但 `countdownItems` 定义在组件体内（非 useMemo），每次 re-render 都会重新创建，导致三个 CountdownCard 接收新的 `item` 对象引用

### 4.2 currentStage（夜班阶段）

```typescript
const [currentStage, setCurrentStage] = useState<NightShiftStage>('mid');
```

- **判断逻辑**（`determineStage`）：

| 时间段 | 阶段 | 含义 |
|--------|------|------|
| 22:00 – 00:59 | `early` | 夜班初期 |
| 01:00 – 03:59 | `mid` | 夜班中期 |
| 04:00 – 05:59 | `late` | 夜班后期 |
| 06:00 – 21:59 | `pre_sleep` | 睡前 |

- **更新频率**：与 `currentTime` 同步，每秒重新判断
- **问题**：
  - 未同步到 Store，其他页面无法共享阶段状态
  - `06:00–21:59` 全部归为 `pre_sleep`，范围过大，白天的细分场景未覆盖

### 4.3 isCheckedIn（打卡标记）

```typescript
const [isCheckedIn, setIsCheckedIn] = useState(false);
```

- **初始值**：`false`
- **更新时机**：仅在 `handleCheckin` 中设为 `true`
- **持久化**：无。每次组件挂载（包括页面切换回来）都重置为 `false`
- **问题**：用户打卡后切换 tab 再切回，打卡状态丢失，可重复打卡

### 4.4 checkinStreak（连续打卡天数）

```typescript
const [checkinStreak, setCheckinStreak] = useState(7);
```

- **初始值**：硬编码为 `7`
- **更新逻辑**：打卡成功后 `setCheckinStreak((prev) => prev + 1)`
- **持久化**：无
- **问题**：详见第六节风险分析

### 4.5 encouragement（鼓励语）

```typescript
const [encouragement, setEncouragement] = useState(encouragements[0]);
```

- **切换时机**：组件初始化时随机 + `useDidShow` 时随机 + 下拉刷新时随机
- **无问题**：纯展示逻辑，无副作用

---

## 五、CountdownCard 计算逻辑

### 5.1 三个倒计时的目标时间

| ID | type | label | 目标时间 | 图标 | 颜色 |
|----|------|-------|----------|------|------|
| 1 | off_work | 距离下班 | 当日 08:00:00 | 🏠 | #F59E0B |
| 2 | sunrise | 距离日出 | 当日 05:30:00 | 🌅 | #FB923C |
| 3 | family_wake | 家人醒来还有 | 当日 07:00:00 | 👨‍👩‍👧 | #10B981 |

目标时间通过 `dayjs().format('YYYY-MM-DD') + ' HH:mm:ss'` 拼接，即取当前日期 + 固定时刻。

### 5.2 剩余时长计算（CountdownCard 内部）

```typescript
const calculateRemaining = () => {
  const now = dayjs();
  let target = dayjs(item.targetTime);
  if (target.isBefore(now)) {
    target = target.add(1, 'day');
  }
  const diff = target.diff(now, 'second');
  setRemaining(diff);
};
```

计算链路：
1. 获取当前设备时间 `now`
2. 解析 `item.targetTime` 为 `target`
3. 若 `target` 已过，则顺延一天
4. 计算秒级差值 `diff`
5. `formatTime` 将秒转为 `HH:MM:SS` 显示
6. `Math.max(0, remaining)` 防止负数

### 5.3 进度条计算

```typescript
const progress = Math.min(100, ((totalDuration - remaining) / totalDuration) * 100);
```

- `totalDuration` 由父组件传入，硬编码为 `36000`（10小时）
- 语义：假设整个班次时长为 10 小时，用 `已过去时间 / 总时长` 表示进度
- **问题**：
  - 若在非班次时段查看（如 20:00），`remaining` 可能远大于 `totalDuration`，导致 `totalDuration - remaining` 为负值，进度条宽度为负
  - 进度条仅对「下班」倒计时有意义，对「日出」和「家人醒来」无语义

### 5.4 跨午夜场景分析

当页面跨越午夜 00:00 时：

| 时间点 | countdownItems 生成的 targetTime | CountdownCard 内部行为 |
|--------|----------------------------------|----------------------|
| 23:59:59 (6月16日) | "2026-06-16 08:00:00" | target 已过 → add(1day) → 6月17日 08:00，剩余约8小时 |
| 00:00:01 (6月17日) | "2026-06-17 08:00:00" | target 未过，剩余约8小时 |

由于 `currentTime` 每秒更新触发 re-render，`countdownItems` 会使用新日期重新生成，目标时间自然切换到新日期，倒计时平滑过渡。**跨午夜场景无计算错误。**

但存在冗余计算：页面级 `setInterval` 每秒更新 `currentTime` → 触发 re-render → 重新创建 `countdownItems` → 三个 CountdownCard 各自的 `setInterval` 也在每秒独立计算。**实际上有 4 个独立的 1 秒定时器在并行运行**（1 个页面级 + 3 个卡片级），造成不必要的性能开销。

---

## 六、成就预览筛选链路

### 6.1 数据源

文件：`src/data/achievements.ts`，共 12 条成就，4 个分类：

| category | 数量 | 示例 |
|----------|------|------|
| checkin | 4 | 夜班新人、坚持一周、月光战士、夜行者 |
| social | 3 | 初来乍到、声音达人、社交达人 |
| game | 3 | 游戏新手、游戏达人、节奏大师 |
| health | 2 | 养生达人、美食分享家 |

当前数据中 `isUnlocked: true` 的有 4 条（id: 1, 2, 5, 8）。

### 6.2 筛选逻辑

```typescript
const unlockedAchievements = achievements.filter((a) => a.isUnlocked).slice(0, 5);
const lockedAchievements = achievements.filter((a) => !a.isUnlocked).slice(0, 2);
const displayAchievements = [...unlockedAchievements, ...lockedAchievements];
```

链路：

```
achievements (12条)
    │
    ├── filter(isUnlocked === true) → 4条 → slice(0,5) → 4条 (不足5条全部保留)
    │
    ├── filter(isUnlocked === false) → 8条 → slice(0,2) → 2条
    │
    └── 合并 → 最多7条展示 (5已解锁 + 2未解锁)
```

### 6.3 问题

1. **展示未使用 AchievementBadge 组件**：页面虽然 import 了 `AchievementBadge`，但实际渲染中直接用了内联的 View/Text 结构，未使用该组件，导致 `AchievementBadge` 成为死代码。
2. **成就数据为静态硬编码**：`isUnlocked`、`progress` 等字段写死在源码中，不随用户行为变化，成就系统无实际运转。
3. **筛选无分类维度**：不区分成就类别，仅按解锁状态分两组，用户无法感知成就的多样性。

---

## 七、连续打卡天数风险分析（核心结论）

### 7.1 当前实现

```typescript
const [isCheckedIn, setIsCheckedIn] = useState(false);
const [checkinStreak, setCheckinStreak] = useState(7);

const handleCheckin = () => {
  if (isCheckedIn) { /* 提示已打卡 */ return; }
  setTimeout(() => {
    setIsCheckedIn(true);
    setCheckinStreak((prev) => prev + 1);
  }, 800);
};
```

### 7.2 风险矩阵

| 场景 | 风险等级 | 具体表现 | 根因 |
|------|----------|----------|------|
| **跨日期** | 🔴 严重 | 每天首次打开页面，`isCheckedIn` 重置为 `false`，用户可重复打卡；`checkinStreak` 重置为 7，连续天数永远从 7 开始 | 无持久化、无日期比对 |
| **应用切后台** | 🔴 严重 | Android 回收内存或小程序销毁实例后，React 状态全部丢失，打卡记录和连续天数清零 | 纯内存状态，无持久化 |
| **设备时间异常** | 🟡 中等 | 用户修改设备时间后：① `determineStage` 可能误判阶段；② CountdownCard 的 `dayjs()` 取到错误时间，倒计时不准；③ 无服务端时间校验 | 全链路依赖 `dayjs()` 读取本地时间 |
| **快速重复点击** | 🟡 中等 | `handleCheckin` 使用 `setTimeout(800ms)` 模拟异步，在 800ms 内再次点击可绕过 `isCheckedIn` 检查（因 `isCheckedIn` 尚未设为 `true`），导致 `checkinStreak` 被多次 +1 | 状态更新异步，缺少防抖/锁 |
| **跨午夜打卡** | 🔴 严重 | 无「打卡日」概念。若用户在 23:50 打卡，0:10 再打卡，两次打卡间隔仅 20 分钟但跨了日期，当前逻辑无法区分是同一天还是不同天 | 无日期维度记录 |

### 7.3 根因总结

连续打卡天数计算错误的根本原因有四：

1. **无持久化层**：`isCheckedIn` 和 `checkinStreak` 是纯 React 状态，组件卸载即丢失，无法跨会话保持
2. **无日期维度**：没有记录「在哪一天打了卡」，无法判断两次打卡是否属于同一天，也无法判断是否连续
3. **无服务端校验**：全部逻辑基于客户端 `dayjs()` 时间，设备时间可被篡改
4. **无并发控制**：打卡操作无防抖/乐观锁，快速点击可重复触发

### 7.4 修复建议

| 优先级 | 建议 | 说明 |
|--------|------|------|
| P0 | 引入持久化存储 | 使用 `Taro.setStorageSync` / `getStorageSync` 持久化打卡记录，结构至少包含 `{ date: 'YYYY-MM-DD', isCheckedIn: boolean, streak: number, lastCheckinDate: string }` |
| P0 | 增加日期维度 | 打卡时记录当天日期字符串，页面加载时与今日比对，决定 `isCheckedIn` 初始值；与昨日比对，决定 `checkinStreak` 是 +1 还是重置为 1 |
| P1 | 打卡防抖 | 在 `handleCheckin` 入口立即设置 `isCheckedIn = true`（乐观更新），或使用 `ref` 锁防止重复调用 |
| P1 | 同步 Store 状态 | 将 `determineStage` 的结果写入 Store 的 `setCurrentStage`，使其他页面可共享；将 `workStartTime/workEndTime` 连接到倒计时目标时间 |
| P2 | 服务端时间校验 | 关键操作（打卡、阶段判断）获取服务端时间而非设备时间，或至少增加偏差检测告警 |
| P2 | 消除冗余定时器 | 移除页面级 `setInterval`，仅保留 CountdownCard 内部定时器，或反过来由页面统一计算后传递 `remaining` 给卡片 |

---

## 八、数据依赖关系总结

```
                          ┌──────────────────┐
                          │  dayjs() 设备时间  │ ← 全局唯一时间源（无服务端校验）
                          └────────┬─────────┘
                                   │
              ┌────────────────────┼─────────────────────┐
              │                    │                     │
              ▼                    ▼                     ▼
     determineStage()      countdownItems        CountdownCard
     (页面本地)             目标时间拼接           calculateRemaining()
     每秒判断阶段           当日日期+固定时刻       target.isBefore→add(1day)
              │                    │                     │
              ▼                    ▼                     ▼
     currentStage           item.targetTime        remaining (秒)
     (页面本地状态)          (传给CountdownCard)     → formatTime → HH:MM:SS
     ⚠️ 未同步到Store                                → progress bar
                                                       (totalDuration硬编码36000)

     ─────────────────────────────────────────────────────────

     handleCheckin()              achievements[]          encouragements[]
     │                            │                       │
     ├─ isCheckedIn → true        filter(isUnlocked)      Math.random()
     ├─ checkinStreak + 1         slice(0,5)              │
     │                            │                       ▼
     ⚠️ 无持久化                  filter(!isUnlocked)    encouragement
     ⚠️ 无日期维度                slice(0,2)              (useDidShow时刷新)
     ⚠️ 无防抖                   │
                                 合并 → displayAchievements
                                 (最多7条)
```

---

## 九、涉及文件索引

| 文件 | 职责 |
|------|------|
| `src/store/useAppStore.ts` | Zustand 全局状态定义 |
| `src/pages/countdown/index.tsx` | 倒计时页面主逻辑 |
| `src/pages/countdown/index.config.ts` | 页面配置（标题、下拉刷新） |
| `src/pages/countdown/index.module.scss` | 页面样式 |
| `src/components/CountdownCard/index.tsx` | 倒计时卡片组件（含独立定时器） |
| `src/components/AchievementBadge/index.tsx` | 成就徽章组件（当前未被使用） |
| `src/data/achievements.ts` | 成就静态数据源 |
| `src/types/index.ts` | 类型定义（CountdownItem、NightShiftStage、Achievement） |
