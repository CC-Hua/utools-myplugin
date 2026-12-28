# utools-myplugin

个人自用的 uTools 插件合集。每个插件独立放在各自的文件夹中，文件夹本身就是完整的 uTools 插件目录，可单独导入 uTools 开发者工具调试或打包为 `.upxs`。

## 插件列表

| 插件 | 文件夹 | 功能简介 | 常用指令 |
| --- | --- | --- | --- |
| 文件查重 | [`utools-dupfile-finder`](./utools-dupfile-finder) | 扫描文件夹查找重复文件、重复视频与内容相似的视频，可视化对比后选择性清理 | `视频查重` `文件查重` `重复文件` |
| 文件夹工具 | [`utools-folder-toolkit`](./utools-folder-toolkit) | 把选中的文件或文件夹收进一个新建文件夹，或把文件夹拆开、将内容平铺出来 | `新建文件夹` `解散文件夹` |
| 电源定时 | [`utools-power-timer`](./utools-power-timer) | 定时关机、定时重启、定时睡眠，支持倒计时与指定时间 | `定时关机` `定时重启` `定时睡眠` |

各插件的详细功能、使用说明见对应文件夹内的 `README.md`。

## 目录结构

```text
utools-myplugin/
├── utools-dupfile-finder/    # 文件查重
├── utools-folder-toolkit/    # 文件夹工具
└── utools-power-timer/       # 电源定时
```

## 版本标签

原各仓库的版本标签已加上插件名前缀保留在本仓库中，例如 `utools-power-timer/1.0.1`。

## 许可证

各插件文件夹内均保留各自原有的 `LICENSE`（MIT License）。