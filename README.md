# CardGame 服务器名单与部署教程

这个仓库放两样东西：

| 文件 | 是什么 |
| --- | --- |
| [`index.html`](https://ddelete0.github.io/cardgame-servers/) | **Linux 部署教程**（架自己的服务器、走隧道、进公开名单、架设官方服务器） |
| [`official-servers.json`](official-servers.json) | **官方服务器清单**：玩家的游戏进大厅前从网上取这份清单，知道官方服务器有哪几台、默认进哪一台。所以加服务器、换服务器都不用更新游戏 |

Linux 用的服务器程序（`linux-x64`、`linux-arm64` 两个自包含包）在 [Releases](https://github.com/dElete0/cardgame-servers/releases) 里下载。Windows 玩家不用下载：游戏安装目录里自带服务器程序，在游戏里点「服务器」→「把我的电脑设为服务器」即可。

## 游戏从哪里取清单

按下面的先后取，拿到一份就不再往下取：

1. 官方服务器自己对外提供的那一份；
2. 本仓库的 GitHub Pages：<https://ddelete0.github.io/cardgame-servers/official-servers.json>
3. 本仓库的 CDN 镜像：<https://cdn.jsdelivr.net/gh/dElete0/cardgame-servers@main/official-servers.json>（有缓存，最长约 12 小时）

## 怎么改清单

在 GitHub 上直接编辑 `official-servers.json` → Commit changes，一两分钟后第 2 处就是新的。想让第 3 处立刻跟上，在浏览器里打开一次 <https://purge.jsdelivr.net/gh/dElete0/cardgame-servers@main/official-servers.json>。

格式和「换服务器时怎么交接」见教程第 7 节。文件改坏了（不是合法的 JSON）游戏会当没取到，接着用上一次取到的，所以改完可以先用 <https://jsonlint.com> 之类的工具校验一下。

## 目录

```
index.html                          部署教程（GitHub Pages 的首页）
official-servers.json               官方服务器清单
systemd/cardgame-server.service     把服务器做成系统服务的模板
nginx/cardgame-server.conf.example  走隧道时反向代理的写法（WebSocket）
.nojekyll                           让 GitHub Pages 原样发文件
```
