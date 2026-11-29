# Git 与 GitHub 上传教程（ROS 2 学习仓库专用）

> 最后更新：2026-11-29
> 适用对象：茹亚宸，跟学鱼香 ROS 2 课程，工作空间按章节组织（`~/ros2-learning/chaptX/chaptX_ws/`）
> 你的环境：Ubuntu 侧开发（ROS 2 Jazzy），GitHub 保管源码，Windows 侧只看文档
> 这份文档是本次对话的完整沉淀，按"概念 → 首次上传 → 日常使用 → 排错"组织

---

## 一、先搞懂三个概念

### 1.1 源码 vs 编译产物（决定了哪些文件该上传）

```
src/ 里的 .py / .cpp 源码        →  你写的，Git 保管，删了就真没了
build/ install/ log/ 编译产物    →  colcon build 生成的"成品"，删了随时能重新生成
```

- 编译产物**不是垃圾**，它是你程序的可执行部分：`install/` 是 `ros2 run` 能找到你节点的原因，`source install/setup.bash` 加载的就是它。
- 但它**不能上传**：① 里面记录的是绝对路径，换台机器就失效；② 体积大；③ 别人 clone 后一条 `colcon build` 就能自己生成。
- **推论**：删除编译产物后想再运行节点，就必须重新编译。上传只看源码，和编不编译无关。

| 内容 | 传不传 |
|------|--------|
| `package.xml`、`CMakeLists.txt` / `setup.py` | ✅ 包的"身份证"，别人靠它编译 |
| `src/`、`launch/`、`config/`、`urdf/`、`msg/` | ✅ 全部劳动成果 |
| `README.md`、学习笔记（如 `have*.txt`） | ✅ 学习痕迹，面试官会看 |
| `build/`、`install/`、`log/` | ❌ 随时重新生成 |
| `__pycache__/`、`*.pyc` | ❌ Python 缓存 |
| `.vscode/`、`.idea/` | ❌ 个人编辑器配置 |

### 1.2 仓库根目录在哪（不必是工作空间）

Git 仓库 = 你想统一管理的代码集合的最外层。你的结构是按章学习：

```
~/ros2-learning/            ← Git 仓库根（GitHub 上看到的就是这个）
├── .gitignore
├── README.md
├── chapt1/
│   └── chapt1_ws/          ← 第 1 章工作空间（注意嵌套了一层）
│       └── src/...
├── chapt2/
│   └── chapt2_ws/
│       └── src/...
└── chapt3/                 ← 学完一章搬进来一章
```

### 1.3 `.gitignore` 怎么写（关键：`*/` 和 `**/` 的区别）

- `*/build/` 只匹配"**一层**目录下的 build"（如 `chapt2/build`）；
- 你的工作空间嵌套在 `chapt2/chapt2_ws/build`，**两层深**，必须用 `**/`（匹配任意深度）。

你仓库根目录的 `.gitignore` 最终版：

```gitignore
# colcon 编译产物（任意层级的工作空间都覆盖）
**/build/
**/install/
**/log/

# Python 缓存
**/__pycache__/
*.pyc

# 编辑器本地配置
.vscode/
.idea/
```

（如果你决定不上传 `have*.txt` 笔记，就再加一行 `have*.txt`；想传就不用管。）

---

## 二、首次上传完整流程

> 前提：`~/ros2-learning` 已建好，章节文件夹已搬入，编译产物已删
> （`rm -rf ~/ros2-learning/chapt*/chapt*/build install log`，产物删了不影响上传）

### 2.1 初始化并提交

```bash
cd ~/ros2-learning
git init
git add .gitignore README.md chapt1 chapt2
git status        # ★ 命令行习惯：commit 前必看！确认无 build/install/log 字样
git commit -m "init: fishros ROS2 course chapters 1-2"
```

**如果 add 完发现产物混进来了**（已踩过的坑），三步救回：

```bash
cat > .gitignore << 'EOF'
（把 1.3 节的内容粘进来）
EOF
git reset                 # 全部撤出暂存区（文件还在磁盘，只是撤回登记）
git add .gitignore README.md chapt1 chapt2
git status                # 再检查一遍
```

**如果已经 commit 甚至 push 过了才修复**：

```bash
git rm -r --cached .      # 把缓存区里的文件按新 .gitignore 重新整理
git add .
git status
git commit -m "fix: remove build artifacts from tracking"
git push
```

### 2.2 配置 GitHub SSH key（一次性）

```bash
ssh-keygen -t ed25519 -C "你的邮箱"    # 一路回车
cat ~/.ssh/id_ed25519.pub              # 复制输出的全部内容
```

