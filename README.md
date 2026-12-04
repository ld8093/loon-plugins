<p align="center">
  <img src="https://iili.io/3FBKKaj.png" width="700" />
</p>

<h1 align="center">Loon Plugins</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-iOS-blue" alt="Platform iOS" />
  <img src="https://img.shields.io/badge/Loon-v3.2.6+-orange" alt="Loon v3.2.6+" />
  <img src="https://img.shields.io/badge/License-MIT-green" alt="License MIT" />
</p>

<p align="center">一组面向 iOS 高级网络工具 <a href="https://apps.apple.com/app/loon/id1373567447">Loon</a> 的去广告与会员解锁插件集合。</p>

<p align="center">本仓库基于上游仓库 <a href="https://github.com/devchristian1337/loon-plugins">devchristian1337/loon-plugins</a> 进行汉化，规则、脚本与功能均沿用上游原作者，原作者署名保持不变。</p>

## 📋 目录

- [可用插件](#available-plugins)
- [功能特性](#features)
- [前置要求](#requirements)
- [安装](#installation)
- [插件原理](#how-these-plugins-work)
- [常见问题](#troubleshooting)
- [更新](#updates)
- [星标历史](#star-history)
- [免责声明](#disclaimer)
- [许可证](#license)
- [作者](#author)

<h2 id="available-plugins">🔌 可用插件</h2>

| 插件                                                                                                                                                                    | 描述                                       | 主要特性                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | ---------------------------------------------------------------- |
| [Badoo 去广告](https://www.nsloon.com/openloon/import?plugin=https://raw.githubusercontent.com/ld8093/loon-plugins/refs/heads/main/Plugins/Badoo.lpx)   | 拦截 Badoo 使用的广告 SDK                  | 移除横幅、插屏与视频广告，无需 MITM                              |
| [Spotify](https://www.nsloon.com/openloon/import?plugin=https://raw.githubusercontent.com/ld8093/loon-plugins/refs/heads/main/Plugins/Spotify.lpx)       | 去除广告并解锁部分会员功能                 | 去广告，首页/搜索/播放页更清爽，移除 AI DJ                       |
| [YouTube](https://www.nsloon.com/openloon/import?plugin=https://raw.githubusercontent.com/ld8093/loon-plugins/refs/heads/main/Plugins/YouTube.lpx)       | 去除 YouTube App 广告                      | 去广告、后台播放、字幕翻译、频道黑名单                            |
| [SoundCloud](https://www.nsloon.com/openloon/import?plugin=https://raw.githubusercontent.com/ld8093/loon-plugins/refs/heads/main/Plugins/SoundCloud.lpx) | 解锁 SoundCloud Go+ 功能                    | 会员内容与功能，移除"升级"标签页与标识                           |
| [Tinder 去广告](https://www.nsloon.com/openloon/import?plugin=https://raw.githubusercontent.com/ld8093/loon-plugins/refs/heads/main/Plugins/Tinder.lpx) | 隐藏 Tinder 广告与付费弹窗                  | 卡片堆无广告，无 Gold/Platinum 付费弹窗                         |
| [X 去广告](https://www.nsloon.com/openloon/import?plugin=https://raw.githubusercontent.com/ld8093/loon-plugins/refs/heads/main/Plugins/X.lpx)                | 去除 X（Twitter）网页版广告                | 首页信息流无推广帖子与广告轮播                                    |

<h2 id="features">✨ 功能特性</h2>

### Badoo 去广告插件

- 🚫 拦截主流移动广告网络（AdMob、Meta Audience Network、AppLovin、Unity Ads、Vungle、InMobi、Mintegral、Pangle 等）
- 🔒 仅基于规则，无需 MITM 或证书
- ⚠️ 注意：Loon 会把插件规则作用于全部流量，因此这些广告网络在所有 App 中都会被拦截
- ✅ Facebook 登录保持可用

### Spotify 插件

- 🚫 移除播放页、首页、搜索与信息流广告
- 🧹 可选开关：隐藏播放页推荐流、会员信息与 AI DJ 入口
- ⚙️ 默认采用本地 protobuf 覆盖（按 App 版本选择会员配置快照：9.1.76 及以上或更旧，随后修正广告、付费引导与上限标志位）；同样作用于 App 9.1.98 引入的配置与账号属性刷新；另有远端改写作为备选开关
- ⚠️ 注意：音质无法设置为"极高"

### YouTube 插件

- 🚫 拦截信息流、搜索结果（含滚动加载的页面）、Shorts 与播放器中的广告
- ⏯️ 可选后台播放
- 🌍 将已有字幕轨译为 zh-CN 或 en-US
- 🙈 从首页信息流，或从所有信息流与搜索结果中隐藏 Shorts 货架
- 🧭 从底部栏隐藏 Shorts 标签与创作按钮
- 🚷 手动或远程频道黑名单，可选每小时刷新远程名单
- 🔍 内置日志工具用于排障

### SoundCloud 插件

- 🔓 解锁 SoundCloud Go+ 会员功能
- 🎵 访问仅会员可听的曲目与内容
- 🧹 可选移除"升级"标签页和"无广告收听"标识

### Tinder 去广告插件

- 🚫 卡片堆、探索页与匹配列表无广告
- 🙈 隐藏 Gold/Platinum 付费弹窗、提示与推广卡片
- 🎬 赠送额外喜欢次数的激励视频保持可用
- ⚠️ 会员功能未解锁：喜欢次数、Rewind、Passport 与 Likes You 均由服务器端强制校验

### X 去广告插件（网页版）

移除在 Safari 中打开或添加到主屏幕作为网页 App 的 X（Twitter）网页版首页信息流广告。它过滤 `HomeTimeline` 与 `HomeLatestTimeline` GraphQL 响应，丢弃 X 标记为推广的条目。

- 移除推广帖子（ID 以 `promoted` 开头或携带 `promotedMetadata` 的条目），包括会话模块内的推广内容。
- 移除 X 用于多卡片广告的轮播模块（可选，默认开启）。
- 可选：隐藏"推荐关注"建议与消息提示。
- 绝不改动游标与分页指令，无限滚动保持可用；无广告的响应原样放行。
- 仅对 `x.com` 开启 MITM。
- **不支持 X 原生 App**：它在 `api.x.com` 与 `api.twitter.com` 上固定证书并拒绝 Loon 证书，因此其流量既无法检查也无法修改。已在真实抓包中验证。

脚本基于匿名样本测试：在仓库根目录运行 `npm test`。

<h2 id="requirements">📝 前置要求</h2>

- 安装了 [Loon](https://apps.apple.com/app/loon/id1373567447) 的 iOS 设备（3.2.6 及以上；YouTube 与 Spotify 插件需 3.5.1 及以上）
- 在 Loon 设置中开启 QUIC 回退保护
- Spotify、YouTube、SoundCloud 与 Tinder 需开启 MITM 并信任证书
- 不支持 tvOS 设备
- Spotify：启用插件后需重新登录

<h2 id="installation">📲 安装</h2>

1. 确保已安装 [Loon](https://apps.apple.com/app/loon/id1373567447)（v3.2.6+）
2. 在 Loon 设置中开启 QUIC 回退保护
3. 点击所需插件的下载链接：
   - [Badoo 去广告插件](https://www.nsloon.com/openloon/import?plugin=https://raw.githubusercontent.com/ld8093/loon-plugins/refs/heads/main/Plugins/Badoo.lpx)
   - [Spotify 插件](https://www.nsloon.com/openloon/import?plugin=https://raw.githubusercontent.com/ld8093/loon-plugins/refs/heads/main/Plugins/Spotify.lpx)
   - [YouTube 插件](https://www.nsloon.com/openloon/import?plugin=https://raw.githubusercontent.com/ld8093/loon-plugins/refs/heads/main/Plugins/YouTube.lpx)
   - [SoundCloud 插件](https://www.nsloon.com/openloon/import?plugin=https://raw.githubusercontent.com/ld8093/loon-plugins/refs/heads/main/Plugins/SoundCloud.lpx)
   - [Tinder 去广告插件](https://www.nsloon.com/openloon/import?plugin=https://raw.githubusercontent.com/ld8093/loon-plugins/refs/heads/main/Plugins/Tinder.lpx)
4. Loon 会提示添加插件——点击"添加插件"确认
5. YouTube 与 Spotify 可在 Loon App 中配置插件设置
6. 重启对应 App
7. 稍候片刻待插件生效

<h2 id="how-these-plugins-work">🔧 插件原理</h2>

这些插件采用多种技术改善 App 体验：

- **基于规则的拦截**：在域名层面拒绝连接广告网络
- **URL 改写**：拦截广告请求并修改网络响应
- **脚本注入**：修改 App 行为以启用会员功能
- **MitM（中间人）**：安全拦截并修改流量
- **请求头处理**：通过修改请求头绕过限制

<h2 id="troubleshooting">❓ 常见问题</h2>

**Badoo 去广告插件问题：**

- 若仍出现广告，强制关闭并重新打开 Badoo
- 部分来自 Badoo 自有域名的赞助内容，未开启 MITM 无法拦截

**Spotify 插件问题：**

- 启用插件后重新登录
- 两个 protobuf 脚本只启用其一，不要同时开启
- 重启 App 并等待数分钟使更改生效
- 部分会员功能可能仍不可用（如极高音质）
- Spotify 更新后，也需在 Loon 中更新插件：配置快照跟随 App 版本

**YouTube 插件问题：**

- 确认已开启 MITM 且信任 Loon 证书
- 若仍出现广告，尝试清理 App 缓存或重装 YouTube
- 后台播放需为 YouTube 开启"后台 App 刷新"
- 使用内置日志工具收集诊断信息

**SoundCloud 插件问题：**

- 安装插件后重启 App
- 部分地区受限内容可能仍不可用

**Tinder 去广告插件问题：**

- 强制关闭 Tinder 后重新打开，以重新拉取配置
- 检查 MITM 对 api.gotinder.com 是否生效
- 喜欢次数与 Gold 功能保持原样：由 Tinder 服务器强制校验

<h2 id="updates">🔄 更新</h2>

欢迎定期回来查看现有插件更新与新插件收录。

<h2 id="star-history">⭐ 星标历史</h2>

<a href="https://www.star-history.com/?repos=ld8093%2Floon-plugins&type=date&legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=ld8093/loon-plugins&type=date&legend=top-left&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=ld8093/loon-plugins&type=date&legend=top-left" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=ld8093/loon-plugins&type=date&legend=top-left" />
  </picture>
</a>

<h2 id="development">🛠️ 开发</h2>

YouTube 脚本由可读源码构建：

- `src/YouTube/request.js` 与 `src/YouTube/response.js` 为源码，含分节注释。
- `Scripts/YouTube/*.min.js` 用 [terser](https://github.com/terser/terser) 生成：先运行一次 `npm install`，每次改动源码后在仓库根目录运行 `npm run build`。
- 切勿手工编辑压缩文件：每个文件头部携带其源码的 SHA-256。

<h2 id="disclaimer">⚠️ 免责声明</h2>

这些插件仅供个人使用，风险自负。开发者不对使用这些插件引发的任何问题负责，包括但不限于账号受限或 App 功能异常。

本插件与 Badoo、Spotify、YouTube、SoundCloud、Tinder 及其母公司无任何关联。

<h2 id="license">📄 许可证</h2>

MIT License

<h2 id="author">👨‍💻 作者</h2>

[devchristian1337](https://github.com/devchristian1337)

---

<p align="center">为 Loon 社区用 ❤️ 制作</p>
