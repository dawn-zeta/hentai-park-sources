# HentaiPark 第三方站点插件仓库

本仓库按 [HentaiPark 源仓库格式](https://github.com/twobirdsfly/Hentai-Park/blob/main/docs/SOURCE_API.md) 分发第三方站点插件，当前包含：

- 糖心Vlog（`tangxinvlog`）`0.0.1`

## 安装

仓库索引地址：

```text
https://raw.githubusercontent.com/dawn-zeta/hentai-park-sources/main/index.json
```

- Android：我的 → 站点 → 添加站点，粘贴上面的索引地址并预览，选择“糖心Vlog”确认安装。
- Web：站点管理 → 安装与更新插件 → 展开“仓库索引 HTTPS 地址”，填入上面的索引地址，取消勾选“官方索引，校验固定提交与分发频道”，加载仓库后预览并确认安装。

第三方仓库由用户确认后手动安装；安装前请核对插件标识、版本与 SHA-256。

## 文件

- `index.json`：仓库索引；脚本地址固定到提交，并附带脚本 SHA-256。
- `tangxinvlog.js`：糖心Vlog 插件脚本。

## 更新

更新插件时先提交新脚本，再更新 `index.json` 中对应条目的 `version`、指向新提交的 `url` 与 `sha256`。`index.json` 保持在 `main` 分支可读，便于应用重新加载仓库时发现更新。

## 来源与许可

插件脚本由本仓库作者贡献至 [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)（对应上游 [PR #145](https://github.com/twobirdsfly/Hentai-Park/pull/145)）；上游仓库按其 AGPL-3.0 许可分发，本仓库依据 MITNC-1.0（MIT + NO CLAUDE License）分发，许可证见 [LICENSE](LICENSE)。
