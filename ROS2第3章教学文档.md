# 《动手学ROS2》第 3 章精讲 —— 以你自己的代码为教材

> **适用环境**：Ubuntu 24.04 + ROS 2 Jazzy（所有 source 路径均为 `/opt/ros/jazzy/setup.bash`）
> **代码基线**：你的仓库 [github.com/ArchenRu/ros2-learning](https://github.com/ArchenRu/ros2-learning) 中 `chapt3/` 目录下的全部源码
> **写给你的话**：这份文档里的每一行代码都取自你自己的仓库。学完这份文档，你应该能回答：**"我抄的这 50 行代码里，每一行为什么存在？"**

---

## 0. 你在第 3 章到底写了什么（先看地图）

你仓库第 3 章的真实结构如下（注意：实际工作空间叫 `topic_ws`，不是 `chapt3_ws`，本文档统一按仓库真实路径写）：

```
~/ros2-learning/chapt3/
├── novel1.txt / novel2.txt / novel3.txt          # 小说文本，用 python http.server 提供下载
├── topic_ws/                                      # 工作空间 1：课堂示例
    └── src/                                       # 所有源码放这里
        ├── demo_python_topic/                     # Python 功能包：小说发布/订阅
        │   ├── demo_python_topic/
        │   │   ├── __init__.py
        │   │   ├── novel_pub_node.py              # ← 发布者节点（本章主角 1）
        │   │   └── novel_sub_node.py              # ← 订阅者节点（本章主角 2）
        │   ├── test/                              # 测试代码（暂时不用管）
        │   ├── package.xml
        │   ├── setup.cfg
        │   └── setup.py                           # ← Python 包的"总开关"
        └── demo_cpp_topic/                        # C++ 功能包：海龟控制
            ├── src/
            │   ├── turtle_circle.cpp              # ← 定时发速度，让海龟画圈（主角 3）
            │   └── turtle_control.cpp             # ← 订阅位姿 + P 控制器（主角 4）
            ├── CMakeLists.txt                     # ← C++ 包的"总开关"
            └── package.xml
```

后来你又提交了**话题综合练习**，相当于第 3 章的"毕业设计"：

```
~/ros2-learning/chapt3/topic_practice_ws/          # 工作空间 2：综合实战
    └── src/
        ├── status_interfaces/                     # ← 自定义消息包（主角 5）
        │   ├── msg/SystemStatus.msg               #    定义"系统状态"的数据格式
        │   ├── CMakeLists.txt
        │   └── package.xml
        ├── status_publisher/                      # Python 包：采集并发布（主角 6）
        │   ├── status_publisher/sys_status_pub.py
        │   ├── package.xml / setup.py / setup.cfg
        │   └── resource/
        └── status_display/                        # C++ 包：Qt 窗口显示（主角 7）
            ├── src/hello_qt.cpp                   #    Qt 入门 10 行（垫场节目）
            ├── src/sys_status_display.cpp
            ├── CMakeLists.txt
            └── package.xml
```

这 7 个源码文件 + 5 个包的构建配置，就是第 3 章从课堂示例到综合实战的全部内容，组成三条"话题链路"：

```
链路 A（Python · 小说朗读）
┌──────────────────┐   novel 话题    ┌──────────────────┐
│  novel_pub_node  │ ─────────────→ │  novel_sub_node  │ ──→ espeakng 朗读
│  (每5秒发一行)   │  String 消息    │  (回调收一行)    │
└──────────────────┘                 └──────────────────┘

链路 B（C++ · 海龟控制）
┌──────────────┐ /turtle1/pose ┌──────────────────┐ /turtle1/cmd_vel ┌────────────┐
│  turtlesim   │ ────────────→ │  turtle_control  │ ───────────────→ │  turtlesim │
│  (仿真器)    │  Pose 消息    │  (P控制器节点)    │  Twist 消息      │  (海龟动)  │
└──────────────┘  ~60次/秒     └──────────────────┘                  └────────────┘
                        turtle_circle 则绕过订阅，直接定时发 /turtle1/cmd_vel

链路 C（综合实战 · Python 发布 + 自定义消息 + C++/Qt 订阅）
┌─────────────────────┐  sys_status 话题   ┌──────────────────────┐
│  sys_status_pub     │ ────────────────→ │  sys_status_display  │ ──→ QLabel 窗口显示
│  (Python·psutil采集)│ SystemStatus 消息  │  (C++·Qt 界面)       │
└─────────────────────┘    每秒 1 条       └──────────────────────┘
          │                                        │
          └──────── status_interfaces ─────────────┘
              （自定义消息包：双方共享的"合同"）
```

一句话总结第 3 章：**把一个"程序"拆成多个"节点"，让它们用"话题"对话，而对话的语法由"功能包 + 工作空间"这套工程规则管理。** 下面逐层拆开。

---

## 1. 先建立总纲：一个 ROS 2 程序是怎么"跑起来"的

你只学过 C++/Python 语法，没写过真实项目，所以我们先用一张图把你写的每个 Python 节点从"敲下回车"到"窗口打印日志"的完整生命周期串起来。以 `novel_pub_node.py` 为例：

```
你在终端敲：ros2 run demo_python_topic novel_pub_node
   │
   ①  ros2 这个命令行工具，在环境变量指定的目录里找到
      install/demo_python_topic/lib/demo_python_topic/novel_pub_node
      —— 这是 setup.py 的 entry_points 自动生成的一个入口脚本
   │
   ②  Python 解释器启动，执行这个入口脚本
      → 它 import demo_python_topic.novel_pub_node → 找到 main 函数并调用
   │
   ③  main() 第一行：rclpy.init()
      → 初始化 ROS 2 全局运行环境（上下文、DDS 通信、信号处理）
   │
   ④  node = NovelPubNode('novel_pub')
      → 调用 __init__ → super().__init__() 把节点"注册"进 ROS
      → 创建发布者、定时器、参数
   │
   ⑤  rclpy.spin(node)
      → 进入事件循环（死循环！），反复检查："定时器到时间了吗？
        有新消息到达吗？" → 到了就调用你写的回调函数
   │
   ⑥  你按 Ctrl+C → 触发异常 → except 捕获 → finally 清理
      → destroy_node() 销毁节点，rclpy.shutdown() 关闭全局环境
      → 程序退出
```

**为什么需要这张图**：你困惑的 `rclpy.init`、`super().__init__()`、`spin()`、回调注册，全都在这张图的 ③④⑤ 步里。后面每一节就是把其中一步放大讲透。你现在写的 chapt2 的 `python_node.py`（你仓库 `chapt2/chapt2_ws/src/demo_python_pkg/demo_python_pkg/python_node.py`）就是这张图的最小版本——第 3 章你只是把第 ④ 步和第 ⑤ 步"加肉"了。

---

## 2. 工作空间与 colcon：为什么需要这层"套娃"

### 2.1 为什么需要它（先讲为什么，再讲怎么用）

设想没有工作空间的世界：你把代码直接放在家里目录，编译出来的可执行文件、Python 模块、配置文件散落一地。想跑 turtle_circle，系统去哪找？想删掉重编，删哪些？想同时保留"能跑的旧版"和"开发中的新版"呢？

工作空间的本质是**给"编译产物"一个隔离的家**：

- `src/` 放你写的源码（唯一需要 git 管理的东西，你的 `.gitignore` 里忽略了 `build/ install/ log/`，就是因为它们是"生成物"，随时可以重新生成）
- `build/` 编译的中间产物（C++ 的 .o 文件、CMake 缓存）
- `install/` **真正生效的成品**——可执行文件、Python 模块、环境钩子脚本
- `log/` 日志，出错时用来排查

类比 C++：`src → build → install` 就像 `.cpp → .o → 可执行文件`。你在 chapt1 用裸 CMake 时手动做过一遍（你的 `chapt1/CMakeLists.txt`），colcon 只是把这些步骤**批量、并行、跨多个包**地自动化了，还额外帮你管理"环境变量注册"这步（见 2.3）。

### 2.2 colcon build 时发生了什么

```bash
cd ~/ros2-learning/chapt3/topic_ws
source /opt/ros/jazzy/setup.bash      # 先拿到 ROS 自带的 200+ 个包
colcon build
```

colcon 扫描 `src/` 下每个包的 `package.xml`，发现 `build_type` 是 `ament_python`（demo_python_topic）就走 Python 安装流程，是 `ament_cmake`（demo_cpp_topic）就走 CMake 流程。构建完，`install/` 下会出现：

```
install/
├── demo_cpp_topic/
│   └── lib/demo_cpp_topic/
│       ├── turtle_circle      # 编译出的 C++ 可执行文件
│       └── turtle_control
└── demo_python_topic/
    ├── lib/demo_python_topic/
    │   ├── novel_pub_node     # entry_points 生成的入口脚本
    │   └── novel_sub_node
    └── lib/python3.12/site-packages/
        └── demo_python_topic/ # 你的 Python 模块被复制/链接到这里
```

### 2.3 source 的本质：不是"激活"，是"改环境变量"

`source install/setup.bash` 做的事，本质是把 `install/` 下每个包的路径**追加进几个环境变量**：

| 环境变量 | 作用 | 对你的代码的影响 |
|---|---|---|
| `AMENT_PREFIX_PATH` | ROS 包的"户口簿" | `ros2 run demo_cpp_topic turtle_control` 就是挨个翻这个变量里的目录找 `lib/demo_cpp_topic/` |
| `PYTHONPATH` | Python 的模块搜索路径 | `import rclpy`、`from demo_python_topic.xxx import ...` 能找到 |
| `PATH`（间接） | 可执行文件搜索路径 | 入口脚本可被直接定位 |

**🧪 验证实验 2-1：亲眼看到环境变量的变化**

```bash
# 终端里执行（注意每开一个新终端都要重新 source！）
echo $AMENT_PREFIX_PATH                                  # 先看：只有 /opt/ros/jazzy
cd ~/ros2-learning/chapt3/topic_ws && source install/setup.bash
echo $AMENT_PREFIX_PATH        # 预期：变成 .../topic_ws/install/demo_python_topic:/opt/ros/jazzy
which novel_pub_node           # 预期：报错 not found（入口脚本不在 PATH，在 lib 下）
ls install/demo_python_topic/lib/demo_python_topic/       # 预期：看到 novel_pub_node novel_sub_node
```

- **预期现象**：source 前后 `AMENT_PREFIX_PATH` 前面多出了你的两个包的 install 路径。
- **现象说明什么**：`source` 没有魔法，它只是改了几个环境变量。这也解释了"为什么新开终端找不到包"——环境变量是**每个终端窗口独立的**，关了就没了。

**🧪 验证实验 2-2：不 source 会怎样**

```bash
# 新开一个终端，故意不 source install/setup.bash，只 source ROS 本体
source /opt/ros/jazzy/setup.bash
ros2 run demo_python_topic novel_pub_node
# 预期：报错 "Package 'demo_python_topic' not found"
# 现象说明：ros2 run 是靠 AMENT_PREFIX_PATH 找包的，你的包没注册进去就等于不存在
```

**小技巧（建议你立刻用上）**：以后编译加 `--symlink-install`：

```bash
colcon build --symlink-install
```

它让 install 里的 Python 文件变成指向 `src/` 的软链接——你改完 `.py` 保存即可生效，**不用重新 colcon build**（C++ 文件仍然必须重编）。省大量时间。

---

## 3. Python 功能包解剖：setup.py 到底在干什么

### 3.1 为什么需要 setup.py（先讲为什么）

问题：`ros2 run demo_python_topic novel_pub_node` 这条命令，ROS 怎么知道要执行你 `novel_pub_node.py` 里的 `main()`？

普通 Python 项目里，你会 `python3 novel_pub_node.py` 手动跑。但 ROS 的玩法是"按包名 + 可执行名"启动。要支持这种玩法，就必须有**一个文件告诉构建系统：这个包叫什么、代码在哪、哪些函数能当命令行入口**。这个文件就是 `setup.py`。它和 `package.xml`、`setup.cfg`、`resource/` 分工如下：

```
demo_python_topic/
├── package.xml        # 给 ROS 看的"身份证"：包名、依赖（rclpy、example_interfaces）
├── setup.py           # 给 Python 打包工具 setuptools 看的：代码怎么安装、入口是谁
├── setup.cfg          # 安装细节微调：入口脚本装到哪个子目录
├── resource/
│   └── demo_python_topic   # 空文件！作用是"占位标记"，见 3.3
├── demo_python_topic/      # ← 真正的 Python 包（有 __init__.py 的目录）
└── test/                   # 单元测试
```

### 3.2 setup.py 逐行精讲

你仓库的 `chapt3/topic_ws/src/demo_python_topic/setup.py`：

```python
from setuptools import find_packages, setup

package_name = 'demo_python_topic'

setup(
    name=package_name,                        # 包名，必须和目录名、package.xml 里的一致
    version='0.0.0',                          # 版本号
    packages=find_packages(exclude=['test']),  # 自动发现所有含 __init__.py 的目录
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),    # 注册进 ROS 的"包索引"
        ('share/' + package_name, ['package.xml']),  # package.xml 也装进 install
    ],
    install_requires=['setuptools', 'requests'],  # pip 层面的依赖（你的 novel_pub_node 用到了 requests）
    zip_safe=True,
    maintainer='archen-ru',
    maintainer_email='archen-ru@todo.todo',
    description='TODO: Package description',
    license='Apache-2.0',
    extras_require={
        'test': ['pytest'],
    },
    entry_points={
        'console_scripts': [
            'novel_pub_node=demo_python_topic.novel_pub_node:main',
            'novel_sub_node=demo_python_topic.novel_sub_node:main',
        ],
    },
)
```

**关键行逐个拆**：

**`packages=find_packages(exclude=['test'])`** —— `find_packages` 扫描本目录，把所有"含有 `__init__.py` 的文件夹"当作 Python 包收集进来。所以它找到的是 `demo_python_topic/`（内层），而不是 `test/`。**删掉 `__init__.py` 会怎样**：`find_packages` 就不认这个目录了，`colcon build` 后 install 里根本没有你的模块，`ros2 run` 直接找不到入口。`__init__.py` 的作用：① 声明"这是个包"（Python 3 有命名空间包的例外，但 ROS 打包体系仍需要它）；② 执行包级初始化代码（你的 `__init__.py` 是空的，完全没问题）。

**`data_files` 两行** —— 这两行是"Python 包"和"ROS 包"的缝合线。第一行把空的 `resource/demo_python_topic` 文件安装到 `share/ament_index/resource_index/packages/` 下。ROS 靠**这个文件的存在**来认定"哦，demo_python_topic 是一个 ROS 包"。删掉会怎样：`ros2 pkg list` 里没有你，部分 ros2 工具链不认这个包。第二行把 `package.xml` 复制进 install——ROS 工具（比如 `ros2 pkg` 查依赖）读的是 install 里这份。

**`entry_points → console_scripts`（全文档最重要的一行）** —— 语法是 `命令名=模块路径:函数名`：

```
novel_pub_node = demo_python_topic.novel_pub_node : main
   ↑                  ↑                              ↑
ros2 run 后面的     import 哪个 .py 文件            执行哪个函数
第二个参数
```

装完后 setuptools 会**替你生成**一个可执行脚本 `install/.../lib/demo_python_topic/novel_pub_node`，内容大致是：

```python
from demo_python_topic.novel_pub_node import main
main()
```

这就是 1 节总纲图里第 ①② 步的真身。**🧪 验证实验 3-1：亲眼看这个生成的脚本**

```bash
cat ~/ros2-learning/chapt3/topic_ws/install/demo_python_topic/lib/demo_python_topic/novel_pub_node
```

- **预期现象**：看到一小段 Python 代码，核心就是 `import ... main()`（外加 setuptools 的加载逻辑）。
- **现象说明**：`ros2 run` 不是魔法，它执行的就是这个几行的"转发脚本"。你以后写 C++ 时对比一下：C++ 的"入口"是真编译出来的二进制，Python 的"入口"是个生成的脚本。

**🧪 验证实验 3-2：改入口名，理解绑定关系**

把 setup.py 里 `'novel_pub_node=...'` 改成 `'novel_publisher=...'`，然后：

```bash
cd ~/ros2-learning/chapt3/topic_ws && colcon build --symlink-install && source install/setup.bash
ros2 run demo_python_topic novel_publisher    # 预期：正常启动（日志输出"novel_pub,启动！"）
ros2 run demo_python_topic novel_pub_node     # 预期：报错 No executable found
```

- **现象说明**：命令名和函数/文件名没有任何必然联系，全部由 `entry_points` 这一行绑定。注意：**改 setup.py 必须重新 colcon build**（入口脚本要重新生成），即使你用了 `--symlink-install`。

### 3.3 package.xml：ROS 眼里的你

`package.xml` 是给 ROS 生态看的身份证，最关键的几行：

```xml
<name>demo_python_topic</name>
<depend>rclpy</depend>                          <!-- 代码里 import rclpy → 声明依赖 -->
<depend>example_interfaces</depend>             <!-- 你用它的 String 消息 -->
<exec_depend>python3-requests</exec_depend>     <!-- 运行时才需要的依赖（apt 包名） -->
<export><build_type>ament_python</build_type></export>  <!-- 告诉 colcon：用 Python 流程装我 -->
```

**谁在读它**：colcon build（决定构建方式）、`ros2 pkg` 工具、以及未来的依赖检查工具（rosdep）。**删掉 `example_interfaces` 依赖会怎样**：本机大概率还能跑（因为别的 ROS 包把它带进来了），但换一台机器、或用 rosdep 装依赖时就会缺——这是"能跑 ≠ 写对了"的典型例子，工程上要养成"用了什么就声明什么"的习惯。

### 3.4 setup.cfg：一句话讲完

```ini
[develop]
script_dir=$base/lib/demo_python_topic
[install]
install_scripts=$base/lib/demo_python_topic
```

它只是把入口脚本的安装目录固定到 `lib/<包名>/`——这是 ROS 的约定位置，`ros2 run` 会来这里找。**别改它**，新建包时照抄即可。

---

## 4. 节点与 Node 类：为什么必须继承？

### 4.1 你其实早就写过继承了——从 chapt2 说起

看你自己在 chapt2 写的代码（`chapt2/chapt2_ws/src/demo_python_pkg/demo_python_pkg/writer_node.py`）：

```python
from demo_python_pkg.person_node import PersonNode, rclpy

class WriterNode(PersonNode):          # WriterNode 继承 PersonNode
    def __init__(self, node_name, name, age, book):
        super().__init__(node_name, name, age)   # PersonNode 又继承 Node
        self.book = book
```

你已经在不知不觉中写了一条**三层继承链**：`WriterNode → PersonNode → Node`。第 3 章的 `NovelPubNode(Node)` 只是这条链的简化版。所以"为什么继承 Node"这个问题，可以翻译成你熟悉的 OOP 语言：

**Node 是一个"半成品基类"**。它实现了：节点名管理、日志器、参数服务器接口、创建发布者/订阅者/定时器的工厂方法、以及"被事件循环调度"所需的一切内部状态。**没实现的**是"你的节点到底干什么事"——这正是你子类里 `__init__` 和回调函数要填的空。这就是**模板方法模式**的思路：基类定骨架，子类填肉。

用你懂的 C++ 概念类比：`Node` 像一个带虚函数槽位的框架基类：

```cpp
// 概念类比（非真实代码）
class Node {                    // rclpy 的 Node
public:
    Logger get_logger();
    Publisher create_publisher(...);
    Timer create_timer(...);
    virtual void on_timer() {}   // ← 框架预留的"空位"，等你来填
};
class NovelPubNode : public Node {
    void on_timer() override {   // ← 你填的肉
        publisher.publish(msg);
    }
};
```

rclpy 的真实做法是"组合式回调"（你把 `timer_callback` 函数注册给 `create_timer`），但本质相同：**你把代码交给框架，框架在合适的时机替你调用**。这在软件工程里叫**控制反转（IoC）**——普通作业是你写 main 调函数，ROS 是你写函数、main（spin 循环）归框架管。

> **诚实补充**（对你理解 OOP 有好处）：rclpy 里"继承"并不是语法上必须的——rclpy 的方法都是 public 的，你理论上可以 `self.node = Node('x')` 组合使用。但课程/社区统一用继承，因为：① 你可以直接 `self.get_logger()` 而不是 `self.node.get_logger()`；② 语义清晰——你的类**就是一个**节点，而不是"持有一个节点"。理解这层区分，比背"必须继承"重要。

### 4.2 novel_pub_node.py 逐行精讲（本章主角 1）

文件：`chapt3/topic_ws/src/demo_python_topic/demo_python_topic/novel_pub_node.py`

先看你代码的原貌（保持原样引用）：

```python
from queue import Queue

from example_interfaces.msg import String
import rclpy
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node
import requests


class NovelPubNode(Node):
    def __init__(self, node_name):
        super().__init__(node_name)
        self.get_logger().info(f'{node_name},启动！')
        self.novels_queue_ = Queue()
        self.novel_publisher_ = self.create_publisher(String, 'novel', 10)
        self.create_timer(5, self.timer_callback)
        self.declare_parameter(
            'novel_source', 'http://127.0.0.1:8000/novel1.txt')

    def timer_callback(self):
        if self.novels_queue_.qsize() > 0:
            line = self.novels_queue_.get()
            msg = String()
            msg.data = line
            self.novel_publisher_.publish(msg)
            self.get_logger().info(f'发布了：{msg}')

    def download(self, source):
        if not source.startswith(('http://', 'https://')):
            raise ValueError(f'小说地址必须是 HTTP URL：{source}')
        response = requests.get(source, timeout=10)
        response.raise_for_status()
        response.encoding = response.apparent_encoding or 'utf-8'
        text = response.text
        self.get_logger().info(f'下载{source},{len(text)}')
        for line in text.splitlines():
            self.novels_queue_.put(line)


def main():
    rclpy.init()
    node = NovelPubNode('novel_pub')
    try:
        source = node.get_parameter('novel_source').value
        node.download(source)
        rclpy.spin(node)
    except (KeyboardInterrupt, ExternalShutdownException):
        return
    except (ValueError, requests.RequestException) as exc:
        node.get_logger().error(f'小说加载失败：{exc}')
    finally:
        node.destroy_node()
        if rclpy.ok():
            rclpy.shutdown()
```

#### 导入区逐行

| 代码行 | 在做什么 | 谁在用它 | 删掉会怎样 |
|---|---|---|---|
| `from queue import Queue` | 导入线程安全的队列 | `__init__`（建队列）、`download`（塞数据）、`timer_callback`（取数据） | `NameError: Queue`，程序起不来 |
| `from example_interfaces.msg import String` | 导入话题上跑的消息类型 | `create_publisher(String,...)`、`timer_callback` 里 `msg = String()` | NameError。**注意：消息类型是"话题的语法"**，发布/订阅双方必须 import 同一个 |
| `import rclpy` | 导入 ROS 2 的 Python 客户端库 | `rclpy.init/spin/ok/shutdown` | NameError，起不来 |
| `from rclpy.executors import ExternalShutdownException` | 导入"外部关闭"异常类型 | `main` 的 except 分支 | 程序能跑，但 **Ctrl+C 时会打一屏 traceback**（Jazzy 下 Ctrl+C 会抛这个异常） |
| `from rclpy.node import Node` | 导入节点基类 | `class NovelPubNode(Node)` | 类定义直接 NameError |
| `import requests` | HTTP 库（非 ROS，普通 pip 包） | `download` 里发 GET 请求 | NameError；且 `main` 的 `except requests.RequestException` 也炸 |

#### `__init__` 逐行（这里是"节点装配车间"）

| 代码行 | 在做什么 | 谁在调用它 | 删掉会怎样 |
|---|---|---|---|
| `def __init__(self, node_name):` | 构造函数，node_name 由 main 传入 `'novel_pub'` | Python 在 `NovelPubNode('novel_pub')` 时自动调用 | —— |
| `super().__init__(node_name)` | **把节点名交给 Node 基类完成注册**：分配内部句柄、生成 logger、向 DDS 声明这个节点的存在 | 你（子类构造）调用基类构造 | 下一行 `get_logger()` 立刻崩（Node 内部没初始化），报类似 `AttributeError/RuntimeError`。**这是初学最常见错误** |
| `self.get_logger().info(...)` | 打日志。注意：不走 `print`，走 ROS 日志系统（带颜色、时间戳、节点名前缀，`ros2 run` 时统一管理） | 你主动调用 | 只是没这行输出，无影响 |
| `self.novels_queue_ = Queue()` | 建一个"小说暂存仓库"：download 一次性塞入几百行，timer_callback 每 5 秒取一行——**用队列把"下载速度"和"发布速度"解耦** | `download` 写、`timer_callback` 读 | `AttributeError`，回调崩 |
| `self.novel_publisher_ = self.create_publisher(String, 'novel', 10)` | **创建发布者**。三个参数：消息类型 String、话题名 'novel'（就是"频道名"）、QoS 深度 10（6 节详讲）。返回发布者对象，**必须存成成员变量**保命 | 基类 Node 的工厂方法；被 `timer_callback` 使用 | 回调里 NameError。**细节坑**：如果你写 `self.create_publisher(...)` 但不赋值给 self.xxx，Python 的垃圾回收可能回收这个发布者对象，发布会莫名失效——ROS Python 的经典坑 |
| `self.create_timer(5, self.timer_callback)` | **注册定时回调**：告诉框架"每 5 秒替我调用一次 timer_callback"。注意**只注册，不执行**——真正执行要等 spin 转起来（第 5 节） | 基类工厂方法；执行者是 spin 里的执行器 | 没人发布小说，程序安静挂着 |
| `self.declare_parameter('novel_source', 'http://...')` | 向参数服务器声明一个参数，带默认值。之后可用命令行 `--param novel_source:=xxx` 覆盖 | `main` 里 `get_parameter` 读取 | `main` 里 `get_parameter` 抛 `ParameterNotDeclaredException` |

**注意一个细节**：你这里 `create_timer` 的返回值没有存成 `self.xxx_timer_`（turtle_circle.cpp 里存了 `timer_`）。在 rclpy 里定时器对象被框架持有引用，不存也能跑；但存下来是好习惯（将来想 `timer.cancel()` 停表时有抓手）。

#### `timer_callback` 逐行（这里是"被框架调用的肉"）

| 代码行 | 在做什么 | 谁在调用 | 删掉会怎样 |
|---|---|---|---|
| `def timer_callback(self):` | 定义回调函数本体 | **rclpy 的执行器（executor），每 5 秒一次**——不是你任何一行代码显式调用它！ | create_timer 注册时引用它，删了定义就 NameError |
| `if self.novels_queue_.qsize() > 0:` | 队列空就不发（小说读完了保持安静） | — | 队列空时 `get()` 会**阻塞卡死整个节点**（Queue.get 默认无限等待），定时器、信号全失效——这个 if 是保命逻辑 |
| `line = self.novels_queue_.get()` | 从仓库取一行 | — | 无 line 可发 |
| `msg = String()` | **新建消息对象**。注意 String 不是"字符串"，是一个只有 `.data` 字段的结构体 | — | NameError |
| `msg.data = line` | 填充消息负载 | — | 发布的是空字符串，订阅端"朗读空行" |
| `self.novel_publisher_.publish(msg)` | **把消息发上 'novel' 话题**。从这行之后，控制权离开你的代码，进入 DDS 通信层（第 6 节拆） | — | 订阅节点永远收不到，`ros2 topic echo novel` 也空 |
| `self.get_logger().info(f'发布了：{msg}')` | 打印日志确认 | — | 无影响，但删了你就瞎了 |

#### `download` 逐行（这是普通 Python，不涉及 ROS）

这个方法是"业务逻辑"，和 ROS 无关——**这正是 ROS 节点编程的好示范：通信骨架归框架，业务归你自己**。几行值得注意：`raise ValueError` 让 main 的 except 能接住并打出友好错误；`response.encoding = response.apparent_encoding or 'utf-8'` 是解决中文乱码（requests 自动探测编码，探测不到回退 utf-8）；`timeout=10` 防止网络卡死时线程永久挂起。它被 `main` 在 spin **之前**同步调用——意味着下载完成前节点不响应任何事件（对本程序无所谓，下载很快）。

#### `main` 逐行（总指挥）

| 代码行 | 在做什么 | 删掉会怎样 |
|---|---|---|
| `rclpy.init()` | **初始化全局 ROS 环境**：创建全局 Context、初始化底层 DDS（Jazzy 默认 Fast DDS）、注册 SIGINT 信号处理器（为 Ctrl+C 做准备）。**一个进程只能调一次** | 后面所有 rclpy 调用抛 `NotInitializedException` |
| `node = NovelPubNode('novel_pub')` | 构造节点（触发 4.2 那一整节） | 无节点可 spin |
| `source = node.get_parameter(...).value` | 读参数（可用命令行覆盖，见实验 4-1） | 用不了参数化功能 |
| `node.download(source)` | 下载小说塞满队列 | 队列永远空，timer_callback 的 if 永远不成立——**程序"正常"运行但一行都不发**（这个"静默失败"值得记住：没有报错 ≠ 在干活） |
| `rclpy.spin(node)` | **进入事件循环，从此 main 的执行流停在这行**（详见第 5 节）。Ctrl+C 或 shutdown 之前不返回 | `__init__` 只执行一次就退出进程——**发布者创建完程序就结束，一条消息都发不出去** |
| `except (KeyboardInterrupt, ExternalShutdownException): return` | **优雅退出**：Jazzy 下你按 Ctrl+C，信号处理器关闭上下文，spin 抛出异常（不同版本抛 KeyboardInterrupt 或 ExternalShutdownException，所以两个都接住最稳——**你这行写得完全正确，是 Jazzy 的标准写法**） | 去掉就打 traceback（你另一个节点 novel_sub_node 就有这个问题，见第 9 节） |
| `except (ValueError, requests.RequestException) as exc:` | 接住"小说地址非法/网络失败"，打成 ROS 错误日志 | 下载失败时打裸 traceback，不友好 |
| `finally:` 块 | **无论怎么退出都执行**：`destroy_node()` 释放节点资源（销毁发布者、定时器、向 DDS 注销）；`rclpy.shutdown()` 关闭全局环境。`if rclpy.ok():` 防止重复关闭 | 短期看不出问题，长期看是资源泄漏 + 下次同进程初始化可能报错的习惯问题 |

**🧪 验证实验 4-1：参数系统真的能用**

```bash
# 先把小说文件用 http 服务起来（另开终端，保持运行）
cd ~/ros2-learning/chapt3 && python3 -m http.server 8000
# 用参数覆盖默认值，读第二本小说
ros2 run demo_python_topic novel_pub_node --ros-args -p novel_source:=http://127.0.0.1:8000/novel2.txt
```

- **预期现象**：日志里"下载http://127.0.0.1:8000/novel2.txt,xxx"（长度和 novel1 不同），发布的内容换成第二本。
- **现象说明**：`declare_parameter` 声明的参数可以被 `-p 参数名:=值` 在启动时覆盖——这就是"把配置写死在代码里"和"参数化"的差距，实盘项目里大量用。

**🧪 验证实验 4-2：删掉 super().__init__() 亲眼看崩**

把 `super().__init__(node_name)` 这一行注释掉，`colcon build --symlink-install` 后运行（用 --symlink-install 的好处：改 .py 不用重新 build，直接跑）：

- **预期现象**：程序立刻崩溃，报 `AttributeError`（或 RuntimeError），提示 Node 相关属性不存在——崩在下一行 `get_logger()`。
- **现象说明**：子类 `__init__` 只是"你的装配代码"；基类构造才是"真正把节点立起来"的步骤。Python 不会自动帮你调基类构造（C++ 会自动调默认构造，Python 必须显式 `super().__init__()`——两门语言的重要差异）。

**🧪 验证实验 4-3：换节点名，用 ROS 工具看到它**

```bash
ros2 run demo_python_topic novel_pub_node &     # 后台跑起来
ros2 node list                                   # 预期：/novel_pub（还有 /turtlesim 等其他在跑的）
ros2 node info /novel_pub                        # 预期：看到 Publishers: novel [example_interfaces/msg/String]
kill %1                                          # 收掉后台任务
```

- **现象说明**：`main` 里传的字符串 `'novel_pub'` 通过 `super().__init__(node_name)` 变成了全网唯一的节点 ID——ROS 的可视化/调试工具全靠它认节点。**同名的两个节点不能共存**（后启动的会把前者踢下线或被拒，这也是后面第 9 节一个小伏笔）。

---

## 5. spin：事件循环——"程序到底在哪儿跑"

### 5.1 把 spin 展开成你看得懂的伪代码

你的困惑列表里就有 spin。真相是：`rclpy.spin(node)` 里面的逻辑，用你会的 Python 写出来大概是这样：

```python
def spin(node):                        # 伪代码！帮你理解，真实实现更精细
    executor = SingleThreadedExecutor()
    executor.add_node(node)            # 把你的节点交给执行器管理
    while rclpy.ok():                  # 只要没 Ctrl+C / 没 shutdown 就一直转
        # 1. 收集"就绪事件"：哪个定时器到点了？哪个订阅有新消息？
        ready = executor.wait_for_ready_callbacks()   # ← 阻塞等待，让出 CPU
        for callback in ready:
            callback()                 # 2. 执行——这时才真正调用你写的 timer_callback / novel_callback
```

**关键结论（记住这三句）**：

1. **spin 是个死循环**。你的 main 之所以不会"跑完退出"，就是因为卡在 spin 里转圈。
2. **你写的回调函数，调用者是执行器（executor），不是你的任何代码**。`create_timer(5, self.timer_callback)` 只是"登记"；spin 循环每一圈检查"到 5 秒了吗？"，到了才 call 你。
3. **默认执行器是单线程的**——所有回调（定时器、订阅）都在**调用 spin 的那个线程**里依次执行。这是下一个实验要亲眼验证的。

### 5.2 为什么必须 spin（把 4.2 的伏线收掉）

你在 4.2 看到过：删掉 `rclpy.spin(node)`，`__init__` 跑完进程就退出。因为你的代码里**没有任何一行是"主循环"**——普通作业是 `while True: 干活()`，ROS 把这个 while 收编了：你在 `__init__` 里**声明**"我对哪些事件感兴趣、事件发生时调用谁"（注册发布/订阅/定时器），然后 spin 替你"等事件→派发回调"。

这是框架和你分工的分界线，再强调一遍控制反转：**你提供函数，框架提供循环**。

**🧪 验证实验 5-1：注释 spin，亲眼看区别**

把 `main` 里的 `rclpy.spin(node)` 注释掉运行：

- **预期现象**：打印"novel_pub,启动！"、下载日志，然后**程序立刻退出**（0.1 秒内回到提示符），一条"发布了"都没有。
- **现象说明**：`__init__` 只是"装配"，`spin` 才是"运转"。装配完成不等于开始工作。

**🧪 验证实验 5-2：证明回调跑在 main 线程（单线程执行器）**

在 `timer_callback` 第一行临时加：

```python
self.get_logger().info(f'本回调运行在：{threading.get_ident()}')   # 文件顶部 import threading
```

再在 `main` 的 `rclpy.spin(node)` 前加：

```python
print(f'main 线程：{threading.get_ident()}')
```

- **预期现象**：两个数字**完全相同**。
- **现象说明**：单线程执行器下，回调和你主线程是同一个线程。推论（重要）：**如果某个回调耗时长（比如 3 秒），期间所有其他回调全部停摆**——这就是你 novel_sub_node 里为什么要把朗读放进单独线程的原因（6.3 详讲）。

**🧪 验证实验 5-3：让回调"卡住"，看定时器失灵**

临时把 `timer_callback` 里加一行 `time.sleep(8)`（import time）：

- **预期现象**：日志变成大约每 8~13 秒才一条"发布了"（而不是每 5 秒）。
- **现象说明**：定时器到点 → 执行器调回调 → 回调睡 8 秒 → 期间执行器无法检查下一次到点。**回调里绝不能写阻塞/长耗时代码**，是 ROS 2 的铁律（正确做法正是你 sub 节点里"回调只入队，慢活交给别的线程"的写法）。

---

## 6. 话题：从 publish() 到对方回调，中间发生了什么

### 6.1 为什么需要"话题"（先讲为什么）

如果只有一个程序，函数调用就够了：`A.foo()` 直接调过去。但你现在的架构是**两个独立进程**（novel_pub_node 和 novel_sub_node 各是一个 `ros2 run`），进程之间内存完全隔离，函数指针传不过去。于是需要一个"跨进程的函数调用机制"——这就是话题的本质：**发布/订阅模式的一对多投递**。

用你熟的 C++ 知识接：**回调函数 ≈ 你把函数指针注册给框架，框架替你调用**。话题就是把这个思想扩展到进程间：

```
发布进程                                 订阅进程
   │                                        │
publisher.publish(msg)                     novel_callback(msg)
   │            ↑                        ↑      │
   │        (整个中间过程归 DDS 管)        │      │
   └──序列化──→ 写入发送缓存(depth 10)──网络──→ 读入接收缓存(depth 10)──执行器发现"有新消息"──┘
```

拆成 6 步（对着你的 novel 链路读）：

1. **你调用 `self.novel_publisher_.publish(msg)`**——控制权交给 rclpy。
2. **序列化**：`String` 对象（Python 里的类实例）被转成**字节流**（CDR 格式）。为什么：网络上只能传字节，双方进程里的对象内存布局完全不同。
3. **写入发布端缓存**（深度 10）：万一订阅方不在线/来不及收，先存 10 条。
4. **发现与匹配**：底层 DDS（Jazzy 默认 Fast DDS）自动在局域网内"广播自我介绍"："我叫 novel_pub，我在 'novel' 话题上发布 String 类型，QoS 是 reliable+keep_last(10)"。订阅方报名时对上暗号（**话题名、消息类型、QoS 三者全匹配**才算配对成功）。
5. **字节流走网络**到订阅方，写进接收缓存（深度 10）。
6. **执行器唤醒**：spin 循环发现接收缓存有货 → 反序列化成 `String` 对象 → **调用你注册的 `novel_callback`**。

**三个必须匹配的东西，错一个都连不上**（后面实验 6-3 会让你亲眼看到）：
- **话题名**：`'novel'` vs `'novel'` ✓（你的两节点写的一致）
- **消息类型**：`example_interfaces.msg.String` 两边一致 ✓
- **QoS**：两边都是默认（reliable, keep_last, depth 10）✓

### 6.2 你的发布端 vs 订阅端，并排对照

发布端（你仓库 `novel_pub_node.py`）：

```python
self.novel_publisher_ = self.create_publisher(String, 'novel', 10)
#                                            ↑类型     ↑话题名  ↑QoS深度
```

订阅端（你仓库 `novel_sub_node.py`）：

```python
self.novel_subscriber_ = self.create_subscription(String, 'novel', self.novel_callback, 10)
#                                             ↑类型     ↑话题名   ↑收到消息时调用谁      ↑QoS深度
```

注意对称性：**发布端注册"往哪发"，订阅端注册"从哪收 + 收到后调谁"**。订阅端多出来的 `self.novel_callback` 就是"函数指针注册"的现场——你把 `self`（对象）和方法引用一起交给了框架，将来 DDS 送来消息时，框架执行等价于 `node.novel_callback(msg)` 的调用。

**QoS 深度 10 是什么**：缓存"最近 10 条消息"，满了就**丢最旧的**（keep_last 策略）。发布端的 10 约束"没人收时最多攒 10 条"，订阅端的 10 约束"回调来不及处理时最多压 10 条"。你的场景 5 秒一条，10 绰绰有余；换成摄像头图像（30fps）就要认真设计了。

### 6.3 novel_sub_node.py 逐行精讲（本章主角 2）

文件：`chapt3/topic_ws/src/demo_python_topic/demo_python_topic/novel_sub_node.py`

```python
import espeakng
import rclpy
from rclpy.node import Node
from example_interfaces.msg import String
from queue import Queue
import threading
import time

class NovelSubNode(Node):
    def __init__(self,node_name):
        super().__init__(node_name)
        self.get_logger().info(f'{node_name},启动！')
        self.novel_queue_ = Queue()
        self.novel_subscriber_ = self.create_subscription(String,'novel',self.novel_callback,10)
        self.speech_thread_ = threading.Thread(target=self.speak_thread)
        self.speech_thread_.start()

    def novel_callback(self,msg):
        self.novel_queue_.put(msg.data)
    def speak_thread(self):
        speaker = espeakng.Speaker()
        speaker.voice = 'zh'
        while rclpy.ok():
            if(self.novel_queue_.qsize()>0):
                text = self.novel_queue_.get()
                self.get_logger().info(f'朗读：{text}')
                speaker.say(text)
                speaker.wait()
            else:
                time.sleep(1)


def main():
    rclpy.init()
    node = NovelSubNode('novel_sub')
    rclpy.spin(node)
    rclpy.shutdown()
```

重点行拆解（导入区和 super 部分与 4.2 完全同理，不再重复）：

| 代码行 | 在做什么 | 谁在调用 | 删掉会怎样 |
|---|---|---|---|
| `import espeakng` | 导入 TTS（文字转语音）库，**普通 pip 包，与 ROS 无关** | `speak_thread` | `ros2 run` 启动即 ImportError 崩溃（见第 9 节改进建议） |
| `self.novel_queue_ = Queue()` | 第二个队列！和发布端的队列**作用不同**：这个是把"快回调"和"慢朗读"解耦的**生产者-消费者队列** | `novel_callback` 生产、`speak_thread` 消费 | 朗读和回调耦合，见下 |
| `self.create_subscription(String,'novel',self.novel_callback,10)` | 注册订阅：话题名+类型和发布端**必须完全一致**；第三个参数是回调函数本体（不是调用！没有括号！） | 执行器在收到消息时调用 `novel_callback` | 没人收到小说 |
| `self.speech_thread_ = threading.Thread(...)` + `.start()` | 起一个**独立于执行器线程**的朗读线程。**为什么必须这样做**：朗读一句话要几秒（`speaker.wait()` 阻塞），如果直接在 `novel_callback` 里朗读，就复现了实验 5-3 的灾难——回调阻塞，执行器停摆，消息堆积被丢 | 操作系统调度 | 回调里直接 `speaker.say` → 消息越积越多、大量被 QoS 丢弃 |
| `def novel_callback(self, msg):` + `put(msg.data)` | **回调本体只做一件事：把文本塞进队列，立刻返回**（微秒级）。这就是"回调要快，慢活外包"的标准姿势 | 执行器，每当有新 String 到达 | speak_thread 永远等不到数据 |
| `while rclpy.ok():` | 朗读线程的退出条件：rclpy 全局环境关闭后循环自然结束（配合 Ctrl+C） | — | 线程永远不退出，进程关不掉 |
| `speaker.say(text); speaker.wait()` | 非阻塞提交朗读 + 阻塞等读完（注意顺序） | — | 不 wait 的话文本会互相打断 |
| `time.sleep(1)` | 队列空时歇 1 秒，**别空转烧 CPU** | — | CPU 一个核被拉满（100% usage） |
| `main` 里的 `rclpy.spin(node)` | 事件循环：驱动 `novel_callback` 被调用。**注意：朗读线程不归 spin 管**，它在自己的 while 里自转 | — | 回调不触发，队列永远空 |

**两处 Queue 的分工全景图**（这是你这个程序最值得学的设计）：

```
novel_pub 节点:  download --put--> [队列A] --get(每5s)--> timer_callback --publish-->
                    (一次几百行)                        (匀速放出)

novel_sub 节点:  novel_callback --put--> [队列B] --get--> speak_thread --> 扬声器
                    (来多快塞多快,微秒级)              (读一句几秒,慢慢消化)
```

**🧪 验证实验 6-1：不写一行代码，偷听你的话题**

```bash
# 终端1: cd ~/ros2-learning/chapt3 && python3 -m http.server 8000
# 终端2: ros2 run demo_python_topic novel_pub_node
# 终端3:
ros2 topic list                    # 预期：看到 /novel（还有 /rosout 等系统话题）
ros2 topic echo /novel             # 预期：每 5 秒打印一条 data: '第一章 少年踏上修仙路' 样式的消息
ros2 topic info /novel             # 预期：Publisher count: 2（你的节点 + echo 工具自己）
                                    #         Subscriber count: 0 或 1（取决于有没有 sub/echo 在跑）
```

- **现象说明**：`ros2 topic echo` 就是一个"万能订阅者"——它证明话题是**一对多**的：你发布一条，订阅的人各拿一份，互不影响（发布者根本不知道有谁在听，这叫解耦）。

**🧪 验证实验 6-2：手动扮演发布者，喂你的订阅节点**

```bash
# 终端1: ros2 run demo_python_topic novel_sub_node
# 终端2:
ros2 topic pub /novel example_interfaces/msg/String "{data: '你好，我是命令行发布的'}" --rate 1
```

- **预期现象**：sub 节点日志持续打印"朗读：你好，我是命令行发布的"，且扬声器真在读。
- **现象说明**：novel_sub_node 完全不知道消息来自 Python 节点还是命令行工具——**话题通信只认"话题名+类型+QoS"，不认发送者是谁**。这就是为什么 ROS 生态里工具能即插即用。

**🧪 验证实验 6-3：话题名不匹配，亲眼看"失联"**

把 `novel_sub_node.py` 里的 `'novel'` 改成 `'novels'`（多个 s），保存（--symlink-install 下直接生效），重新跑 pub + sub：

- **预期现象**：两个节点都正常启动，但 sub **一条也收不到**；`ros2 topic list` 里出现 `/novel` 和 `/novels` 两个话题。
- **现象说明**：话题名是唯一的"频道号"，一字之差就是两个平行世界，**不会有任何报错**——这类 bug 极其常见，排查手段就是实验 6-1 的 `ros2 topic list/info`。顺便记住：C++/Python 双语言混连时，类型也必须同一个（都用 example_interfaces 的 String）。

---

## 7. C++ 功能包：同样的思想，另一副躯壳

### 7.1 给只写过 .cpp 文件的你：先补"编译链接"的课

你说过对"编译、链接、程序怎么跑起来"只有模糊印象——这节补上，因为 C++ 包的一切复杂度都源于此。

Python 的 `ros2 run` 执行的是"入口脚本 + 你的 .py 文件"（解释器现场读代码）。C++ 不行：**CPU 只认机器码**，所以从 .cpp 到"能跑的程序"必须走三步：

```
turtle_circle.cpp ──(预处理:#include 展开)──→ 展开后的源码
   ──(编译:语法检查+生成汇编)──→ turtle_circle.cpp.o   ← 半成品：只有你自己的代码
   ──(链接:把 .o 和库拼成可执行文件)──→ turtle_circle  ← 成品
        要链接什么？你 #include 了 rclcpp.hpp，但头文件只有"声明"，
        真正的实现代码在 ROS 的库文件(.so)里——链接就是把"你的调用"和"库的实现"缝起来
```

- **头文件（.hpp）= 说明书**：告诉编译器"有这些东西、长什么样"（声明）。
- **库文件（.so）= 实物**：真正的实现。`#include<rclcpp/rclcpp.hpp>` 只是读了说明书；**CMakeLists.txt 里 `find_package` + 链接，才是把实物搬进你的程序**。只 include 不链接 → 编译能过、链接报 `undefined reference`（经典报错，现在你知道它什么意思了）。

### 7.2 CMakeLists.txt 逐行精讲

文件：`chapt3/topic_ws/src/demo_cpp_topic/CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.8)              # 要求的 CMake 最低版本（CMake 是"构建过程的指挥"）
project(demo_cpp_topic)                          # 项目名，必须与目录名/package.xml 一致；此后可用 ${PROJECT_NAME} 引用

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)  # 打开全部编译警告——好习惯，写错早发现
endif()

find_package(ament_cmake REQUIRED)               # 找构建工具链（Python 包不需要，C++ 包必须）
find_package(rclcpp REQUIRED)                    # 找 rclcpp：找到它的头文件目录和库文件路径，存进变量
find_package(geometry_msgs REQUIRED)             # Twist 消息的头文件和生成代码
find_package(turtlesim REQUIRED)                 # Pose 消息（只有 turtle_control 用到）

add_executable(turtle_circle src/turtle_circle.cpp)      # 步骤①：把 .cpp 编译成可执行文件（名字叫 turtle_circle）
ament_target_dependencies(turtle_circle rclcpp geometry_msgs)  # 步骤②：给 turtle_circle 缝上 rclcpp、geometry_msgs 的头文件+库

add_executable(turtle_control src/turtle_control.cpp)   # 同样两步，做第二份可执行文件
ament_target_dependencies(turtle_control rclcpp geometry_msgs turtlesim)

install(TARGETS turtle_circle turtle_control
  DESTINATION lib/${PROJECT_NAME}
)                                               # 步骤③：把成品拷进 install/demo_cpp_topic/lib/demo_cpp_topic/
                                                # ← ros2 run 就是在这里找到它们的！

ament_package()                                 # 收尾：向 ament 包管理系统登记本包（相当于 Python 包的 resource 标记）
```

**`add_executable` 是 C++ 包的 `entry_points`**：Python 里你声明"函数当入口"，C++ 里你声明"哪个 .cpp 编译成哪个可执行文件"。**每新增一个 .cpp 节点文件，必须加两行（add_executable + ament_target_dependencies）+ 把名字塞进 install**——这是 C++ 包比 Python 包"繁琐"的根源，也是第 11 节自测题 9 的考点。

`BUILD_TESTING` 那段（find_package ament_lint_auto...）是测试/lint 配置，照抄即可，不影响功能。

**🧪 验证实验 7-1：看链接了什么**

```bash
cd ~/ros2-learning/chapt3/topic_ws
colcon build
ldd install/demo_cpp_topic/lib/demo_cpp_topic/turtle_circle | grep -i -E "rclcpp|fastdds" | head -5
```

- **预期现象**：列出 `librclcpp.so`、`librmw_fastdds_cpp.so` 等一串动态库路径（都在 /opt/ros/jazzy/lib 下）。
- **现象说明**：你的可执行文件运行时**动态加载**这些库（和 Windows 的 dll 一个道理）。这也解释了为什么运行前要 `source /opt/ros/jazzy/setup.bash`——它设置了库的搜索路径（LD_LIBRARY_PATH），否则运行时报"cannot open shared object file"。

### 7.3 turtle_circle.cpp 逐行（先看简单版，与 Python 全面对照）

文件：`chapt3/topic_ws/src/demo_cpp_topic/src/turtle_circle.cpp`

```cpp
#include<rclcpp/rclcpp.hpp>                        // C++ 版的 import rclpy（说明书）
#include<geometry_msgs/msg/twist.hpp>              // Twist 消息（Python 里是 from geometry_msgs.msg import Twist）
#include<chrono>                                   // 时间库（下面的 1000ms 要用）

using namespace std::chrono_literals;              // 让你能直接写 1000ms 这种字面量（否则要写 std::chrono::milliseconds(1000)）

class TurtleCircleNode:public rclcpp::Node         // ← 和 Python 一模一样的继承！
{
private:                                            // C++ 特有：成员要声明访问级别（Python 没有）
    rclcpp::TimerBase::SharedPtr timer_;            // 智能指针持有定时器（Python 里 self.xxx 随便存）
    rclcpp::Publisher<geometry_msgs::msg::Twist>::SharedPtr publisher_;  // 发布者（注意模板参数 <> 里写消息类型）

public:
    explicit TurtleCircleNode(const std::string& node_name):Node(node_name)   // ← super().__init__() 的 C++ 写法：初始化列表
    {
        publisher_ = this->create_publisher<geometry_msgs::msg::Twist>("/turtle1/cmd_vel",10);
        timer_ = this->create_wall_timer(1000ms,std::bind(&TurtleCircleNode::timer_callback,this));
    }
    void timer_callback(){                          // ← 和 Python 同名同角色：被执行器调用的回调
        auto msg = geometry_msgs::msg::Twist();
        msg.linear.x = 1.0;                         // 前进速度 1 m/s
        msg.angular.z = 0.5;                        // 转向角速度 0.5 rad/s
        publisher_->publish(msg);                   // ← publish 逐字对应 Python 的 publish
    }
};
int main(int argc,char* argv[])
{
    rclcpp::init(argc,argv);                        // ← rclpy.init() 的对应（多传 argc/argv：ROS 会解析命令行参数）
    auto node = std::make_shared<TurtleCircleNode>("turtle_circle");  // ← new 一个节点，用 make_shared 包成智能指针
    rclcpp::spin(node);                             // ← rclpy.spin() 的对应：同一个事件循环思想
    rclcpp::shutdown();                             // ← rclpy.shutdown() 的对应
}
```

**Python ↔ C++ 对照表（贴墙级别，建议背下来）**：

| 概念 | 你的 Python 代码 | 你的 C++ 代码 |
|---|---|---|
| 初始化 | `rclpy.init()` | `rclcpp::init(argc, argv)` |
| 继承节点 | `class NovelPubNode(Node)` | `class TurtleCircleNode:public rclcpp::Node` |
| 调基类构造 | `super().__init__(node_name)` | `:Node(node_name)`（初始化列表） |
| 创建发布者 | `self.create_publisher(String,'novel',10)` | `this->create_publisher<Twist>("/turtle1/cmd_vel",10)`（类型进了模板参数 `<>`） |
| 创建定时器 | `self.create_timer(5, self.timer_callback)` | `this->create_wall_timer(1000ms, std::bind(&类::回调, this))` |
| 回调 | `def timer_callback(self)` | `void timer_callback()` |
| 发消息 | `self.novel_publisher_.publish(msg)` | `publisher_->publish(msg)` |
| 日志 | `self.get_logger().info(...)` | `RCLCPP_INFO(get_logger(), "...", ...)`（printf 风格，没有 f-string，要手动换行 `\n`） |
| 事件循环 | `rclpy.spin(node)` | `rclcpp::spin(node)` |
| 对象管理 | 垃圾回收自动管 | `std::make_shared` 智能指针手动管（下面细讲） |

### 7.4 C++ 特有的四个坑（Python 玩家最容易栽的地方）

**坑 1：头文件 vs import。** Python 的 `import requests` 一步到位；C++ 的 `#include` **只拿说明书**，必须再在 CMakeLists 里 `find_package` + `ament_target_dependencies` 才算"拿实物"。症状：`undefined reference to ...`。你在 chapt2 的 `cpp_node.cpp` 里写过 `#include<bits/stdc++.h>`——那是 GCC 私有的"全家桶"头，非标准，换编译器就崩；**chapt3 你已经没这么写了，进步了**，保持住。

**坑 2：`std::bind` 和占位符。** 这是你 turtle_control.cpp 里最劝退的一行：

```cpp
subscriber_ = this->create_subscription<turtlesim::msg::Pose>(
    "/turtle1/pose", 10,
    std::bind(&TurtleControlNode::on_pose_received_, this, std::placeholders::_1));
```

翻译成人话。C++ 里成员函数不能单独存在（必须属于某个对象），所以"把回调交给框架"需要两个信息：**函数是哪个**（`&TurtleControlNode::on_pose_received_`，成员函数指针）、**将来作用在谁身上**（`this`）。`std::placeholders::_1` 是"留一个空位，将来 DDS 传来消息时，框架把消息填进这个空位"。对照 Python：`self.novel_callback` 一个引用就携带了"对象+函数"两个信息（Python 方法的本质就是绑定好的函数），C++ 要手工绑定。**等价且更顺眼的现代写法是 lambda**：

```cpp
subscriber_ = this->create_subscription<turtlesim::msg::Pose>(
    "/turtle1/pose", 10,
    [this](const turtlesim::msg::Pose::SharedPtr pose) {   // ← 捕获 this，参数就是消息
        on_pose_received(pose);
    });
```

**坑 3：智能指针。** `rclcpp::Publisher<...>::SharedPtr` = `std::shared_ptr`。Python 里对象没人引用就被自动回收，你从不需要想"谁拥有这个对象"；C++ 裸 `new`/`delete` 容易内存泄漏/悬垂，所以现代 C++ 用引用计数智能指针：**最后一个持有者释放时，对象自动销毁**。你把 `publisher_`、`timer_`、`subscriber_` 存成成员（SharedPtr），正是为了保证"节点活着，它们就活着"——和你 Python 里必须存 `self.novel_publisher_` 是同一个理由。`std::make_shared<TurtleCircleNode>("turtle_circle")` 则是"一步 new + 包成智能指针"，现代 C++ 不再写裸 new。

**坑 4：消息按 `const SharedPtr` 传，不是拷贝。** 回调签名 `void on_pose_received_(const turtlesim::msg::Pose::SharedPtr pose)`：传的是**指向消息的共享指针**，不拷贝整个消息（Pose 有 x/y/theta 等字段，高频下拷贝浪费）。加 `const` 是向编译器承诺"我只读不改"——改了会编译报错，这是 C++ 帮你把关（Python 没人拦你，改坏了运行时才发现）。

### 7.5 turtle_control.cpp 逐行（本章主角 4：订阅 + 控制算法）

文件：`chapt3/topic_ws/src/demo_cpp_topic/src/turtle_control.cpp`

先看结构（去掉算法细节）：

```cpp
class TurtleControlNode:public rclcpp::Node
{
private:
    rclcpp::TimerBase::SharedPtr timer_;                                     // (a) 定时器：被注释掉没用了，残留
    rclcpp::Publisher<geometry_msgs::msg::Twist>::SharedPtr publisher_;      // (b) 发布者：发速度指令
    rclcpp::Subscription<turtlesim::msg::Pose>::SharedPtr subscriber_;       // (c) 订阅者：收当前位置
    double target_x_{1.0};    // 目标点。花括号初始化 = C++11 的统一初始化语法
    double target_y_{1.0};
    double k_{1.0};           // P 控制的比例系数
    double max_speed_{3.0};   // 限幅
public:
    explicit TurtleControlNode(const std::string& node_name):Node(node_name)
    {
        publisher_ = this->create_publisher<geometry_msgs::msg::Twist>("/turtle1/cmd_vel",10);
        //timer_ = this->create_wall_timer(...);   // ← 被注释：定时器方案废弃，改用"订阅即心跳"
        subscriber_ = this->create_subscription<turtlesim::msg::Pose>(
            "/turtle1/pose",10,std::bind(&TurtleControlNode::on_pose_received_,this,std::placeholders::_1));
    }
    void on_pose_received_(const turtlesim::msg::Pose::SharedPtr pose){
        /* ... 控制算法 ... */
        publisher_->publish(msg);
    }
};
```

**三个关键设计理解题（比逐行更重要）**：

1. **这个节点没有 timer 也能"循环"？** 对。turtlesim 以约 60Hz 不断发布 `/turtle1/pose`，你的订阅回调每秒被触发 ~60 次，**每次回调末尾 publish 一条速度指令**——"别人发消息"充当了这个节点的心跳。这就是订阅驱动式控制（对比 turtle_circle 的定时器驱动式）。注释掉的 timer 行是课程演进痕迹（先讲定时器方案再换成订阅方案），留着不影响运行，但建议删（第 9 节）。
2. **一条 publish 链两次跨进程**：pose 从 turtlesim 进程 → 你的进程（第 1 次跨进程），cmd_vel 从你的进程 → turtlesim 进程（第 2 次）。你的节点在中间做"翻译"：位姿→速度。
3. **`explicit`** 是好东西：防止 `TurtleControlNode n = "some_string";` 这种隐式转换的意外写法，强制大家用 `TurtleControlNode n("...")`。你写上了，加分项。

**控制算法逐块**（回调体，~60 次/秒执行一次）：

```cpp
// 1. 获取当前位置：pose 是共享指针，用 -> 访问字段（等价 Python 的 pose.x）
auto current_x = pose->x;
auto current_y = pose->y;
RCLCPP_INFO(get_logger(),"当前：x=%f,y=%f",current_x,current_y);   // printf 风格日志

// 2. 算距离差和角度差
auto distance = std::sqrt((target_x_-current_x)*(target_x_-current_x)
                         +(target_y_-current_y)*(target_y_-current_y));   // 勾股定理
auto angle = std::atan2((target_y_-current_y),(target_x_-current_x)) - pose->theta;
//          ↑ 目标方向角(相对x轴)                ↑ 当前朝向 → 差值 = 还要转多少

// 3. 控制策略（P 控制：输出正比于误差）
auto msg = geometry_msgs::msg::Twist();
if (distance>0.1)                       // 没到位才动
{
    if (fabs(angle)>0.2)                // 偏得多 → 先原地转（只给角速度）
        msg.angular.z=fabs(angle);
    else                                 // 对准了 → 前进（速度=系数×距离，越近越慢）
        msg.linear.x = k_*distance;
}
// 4. 限幅（P 控制距离远时速度爆炸，封顶）
if (msg.linear.x>max_speed_) msg.linear.x = max_speed_;

publisher_->publish(msg);               // 每次回调必发（哪怕全 0：全 0 = "站住别动"）
```

- **P 控制的直觉**：像端着水杯走向桌子——偏得多就走快/转快（正比），接近了自然减速（distance 变小），0.1 米内当作"到了"。
- **为什么每次都 publish**（包括速度为 0 时）：turtlesim 的速度是"保持型"——发一次 1.0 m/s 它就一直走。到了目标点必须持续发 0 才停得住。**不发 = 失去控制权**，这是机器人控制的通用铁律（后来的"看门狗/心跳停机"机制都源于此思想）。
- **`fabs(angle)` 的问题**：见第 9 节体检报告第 5 条（它不是编译错误，但行为可优化）。

**🧪 验证实验 7-2：跑通 C++ 链路 + 调整参数看行为**

```bash
# 终端1
ros2 run turtlesim turtlesim_node
# 终端2（先编译再跑：cd ~/ros2-learning/chapt3/topic_ws && colcon build && source install/setup.bash）
ros2 run demo_cpp_topic turtle_control
# 预期：海龟缓缓走向 (1.0, 1.0)，到位后停住；终端2刷"x=...,y=..."日志
```

把 `double k_{1.0};` 改成 `double k_{5.0};`，`colcon build`（**C++ 改代码必须重新编译**，--symlink-install 也救不了）再跑：

- **预期现象**：海龟冲得更快、在目标点附近来回"过冲"震荡。
- **现象说明**：P 控制里增益 k 过大 → 超调震荡。你亲手调参体验了一次最基础的控制理论。再试试 k=0.1（慢但稳）。

**🧪 验证实验 7-3：偷看 cmd_vel（把 C++ 话题也用 Python 工具听）**

```bash
ros2 topic echo /turtle1/cmd_vel        # turtle_control 运行时
# 预期：刷屏的 Twist 消息：到位前 linear.x>0 或 angular.z>0；到位后全 0
ros2 topic hz /turtle1/cmd_vel          # 预期：约 60 Hz —— 印证"订阅驱动"：pose 多快，它就多快
```

- **现象说明**：话题通信与语言无关——C++ 发布的话题，Python 写的命令行工具照听不误（双方都走同一套 DDS 序列化协议）。这就是 ROS "多语言生态"的地基。

---

## 8. 综合实战：topic_practice_ws（自定义消息 + Python 采集 + C++/Qt 显示）

> 这一章基于你新提交的 `chapt3/topic_practice_ws`。前三条链路用的是"现成消息 + 简单终端输出"，这条链路是**真实机器人项目的标准形态**：自定义数据格式 + 采集节点 + 跨语言 GUI 显示节点。学完这章，你第 3 章才算真正"毕业"。

### 8.0 三个包的分工：为什么拆成三个

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────┐
│ status_publisher │      │ status_interfaces │      │ status_display  │
│  Python·采集发布 │ 依赖 │   自定义消息包     │ 依赖 │  C++·Qt 显示    │
└─────────────────┘ ───→ └──────────────────┘ ←─── └─────────────────┘
```

- **status_interfaces**：只定义"数据长什么样"（SystemStatus.msg），不含任何逻辑。
- **status_publisher**：负责数据**从哪来**（psutil 读系统状态）。
- **status_display**：负责数据**怎么呈现**（Qt 窗口）。

为什么消息定义要**独立成一个包**，而不是塞进 publisher 包里？三个理由：

1. **双语言都要用**：发布方是 Python（`from status_interfaces.msg import SystemStatus`），显示方是 C++（`#include <status_interfaces/msg/system_status.hpp>`）。如果定义放在 ament_python 包里，C++ 包没法对它声明编译依赖（构建体系不同）——依赖方向会乱成一团。
2. **接口是契约**：消息字段一变，两边都受影响。独立成包、依赖关系显式声明（两边 package.xml 都 `<depend>status_interfaces</depend>`），谁动了契约一目了然。
3. **复用**：明天再加一个"把状态存数据库"的节点，直接 depend 接口包就行，完全不碰发布方。

还记得第 11 节 Q10 的结论吗——"统一消息来源（标准包或自己的接口包）是硬规矩"。**你现在提交的 status_interfaces 正是这个规矩的正确实践**。

### 8.1 status_interfaces：自定义你的消息

之前三条链路用的是现成的 String/Twist/Pose。现在你要**自己定义消息**——这是"发布/订阅双方必须用同一个类型"这条规矩的必然要求：你的数据结构，标准库里没有。

你的消息定义 `status_interfaces/msg/SystemStatus.msg`（逐行）：

```python
builtin_interfaces/Time stamp # 记录时间戳      ← 类型是"另一个消息"（嵌套）
string host_name             # 主机名称         ← string 自解释
float32 cpu_percent          # CPU 使用率        ← float32：约 1600 万以内精确
float32 memory_percent       # 内存使用率
float32 memory_total         # 内存总大小（MB）
float32 memory_available     # 剩余内存（MB）
float64 net_sent             # 网络累计发送量（MB）← float64：精度到 10 的 15+ 次方
float64 net_recv             # 网络累计接收量（MB）
```

四个值得注意的设计点：

1. **语法**：每行 `类型 字段名`，`#` 后是注释。**这个 .msg 文件本身不是代码**，是一份"合同文本"。
2. **float32 vs float64 有讲究**：float32 只有 24 位有效精度（最多精确表示约 1600 万）。CPU 百分比 0~100，float32 足够；但网络**累计**发送量会一直涨（一台跑几个月的服务器可能上 GB→MB 计数可能很大），用 float64 保险。**数据类型选择背后是"值的量级和精度需求"**，不是随手填的。
3. **stamp 用 `builtin_interfaces/Time` 而不是裸的 int/float**：这是 ROS 标准时间类型（秒+纳秒两个字段）。好处：① 全生态统一格式，工具认识；② 将来接仿真时间（机器人仿真里"时间流速"可调）不需要改接口。**给数据打时间戳是消息设计的行业惯例**——数据没有时间戳，拿到手就不知道它是"多久以前的"。
4. **字段类型可以嵌套另一个消息**：`builtin_interfaces/Time` 是 ROS 最底层的标准消息之一，你的 SystemStatus 把它当字段用——就像搭积木。

**msg 文件怎么变成能用的代码**——看 `status_interfaces/CMakeLists.txt` 的核心三行：

```cmake
find_package(rosidl_default_generators REQUIRED)   # 找到"合同翻译器"：消息代码生成器
rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/SystemStatus.msg"                           # 输入：你的合同文本
  DEPENDENCIES builtin_interfaces                  # 字段里用了别的包的消息 → 声明
)
ament_export_dependencies(rosidl_default_runtime)  # 让依赖本包的下游能找到生成的类型
```

`rosidl_generate_interfaces` 在**编译期**把 .msg 翻译成两份"合同副本"：

- Python 副本：`status_interfaces.msg.SystemStatus` 类，装进 install 的 site-packages（给 status_publisher 用）
- C++ 副本：`status_interfaces/msg/system_status.hpp` 头文件 + 类型支持库（给 status_display 用）

之后双方使用它，和使用 String/Twist 完全一样——**你已经从"消息的消费者"升级为"消息的生产者"**。

package.xml 里三个新面孔：`build_depend rosidl_default_generators`（编译期需要跑生成器）、`exec_depend rosidl_default_runtime`（运行期加载类型支持）、`member_of_group rosidl_interface_packages`（自我声明"我是接口包"）。

**改 .msg 的铁律**：必须重新 colcon build；想精准地"只重编接口包 + 依赖它的包"，用：

```bash
colcon build --packages-above status_interfaces   # 它和它的所有下游
colcon build --packages-select status_interfaces  # 只编它自己（下游不编）
```

**🧪 验证实验 8-1：看 ROS 给你生成的"合同"**

```bash
cd ~/ros2-learning/chapt3/topic_practice_ws
source /opt/ros/jazzy/setup.bash && colcon build && source install/setup.bash
ros2 interface show status_interfaces/msg/SystemStatus
ros2 interface show std_msgs/msg/String        # 对照：标准包的消息也是同一种"合同"
```

- **预期现象**：打印出 8 个字段的类型和注释，格式和 .msg 文件一致。
- **现象说明**：自定义消息和标准消息在 ROS 里**地位完全平等**——类型是 ROS 的一等公民，有专门的查询工具。你自己的 SystemStatus 和 String 的差距，只是"谁的合同"而已。

### 8.2 status_publisher（Python）：模板的第二次应用

先别逐行读，先做一件事：**和你自己的 novel_pub_node 并排放**——

| 模板槽位 | novel_pub_node.py | sys_status_pub.py |
|---|---|---|
| 发布者 | `create_publisher(String, 'novel', 10)` | `create_publisher(SystemStatus, 'sys_status', 10)` |
| 节拍器 | `create_timer(5, self.timer_callback)` | `create_timer(1.0, self.timer_callback)` |
| 数据源 | requests 下载小说 | psutil 读系统状态 |
| 回调组装发布 | `msg = String(); msg.data = line; publish` | `msg = SystemStatus(); 填 8 个字段; publish` |

**骨架一模一样**——这就是第 4 章说的"Node 半成品基类 + 你填业务"的威力：掌握了模板，换业务只是换数据源和字段。逐行讲只挑新增知识点：

```python
import psutil                                       # 读 CPU/内存/网络的库（pip install psutil 或 sudo apt install python3-psutil）
from status_interfaces.msg import SystemStatus      # ← 导入你自己定义的消息（和 import String 同款语法！）
```

```python
msg.stamp = self.get_clock().now().to_msg()         # ← 重点行，三层拆解：
```

- `self.get_clock()`：拿到**节点的时钟**。为什么不用 Python 的 `datetime.now()`？——ROS 的时钟可以切换数据源（墙钟/仿真钟），所有 ROS 组件统一从 clock 拿时间，将来做仿真时间同步时你的代码**一行都不用改**。用 datetime 就把这个未来堵死了。
- `.now()`：得到 ROS 的 Time 对象（秒+纳秒）。
- `.to_msg()`：转成消息能装的 `builtin_interfaces/Time`。（Time 对象本身不能直接塞进消息，要转一次。）

```python
msg.memory_total = memory_info.total / 1024 / 1024  # 字节 → MB，在发布端统一单位
```

**在发布端把单位换算好**是重要的工程习惯：订阅者可能有十个，如果发布的是原始字节数，每个订阅者都要自己除一遍（还可能有人忘了除）。契约里写明单位（字段注释"MB"），下游拿来就用。

main 里一个细节：`rclpy.init(args=args)`——比之前的 `rclpy.init()` 多透传了命令行参数（main 签名也多了 `args=None`，由入口脚本传入 sys.argv）。这让你能用 `--ros-args -p xxx:=yyy` 覆盖参数，是更规范的写法。

**这个节点唯一的问题**：main 的 Ctrl+C 处理又是"裸奔"版（`finally` 里 `rclpy.shutdown()` 也没判断 `rclpy.ok()`）——老毛病复发，见第 9 节 ⑨。

**🧪 验证实验 8-2：不写一行 GUI，消费你的数据**

```bash
# T1:
ros2 run status_publisher sys_status_pub
# T2:
ros2 topic echo /sys_status
ros2 topic hz /sys_status
# 折腾：T1 里跑个吃 CPU 的东西，看数据变化
yes > /dev/null &
```

- **预期现象**：echo 每秒打印 8 个字段的实时值（`yes` 跑起来后 cpu_percent 明显上涨）；hz 显示约 1.0。
- **现象说明**：**采集和显示是解耦的**——你不写任何显示代码，数据照样可看、可录、可回放（rosbag，后续章节）。这就是"采集/显示分包"换来的生态红利：echo 只是众多"随手就能接上"的消费者之一。

### 8.3 status_display（C++ + Qt）：两个事件循环的共舞

先跑垫场节目 `hello_qt.cpp`（全文件只有 10 行，却是理解后面一切的钥匙）：

```cpp
#include <QApplication>
#include <QLabel>

int main(int argc, char *argv[])
{
    QApplication app(argc, argv);   // Qt 的"rclcpp::init"：初始化 GUI 运行环境
    QLabel label("Hello Qt");       // 一个文本框控件
    label.show();                   // 显示窗口
    return app.exec();              // ← Qt 版的 spin()：进入事件循环，直到窗口关闭
}
```

**关键认知：`app.exec()` 和 `rclpy.spin()` 是同一种东西**——事件循环：等事件 → 派发处理。Qt 等的是鼠标/键盘/窗口重绘事件，ROS 等的是消息/定时器。你的 status_display 要**同时跑两个事件循环**，全文件的难点都源于此。

#### 节点类部分

```cpp
class SysStatusDisplay : public rclcpp::Node
{
private:
    rclcpp::Subscription<SystemStatus>::SharedPtr subscriber_;
    QLabel *label_;                                                 // Qt 控件，裸指针

public:
    SysStatusDisplay() : Node("sys_status_display"), label_(new QLabel())
    {
        subscriber_ = create_subscription<SystemStatus>(
            "sys_status", 10,
            [this](const SystemStatus::SharedPtr msg) {            // ← lambda 回调！
                const QString text = get_qstr_from_msg(msg);
                QMetaObject::invokeMethod(
                    label_, [label = label_, text]() {             // ← 按值捕获！
                        label->setText(text);
                        label->adjustSize();
                    },
                    Qt::QueuedConnection);                         // ← 跨线程投递！
            });
        label_->setText(get_qstr_from_msg(std::make_shared<SystemStatus>()));
        label_->show();
    }
    ~SysStatusDisplay() override { delete label_; }                // 裸指针要手动 delete
```

三个重点，一个比一个重要：

**重点 1：lambda 回调**。还记得第 7.4 节坑 2 里 `std::bind(&类::回调, this, placeholders::_1)` 那行劝退代码吗？这里的 `[this](const SystemStatus::SharedPtr msg){...}` 就是它的现代等价写法——**课程在新代码里换了风格**（两个都是你自己仓库里的代码，正好对照学）。`[this]` 捕获对象指针（等价 bind 的 this），参数就是消息（等价 _1）。

**重点 2：为什么回调里不能直接 `label_->setText(text)`（全文最重要的一处理解题）**。

推理链：回调由谁调？→ 执行器。执行器跑在哪个线程？→ 看 main：spin 被放进了**子线程**（下面讲）。所以回调在**子线程**执行。而 Qt 的铁律：**GUI 控件只能在创建它的线程（这里是主线程）里操作**。

解决方案就是 `QMetaObject::invokeMethod(label_, 任务, Qt::QueuedConnection)`：把"setText"这个任务**打包成事件，投递到 Qt 主线程的事件队列**，由主线程的事件循环（app.exec()）取出来执行。`Qt::QueuedConnection` 的意思就是"排队投递到目标对象所属线程"。

**这不是 Qt 的怪癖，是所有 GUI 框架的通用约束**——浏览器 JS、Android、iOS 全是这样规定的。再对照你 Python 版 novel_sub_node 的设计（回调只入队、朗读交给别的线程），你会发现思想同源：**回调要快进快出，重活/有归属权的活，送到正确的线程去干**。

**重点 3：`[label = label_, text]` 按值捕获**。这个 lambda 被投递出去后要"活过"当前函数返回，如果捕获引用，函数返回后引用就悬垂了（指向已销毁的局部变量）。所以 label 指针和 text 字符串都**拷贝一份**存进 lambda。`label = label_` 这种写法叫"初始化捕获"（C++14 语法：给捕获起个新名字）。

`get_qstr_from_msg` 是纯字符串拼接（stringstream → QString），没有新知识。析构函数 `delete label_` 是裸指针的代价——C++ 没有垃圾回收，new 了就要 delete（用智能指针管 QLabel 也可以，课程为简洁用了裸指针+手动 delete，能接受）。

#### main 部分：双循环的优雅握手（全仓库最难的 15 行）

```cpp
rclcpp::init(argc, argv);                          // ROS 世界初始化
QApplication app(argc, argv);                      // Qt 世界初始化
auto node = std::make_shared<SysStatusDisplay>();  // 构造节点（此时在主线程，QLabel 归主线程）

rclcpp::on_shutdown([&app]() {                     // ① ROS 先退（Ctrl+C）→ 带走 Qt
    QMetaObject::invokeMethod(&app, "quit", Qt::QueuedConnection);
});
std::thread spin_thread([&node]() {                // ② spin 搬进子线程！
    rclcpp::spin(node);
});
QObject::connect(&app, &QCoreApplication::aboutToQuit, []() {   // ③ Qt 先退（关窗口）→ 带走 ROS
    rclcpp::shutdown();
});

const int exit_code = app.exec();                  // ④ 主线程跑 Qt 事件循环（阻塞在这行）
if (spin_thread.joinable()) {
    spin_thread.join();                            // ⑤ 等 spin 线程收尾
}
return exit_code;
```

**为什么 spin 进子线程、app.exec() 留主线程？**——GUI 必须主线程（重点 2 的铁律反推），ROS 事件循环没有线程限制，所以它让位。

**为什么 ①③ 两个方向都要留退路？**——用户可能按 Ctrl+C（ROS 侧先收到信号），也可能直接点窗口的 ×（Qt 侧先收到）。无论谁先退，另一边都能被"带"走，不留孤儿线程：

- Ctrl+C 路径：ROS 上下文关闭 → `on_shutdown` 回调触发 → 投递 quit 给 Qt → `app.exec()` 返回 → join spin 线程 → 干净退出。
- 关窗口路径：`aboutToQuit` 信号 → `rclcpp::shutdown()` → spin 内部的等待被打断、spin 返回 → join → 干净退出。

**这就是真实机器人项目的"关闭"长什么样**。它比 Python 版的 try/finally 复杂一个量级，但逐个机制拆开看，每一个你都已经在前面章节见过（事件循环=第 5 章、跨线程投递=重点 2、优雅退出=第 4 章 finally）。**能独立把这 15 行讲到别人懂，就证明第 3 章你真学会了。**

#### CMakeLists：两套链接方式同台

```cmake
find_package(Qt5 REQUIRED COMPONENTS Widgets)      # 找 Qt5 的 Widgets 组件（按钮/标签/窗口）
add_executable(hello_qt src/hello_qt.cpp)
target_link_libraries(hello_qt Qt5::Widgets)       # ← Qt 是普通第三方库：直接链接
add_executable(sys_status_display src/sys_status_display.cpp)
target_link_libraries(sys_status_display Qt5::Widgets)
ament_target_dependencies(sys_status_display rclcpp status_interfaces)  # ← ROS 包：走 ament 依赖
```

**分工**：Qt 不属于 ROS 生态，用 CMake 原生的 `target_link_libraries`；ROS 的包用 `ament_target_dependencies`（它内部干的事一样——加头文件路径+链接库，只是替你处理了 ament 的安装目录规则）。**两种方式混用完全正常**，真实项目里几乎必然混用（GUI 库、OpenCV、Eigen 都是"外库"，ROS 包是"内库"）。

package.xml 同样体现了"内外有别"：`build_depend qtbase5-dev`（**编译期**依赖：头文件和 .so 的开发包）、`exec_depend libqt5widgets5`（**运行期**依赖：运行时加载的库）——区分编译期/运行期依赖，和 8.1 里 rosidl 那两个依赖是同一种思维。

编译前装依赖（一次即可）：`sudo apt install qtbase5-dev python3-psutil`。

**🧪 验证实验 8-3：跑通整条链路 C**

```bash
# T1:
cd ~/ros2-learning/chapt3/topic_practice_ws && source install/setup.bash
ros2 run status_publisher sys_status_pub
# T2（source 过同一工作空间）:
ros2 run status_display sys_status_display
# 预期：弹出窗口，每秒刷新 8 行系统状态；关掉窗口，T1 的 pub 还活着（解耦！）
```

- **现象说明**：① 跨语言链路通（Python 发→C++ 收）；**② 关掉显示窗口，发布者照常跑**——节点之间真的谁也不认识谁，显示端挂了不影响采集端，这就是分节点的容错红利。

**🧪 验证实验 8-4（探索向，建议做）：亲手违反一次"GUI 线程铁律"**

把回调里整段 `QMetaObject::invokeMethod(...)` 换成直接一行 `label_->setText(get_qstr_from_msg(msg));`，重编再跑（多跑几次、多开关几个窗口）：

- **预期现象**：可能看起来正常工作；也可能某次刷新时窗口花屏、卡死，或直接段错误（Segmentation fault）——**每次跑结果都可能不一样**。
- **现象说明**：这就是**数据竞争/未定义行为**最阴险的地方：不保证当场发作，但随时可能。确定性 bug 好查（必现），"偶尔崩"的 bug 最毒（难复现、难定位）。`invokeMethod + QueuedConnection` 就是这个问题的正解。以后面试被问"为什么跨线程不能直接更新 UI"，这个亲手做过的实验就是你的底气。

---

## 9. 你的代码体检报告（逐条：问题 → 影响 → 修正版）

以下是把你仓库当真实项目 review 的结果（含你新提交的 topic_practice_ws）。**没有一条是"编译不过"级别的大错**（能跑），但每一条都值得修，按严重程度排序。

### ① README.md 用了 humble 路径（与 Jazzy 不匹配）

`README.md` 第 6-7 行：

```markdown
source /opt/ros/humble/setup.bash     ← 你的环境是 Jazzy！
```

**修正**：改成 `source /opt/ros/jazzy/setup.bash`。低级但要改——半年后你自己按 README 复现会莫名报错（humble 的包根本没装）。

### ② novel_sub_node.py：Ctrl+C 打 traceback + 进程可能挂死

对比你两个节点的 `main`：pub 节点有完整的 try/except/finally（教科书级正确），sub 节点却是裸奔：

```python
def main():
    rclpy.init()
    node = NovelSubNode('novel_sub')
    rclpy.spin(node)          # Ctrl+C 时这行直接抛异常炸出去
    rclpy.shutdown()          # ← 永远执行不到！
```

**影响**：Jazzy 下按 Ctrl+C，spin 抛 `ExternalShutdownException`，你没接 → 打一屏 traceback，`rclpy.shutdown()` 和清理逻辑被跳过；另外 `speech_thread_` 不是守护线程，进程可能挂着不退出。

**修正版**（与你的 pub 节点风格统一，顺便把线程设置成 daemon）：

```python
def main():
    rclpy.init()
    node = NovelSubNode('novel_sub')
    try:
        rclpy.spin(node)      # 事件循环
    except (KeyboardInterrupt, ExternalShutdownException):
        pass                   # Ctrl+C 优雅退出，不打 traceback
    finally:
        node.destroy_node()
        if rclpy.ok():
            rclpy.shutdown()
```

（文件顶部补 `from rclpy.executors import ExternalShutdownException`；`__init__` 里建线程时加 `daemon=True`：`threading.Thread(target=self.speak_thread, daemon=True)`，保证主线程退出时朗读线程不拖住进程。）

### ③ novel_sub_node.py：`import espeakng` 放文件顶部

**影响**：换机器/虚拟机没装 espeakng 时，`ros2 run` 报的是干巴巴的 `ModuleNotFoundError: No module named 'espeakng'`——对使用者不友好（还以为是 ROS 的问题）。

**修正思路（二选一）**：a) 延迟到 `speak_thread` 里 import，错误只在真正用到时出现；b) 顶层 try 包一层，报错时提示 `pip install espeakng && sudo apt install espeak-ng`。工程上这叫"依赖的显式化"。