网页操作：GitHub → 头像 → Settings → SSH and GPG keys → New SSH key → 粘贴 → Add。

验证：`ssh -T git@github.com`，看到 `successfully authenticated` 即通。

### 2.3 建远程仓库并推送

网页操作：GitHub 首页 → **New repository**：

- 名字：`ros2-learning`
- 选 **Public**（公开仓库才能直接写进简历）
- **不要勾选** "Add a README" 等任何初始化选项（否则远端有历史，会和本地冲突）

命令行：

```bash
git remote add origin git@github.com:你的GitHub用户名/ros2-learning.git
git branch -M main
git push -u origin main
```

**验证**：刷新 GitHub 仓库页面，能看到 chapt1/chapt2 且无 build/log 文件，即成功。

---

## 三、日常使用：三连命令

以后每学完一节、写完代码：

```bash
cd ~/ros2-learning
git add .
git commit -m "add talker/listener for topic lesson"   # 英文短句说清做了什么
git push
```

学完新章节要纳入仓库时：

```bash
# 1. 把章节搬进来，删掉编译产物
mv ~/chapt3 ~/ros2-learning/
rm -rf ~/ros2-learning/chapt3/chapt3_ws/build install log

# 2. 三连
cd ~/ros2-learning
git add chapt3
git commit -m "add chapter 3"
git push
```

**commit message 写法建议**：用英文短句动词开头，一节一提交，比如
`add topic publisher demo`、`add subscriber with qos change`。这份提交历史本身就是简历上的学习轨迹。

---

## 四、和 ROS 2 相关的配套知识

### 4.1 编译与运行（想跑节点时才需要）

```bash
cd ~/ros2-learning/chapt2/chapt2_ws     # 注意：你的工作空间嵌套了一层 _ws
source /opt/ros/jazzy/setup.bash        # 每个新终端先 source 系统环境
colcon build
source install/setup.bash               # 编译完 source 自己的产物，顺序：先系统后自己
ros2 run <包名> <节点名>
```

- **source 是什么**：把环境变量（`PATH`/`PYTHONPATH`/`LD_LIBRARY_PATH` 等）加载进当前终端，相当于"给终端发 ROS 2 门禁卡"。环境变量只在当前终端有效，所以**每个新终端都要重新刷卡**。
- **Jazzy 的路径是 `/opt/ros/jazzy/setup.bash`**（Humble 是 `/opt/ros/humble/...`，网上教程看到 humble 就替换成 jazzy，话题阶段的 API 完全一致）。
- **一劳永逸**：`echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc` 后新终端自动加载。

### 4.2 双系统怎么共享这份代码

**不共享同一个文件夹**（换行符 CRLF/LF、文件权限、编译产物路径三重坑），**用 GitHub 当桥梁**：

```bash
# Windows 侧（Git Bash）想看代码时
git clone git@github.com:你的用户名/ros2-learning.git
```

GitHub 主页本身就是简历的一部分，实习申请时可直接贴 `github.com/用户名/ros2-learning`。

---

## 五、常见报错速查

| 现象 | 原因 | 处理 |
|------|------|------|
| `git status` 里出现 build/install/log | `.gitignore` 没匹配到（嵌套目录要用 `**/`）或 add 在先 | 见 2.1 的救回流程 |
| `ssh -T` 认证失败 | key 没配好或复制不全 | 重新 `cat ~/.ssh/id_ed25519.pub` 全选复制（从 `ssh-ed25519` 到邮箱） |
| `push` 被拒 `rejected` | 远端仓库建时勾了初始化选项，两边历史不一致 | 把报错贴给专家，别直接 `--force` |
| `commit` 提示 `Please tell me who you are` | Git 还不知道你的身份 | `git config --global user.name "你的名字"` 和 `git config --global user.email "你的邮箱"` |
| `ros2: command not found` | 新终端没 source | `source /opt/ros/jazzy/setup.bash` |
| `ros2 run` 找不到自己的包 | 没编译或没 source install | 先 `colcon build`，再 `source install/setup.bash` |

---

## 六、本章收获（你已经掌握的）

- [x] 源码与编译产物的区别，为什么只上传源码
- [x] `.gitignore` 的 `*/` 与 `**/` 匹配层级差异
- [x] `git add → status 检查 → commit → push` 的标准流程与救回方法
- [x] SSH key 配置与远程仓库关联
- [x] `source` 的本质（环境变量加载）与 Jazzy 路径
- [x] 双系统经 GitHub 同步的正确姿势

*维护：ROS 2 开发专家。遇到本文未覆盖的报错，把终端输出原样发给专家。*
