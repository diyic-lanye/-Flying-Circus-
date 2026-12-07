[README.md](https://github.com/user-attachments/files/35984539/README.md)
# -Flying-Circus-# 空中综合竞技 FC（Flying Circus 同人）

> 一款用 **Godot 4** 制作的 3D 空中竞技同人小游戏，灵感来自《苍之彼方的四重奏》中的 Flying Circus。
> 穿上反重力靴，在 300 米见方的悬浮赛场里与对手争抢浮标、贴身缠斗。

![高空竞技](docs/screenshots/01-hero.jpg)
![冲刺](docs/screenshots/02-boost.jpg)

---

## 玩法简介

- **场地**：海面上空 30 米的四个悬浮浮标，顺时针编号 1→4，边长 300 米
- **赛制**：单局 **3 分钟**，得分高者获胜
- **得分**
  - 触碰浮标 **+1**（浮标被任意一方触碰后即"消耗"，另一人只能去抢下一个）
  - 贴到对手**后背** **+1**（无需按键，判定较宽松）
- **反弹**：触标 / 贴背得分时双方被弹开；第一条线上身体接触不弹开也不计分

### 抄近道限制

越过自己该触的目标浮标却没碰它（例如绕过 3 号标直飞 3-4 线）→ 判定「抄近道锁定」，
此时不能触碰目标浮标，**必须先与已触过标的对手身体触碰或航线交叉**才能解锁。

---

## 下载游玩

到 **[Releases](../../releases)** 页面下载 `FlyingCircus.exe`，双击即玩（Windows 10/11）。

> 单文件 exe，无需安装。想换上自己的 BGM：把 `bgm.ogg` 或 `bgm.mp3` 放到 exe 同目录即可。

## 操作

| 按键 | 动作 |
|---|---|
| 鼠标 / 方向键 | 转向 |
| W / S | 加速 / 减速 |
| Shift | 冲刺（消耗体力） |
| 空格 / Ctrl | 上升 / 下降 |
| A / D | 左右侧移 |
| **Q** | 技能：空中回弹（反向 30° 反弹，速度不变） |
| **E** | 技能：弧形加速（弧线冲刺，终点回到原瞄准线） |
| V | 第一 / 第三人称切换 |
| F11 | 全屏切换 |
| Esc | 暂停 / 回主菜单 |

---

## 从源码运行 / 构建

1. 安装 [Godot 4.4](https://godotengine.org/download)（标准版即可，不需要 .NET）
2. 用 Godot 打开 `game/project.godot`
3. 按 **F5** 直接运行
4. 导出：`项目 → 导出 → Windows Desktop`（首次需下载导出模板）

命令行导出（可选）：

```bash
godot --headless --path game --export-release "Windows Desktop" build/FlyingCircus.exe
```

## 项目结构

```
game/            Godot 工程
  scenes/        场景（比赛 / 菜单 / 角色 / 赛场）
  scripts/       脚本（飞行 / 规则 / AI / 音效 / 联机 / UI）
  assets/        着色器与程序化生成的贴图
  tests/         自动化测试（规则 41 项 + 流程 / 技能 / 联机自检）
docs/            设计文档、截图、发布指南
```

## 测试

```bash
# 规则引擎单元测试（41 项断言）
godot --headless --path game --script res://tests/test_rules.gd

# 流程冒烟测试
godot --headless --path game --quit-after 100000 res://tests/match_check.tscn
```

## 已知限制

- 联机为主机权威 + 位置同步（约 20Hz），无输入预测，异地高延迟下操作会有跟随感
- 联机模式不支持单方重开（会不同步），请回主菜单重新建房
- 渲染使用 Compatibility 后端，不支持体积雾 / SSAO 等高级效果

---

## 授权与声明

- **代码**：MIT License（见 [LICENSE](LICENSE)）
- **美术 / 音效 / 音乐**：全部由程序生成，未使用任何第三方素材
- **同人声明**：本项目是《苍之彼方的四重奏》(Aokana) 的非官方同人作品，
  与原作版权方无关联，**不用于商业用途**；未使用任何官方素材。
  相关名称与设定归其版权方所有。若版权方有异议，将立即下架。

## 致谢

- [Godot Engine](https://godotengine.org) —— 开源游戏引擎
- 所有规则灵感来自《苍之彼方的四重奏》

---

## English

A fan-made 3D aerial racing game inspired by *Flying Circus* from *Aokana*.
Built with **Godot 4**, single-file Windows build, LAN multiplayer over ENet.

- 3-minute matches, 4 floating buoys above the sea
- Score by touching buoys in order, or by slapping your opponent's back
- Two skills: reverse-bounce (Q) and curved dash (E)
- Local split-screen and LAN multiplayer
- All art/audio are procedurally generated; no third-party assets

Download the latest `FlyingCircus.exe` from **Releases**. Source runs with Godot 4.4
(open `game/project.godot`, press F5).

This is a **non-commercial fan project**, not affiliated with the original rights holders.