### ④ turtle_control.cpp：没显式 `#include <cmath>`，且 `fabs` 没加 std::

你用了 `std::sqrt`、`std::atan2`、`fabs`，但 `<cmath>` 没写（现在能编过是因为其他头**顺带**包含了它——这叫传递包含，脆弱：换版本/换头文件组合就崩，而且你开了 -Wpedantic，`fabs` 不加命名空间属于 C 遗留用法）。

**修正**：文件头加 `#include<cmath>`，代码里统一写 `std::fabs(angle)`。**通用规则：用了什么就 include 什么，永远不赌"别人会带进来"。**

### ⑤ turtle_control.cpp：`fabs(angle)` 让海龟只会逆时针转

`angle = atan2(目标偏移y, 目标偏移x) - theta`，取值范围约 [-2π, 2π]。你取 `fabs` 后角速度恒为正——**即使顺时针转 0.3 弧度就到，它也要逆时针绕一大圈**（最坏多绕 2π）。另外角度差没归一化，distance>0.1 且 angle=3.5 时会转 3.5 rad 而不是走捷径。

**修正版控制段**（保留你的策略结构，只修角度处理）：

```cpp
// 角度差归一化到 (-π, π]：走"最短转角"
double angle = std::atan2((target_y_-current_y),(target_x_-current_x)) - pose->theta;
angle = std::atan2(std::sin(angle), std::cos(angle));   // 数学技巧：三角函数绕一圈自动折叠

if (distance>0.1)
{
    if (std::fabs(angle)>0.2)
        msg.angular.z = angle;      // ← 保留符号：该顺转就顺转
    else
        msg.linear.x = k_*distance;
}
```

