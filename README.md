# h5-release

Official product sites and landing pages.

## Layout

Each product lives in its own folder (folder name = project name):

| Path | Product |
| --- | --- |
| `/THEOL-downloader/` | 课程资源助手（THEOL 课件批量下载） |
| `/m3e-canvas/` | M3E Canvas（Material 3 Expressive 界面草图 → vibe-coding 提示） |
| `/codex-retry-rescue/` | Codex Retry Rescue（Codex 断流/限流/会话死亡自动救援） |
| `/buct-pan/` | 北化云盘 Skill（学校网盘文件管理、浏览器认证与约 2T 群组空间） |

Root `index.html` is a directory of product sites. Add a new product as `/<folder>/` and link it from the root.

`/codex-retry-rescue/` 是构建产物，源码在 [vg188/codex-retry-rescue](https://github.com/vg188/codex-retry-rescue) 的 `site/`（Vite + React + Tailwind，字体随包自托管，运行时零外部请求）。改完跑 `npm run build`，把 `dist/*` 覆盖到本目录。

`/buct-pan/` 是构建产物，skill 和产品页源码在 [vg188/buct-pan](https://github.com/vg188/buct-pan)。先在源仓库发布版本，再下载 GitHub Release 的 `buct-pan.zip` 与 `release.json`，运行 `python -B scripts/sync_h5.py --h5-root <本仓库路径>` 同步页面与经过 SHA-256 核对的镜像包。页面的主下载入口指向 GitHub 最新发布，本站镜像标明具体版本。

## Local preview

Serve this directory as static files and open `/` or a product path listed above.
