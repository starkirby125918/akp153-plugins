# AKP153 插件商店（akp153-plugins）

AKP153 主机（AJAZZ AKP153 / StreamDock 293S 的自研驱动与插件宿主，桌面客户端 `AKP153.exe`，1.2.0+）的**插件目录**。

## 怎么用

1. 打开 AKP153 客户端 → 顶栏「插件」→ 点「刷新在线」（等价 `POST /api/market/refresh`）
2. 商店会读取本仓库的 [`catalog.json`](catalog.json) 并显示全部插件；点「安装」即可（自动下载对应的 `*.streamDeckPlugin`，并在 `plugins.json` 记录来源与 sha256）
3. 也可以直接到对应项目 Releases 下载 `*.streamDeckPlugin` 手动安装（把文件拖进「插件」页，或 `POST /api/plugins/install`）

## 目录里有什么

- **官方插件（3 个，本仓库 Release `v0.1.0` 资产）**：
  | 插件 | UUID | 说明 |
  |---|---|---|
  | AKP153 Demo | `com.akp153.demo` | 示例插件（原生 A 协议）：出图 + 亮度能力 |
  | AKP153 Clock | `com.akp153.clock` | 时钟：按键显示时间，点击切换日期 |
  | AKP153 Counter | `com.akp153.counter` | 计数器：按一次 +1 |
- **第三方开源插件（自动收录，约 237 个）**：通过 GitHub 搜索（`topic:streamdeck` / `stream-deck` / `elgato-stream-deck`、`streamdeck plugin` 等 6 组关键词，675 个候选仓库）逐个检查最新 Release，凡是带 `*.streamDeckPlugin` 资产的仓库收录一条（`source: "store"`，`url` 指向该仓库 Releases 的下载直链，`uuid` 取自资产文件名）。

> 第三方插件均为各自作者发布的开源/免费插件，**本仓库只做目录索引，未逐个实测**；部分插件需要配套软件（如 HWiNFO、OBS、Home Assistant 等）或仅支持特定系统。安装前请自行判断来源可信度。
> 已排除：仅 macOS 的插件、开发模板、与主机内置 `DEFAULT_GITHUB_SOURCES`（AudioSwitcher / HWiNFO / Flight Tracker / Text File Tools）重复的仓库、同 UUID 的重复仓库。
> 另有少数旧版 **HTML 入口插件**（manifest `CodePath` 为 `.html`，Elgato SDK 4 之前）主机不支持——安装后插件页会提示 `HTML-only plugin` 且 `code_path_ok=false`，不会启动。

## catalog.json 格式

```json
{
  "items": [
    {
      "id": "store:demo",
      "name": "AKP153 Demo",
      "version": "0.1.0",
      "description": "…",
      "author": "akp153",
      "category": "示例",
      "uuid": "com.akp153.demo",
      "zip": "",
      "url": "https://github.com/starkirby125918/akp153-plugins/releases/download/v0.1.0/com.akp153.demo.streamDeckPlugin",
      "homepage": "https://github.com/starkirby125918/akp153-plugins",
      "source": "store"
    },
    {
      "id": "gh:cgiesche/streamdeck-homeassistant",
      "name": "StreamDeck Homeassistant",
      "version": "3.9.0",
      "description": "Control your Home Assistant devices from StreamDeck",
      "author": "cgiesche",
      "category": "智能家居",
      "uuid": "de.perdoctus.streamdeck.homeassistant",
      "zip": "",
      "url": "https://github.com/cgiesche/streamdeck-homeassistant/releases/download/3.9.0/de.perdoctus.streamdeck.homeassistant.streamDeckPlugin",
      "homepage": "https://github.com/cgiesche/streamdeck-homeassistant",
      "source": "store"
    }
  ]
}
```

| 字段 | 说明 |
|---|---|
| `id` | 全局唯一：官方 `store:*`；第三方 `gh:<owner>/<repo>` |
| `name` / `description` / `author` / `category` | 商店展示用 |
| `version` | 语义化版本（取自 Release tag，去掉前导 `v`）；比已安装版本高时 `update_available=true` |
| `uuid` | 插件 UUID（第三方取自资产名 `<uuid>.streamDeckPlugin`），用于「已安装」判定与版本比较 |
| `url` | 下载直链；非空时主机用 `curl.exe` 下载该地址的 zip 再安装（`zip` 置空） |
| `homepage` / `source` | 来源展示；本仓库条目固定 `source: "store"` |

## 安全说明

- 插件是 Windows 可执行程序（Elgato SDK 插件或原生 A 协议插件），安装后由 AKP153 主机以子进程运行；请只安装你信任的插件。
- 安装时主机会记录 `source` 与 `sha256`（`%APPDATA%\akp153\plugins.json` 的 `records`），可在「插件」页人工比对。
- 本仓库只存放目录与 3 个官方插件发布包（`*.streamDeckPlugin`），不含任何源码或用户数据。