**验证**：修正后海龟出现在目标点左下方时（angle 为正/为负各试一次），两个方向都会"抄近道"转向。

### ⑥ turtle_control.cpp：死代码与命名

- `#include<chrono>`、`using namespace std::chrono_literals;`、被注释的 `timer_ = ...` 行：都是废弃方案残留，**删**（留着会误导半年后的你："这里是不是还有个定时器？"）。1000ms 相关的东西在 turtle_circle.cpp 才是活的。
- `on_pose_received_` 尾下划线：你的 Python 代码用尾下划线标**数据成员**（`novels_queue_`，这是 ROS 社区惯例），但 C++ 里把它用在**成员函数**上，和同文件 `publisher_`（真成员变量）打架。建议函数就叫 `on_pose_received`，下划线留给变量。纯粹是一致性问题，但工程里"风格一致 = 降低他人读代码成本"。

### ⑦ test/novel_pub_node.py 是过期残影

`chapt3/topic_ws/src/demo_python_topic/test/novel_pub_node.py` 里有一个早期的 `NovelPubNode` 空壳类（没有发布者、定时器），与 `demo_python_topic/` 下的正式版本**重名不同实现**。它不会被 find_packages 打进安装（好），但会混淆搜索、且跑 ament 测试时会被扫到。建议删除或改名。

