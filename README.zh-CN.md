<a href="https://julianization.github.io/vanguard/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark-zh.webp">
    <img src=".github/assets/hero-light-zh.webp" width="100%" alt="雨夜的天桥上，巨型粉色全息果冻俯视着一个仰头的人。Vanguard：从使用 AI，到带领 AI。">
  </picture>
</a>

<p align="center">
  <b>一个应用，管好你所有的 agent。</b><br>
  Claude Code、Codex、程小帮和你电脑上的其他 agent，变成一支小队。<br>
  你派活、拍板、看全局，它们之间自己接力。
</p>

<p align="center">
  <a href="https://github.com/Julianization/vanguard-app/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/Julianization/vanguard-app?style=flat-square&label=release&color=E67700"></a>
  <img alt="macOS 13.4 及以上" src="https://img.shields.io/badge/macOS-13.4%2B-1D1D1F?style=flat-square&logo=apple&logoColor=white">
  <img alt="Apple 芯片" src="https://img.shields.io/badge/Apple%20silicon-arm64-1D1D1F?style=flat-square">
  <a href="https://github.com/Julianization/vanguard-app/releases"><img alt="下载次数" src="https://img.shields.io/github/downloads/Julianization/vanguard-app/total?style=flat-square&color=0A7CFF"></a>
  <a href="https://github.com/stablyai/orca"><img alt="基于 Orca" src="https://img.shields.io/badge/built%20on-Orca-6E6E73?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://github.com/Julianization/vanguard-app/releases/latest/download/Vanguard.dmg">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/download-dark-zh.svg">
      <img src=".github/assets/download-light-zh.svg" height="52" alt="下载 Mac 版">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://julianization.github.io/vanguard/"><b>官网</b></a>
  &nbsp;·&nbsp; <a href="#影片">影片</a>
  &nbsp;·&nbsp; <a href="#安装">安装</a>
  &nbsp;·&nbsp; <a href="#常见问题">常见问题</a>
  &nbsp;·&nbsp; <a href="README.md">English</a>
</p>

<br>

<img src=".github/assets/statement-zh.webp" width="100%" alt="以前，你夹在 AI 中间：把 Codex 的结论复制给 Claude Code，一遍遍点“允许”，盯着谁做完了、谁卡住了。现在，它们是一支队伍。你只管派活、拍板、看全局。">
<img src=".github/assets/before-after-zh.webp" width="100%" alt="之前：十几个窗口，你夹在中间。一道光扫过。之后：一个窗口，一支小队。">
<img src=".github/assets/assign-zh.webp" width="100%" alt="第一幕，派活。@ 一个 Bot 它就开工，Bot 之间自己接力，一条消息最多接力 12 轮。">
<img src=".github/assets/decide-zh.webp" width="100%" alt="第二幕，拍板。要你拍板的事一件不漏，批准、拒绝、回答都能在刘海上就地完成。">
<img src=".github/assets/oversee-zh.webp" width="100%" alt="第三幕，看全局。像素办公室、用量和预算、刘海上的各家额度。">
<img src=".github/assets/switchboard-zh.webp" width="100%" alt="总机。五条线，每条都经你同意：你的 Bot、终端里的 agent、桌面 App、来访的 agent、另一台 Mac。">
<img src=".github/assets/squad-zh.webp" width="100%" alt="每个 Bot 都是你的队友：Forge、Lens、Harbor、程小帮，发呆、看书、打字、用电脑。">

<br>

## 影片

<a href="https://github.com/Julianization/vanguard-app/releases/latest/download/Vanguard-film-1080p.mp4">
  <img src=".github/assets/film-poster.jpg" width="100%" alt="Vanguard 影片：蜂蜜果冻图标悬在地球的弧线上。点击播放。">
</a>

<p align="center"><sub>▶ <b>看影片</b> · 1080p · MP4 · 画面均为演示数据</sub></p>

<br>

## 安装

