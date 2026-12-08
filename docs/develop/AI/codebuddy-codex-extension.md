---
title: 在 CodeBuddy 中安装 Codex 扩展：命令行方案
# comments: true
tags:
  - AI
  - Codex
  - CodeBuddy
---

# 在 CodeBuddy 中安装 Codex 扩展：命令行方案

VS Code 里能直接搜到 OpenAI 的 Codex 扩展（`openai.chatgpt`），CodeBuddy 里却搜不到。原因是两边连接的扩展市场不同：Codex 只上架在微软官方市场，而 CodeBuddy CN 默认使用 Open VSX。最省事的办法是用自带的命令行工具安装。

![c7f3d69dbd792ebe5e4092bc936b6c78.png](https://i.imgant.com/v2/FzOGdBz.png)

> 建议搭配阅读：
>
> - [Codex 指南](/develop/ChatGPT/)
> - [CC Switch：Claude Code / Codex 模型切换工具](cc-switch/)
> - [AI Coding Agent：从代码补全到自主软件工程](ai-coding-agent/)

## 为什么搜不到

| 环境 | 默认扩展市场 | 能否搜到 Codex |
|------|-------------|---------------|
| VS Code | 微软官方市场 `marketplace.visualstudio.com` | 可以 |
| CodeBuddy CN | Open VSX `open-vsx.org` | 通常搜不到 |

CodeBuddy CN 的应用配置里写着扩展市场地址：

```json
"extensionsGallery": {
  "serviceUrl": "https://open-vsx.org/vscode/gallery",
  "itemUrl": "https://open-vsx.org/vscode/item"
}
```

## 用 CLI 安装

### 1. 确认命令行工具可用

CodeBuddy CN 的命令行工具是 `buddycn`：

```bash
buddycn -v
```

输出类似：

```text
CodeBuddy CN 5.0.0
```

如果提示命令不存在，先确认安装时已把 `buddycn` 加入 `PATH`；国际版 CodeBuddy 的命令可能是 `buddy`，按实际安装情况替换即可。

### 2. 安装 Codex 扩展

```bash
buddycn --install-extension openai.chatgpt --force
```

实测输出：

```text
Installing extensions...
Installing extension 'openai.chatgpt'...
Extension 'openai.chatgpt' v26.1201.41126 was successfully installed.
```

`--force` 表示安装或更新到当前市场可用的最新版本；如果要指定版本，可以写成 `openai.chatgpt@版本号`。

### 3. 验证并重载

```bash
buddycn --list-extensions --show-versions | grep openai.chatgpt
```

看到类似下面这一行就说明装好了：

```text
openai.chatgpt@26.1201.41126
```

命令行安装不会自动刷新已经打开的扩展宿主，重启 CodeBuddy CN，或执行“Developer: Reload Window”，扩展列表里就会出现 Codex。首次打开 Codex 面板时，按提示用 ChatGPT 账号登录即可。

!!! info "账号要求"
    Codex 扩展需要 ChatGPT Plus、Pro、Business、Edu 或 Enterprise 计划；免费账号无法使用。

## 备选：改用微软官方市场

在 IDE 设置里搜索 `gallery`，或直接编辑用户设置文件 `~/Library/Application Support/CodeBuddy CN/User/settings.json`：

```json
{
  "extensions.gallery.url": "https://marketplace.visualstudio.com",
  "extensions.gallery.selectedServiceUrl": "https://marketplace.visualstudio.com/_apis/public/gallery"
}
```

`extensions.gallery.url` 是市场地址，`extensions.gallery.selectedServiceUrl` 是扩展服务实际调用的地址。重启后到扩展面板搜索 `Codex` 即可；若仍搜不到，回到上面的 CLI 方案。

## 常见坑

### 不要改应用内置配置

直接修改 `/Applications/CodeBuddy CN.app/Contents/Resources/app/product.json` 里的 `extensionsGallery` 会破坏 macOS 应用签名，应用更新也可能覆盖这类修改。

!!! warning "不建议修改应用包内文件"
    要切市场，用用户设置或 CLI；不要改 `.app` 里的文件。

### 更新后扩展丢失

CodeBuddy 更新后扩展市场配置可能被重置，重新执行一次安装命令即可：

```bash
buddycn --install-extension openai.chatgpt --force
```

### 无法连接官方市场

可以从 [Visual Studio Marketplace 的 Codex 页面](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt) 下载 `.vsix`，再本地安装：

```bash
buddycn --install-extension /path/to/openai.chatgpt-26.1201.41126.vsix
```

路径换成你实际下载的文件名。