### ⑧ 小事两件（可不改，知道就行）

- `novels_queue_` 无上限：一本小说几百行无所谓；若哪天换成 10MB 文本会全进内存。量级变了要改设计。
- C++ `main` 没写 `return 0;`：C++ 标准允许 main 隐式返回 0，合法；显式写上更像"完成时态"的好习惯。
- 你 README 写的 `chaptX` 泛化编译说明不错，但仓库里 chapt1 的 build 产物（CMakeCache.txt 等）被一起提交了（.gitignore 是后来加的？）——`git rm -r --cached chapt1/CMakeFiles chapt1/CMakeCache.txt ...` 可以清掉历史提交里的构建产物，仓库会干净很多。

### ⑨ sys_status_pub.py：Ctrl+C 裸奔（老毛病复发 + 传染性）

新提交的 `status_publisher/status_publisher/sys_status_pub.py` 的 main：

```python
def main(args=None):
    rclpy.init(args=args)
    node = SystemStatusPub('sys_status_pub')
    try:
        rclpy.spin(node)
    finally:
        node.destroy_node()
        rclpy.shutdown()     # ← Ctrl+C 时上下文已在关闭中，这里可能再抛异常
```

比 novel_sub_node 好一点（有 finally），但 spin 没接 `KeyboardInterrupt/ExternalShutdownException`（Ctrl+C 打 traceback），且 `rclpy.shutdown()` 没包 `if rclpy.ok()`。**注意这个问题的"传染性"**：你每写一个新节点就复制一遍这个模式，一个习惯错误会扩散到全仓库。建议：定一个你自己的标准 main 模板，以后所有节点照抄它——

