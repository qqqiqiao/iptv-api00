<div align="center">

# 📺 我的 IPTV 订阅

### 👉 [点这里打开结果页（订阅地址 / 预览 / 下载）](https://qqqiqiao.github.io/iptv-api00/)

</div>

---

## 订阅地址（直接粘进播放器）

| 格式 | 地址 |
| --- | --- |
| M3U | `https://qqqiqiao.github.io/iptv-api00/result.m3u` |
| TXT | `https://qqqiqiao.github.io/iptv-api00/result.txt` |
| IPv4 | `https://qqqiqiao.github.io/iptv-api00/ipv4.m3u` |
| IPv6 | `https://qqqiqiao.github.io/iptv-api00/ipv6.m3u` |

每台最多 5 条线路；本机实测能播的线路固定排在最前面（白名单不参与测速）。

## 怎么重新生成

1. 打开 [Actions → Generate playlist manually](https://github.com/qqqiqiao/iptv-api00/actions/workflows/main.yml)
2. 右上角点 **Run workflow**，弹窗里再点绿色 **Run workflow**
3. 等 7–8 分钟，结果自动更新到上面的地址，同时生成一个 Release 存档

## 频道范围

- **央视**：CCTV-1 ~ 10、12、13、14，第一剧场、风云剧场、怀旧剧场
- **卫视**：广东、深圳、香港、浙江、湖南、江苏、江西、东方、东南、安徽、辽宁、广西、贵州、四川、重庆、云南、山东、山西、陕西、新疆、西藏

## 想改配置改这几个文件

| 文件 | 作用 |
| --- | --- |
| `config/demo.txt` | 要哪些频道、怎么分组 |
| `config/subscribe.txt` | 采集用的订阅源 |
| `config/whitelist.txt` | 只信实测可播的线路，格式 `频道名,地址`，不测速、永远排最前 |
| `config/config.ini` | 测速、清晰度、每台条数等参数 |

> 结果不会提交回仓库（3.x 版本的设计），只发布到 GitHub Pages 和每次运行的 Release。

---

本项目是 [Guovin/iptv-api](https://github.com/Guovin/iptv-api) 的 fork，完整功能说明、参数文档见上游仓库；本仓库原 README 内容可在 Git 历史（commit 8f9e6e5 之前）中查看。