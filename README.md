# 烟火合成摊 Night Market Merge Stall

合成食材、出餐赚钱，把路边摊做成美食街。单文件 H5 小游戏原型，
为 TapTap / 微信小游戏 IAA（激励视频广告）变现设计。

Merge ingredients, serve customers, grow your night-market stall.
A single-file H5 mini-game prototype designed for rewarded-ad (IAA)
monetization on TapTap / WeChat mini games.

**在线试玩：https://shajiasz.github.io/night-market-merge/**

## 玩法 How to play

1. 点进货按钮（面食 / 烧烤 / 饮品），消耗体力获得基础食材
2. 点选两个相同食材合成更高级的菜（5 级合成链 × 3 条线）
3. 点顾客订单出餐赚钱，顾客有耐心条，过期会离开
4. 攒金币升级摊位：体力上限提升、收益加成、进货偶尔出高级食材
5. 离线有收益和体力恢复，进度保存在浏览器本地

## 变现设计 Monetization (IAA)

原型里的广告按钮是模拟激励视频，上架时替换为平台 SDK：

- **体力补充**：体力耗尽时看广告 +20（最核心的激励点）
- **双倍收益**：看广告开启 5 分钟出餐双倍
- **神秘宝箱**：看广告随机获得 3 级食材
- 广告原则：玩家主动点击才播、看完才发奖、失败不卡游戏；
  首次启动 60 秒内不展示广告（TapTap 审核规范）

## 上架路径 Launch path

- **TapTap H5 小游戏**：个人认证开发者 → 前置备案（约 20 个工作日）
  → 接入激励视频（平台 0 分成）→ 提审。无内购则不需要版号。
- **微信小游戏**：个人主体休闲类目 → 小游戏备案 + 小程序备案
  → 流量主广告（普通分成 50%）。无内购不需要版号。
- 代码为纯 H5 单文件，移植时只需替换广告调用和存档接口。

## 待迭代 TODO

- 拖拽合成（当前点选合成）、更多合成链（海鲜、甜品）
- 每日任务、图鉴收集、排行榜
- 数值平衡：订单分布、体力节奏、升级曲线需真机数据调优
- 美术：当前为 emoji 原型，上架版需统一画风素材

## License

MIT