```python
def main(args=None):
    rclpy.init(args=args)
    node = SystemStatusPub('sys_status_pub')
    try:
        rclpy.spin(node)
    except (KeyboardInterrupt, ExternalShutdownException):   # 顶部补：from rclpy.executors import ExternalShutdownException
        pass
    finally:
        node.destroy_node()
        if rclpy.ok():
            rclpy.shutdown()
```

**值得表扬的四处**（不是彩虹屁，是有依据的）：pub 节点的 try/except/finally + `if rclpy.ok()` 是 Jazzy 下教科书级的退出清理；`declare_parameter` 参数化小说源是好工程直觉；C++ 构造函数写 `explicit`、成员初始化用 `{}` 统一初始化，都是超出课程要求的好习惯；**新提交里 status_display 的"双事件循环优雅握手"（8.3 节 main 的 15 行）和 status_interfaces 的接口包拆分，已经是准工程水准**——尤其 maintainer 邮箱也换成了真实邮箱，仓库的"对外形象"完整了。

---

## 10. 完整运行手册（把第 3 章全部跑起来）

```bash
# 每个新终端都要先做：
source /opt/ros/jazzy/setup.bash
source ~/ros2-learning/chapt3/topic_ws/install/setup.bash

# ---------- 链路 A：小说朗读（4 个终端）----------
# T1: 提供小说下载服务
cd ~/ros2-learning/chapt3 && python3 -m http.server 8000
# T2: 发布节点
ros2 run demo_python_topic novel_pub_node
# T3: 订阅朗读节点（需要先: sudo apt install espeak-ng && pip install espeakng）
ros2 run demo_python_topic novel_sub_node
# T4: 观察工具
ros2 topic echo /novel

# ---------- 链路 B：海龟控制（3 个终端）----------
# T1: 仿真器
ros2 run turtlesim turtlesim_node
# T2: 画圈（二选一）或 P 控制（二选一）
ros2 run demo_cpp_topic turtle_circle
ros2 run demo_cpp_topic turtle_control
# T3: 观察工具
ros2 topic echo /turtle1/cmd_vel
ros2 topic hz /turtle1/pose

# ---------- 链路 C：系统状态监控（topic_practice_ws，先装依赖）----------
# 一次性依赖：
sudo apt install qtbase5-dev python3-psutil
# 每个终端（注意：链路 C 的工作空间和链路 A/B 的 topic_ws 是两个！source 对应的）
source /opt/ros/jazzy/setup.bash
source ~/ros2-learning/chapt3/topic_practice_ws/install/setup.bash
# 编译（首次）：
cd ~/ros2-learning/chapt3/topic_practice_ws && colcon build
# T1: 采集发布节点
ros2 run status_publisher sys_status_pub
# T2: Qt 显示节点（也可用 ros2 topic echo /sys_status 代替）
ros2 run status_display sys_status_display
# 也可以单独跑 Qt 入门垫场节目：
ros2 run status_display hello_qt

# ---------- 通用调试五件套 ----------
ros2 node list           # 网里有哪些节点
ros2 node info /novel_pub  # 某节点的发布/订阅清单
ros2 topic list          # 网里有哪些话题
ros2 topic info /novel   # 某话题的发布/订阅者数量
ros2 topic echo /novel   # 实时偷听某话题
```