1. **下载** [`Vanguard.dmg`](https://github.com/Julianization/vanguard-app/releases/latest/download/Vanguard.dmg)，打开后把 Vanguard 拖进「应用程序」。会用终端的话，一行命令：

   ```bash
   curl -L -o ~/Downloads/Vanguard.dmg https://github.com/Julianization/vanguard-app/releases/latest/download/Vanguard.dmg && open ~/Downloads/Vanguard.dmg
   ```

2. **放行一次。** 不是 App Store 来的应用，macOS 第一次会拦下：打开「系统设置 → 隐私与安全性」，点「仍要打开」。提示「已损坏」时运行：

   ```bash
   xattr -dr com.apple.quarantine "/Applications/Vanguard.app"
   ```

3. **选聊天还是终端。** 首次打开只问这一件事，两边都有实时预览。然后跟着 10 站导览走一遍。

第一次打开，Vanguard 会找到你的 agent，建好 Pilot、Codex、程小帮三个 Bot 和一个「小队」群，接入前逐项问你，再把 HUD 放到刘海上。

> [!IMPORTANT]
> **默认是完全放权**：agent 改文件、跑命令不会每次都问。想每一步都确认，到「设置 → Agent」把新会话的初始权限改成「需要批准」。Vanguard 只驱动你电脑上已有的 agent，请先装好并登录。

<br>

## 你在用的 agent，都能接

<p>
  <img src=".github/assets/agent-claude.png" height="44" alt="Claude Code" title="Claude Code">&nbsp;&nbsp;
  <img src=".github/assets/agent-chatgpt.png" height="44" alt="Codex" title="Codex">&nbsp;&nbsp;
  <img src=".github/assets/agent-cursor.png" height="44" alt="Cursor" title="Cursor">&nbsp;&nbsp;
  <img src=".github/assets/agent-grok-bot.png" height="44" alt="Grok" title="Grok">&nbsp;&nbsp;
  <img src=".github/assets/agent-chengxiaobang.png" height="44" alt="程小帮" title="程小帮">
</p>

Claude Code、Codex、Cursor、Gemini、Grok、OpenCode、Aider、程小帮，还有 30 来种。Vanguard 不自带模型，也不替代任何 agent：它通过各家官方接口驱动，它们每次升级，Vanguard 也跟着变强。

<br>

## 常见问题

<details>
<summary><b>和直接开几个窗口，有什么区别？</b></summary>
<br>
agent 还是你在用的那些。Vanguard 加的是调度：@ 谁谁醒，Bot 之间互相接力，没被叫到的下次补上；终端里的 agent 能互相发消息；所有要你处理的事在一张清单里；各家 agent 的历史能在一处搜。
</details>

<details>
<summary><b>会不会把我的代码、密钥发出去？</b></summary>
<br>
Vanguard 自己不调模型。代码只交给你本来就在用的 agent，和你直接用它一样。没有遥测，不经云端中转；配对另一台电脑时，内容端到端加密、只走直连。
</details>

<details>
<summary><b>怎么更新？</b></summary>
<br>
在公司网络里不用管：它会在后台下好新版本，状态栏提示「新版本已就绪 · 重启更新」。在外面，回到这里重新下载最新版就好。
</details>

<details>
<summary><b>token 算谁的？</b></summary>
<br>
算各家 agent 自己登录的账号，和你直接用它一样。有多个账号时可以在 Vanguard 里切换。页面上的花费，是按本机记录和单价表估出来的。
</details>

<details>
<summary><b>为什么不自己做模型、自己写 agent？</b></summary>
<br>
Claude Code、Codex 这些已经是各家最强、迭代最快的执行者。Vanguard 用官方接口驱动它们，它们变强它就变强，力气只花在它们各自做不到的一件事上：让它们成为一支队伍。
</details>

<details>
<summary><b>只想要刘海上的 HUD，可以吗？</b></summary>
<br>
可以，装 <a href="https://github.com/Julianization/si-future-hud">SI Future HUD</a> 就行，它会继续维护。想带一支小队时再加 Vanguard，两个能装在同一台电脑上，各用各的数据目录。
</details>

<br>

<a href="https://github.com/Julianization/si-future-hud"><img src=".github/assets/family-zh.jpg" width="100%" alt="两款产品。Vanguard，整支小队；SI Future HUD，只要刘海。"></a>

<p align="center">想带整支小队，用 <b>Vanguard</b> &nbsp;·&nbsp; 只要刘海，用 <a href="https://github.com/Julianization/si-future-hud"><b>SI Future HUD</b></a></p>

<br>

## 致谢

Vanguard 基于开源项目 [Orca](https://github.com/stablyai/orca)（MIT 协议，© Lovecast Inc.）改造，Bot、群聊、工作区、终端这些底座来自它。这个仓库存放 Vanguard 的安装包、影片和说明。

<br>

<p align="center">
  <img src=".github/assets/icon.png" width="44" alt=""><br>
  <sub>作者 <a href="https://github.com/Julianization">许成凯</a> · 截图和动图均为演示数据</sub>
</p>
