> **状态：暂时归档（Temporary Archive）｜2026-12-29**
>
> 本仓库处于 GitHub 只读归档状态。这是**暂时归档**，不是永久归档，也不代表项目终止。
> 归档期间，代码、提交历史以及已有的 Release / Pages 保持可访问；公开仓可克隆、Star、Fork，私有仓仅限现有协作者。不能提交代码、发起 Issue / PR、评论或发布新版本。
> 恢复开发时，由仓库所有者解除归档（unarchive），更新本声明，并同步修改治理台账中的 `lifecycle`。
> 治理口径见 [ReSerendipity/.github 治理规范 §15.7](https://github.com/ReSerendipity/.github/blob/main/governance/REPOSITORY_GUIDELINES.md)。

# Emotion-Special-Benchmark — 竞品《今日情绪特调》实测记录

> 2026-12-19 对 TRAE 社区同类竞品《【用TRAE做兴趣卡】今日情绪特调｜把今天的心情，摇成一杯酒》（作者 didi，V1.0.1，已上线）做的逐帧实测存档。
> 实测时间：2026-12-19 15:35–15:50（北京时间）。本目录是 2026-12-19 时点的静态记录，不代表竞品当前线上状态。
> 2026-12-28 由原目录名「实测-今日情绪特调-2026-12-19」改为英语驼峰命名 `emotionSpecialBenchmark` 并纳入 Git 版本管理；2026-12-29 按治理规范改为 Train Case `Emotion-Special-Benchmark`，公开并暂时归档。

## 内容

| 路径 | 说明 |
| --- | --- |
| `实测报告-今日情绪特调.md` | 逐帧体验记录：19.3 秒录屏时间线、做得好的地方、发现的问题 / 可乘之机、与《情绪汽水铺》的体验对照、可落地借鉴（P0–P2）与对矩阵的启示 |
| `demo_611209.mp4` | 作者帖内演示视频快照（19.3 秒，576×1280，HEVC/AAC，872 KB） |
| `frames/` | 录屏关键帧与联系表：`f_0.3.png` / `f_2.8.png` / `f_7.2.png` / `f_9.8.png` / `f_16.0.png` / `f_18.4.png`、`card_results_2fps.png`、`card_zoom_0.3.png`、`landing_zoom_7.2.png`、`poster_zoom.png` |

## 实测方式与限制

- 帖内二维码已解码为抖音兴趣卡深链，但当时真机未安装抖音 App，无法拉起实时卡片；Windows 仅有抖音开发者工具。
- 因此「实测」= 逐帧回放作者 19.3 秒真机录屏，并结合帖子原文、发布截图与二维码信息交叉核对；涉及「疑似问题」的判断均为视频观察。

## 关联（同属 `Douyin-InterestCard/`，不在本仓库内）

- `../竞品调研-用TRAE做兴趣卡-2026-12-19.md` + `../数据附录-用TRAE做兴趣卡标签249帖-2026-12-19.tsv`：249 帖全景调研原始数据
- `../Douyin-InterestCard-EmotionSoda`：《情绪汽水铺》交付包（策划 / 原型 / 待部署工程 / 发布物料 / 执行报告，`06-V2优化说明.md` 即依据本次实测）
- `../soda-shop`：《情绪汽水铺》官方兴趣卡工程工作区（已上线 V1.0.0）