---

## 11. 自测 12 题（概念 4 / 动手 3 / 工程 3 / 实战 2）

做题规则：先不看答案，全部写在纸上或注释里，再对答案。题目全部针对**你仓库里的代码**。

### 概念题（检验"真理解"）

**Q1.** 你的 `novel_pub_node.py` 中，`timer_callback` 是谁在什么时机调用的？如果删掉 `main` 里的 `rclpy.spin(node)`，`timer_callback` 还会被调用吗？为什么？

**Q2.** 你的 `novel_pub_node.py` 里 `create_publisher(String, 'novel', 10)` 和 `novel_sub_node.py` 里 `create_subscription(String, 'novel', self.novel_callback, 10)`，两个 `10` 分别约束什么？两边配对需要满足哪三个条件，错一个会发生什么（有报错吗）？

**Q3.** `NovelPubNode` 为什么要 `super().__init__(node_name)`？如果删掉这行，第一个崩溃的是哪一行代码、报什么类型的错？`rclpy.init()` 和 `super().__init__()` 干的事有何本质区别（一个管什么范围，一个管什么范围）？

**Q4.** 你的 `setup.py` 里 `entry_points` 写着 `'novel_pub_node=demo_python_topic.novel_pub_node:main'`。请完整描述：敲下 `ros2 run demo_python_topic novel_pub_node` 回车之后，到你 `main()` 的第一行执行之前，中间发生了哪几步？如果新开一个没有 source 过 `install/setup.bash` 的终端执行同样命令，会在哪一步失败？

