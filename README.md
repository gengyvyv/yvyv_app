# GiYU 公开站点规则

在 GiYU 中按内容类型创建分组，导入对应 JSON，或将下表的原始链接添加为同类型订阅。预览时跳过已有的内置来源。启用后，搜索词会发送给相应站点。

## 实测扩展包（598 条）

2026-12-21 整理并扩充。以下各包和原精选包按同类型站点主机名去重，可单独订阅。已导入转换包的用户请在预览时跳过重复站点。建议先启用少量来源，避免将搜索词发给大量第三方。站点可能含成人内容，未逐条分级。

| 订阅链接 | 类型 | 数量 | 检索范围和注意事项 |
|---|---|---:|---|
| [影视采集与扩展视频](https://raw.githubusercontent.com/gengyvyv/yvyv_app/main/verified/video.json) | 视频 | 110 | 原影视采集支持片名搜索，优先试「西游记」；另含公开视频站和已标记「成人」的规则。 |
| [动画和剧集](https://raw.githubusercontent.com/gengyvyv/yvyv_app/main/verified/series.json) | 视频 | 5 | 含 Caminandes、A Voz Roubada、蓝熊船长、睡魔和 Flirt English。 |
| [PeerTube 公开系列](https://raw.githubusercontent.com/gengyvyv/yvyv_app/main/verified/peertube.json) | 视频 | 123 | 按站内播放列表名称检索，以教育、技术和创作内容为主。 |
| [漫画](https://raw.githubusercontent.com/gengyvyv/yvyv_app/main/verified/comic.json) | 漫画 | 160 | 含泰拉记事社、Bug Martini、多语种连载和原创成人网络漫画。部分站点只检索特定专栏。 |
| [小说](https://raw.githubusercontent.com/gengyvyv/yvyv_app/main/verified/novel.json) | 小说 | 126 | 含古诗集、国学梦、虚阁网、网络文学和成人小说站点；部分站点可能含成人内容。 |
| [小说（含 HTTP）](https://raw.githubusercontent.com/gengyvyv/yvyv_app/main/verified/novel-http.json) | 小说 | 74 | 这些规则含明文 HTTP 地址，搜索词或阅读请求可能泄露。按需单独启用。 |

[查看每个站点的示例搜索词](verified/README.md)。PeerTube 分包只搜本站的播放列表，建议按示例词选站。泰拉记事社需客户端支持 `numberedImageMetadata` 和 `rowNumber`。少数小说规则使用文本处理脚本。

抽查依据为 2026-12-20 的本地验收记录及 12 月 21 日的新增测试。视频在 Android 模拟器上检查首集、拖动后和切换第二集的画面帧、音频及进度。阅读规则检查正文或漫画图片解码，古诗集抽查《西游记》前两回，Bug Martini 抽查一篇。抽查结果受网络、地区和站点变化影响，不保证所有内容始终可用。仅在有权访问时使用。

2026-12-21 晚些时候批量增补：视频、漫画、小说各 100 条，来自此前验证记录中通过的规则，并再次检查基础地址可达。标记为 `groupName: "成人"` 的规则导入后默认停用，需在分组内手动启用；请自行确认所在地区和使用条件。

## 文件转换包（811 条）

按转换报告中的成功输出收录，不要求逐站真机通过。请新建独立分组按需导入，不建议一次启用所有来源。部分来源使用 HTTP，搜索词可能明文传输；部分配置带文本处理脚本。网站变更、登录要求、规则能力和请求头脱敏都可能影响使用。

| 订阅 | 数量 |
|---|---:|
| [小说转换包](https://raw.githubusercontent.com/gengyvyv/yvyv_app/main/converted/novel.json) | 742 |
| [漫画转换包](https://raw.githubusercontent.com/gengyvyv/yvyv_app/main/converted/comic.json) | 67 |
| [视频转换包](https://raw.githubusercontent.com/gengyvyv/yvyv_app/main/converted/video.json) | 2 |

20 份输入的合并转换报告共 819 条成功输出。剔除 8 条在请求地址中携带固定密钥或令牌的配置，另有 18 条已移除 Cookie、认证头或设备标识。未收录转换失败、身份冲突、重复或待复核项。转换包与下方精选包存在重叠，按同类 `baseUrl` 判断，优先保留精选规则。

## 精选包（19 条）

| 类型 | 规则 | 范围 |
|---|---:|---|
| [小说](https://raw.githubusercontent.com/gengyvyv/yvyv_app/main/novel.json) | 10 | 美国国会图书馆伊索寓言、逐浪、潇湘书院、青空文庫、安徒生中心、格林童话、17K 推荐榜、红袖、晋江指定作者目录、UU 看书 |
| [漫画](https://raw.githubusercontent.com/gengyvyv/yvyv_app/main/comic.json) | 7 | xkcd、Pepper&Carrot、快看移动版、腾讯动漫、快看网页版、咚漫、瓜子漫画 |
| [视频](https://raw.githubusercontent.com/gengyvyv/yvyv_app/main/video.json) | 2 | 央视公开点播、NASA 影像库 |

按 2026-12-18 及此前的 Android 样本验收记录整理，建议使用支持上述规则的 1.0.21 或更新构建。只抽验了公开内容，不保证每部作品、每一章或长片全程可用。17K 仅检索推荐榜，部分文学和漫画来源仅检索指定目录。快看两条规则对应不同入口，可只选一个。NASA 在较早一轮出现过详情加载失败。

原有 JSON5 文件保持不变。以上三个分类包不包含播放器演示、测试断言、设备记录或登录凭据。
