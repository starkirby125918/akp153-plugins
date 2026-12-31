# AKP153 插件商店（akp153-plugins）

AKP153 主机（AJAZZ AKP153 / StreamDock 293S 的自研驱动与插件宿主，桌面客户端 `AKP153.exe`，1.2.0+）的**官方插件目录**。

## 怎么用

1. 打开 AKP153 客户端 → 顶栏「插件」→ 点「刷新在线」（等价 `POST /api/market/refresh`）
2. 商店会读取本仓库的 [`catalog.json`](catalog.json) 并显示下方插件；点「安装」即可（自动下载本仓库 Releases 里的 `*.streamDeckPlugin`，并在 `plugins.json` 记录来源与 sha256）
3. 也可以直接到 Releases 下载 `*.streamDeckPlugin` 文件手动安装（把文件拖进「插件」页，或 `POST /api/plugins/install`）

## 插件列表（v0.1.0）

| 插件 | UUID | 类型 | 说明 |
|---|---|---|---|
| AKP153 Demo | `com.akp153.demo` | 原生 A 协议 | 内置示例插件：绑定到按键后显示一张图，并申请亮度能力（会亮到 77%） |
| AKP153 Clock | `com.akp153.clock` | 原生 A 协议 | 时钟：按键显示当前时间 HH:MM，点击切换日期 |
| AKP153 Counter | `com.akp153.counter` | 原生 A 协议 | 计数器：每按一次 +1，按键显示当前计数 |

> 版本号与每个插件的 `manifest.json` 一致；Release 资产命名约定 `<uuid>.streamDeckPlugin`。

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
    }
  ]
}
```

| 字段 | 说明 |
|---|---|
| `id` | 全局唯一；用 `store:` 前缀与主机自带目录（`demo` / `clock` / `counter`）区分 |
| `name` / `description` / `author` / `category` | 商店展示用 |
| `version` | 语义化版本；比已安装版本高时 `update_available=true` |
| `uuid` | 插件 UUID，用于「已安装」判定与版本比较 |
| `url` | 非空时主机用 `curl.exe` 下载该地址的 zip 再安装（`zip` 置空） |
| `homepage` / `source` | 来源展示；本仓库条目固定 `source: "store"` |

## 安全说明

- 插件是 Windows 可执行程序（原生 A 协议），安装后由 AKP153 主机以子进程运行；请只安装你信任的插件。
- 安装时主机会记录 `source` 与 `sha256`（`%APPDATA%\akp153\plugins.json` 的 `records`），可在「插件」页人工比对。
- 本仓库只存放插件目录与发布包（`*.streamDeckPlugin`），不含任何源码或用户数据。
