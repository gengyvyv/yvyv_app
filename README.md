# GiYU 公开站点规则

在 GiYU 中按内容类型创建分组，导入对应 JSON，或将下表的原始链接添加为同类型订阅。预览时跳过已有的内置来源。启用后，搜索词会发送给相应站点。

| 类型 | 规则 | 范围 |
|---|---:|---|
| [小说](https://raw.githubusercontent.com/gengyvyv/yvyv_app/main/novel.json) | 7 | 美国国会图书馆伊索寓言、逐浪、潇湘书院、青空文庫、安徒生中心、格林童话、17K 推荐榜 |
| [漫画](https://raw.githubusercontent.com/gengyvyv/yvyv_app/main/comic.json) | 6 | xkcd、Pepper&Carrot、快看移动版、腾讯动漫、快看网页版、咚漫 |
| [视频](https://raw.githubusercontent.com/gengyvyv/yvyv_app/main/video.json) | 2 | 央视公开点播、NASA 影像库 |

按 2026-12-18 Android 样本验收记录整理，建议使用支持上述规则的 1.0.21 或更新构建。只抽验了公开内容，不保证每部作品、每一章或长片全程可用。17K 仅检索推荐榜，部分文学和漫画来源仅检索指定目录。快看两条规则对应不同入口，可只选一个。NASA 在较早一轮出现过详情加载失败。

原有 JSON5 文件保持不变。以上三个分类包不包含播放器演示、测试断言、设备记录或登录凭据。