### 动手题（上机验证）

**Q5.** 修改 `novel_pub_node.py`：发布周期从 5 秒改成 1 秒，且每次发布**连续的两行**（一次 get 两条、拼成一条消息发布）。写出你改的每一行。提示：只需改 3 处以内；注意队列只剩 1 行时的边界处理（别让 get 阻塞）。

**Q6.** 不修改任何代码，只用命令行工具，让 turtlesim 里的海龟原地转圈。写出命令。再解释：`turtle_control` 运行时，`/turtle1/cmd_vel` 上同时有你的节点和命令行工具两个发布者，海龟听谁的？

**Q7.** 给 `turtle_control.cpp` 加上参数化目标点：`declare_parameter<double>("target_x", 1.0)`、`target_y` 同理，构造函数里读入替代写死的 `target_x_{1.0}`，然后从命令行启动 `ros2 run demo_cpp_topic turtle_control --ros-args -p target_x:=8.0 -p target_y:=8.0`，观察海龟跑向新目标。写出改动的代码行（rclcpp 参数 API 可查文档：`get_parameter("target_x").get_value<double>()`）。

### 工程题（进项目会遇到）

**Q8.** 你的 `novel_sub_node` 按 Ctrl+C 打 traceback，`novel_pub_node` 不打。指出 sub 节点 `main` 缺了什么结构、`speech_thread_` 缺了什么属性，写出修正后的 `main`（及需要补的 import）。

