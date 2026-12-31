# 采集接口与直播源检测报告

- **检测时间**：2026-12-31T07:08:36.378Z
- **模式**：full（含播放流抽查）
- **点播结果**：29 个可用 / 共检测 41 个接口
- **直播结果**：1 个可用 / 共检测 6 个源

| 状态 | 名称 | 接口地址 | 片库总数 | 搜索耗时 | 播放抽查 | 来源 |
|---|---|---|---|---|---|---|
| ✅ | 巨量资源 | `https://api.juliang.live/api/provide/vod` | 18 | 720ms | ❌ fail(HTTP 403) | applecms-sources |
| ✅ | 暴风资源 | `https://bfzyapi.com/api.php/provide/vod` | 1000 | 500ms | ❌ fail(HTTP 404) | applecms-sources |
| ✅ | 量子资源 | `https://cj.lziapi.com/api.php/provide/vod` | 1000 | 305ms | ❌ fail(HTTP 404) | applecms-sources |
| ⚠️ 搜索空 | 索尼资源 | `https://suoniapi.com/api.php/provide/vod` | - | -ms | — | applecms-sources |
| ⚠️ 搜索空 | 闪电资源 | `http://sdzyapi.com/api.php/provide/vod` | - | -ms | — | applecms-sources |
| ✅ | 光速资源 | `https://api.guangsuapi.com/api.php/provide/vod` | 12 | 126ms | ❌ fail(UND_ERR_SOCKET) | applecms-sources |
| ✅ | 金鹰资源 | `http://jyzyapi.com/api.php/provide/vod` | 12 | 61ms | ✅ | applecms-sources |
| ✅ | 素博资源 | `https://subocaiji.com/api.php/provide/vod` | 12 | 253ms | ❌ fail(UND_ERR_SOCKET) | applecms-sources |
| ✅ | 红牛资源 | `https://www.hongniuzy2.com/api.php/provide/vod` | 12 | 295ms | ✅ | applecms-sources |
| ✅ | 豪华资源 | `https://hhzyapi.com/api.php/provide/vod` | 12 | 234ms | ❌ fail(UND_ERR_SOCKET) | applecms-sources |
| ✅ | 虎牙资源 | `https://www.huyaapi.com/api.php/provide/vod` | 12 | 245ms | ❌ fail(UND_ERR_SOCKET) | applecms-sources |
| ✅ | 极速资源 | `https://jszyapi.com/api.php/provide/vod` | 9 | 187ms | ❌ fail(UND_ERR_SOCKET) | applecms-sources |
| ✅ | 非凡资源 | `https://cj.ffzyapi.com/api.php/provide/vod` | 4 | 46ms | ❌ fail(HTTP 403) | applecms-sources |
| ✅ | 魔都资源 | `https://caiji.moduapi.cc/api.php/provide/vod` | 4 | 102ms | ✅ | applecms-sources |
| ✅ | 如意资源 | `https://cj.rycjapi.com/api.php/provide/vod` | 8 | 373ms | ✅ | applecms-sources |
| ✅ | 电影天堂资源 | `https://caiji.dyttzyapi.com/api.php/provide/vod` | 3 | 53ms | ❌ fail(HTTP 403) | applecms-sources |
| ⚠️ 搜索空 | 天涯资源 | `https://tyyszyapi.com/api.php/provide/vod` | - | -ms | — | applecms-sources |
| ✅ | U酷资源 | `https://api.ukuapi.com/api.php/provide/vod` | 6 | 75ms | ❌ fail(HTTP 403) | applecms-sources |
| ✅ | 360采集 | `https://360zy.com/api.php/provide/vod` | 7 | 483ms | ❌ fail(UND_ERR_CONNECT_TIMEOUT) | tvbox-config |
| ✅ | 无尽采集 | `https://api.wujinapi.net/api.php/provide/vod` | 128535 | 322ms | ❌ fail(HTTP 403) | tvbox-config |
| ✅ | 无尽采集2 | `https://api.wujinapi.me/api.php/provide/vod` | 128535 | 85ms | ❌ fail(HTTP 403) | tvbox-config |
| ✅ | 光速采集 | `https://api.guangsuapi.com/api.php/provide/vod` | 12 | 16ms | ❌ fail(UND_ERR_SOCKET) | tvbox-config |
| ✅ | 新浪采集 | `https://api.xinlangapi.com/xinlangapi.php/provide//vod` | 12 | 306ms | ❌ fail(UND_ERR_SOCKET) | tvbox-config |
| ❌ 不可达 | 百度采集 | `https://api.apibdzy.com/api.php/provide/vod` | - | -ms | — | tvbox-config |
| ✅ | ckzy采集 | `https://ckzy.me/api.php/provide/vod` | 2 | 110ms | ✅ | tvbox-config |
| ⚠️ 搜索空 | 纯净采集 | `https://api.wsyzy.net/api.php/provide/vod` | - | -ms | — | tvbox-config |
| ✅ | 新4K采集 | `http://cmsyun2.qijiyun.vip/api.php/provide/vod` | 1 | 230ms | ❌ no-m3u8(mp4) | tvbox-config |
| ❌ 不可达 | 海外看 | `https://haiwaikan.com/api.php/provide/vod` | - | -ms | — | gao-0825 |
| ❌ 不可达 | 快帆 | `https://api.kuaifan.tv/api.php/provide/vod` | - | -ms | — | gao-0825 |
| ❌ 不可达 | 乐视 | `https://leshiapi.com/api.php/provide/vod` | - | -ms | — | gao-0825 |
| ⚠️ 搜索空 | 影视 \| 天涯 | `http://tyyszy.com/api.php/provide/vod` | - | -ms | — | xiaoma |
| ✅ | 影视 \| 非凡[直连] | `http://ffzy.tv/api.php/provide/vod` | 4 | 329ms | ❌ fail(HTTP 403) | xiaoma |
| ⚠️ 无播放地址 | 影视 \| 建安 | `http://154.219.117.232:9981/jacloudapi.php/provide/vod` | 66553 | 467ms | — | xiaoma |
| ✅ | ️天堂┃采集 | `http://caiji.dyttzyapi.com/api.php/provide/vod/at/m3u8` | 3 | 53ms | ❌ fail(HTTP 403) | xiaoma |
| ✅ | 新浪资源(切) | `http://api.xinlangapi.com/xinlangapi.php/provide/vod` | 12 | 110ms | ❌ fail(UND_ERR_SOCKET) | xiaoma |
| ✅ | 🍀┃非凡┃资源 | `http://ffzy5.tv/api.php/provide/vod` | 4 | 57ms | ❌ fail(HTTP 403) | eryuehong |
| ⚠️ 搜索空 | 🥬牛牛资源 | `https://api.niuniuzy.me/api.php/provide/vod` | - | -ms | — | fengdou |
| ⚠️ 搜索空 | 🥬丫丫资源 | `https://cj.yayazy.net/api.php/provide/vod` | - | -ms | — | fengdou |
| ✅ | 🥬魔都资源 | `https://www.mdzyapi.com/api.php/provide/vod` | 4 | 118ms | ✅ | fengdou |
| ✅ | 🥬最大资源 | `https://api.zuidapi.com/api.php/provide/vod` | 127793 | 28ms | ❌ fail(HTTP 403) | fengdou |
| ✅ | 🍀┃天堂┃资源 | `https://api.dyttcj.com/api.php/provide/vod` | 3 | 55ms | ❌ fail(HTTP 403) | uuccc |

