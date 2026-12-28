# Emby 插件仓库

自托管的 Emby 插件仓库（Emby 原生插件库格式），装一次，以后在 Emby 里直接点更新。

## 包含的插件

| 插件 | 版本 | 上游 | 说明 |
| --- | --- | --- | --- |
| LLM_AI | 2.26.1 | [reneboulard/LLM_AI](https://github.com/reneboulard/LLM_AI)（MIT） | Emby 里的 AI 助手：读电视节目指南、推荐今晚看什么/录什么、聊天、服务器体检、媒体库管理。支持 Ollama（免费云端）、Gemini 或本地 OpenAI 兼容服务。适配 Emby Server 4.9 / 4.10 |

## 在 Emby 里添加这个仓库（在线安装）

1. 打开 Emby 后台 → **插件** → **仓库**（Repositories）→ 添加仓库
2. 名称随便填（如 `我的插件`），URL 填：

   `https://raw.githubusercontent.com/veraalesialketsa741/Emby/main/manifest.json`

3. 回到 **插件** → **目录**（Catalog），找到 **LLM_AI** → 安装，重启 Emby 即可。

## 更新

上游出新版后，把新版 zip 放进 `plugins/llm-ai/`，并在 `manifest.json` 的 `versions` 里加一条（`version` / `sourceUrl` / `checksum` / `timestamp`），Emby 的插件目录里就会出现更新提示，点一下就升上去了，不用再手动拷 DLL。

注意：如果 Emby 那边拉不到清单，把上面 URL 换成 jsDelivr 镜像：`https://cdn.jsdelivr.net/gh/veraalesialketsa741/Emby@main/manifest.json`。
