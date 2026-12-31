# LibreTV 双源合集

订阅里有 58 个点播接口和 2 个直播播放列表。

## 固定订阅地址

```text
https://raw.githubusercontent.com/kafeibanlv/libretv-source-list/main/libretv-sources.json
```

在 LibreTV 的「设置 → 数据源 → 数据源订阅」中粘贴上述地址，点击「添加并同步」。看到「58 个点播源、2 个直播源」即表示配置导入完成。该文件为 LibreTV-SourceList 格式，不是「配置导入导出」中的整机备份文件。

这个链接指向同一个文件。后续更新仓库中的 `libretv-sources.json` 后，在 App 中重新同步即可，无需更换订阅地址。此仓库没有定时抓取上游的任务，不会自动跟随上游变化。

## 来源与版本

2026-12-31 更新：保留 32 个仍可用的原有点播源，补充 26 个来自最新上游且实测可返回片单的干净点播源，共 58 个点播源；直播播放列表保持 2 个。新上游中混入的成人内容源已剔除。

- [LibreSpark/LibreTV](https://github.com/LibreSpark/LibreTV)，提交 `31e9dafa137fe1d82e5d13307195d7be571d6337`
- [erxuw196/libretv-sources](https://github.com/erxuw196/libretv-sources/blob/edd48c96e9b3b81926c706cb3a51d30e992beeb2/libretv-sources.json)，提交 `edd48c96e9b3b81926c706cb3a51d30e992beeb2`（2026-12-31）
- [smallmain/moontv-aggr-config](https://github.com/smallmain/moontv-aggr-config/blob/505ff252f7074d5eddd882be6f46ed54e90b37fb/full.json)，提交 `505ff252f7074d5eddd882be6f46ed54e90b37fb`（2026-12-30）

本次更新用 `ac=videolist&pg=1&pagesize=2` 逐一测试了点播接口的可用性（返回 JSON 且片单非空）；未对所有源逐一验证具体影片的详情和播放分片。第三方接口可能会临时失效或变更，后续可在 App 中重新同步最新文件。

本仓库保存接口地址配置，不存储媒体文件。第三方服务及内容的权利归其权利人所有；公开接口或开源配置不代表取得内容使用授权。请仅使用获得许可的服务与内容。
