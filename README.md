# GiYU 公开站点规则

在 GiYU 中按内容类型创建分组，导入对应 JSON，或将下表的原始链接添加为同类型订阅。预览时跳过已有的内置来源。启用后，搜索词会发送给相应站点。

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
