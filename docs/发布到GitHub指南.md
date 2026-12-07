# 发布到 GitHub：小白完全指南

> 目标：把**源码**放上 GitHub，把 **exe** 放到 Releases 让别人下载。
> 全程用鼠标点，不用敲命令。

---

## 准备：先搞清楚传什么

| 内容 | 传不传 | 原因 |
|---|---|---|
| `game/`（游戏源码） | ✅ 传 | 只有约 3 MB |
| `docs/`（文档与截图） | ✅ 传 | 约 1 MB |
| `README.md` / `LICENSE` / `.gitignore` | ✅ 传 | 项目门面与授权 |
| `tools/`（Godot 引擎等） | ❌ 不传 | 3.3 GB，别人自己下载 Godot |
| `build/FlyingCircus.exe` | ❌ 不进仓库 | 94 MB，改用 Releases 发布 |

`.gitignore` 已经帮你写好这些规则了，你**不需要手动排除**。

---

## 第一步：注册 GitHub 账号

1. 打开 https://github.com
2. 点右上角 **Sign up**
3. 填邮箱 → 密码 → 用户名（英文，如 `fc-fan`）
4. 收邮件验证

> 用户名会成为网址的一部分：`github.com/你的用户名/仓库名`

---

## 第二步：安装 GitHub Desktop（图形界面，强烈推荐）

1. 打开 https://desktop.github.com
2. 下载 → 安装 → 打开
3. 点 **Sign in to GitHub.com**，用刚注册的账号登录

---

## 第三步：把项目加进去

1. 菜单 **File → Add local repository…**
2. 选择文件夹：`E:\fc-game`
3. 如果提示「这不是 Git 仓库」，点它给的 **create a repository** 链接
4. 确认后，左侧会出现 Changes 列表——**只会列出源码文件**，不会出现 tools 和 exe

> 如果看到几千个文件，说明 `.gitignore` 没生效，检查 `E:\fc-game\.gitignore` 是否存在。

---

## 第四步：第一次提交（Commit）

1. 左下角 Summary 填：`初始版本：FC 空中竞技 v1.0`
2. 点蓝色按钮 **Commit to main**

---

## 第五步：发布仓库（Publish）

1. 点上方 **Publish repository**
2. Name 填：`flying-circus`（或你喜欢的英文名）
3. **取消勾选 Keep this code private**（想公开就要取消）
4. 点 **Publish repository**

完成！仓库地址是 `https://github.com/你的用户名/flying-circus`

---

## 第六步：发布 exe（Releases）

1. 打开仓库网页
2. 右侧点 **Releases → Create a new release**
3. 填：
   - **Tag**：`v1.0`
   - **Title**：`FC 空中竞技 v1.0`
   - **描述**：把下面「发布说明模板」复制进去
4. 下方 **Attach binaries**：把 `E:\fc-game\build\FlyingCircus.exe` 和 `游玩说明.txt` 拖进去
5. 点 **Publish release**

> GitHub 单文件上限 2 GB，94 MB 完全没问题。
> 以后更新版本，重复第六步，Tag 改 `v1.1`、`v1.2` 即可。

---

## 发布说明模板（直接复制）

```markdown
## FC 空中竞技 v1.0

《苍之彼方的四重奏》Flying Circus 同人小游戏，Godot 4 制作。

### 玩法
- 3 分钟一局，抢 4 个悬浮浮标 + 贴对手后背得分
- 两个技能：Q 空中回弹 / E 弧形加速
- 支持本地双人分屏、局域网联机

### 操作
鼠标转向｜W/S 加速减速｜Shift 冲刺｜空格/Ctrl 升降｜A/D 侧移
Q 回弹｜E 弧形加速｜V 切换视角｜F11 全屏｜Esc 暂停

### 下载
下载 `FlyingCircus.exe`，双击即玩（Windows 10/11，无需安装）。
想换 BGM：把 bgm.ogg 放到 exe 同目录。

### 声明
非官方同人作品，不用于商业用途；所有美术/音效均为程序生成。
```

---

## 第七步（可选，但推荐）：让仓库更容易被搜到

在仓库首页右上角 **⚙️ Settings** 旁边有个 **About**，点编辑，填：

- **Description**：`Godot 4 制作的 3D 空中竞技同人游戏（Flying Circus）`
- **Topics**：`godot` `game` `godot4` `multiplayer` `3d` `anime` `fan-game`

---

## 以后更新版本怎么办

1. 改完代码后打开 GitHub Desktop
2. 左下角写一句这次改了什么 → **Commit to main**
3. 右上角 **Push origin**
4. web 上新建一个 Release（Tag 改成 v1.1）

---

## 常见问题

**Q：传上去发现 tools 也在里面？**
A：说明 `.gitignore` 没生效。在 GitHub Desktop 里看 Changes 列表，确认没有 `tools/`。

**Q：能不能把 exe 直接放进仓库？**
A：不推荐。94 MB 的二进制会让仓库变大且每次更新都存一份历史。用 Releases 是标准做法。

**Q：别人下载 exe 会被杀毒软件报毒吗？**
A：Godot 导出的 exe 偶尔会被误报（未签名）。可以说明「如被拦截请选择允许运行」，
或者以后买证书签名（小白阶段不需要）。

**Q：想改成中文仓库名？**
A：可以，但 URL 会有编码问题，建议仓库名用英文，标题用中文。

---

## 检查清单（发布前逐项打勾）

- [ ] GitHub 账号注册完成
- [ ] GitHub Desktop 登录成功
- [ ] `E:\fc-game` 已作为本地仓库添加
- [ ] Changes 里**没有** tools/ 和 build/*.exe
- [ ] 已 Commit 并 Publish（Public）
- [ ] 已创建 Release 并上传 FlyingCircus.exe
- [ ] 仓库 About 填了 Description 和 Topics
- [ ] 打开仓库页面，README 里的截图能正常显示