## 直播（TV）源检测

| 状态 | 名称 | 频道/分组/抽样 | 频道可达率 | 原始地址 |
|---|---|---|---|---|
| ❌ 不可达 | 聚合直播IPTV4 | fetch failed | — | https://raw.githubusercontent.com/vbskycn/iptv/master/tv/iptv4.m3u |
| ❌ 不可达 | 直播聚合lite | fetch failed | — | https://raw.githubusercontent.com/kimwang1978/collect-tv-txt/main/bbxx365_lite.txt |
| ❌ 不可达 | 全球中文台 | fetch failed | — | https://raw.githubusercontent.com/iptv-org/iptv/master/streams/cn.m3u |
| ❌ 不可达 | 广东电信IPTV | fetch failed | — | https://raw.githubusercontent.com/YueChan/Live/main/GNTV.m3u |
| ❌ 不可达 | 北京联通IPTV | fetch failed | — | https://raw.githubusercontent.com/YueChan/Live/main/IPTV.m3u |
| ✅ | 肥羊IPv6 | 82 台 / 4 组 / 抽样 1/8 | 13% | https://live.fanmingming.com/tv/m3u/ipv6.m3u |

> 抽样探测仅验证频道 HTTP 可达性，不等于实际可播放（部分源有地区/网络限制）。GitHub 托管的直播列表在配置中已替换为国内加速地址。

> 采集接口与直播列表均来自公开社区分享，本工具仅做可用性检测，仅供学习研究，请勿用于商业用途。
