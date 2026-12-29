# Arknights Town HD · 泰拉居民

<img src="images/cover.png" width="220" alt="Amiya and Kal'tsit at a cottage window" align="right">

**[Download for Windows](https://github.com/yan-gck/ArknightsTownHD/releases/latest)** · [中文安装说明](#中文安装说明) · [tModLoader on Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3840076111)

Meet 28 Terraria town NPCs with 56 normal and Shimmer appearances. Each has an animated character, a conversation portrait and its own set of greetings. In v0.4.1, the Guide wears Amiya’s 溶溶月 outfit and casts a glowing star.

This Windows release works with the Steam edition of Terraria. It was tested with **1.4.6.2**. The launcher also recognizes **1.4.5.8**. The separate tModLoader edition only needs a Workshop subscription and in-game activation.

<br clear="right">

## Install on Windows

1. Open the [latest release](https://github.com/yan-gck/ArknightsTownHD/releases/latest) and download **both** ZIP files under **Assets**. GitHub’s automatic *Source code* links contain the project page and documentation.

   | File in v0.4.1 | Contents |
   | --- | --- |
   | [1 · Client](https://github.com/yan-gck/ArknightsTownHD/releases/download/v0.4.1/ArknightsTownHD-v0.4.1-1-Client.zip) | Launcher, character editor, GPU textures, settings, guides and client source |
   | [2 · Art](https://github.com/yan-gck/ArknightsTownHD/releases/download/v0.4.1/ArknightsTownHD-v0.4.1-2-Art.zip) | Animation sheets and portraits for the editor |

2. Use **Extract All** twice. Set **the same destination** both times, for example `C:\Games\TownHD`. Merge the two `ArknightsHD_GPU` folders. Check that `Assets` contains `GPU`, `Compact` and `Portraits` side by side. Allow about 9 GB free for the downloads and installation.
3. In Steam, right-click **Terraria → Manage → Browse local files**. Copy the folder path into `ArknightsHD_GPU\game-path.txt`, replacing all the text. Leave out quotes and the filename `Terraria.exe`.
4. Exit Terraria, keep Steam running and double-click **ArknightsTownHD.exe**. The launcher builds a modified copy in `Runtime` and reuses your installed game assets. It leaves the Steam executable unchanged and uses your normal saves. Launch Terraria from Steam to play without HD visuals.

## Customize a character

Open **CharacterEditor.exe**, select an appearance and press **Ctrl+D**. Import a transparent `portrait.png` or a UTF-8 `dialogue.json`. The [English DIY guide](docs/DIY.en.txt) translates the editor buttons. Try the [English dialogue example](docs/dialogue.example.en.json) to get started.

The editor UI and built-in stories use Simplified Chinese. Other game languages keep Terraria’s original greetings until you import custom dialogue. Back up `Custom` and `settings.json` before updating.

[Full installation guide](docs/INSTALL.en.txt) · [Character editor preview](images/editor.png) · [File checksums](https://github.com/yan-gck/ArknightsTownHD/releases/download/v0.4.1/SHA256SUMS.txt)

## 中文安装说明

原版高清客户端适用于 Windows 版 Steam 泰拉瑞亚，已在 **1.4.6.2** 测试。使用 tModLoader 的玩家可直接[订阅工坊版](https://steamcommunity.com/sharedfiles/filedetails/?id=3840076111)，启用模组并重新加载。

1. 前往[下载页](https://github.com/yan-gck/ArknightsTownHD/releases/latest)，在 **Assets** 下下载 **1-Client.zip** 和 **2-Art.zip** 结尾的两个压缩包。GitHub 自动生成的 Source code 只包含本仓库的说明和预览。
2. 在两个压缩包上分别选择「全部提取」，**手动选同一个目标目录**。合并后应只有一个 `ArknightsHD_GPU`，里面的 `Assets` 下应并排放着 `GPU`、`Compact` 和 `Portraits`。
3. 在 Steam 右键 Terraria → 管理 → 浏览本地文件。复制文件夹路径，替换 `game-path.txt` 的全部内容。只填目录，不加引号或 `Terraria.exe`。
4. 退出游戏，保持 Steam 运行。双击 **ArknightsTownHD.exe** 进入高清版。首次启动在 `Runtime` 生成独立副本，沿用原版存档。要玩原版，退出后从 Steam 直接启动即可。
5. 双击 **CharacterEditor.exe** 调整大小、名字或取景。选中普通或微光形态，按 **Ctrl+D** 导入立绘和台词。更新前备份 `Custom` 和 `settings.json`。

本次普通向导换上「溶溶月」，微光形态保留「炉芯终曲」。星光施法动作由本模组编排，沿用原版战斗数值。

<details>
<summary>View Amiya’s five animations · 查看溶溶月动作分解</summary>

![Idle, walking, sitting, interacting and casting](images/amiya.png)
</details>

## Credits

Unofficial, non-commercial fan project. Requires a separately installed copy of Terraria. Terraria belongs to Re-Logic. Arknights characters, art and animations belong to Hypergryph and their respective rights holders. Asset references include [PRTS Wiki](https://prts.wiki/) and Ark-Models. The cover and custom Simplified Chinese dialogue were made with Gemini assistance. The client includes Mono.Cecil and its MIT license.
