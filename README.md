# 体能小屋 · Train Your Body

个人减脂 / 力量打卡站（Rein）。手机浏览器可加到主屏幕。

## 在线

https://jiah558.github.io/train-your-body/

## 功能

- **今日清单**：热量（训练日/休息日）· 蛋白 · 饮水 · 早午晚选菜 · 健身房 A/B/C 组数勾选
- **人体工学**：打开即见下一件待办；大触控区；已完成下沉；四 Tab（今日·训练·体测·我的）
- 早餐固定四选一；午餐为牛排或外卖套餐；晚餐用小锅小灶菜品库；全勤印章动画
- **静奢运动**视觉：冷雾灰底 + 低饱和青绿 / 陶土点缀，区别于投资小屋暖灰莫兰迪
- 数据仅存本机 `localStorage`

## 本地

直接打开 `index.html`，或任意静态服务器托管本目录。

## 喝水提醒（Android 通知栏一键打卡）

思路：GitHub Actions 按时把通知推到手机（ntfy），点通知里的「已喝一杯」会打开
`?water=1&t=...`，页面自动把当天饮水 +1 格。不需要服务器，数据仍只在本机 localStorage。

**一次性设置（约 5 分钟）**

1. 手机装 **ntfy**（Google Play 搜 ntfy；或 F-Droid / GitHub Releases），允许通知。
2. 在 ntfy 里订阅一个自己起的随机 topic，例如 `tyb-water-` 加 8 位随机字符。
   topic 相当于密码，别用 `water` 这类常见词，也别发到公开场合。
3. 打开 GitHub 仓库 **Settings → Secrets and variables → Actions → New repository secret**：
   - Name：`NTFY_TOPIC`
   - Secret：填第 2 步的 topic
4. 到 **Actions → Water reminder → Run workflow** 手动跑一次，手机应收到通知。

**提醒时间**：北京时间 09:30 / 12:30 / 15:30 / 18:30，改
`.github/workflows/water-reminder.yml` 里的 cron 即可（UTC = 北京时间 − 8 小时）。

**打卡规则**

- 点通知里的「已喝一杯」→ 页面打开并自动记一格，弹出「已记 1 杯 · n/4」。
- 同一条通知重复点不会重复记；隔天的旧通知会被忽略。
- 已满 4 格时再点会提示「今天饮水已达标」，不会超记。
- 通知打不开或没收到时，也可以照常在页面里点格子补记。

**注意**

- GitHub 的定时任务可能有几分钟延迟（高峰期更久），喝水提醒不必卡到分钟。
- 公开仓库连续 60 天没有提交时，GitHub 会自动暂停定时工作流；去 Actions 页面点
  **Enable workflow**（或手动 Run 一次）即可恢复。
- 安卓上如果主屏 PWA 和浏览器打开的是两份数据，请固定用同一个入口打卡（首次测试时
  对比一下通知打开后的格数与主屏是否一致）。