**Q9.** 假设你要在 `demo_cpp_topic` 里新增第三个节点文件 `src/turtle_square.cpp`（发方轨迹），`CMakeLists.txt` 需要改哪几处？为什么 Python 包加一个新节点文件几乎不用动构建配置（除了 setup.py 一行），C++ 包却要动 CMakeLists 三处？再回答：用了 `--symlink-install` 后，改 `.py` 不用重编译，改 `.cpp` 为什么仍然必须 `colcon build`？

**Q10.** 实验：sub 节点运行时，执行 `ros2 topic pub /novel std_msgs/msg/String "{data: 'test'}" --rate 1`。novel_sub 收得到吗？为什么两个都叫 String、都有 data 字段，却互不相认？（提示：想想"类型"在 ROS 里是怎么被唯一标识的。）如果要让你写一个能收 std_msgs/String 的订阅者，你代码里要改哪两处？

**实战题（针对 topic_practice_ws）**

**Q11.** 你的 `SystemStatus.msg` 为什么必须放在独立的 `status_interfaces` 包里，而不是定义在 `status_publisher` 包里？给出至少两个理由（其中一条和构建体系有关）。另外：`ros2 interface show status_interfaces/msg/SystemStatus` 能查到你的消息，说明 .msg 文件在 colcon build 之后变成了什么？

**Q12.** `sys_status_display.cpp` 的订阅回调里，为什么不直接调用 `label_->setText(text)`，而要绕一大圈用 `QMetaObject::invokeMethod(..., Qt::QueuedConnection)`？如果直接调，故障是"必然崩溃"还是别的性质？再回答 main 的线程安排：为什么 `app.exec()` 必须留在主线程、`rclcpp::spin` 放进子线程？Ctrl+C 和"点窗口的 ×"两种退出分别走哪条代码路径？

---

### 参考答案

**A1.** 调用者是 rclpy 的执行器（executor，默认单线程 SingleThreadedExecutor），时机是：`rclpy.spin(node)` 进入事件循环后，每圈检查注册的定时器，发现距上次调用已满 5 秒，就调用一次 `timer_callback`。删掉 spin 后**不会被调用**——`create_timer(5, self.timer_callback)` 只是"登记"（记录"5 秒后请调这个函数"），真正检查登记表并派发的循环就是 spin；没有 spin，`__init__` 装配完进程就退出，回调一次都不会执行（对应实验 5-1 现象）。

**A2.** 发布端的 10 约束**发送缓存**：没有订阅者或订阅者来不及收时，最多保留最近 10 条，满了丢最旧（keep_last 策略）；订阅端的 10 约束**接收缓存**：回调来不及处理时最多积压 10 条。配对三条件：**话题名相同（'novel'）、消息类型相同（example_interfaces.msg.String，连"哪个包的 String"都要一致）、QoS 兼容（两边都是默认 reliable）**。错任何一个都**不会有任何报错**——两边安静地各跑各的，话题名错了等于进了平行频道（实验 6-3 验证过），这是话题通信最阴险的坑，必须用 `ros2 topic list/info` 主动排查。

**A3.** `super().__init__(node_name)` 让 Node 基类完成节点注册：初始化内部句柄、创建 logger、向 DDS 声明节点存在。删掉后第一个崩的是下一行 `self.get_logger()`，报 AttributeError（Node 内部状态没建立）。区别：`rclpy.init()` 管**进程级/全局**环境（全局上下文、DDS 初始化、信号处理器，一个进程一次）；`super().__init__()` 管**节点级**资源（这个节点自己的名字、logger、发布/订阅句柄）。一个是"开机"，一个是"开某个应用"。

**A4.** 步骤：① `ros2` 命令行工具根据 `AMENT_PREFIX_PATH` 找到 `install/demo_python_topic/`，在 `lib/demo_python_topic/` 下发现入口脚本 `novel_pub_node`；② 操作系统启动 Python 解释器执行这个脚本（它是 setup.py 的 entry_points 在 colcon build 时**自动生成**的，内容核心就是 `from demo_python_topic.novel_pub_node import main; main()`）；③ import 触发你的模块加载（顶层代码执行）；④ 调用 `main()`。没 source 的终端会在**第①步**失败：`AMENT_PREFIX_PATH` 里没有你的 install 路径，报 `Package 'demo_python_topic' not found`——不是代码错了，是"包没在环境里注册"（实验 2-2）。

**A5.** 改 `__init__` 里 `self.create_timer(5, ...)` → `self.create_timer(1, ...)`；`timer_callback` 改为取两条：

```python
def timer_callback(self):
    if self.novels_queue_.qsize() > 0:          # 边界：只剩 1 行也能发
        line = self.novels_queue_.get()
        if self.novels_queue_.qsize() > 0:      # 第二条先查再取，避免空队列 get() 阻塞卡死执行器
            line += '\n' + self.novels_queue_.get()
        msg = String()
        msg.data = line
        self.novel_publisher_.publish(msg)
        self.get_logger().info(f'发布了：{msg}')
```

关键得分点：**第二条取出前必须再判一次 qsize**——`Queue.get()` 在空队列上无限阻塞，而回调阻塞 = 整个节点所有事件停摆（实验 5-3 的教训）。

**A6.** `ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "{angular: {z: 1.0}}" --rate 10`（rate 要够高，turtlesim 的速度是"保持型"，持续发才持续转）。两个发布者同时发时，海龟**谁的最新听谁的**（订阅方逐条处理，后到的覆盖先到的）——这不是"商量好"的结果，而是消息流竞争：两个发布者以各自频率写，海龟按到达顺序执行，效果近似"抖动/看谁快"。引申认知：**一个话题多发布者是合法但危险的**，工程上要保证只有一个控制源（这正是"仲裁/模式切换"节点存在的意义，后续章节会见到）。

**A7.** 私有成员声明不动，构造函数改为：

```cpp
explicit TurtleControlNode(const std::string& node_name):Node(node_name)
{
    target_x_ = this->declare_parameter<double>("target_x", 1.0);
    target_y_ = this->declare_parameter<double>("target_y", 1.0);
    publisher_ = this->create_publisher<geometry_msgs::msg::Twist>("/turtle1/cmd_vel",10);
    subscriber_ = this->create_subscription<turtlesim::msg::Pose>("/turtle1/pose",10,
        std::bind(&TurtleControlNode::on_pose_received_,this,std::placeholders::_1));
}
```

（`declare_parameter<double>` 声明并返回值，一步完成；原 `double target_x_{1.0};` 的花括号默认值可删或保留作兜底。）改完 `colcon build` 重新编译。预期：海龟跑向 (8.0, 8.0)。延伸：想运行中改参数要加参数回调（`add_parameter_set_callback`，进阶内容，先知道有这个东西）。

**A8.** 缺三样：① `except (KeyboardInterrupt, ExternalShutdownException)` 接住 Ctrl+C 触发的异常（Jazzy 下 spin 会抛它）；② `finally` 里的 `node.destroy_node()` + `rclpy.shutdown()` 清理；③ 线程缺 `daemon=True`。修正版 `main`：

```python
from rclpy.executors import ExternalShutdownException   # 顶部补 import

def main():
    rclpy.init()
    node = NovelSubNode('novel_sub')
    try:
        rclpy.spin(node)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass
    finally:
        node.destroy_node()
        if rclpy.ok():
            rclpy.shutdown()
```

线程处：`threading.Thread(target=self.speak_thread, daemon=True)`。得分点：能说清"裸奔的 spin 在 Ctrl+C 时抛异常导致清理代码被跳过"。

**A9.** CMakeLists 三处：① `add_executable(turtle_square src/turtle_square.cpp)`；② `ament_target_dependencies(turtle_square rclcpp geometry_msgs)`（若用到 turtlesim 消息则加）；③ 把 `turtle_square` 加进 `install(TARGETS turtle_circle turtle_control turtle_square DESTINATION ...)`。原因：C++ 是**编译型**语言，构建系统必须提前知道"哪个文件编成哪个可执行文件、链接哪些库、装到哪"——三件事对应三处配置；Python 是解释型，"可执行入口"只是 setup.py 里一行"函数名→命令名"的映射声明，加文件本身不需要构建。改 .cpp 必须重编译是因为 install 里的成品是**机器码二进制**，源码改了二进制不会自己变；改 .py 不用重编译（--symlink-install 下）是因为 install 里是指向 src 的**软链接**，解释器每次运行都现场读源码。

**A10.** 收不到。虽然 `std_msgs/msg/String` 和 `example_interfaces/msg/String` 字段同名（都是 `string data`），但 ROS 的类型标识是**包名+消息名+字段定义生成的类型哈希**（`rosidl` 生成的 type support），两包的 String 哈希不同 → DDS 层认为**是两个不同的类型** → 匹配失败 → 无声断连（没报错，sub 安静）。验证：`ros2 topic pub` 会警告类型不匹配（或发布一个没人收的新话题）。改两处：sub 文件顶部 `from example_interfaces.msg import String` → `from std_msgs.msg import String`；`create_subscription` 里第一个参数换掉——话题名 'novel' 不用动（名字没变，只是类型换了，等于换了个频道）。核心认知：**"长得像"不算"同一个类型"，跨包的同名消息类型互不相认**；所以项目里统一消息来源（标准包或自己的接口包）是硬规矩——你新提交的 status_interfaces 正是这个规矩的实践，见第 8 节。

**A11.** 理由至少三个（答出两个即算过，但要有"构建体系"那条）：① **双语言共享**：发布方是 Python、显示方是 C++，都要拿到消息定义；消息生成机制（rosidl）挂在 ament_cmake 接口包体系上，若定义放在 ament_python 的 status_publisher 包里，C++ 的 status_display 没法对它声明编译依赖（`find_package` + 链接都无从谈起），依赖关系会乱；② **接口是契约**：字段一变两边都受影响，独立成包 + 两边各自 `<depend>status_interfaces</depend>`，谁动了契约一目了然，且可用 `colcon build --packages-above status_interfaces` 精准重编下游；③ **复用**：以后加"存数据库/上报云端"的节点，直接依赖接口包即可，不用碰发布方。第二问：.msg 在构建时被 `rosidl_generate_interfaces`（rosidl_default_generators）翻译成了各语言的类型支持代码——Python 的 `status_interfaces.msg.SystemStatus` 类（装进 install 的 site-packages）+ C++ 的 `status_interfaces/msg/system_status.hpp` 头文件和类型支持库，`ros2 interface show` 读的就是这套注册后的信息。

**A12.** 因为回调由 rclcpp 执行器调用，而 spin 被 main 放在了子线程，所以**回调运行在子线程**；Qt（和几乎所有 GUI 框架）的铁律是：**控件只能被创建它的线程（主线程）操作**。直接 setText 是跨线程操作 GUI，属于**未定义行为**——不是"必然崩溃"，而是**随机故障**：可能正常、可能花屏、可能段错误，复现率不稳定（这比必崩的 bug 更难查，参见实验 8-4）。`invokeMethod + Qt::QueuedConnection` 的做法是把"更新 UI"打包成事件投进 Qt 主线程队列，由 app.exec() 循环亲自执行。线程安排：GUI 必须主线程（铁律反推）→ `app.exec()` 占主线程；ROS 事件循环没有线程限制 → spin 进 `std::thread`。两条退出路径：**Ctrl+C** → ROS 上下文关闭 → `rclcpp::on_shutdown` 回调 → 投递 quit 给 Qt → `app.exec()` 返回 → `spin_thread.join()` → 退出；**点窗口 ×** → Qt `aboutToQuit` 信号 → `rclcpp::shutdown()` → spin 内部等待被打断、spin 返回 → join → 退出。两条路互为对方的"退路"，不留孤儿线程。

---

## 附：复习路线建议

1. **第一遍（对照代码）**：开着仓库，按 3→4→5→6 的顺序，每节做完该节的验证实验（共 16 个，一个都别跳）。
2. **第二遍（脱离文档）**：只看你的源码，逐行给自己讲"这行干嘛的、谁调用、删了会怎样"，讲不出来的回来查。
3. **第三遍（实战）**：吃透第 8 节链路 C，重点是把 8.3 的"双事件循环 + 跨线程投递 + 优雅关闭"讲到能白板画出来——这是三条链路里最接近真实机器人项目的一个。
4. **第四遍（自测）**：做 12 道题，动手题必须真上机。
5. **修完第 9 节的 ①②⑤⑨** 四个最值得修的问题，把修正 commit 推上你的仓库——这份"review 意见 + 修复"本身就是将来实习面试里"你做过什么"的好素材。

> 记住你的目标：2027 暑假实习。第 3 章这些概念（节点/话题/回调/事件循环）是所有机器人框架（ROS 2、ROS 1、甚至很多中间件）的公共语言，花一周吃透它，后面的传感器、TF、导航全部是它的变奏。

