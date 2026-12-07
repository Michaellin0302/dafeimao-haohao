# 大肥猫好好 🐱

一只住在 macOS 菜单栏上的**卡通金渐层**桌面宠物。陪你上班，每小时提醒你喝水，
到点催你下班打卡，待办事项它帮你记着、到点喊你 —— 数据全在本地，下载即用。

- 项目介绍页（在线版）：<https://midodo.tech/play/haohao/>
- 下载 macOS 版（Apple Silicon）：<https://midodo.tech/downloads/DaFeiMao-HaoHao-1.1.0-AppleSilicon.dmg>
  （也可在本仓库 [Releases](../../releases) 页下载）

## 它会什么

| 功能 | 说明 |
|---|---|
| 桌面陪伴 | 无边框置顶小窗，拖拽、右键换动作；待机呼吸眨眼，偶尔自己洗脸、巡逻 |
| 视线追踪 | Codex Pets v2 精灵自带 16 方向视线，鼠标移到哪眼睛跟到哪 |
| 健康提醒 | 每小时一句暖心话（喝水 / 伸懒腰 / 洗手间…），间隔可调、填 0 关闭 |
| 待办提醒 | 本地待办清单，未完成事项按设定间隔弹金色气泡「别忘啦：xxx」 |
| 上下班打卡 | 自定义上下班时间，到点弹温馨气泡 |
| 多语言 | 简中 / 繁中 / EN / 日 / 西 / 法 |

## 目录结构

```
site/            项目介绍页（纯静态 HTML/CSS/JS，部署于 midodo.tech/test/）
  index.html
  assets/        干净的 PNG 小猫素材（截取自精灵图）
```

## 技术背景

宿主框架 Electron 44，基于开源桌宠宿主 [Petex](https://github.com/iebb/petex)（MIT）二次定制：
新增待办 / 健康提醒 / 上下班打卡三组提醒系统并集中到设置页，删除内置示例宠物，精简界面，全量更名（6 语言）。
猫咪形象「金渐层（午餐肉）」来自 [codexpet.top](https://codexpet.top) 图鉴（作者 @huanchu0213-ui），
素材许可 **CC BY-NC 4.0**，仅限个人娱乐使用。

## 验证

- 项目自带测试套件 40/40 通过；渲染进程 0 报错；提醒链路实机验证通过。
- 安装包 SHA256（v1.1.0 arm64 DMG）：
  `e5ef191d7c58521c6354ebc337448418f70b925245f688bf50e85f67e3d9a9e6`
