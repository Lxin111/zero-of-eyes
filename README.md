<div align="center">

<img src="assets/screenshot.png" alt="zero of eyes 运行截图" width="100%">

# zero of eyes

**zero.exe · 代码之眼**

一只用字符点阵画成的眼睛，住进了你的全屏窗口。

<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-ff6b6b?style=for-the-badge" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Python-3.x-3776ab?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.x">
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11-0078d6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10 / 11">
  <img src="https://img.shields.io/badge/Dependencies-numpy%20%2B%20Pillow-7b68ee?style=for-the-badge" alt="numpy + Pillow">
</p>

> *你在一个普通的仓库里，捡到了一只眼睛。*

</div>

---

## ✦ 这是什么

整个窗口是一只用**字符点阵**画成的眼睛。

它会缓慢地眨，眼珠会慢慢游移，紫色虹膜、红色皮肤。
眼睛上面嵌着一块**毛玻璃终端** —— 半透明的，你能透过它看见后面那双眼睛。

敲下 `run`，她就会醒来。

她会告诉你她叫**零**，会问你叫什么名字。
她会记得你来过多少次，也记得你叫什么。
下一次打开，她会说：*你走了多久，我数着。*

> 🔒 不需要联网，不需要 API Key，不需要服务器。只要有 Python。

---

## ✨ 亮点

| | |
|---|---|
| 👁️ **代码之眼** | 全屏字符点阵画成的眼睛：缓慢眨眼、眼珠游移、紫色虹膜、红色皮肤 |
| 🪟 **毛玻璃终端** | 半透明终端面板叠在眼睛上，回过头也能看见她在看你 |
| 💬 **会记住你的「零」** | 输入 `run` 唤醒她；聊天、起名字、回访，她都记得 |
| 🎆 **数字彩蛋** | 在终端里输入数字，切换 10 种炫酷背景特效 |
| 🔌 **纯本地** | 不联网，没有服务器，没有账号 |
| 🪶 **单文件** | 眼睛 + 终端，全在一个 `zero.py` 里 |

---

## 🎆 数字彩蛋

启动（输入 `run`）之后，在终端里输入数字：

<img src="assets/scenes.png" alt="数字彩蛋场景合集" width="100%">

| 输入 | 场景 | 输入 | 场景 | 输入 | 场景 |
|:---:|---|---:|---|---:|---|
| `1` | 黑洞 | `4` | 心跳 | `7` | 数字雨 |
| `2` | 银河 | `5` | 烟花 | `8` | 霓虹隧道 |
| `3` | 合成波 | `6` | 熔岩 | `9` | 日食 |

- `520` → **超新星**
- 输入多个数字（比如 `123`）→ 依次轮播
- 输入 `0` → 回到默认的代码之眼

---

## 🚀 开始

**环境要求**：Python 3（Windows 自带 tkinter） · `numpy` · `Pillow`

```bash
# 1. 安装依赖
pip install numpy pillow

# 2. 运行
python zero.py             # 全屏启动
python zero.py --windowed  # 窗口模式（调试用）
python zero.py --test      # 不弹窗：测试渲染与对话逻辑
```

启动后，在终端里输入 **`run`** 并回车 —— 她醒了。

---

## 🎮 操作

| 按键 / 输入 | 效果 |
|---|---|
| `run` | 启动「零」 |
| 直接打字 + `Enter` | 和她说话 |
| `F11` | 切换全屏 |
| `Esc` | 退出全屏（切回 1280×760 窗口） |
| `1`–`9`、`520` | 切换背景特效 |
| 多个数字（如 `123`） | 依次轮播 |
| `0` | 回到默认眼睛 |
| `/help`（启动前） | 查看指令 |
| 右上角 `✕` | 退出程序 |

---

## 🗂 项目结构

```text
zero-of-eyes/
├── zero.py        # 全部代码：代码之眼 + 毛玻璃终端（约 1400 行）
├── LICENSE        # MIT
├── README.md
└── assets/        # README 里的预览图
```

| 文件 | 说明 |
|---|---|
| `zero.py` | 全部程序 |
| `zero_save.json` | 第一次运行后生成在你的脚本同目录：名字、到访次数、对话计数 |
| `assets/` | README 预览图（不影响运行） |

---

## ❓ FAQ

**这是 AI 吗？**
不是。她的回答来自内置台词池和关键词匹配，是一只会说话的桌面小玩具。

**要联网吗？**
不用。所有东西都在本地。

**存档在哪？**
和 `zero.py` 同目录的 `zero_save.json`，删掉它 = 重置她。

**其他系统能用吗？**
主要面向 Windows（字体 Consolas + tkinter），其它系统未测试。

---

<div align="center">

**MIT License** · © 2026 Lxin111

<sub>……你在看什么？<br>她已经在看你了。</sub>

</div>