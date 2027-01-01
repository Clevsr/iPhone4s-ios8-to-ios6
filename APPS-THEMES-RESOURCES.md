# 进阶篇：降级之后的 iOS 6.1.3 焕新备忘（应用 / 主题 / 资源）

> 作者：**clevsr_锶**（机主、实测）  
> 协作整理与命令执行：**DeepSeek Harness（AI 助手）**  
> 日期：2027-01-01 · 设备：iPhone 4S 32GB（日版 au，无 SIM 卡，已从 iOS 9.3.6 刷至 iOS 6.1.3 并越狱）

主教程见 [README.md](README.md)。本篇是刷机成功后的「备忘录」：装了哪些 App、主题和插件，从哪来，怎么装，以及踩过的坑。所有链接均为 2027-01-01 当时可访问的来源；旧源、旧链接随时可能失效。

> ⚠️ 先看安全提醒：iOS 6.1.3 已无任何安全更新；第三方客户端、旧软件源与破解包都有风险。建议把本机当离线怀旧机，**不要登录支付、银行、主力 Apple ID 或重要账号**；B 站 / 网易云等建议用备用号。详见 [第 6 节](#security)。

---

## 0. 装完后的「装备清单」

| 类型 | 名称（桌面显示） | 版本 / 标识 | 一句话 |
|---|---|---|---|
| 视频 | **哔哩经典**（SkeuoBili） | v0.2.6 / `com.skeuobili.app` | iOS 6 原生拟物风第三方 B 站客户端 |
| 浏览器 | **Yoko** | v1.4.0-stable / `com.sqmrak.yoko` | 本机 Chromium 150 内核的现代浏览器 |
| 音乐 | **KumoneIOS6** | v1.3.1 / `com.kumone.ios6` | 开源第三方网易云音乐客户端 |
| 游戏 | **Asphalt 8**（狂野飙车8） | v1.4.0 / `com.gameloft.asphalt8` | 经典赛车游戏（含简体中文） |
| 美化 | **WinterBoard** | 0.9.3919 | 主题引擎 |
| 美化 | **Miku 主题** | `com.88ipa.yxlmiku` 1.0.2 | 初音未来主题（保留） |
| 美化 | **Mokou Theme** | `com.iphonerepocenter.touhoumokoutheme` 1.01 | 东方 Project · 藤原妹红主题 |
| 美化 | **Minoriko Theme** | `com.iphonerepocenter.touhouminorikotheme` 1.0 | 东方 Project · 秋穣子主题 |
| 插件 | **Activator**（含 Flipswitch、RocketBootstrap） | libactivator 1.9.13~rc6 | 手势 / 快捷操作 |
| 依赖 | Cydia Substrate、PreferenceLoader、pincrush、libhide | — | 主题与插件运行所需 |
| 工具 | **IPA Installer Console** | 3.4.1-1 | 命令行 `ipainstaller` 装 IPA |
| 补丁 | **AppSync Unified** | 116.0 | 放宽签名校验，才能装解密版 IPA |

> 说明：`NMLFix`（网易云登录修复，来自 apt.gs）也装了，但它只对**官方**网易云 2.7.1（`com.netease.cloudmusic`）生效；我们最终没装官方版，所以它目前是**闲置**的，介意可以直接卸掉（见下方命令）。`GameloftHook` 只下载、**未安装**。

---

## 1. 三个自选应用 + 一个游戏：从哪来、什么情况

### 1.1 哔哩经典 SkeuoBili v0.2.6

- 仓库：<https://github.com/reimurin/SkeuoBili>
- 下载：Releases 里的 `com.skeuobili.app_0.2.6_iphoneos-arm.deb`（约 0.9 MB）
- 许可：MITNC-1.0（Source-Available）
- 官方描述：面向越狱 iOS 6（ARMv7 / A5，512 MB RAM）的原生拟物风第三方哔哩哔哩客户端，支持 iPhone 与 iPad；纯 Rust TLS 1.2/1.3 直连（自带证书，不依赖 iOS 6 老根证书），无需任何外部中转服务器；DASH H.264+AAC 实时转 HLS、1080P 硬解、60fps GPU 弹幕、手势倍速、离线缓存、扫码/Cookie 登录、收藏/评论/历史同步。
- 实测提示（来自作者 README）：A5 的 H.264 硬解标称最高 Level 4.1，部分 1080P 视频若黑屏/卡顿，在播放器右下角切到 **720P** 或在设置里改 **MP4 单流**。
- 安装：`dpkg -i com.skeuobili.app_0.2.6_iphoneos-arm.deb`，postinst 会自动 `su mobile -c uicache`。
- 风险备注：应用本身是公开源码项目，但它是**非官方客户端**；登录 Cookie 由 App 保管，B 站可能对第三方客户端风控。建议用小号。

### 1.2 现代浏览器 Yoko v1.4.0-stable（armv7）

- 仓库：<https://github.com/sqmrak/yoko>（GPLv3）
- 下载：Releases 里的 `Yoko-v1.4.0-stable-armv7.ipa`（68.5 MB）
- 架构：armv7，`MinimumOSVersion` 5.0，兼容 iOS 5–10；arm64 / TrollStore / Filza 版本不适用本机。
- 官方描述：本机运行 Chromium 150.0.7871.222 渲染引擎（Blink 排版、V8 执行脚本），不是系统 WebView；支持搜索/地址栏、固定站点、标签分组、文字查找、缩放、桌面版站点、广告拦截、下载、深浅色主题，界面语言有 English / Русский / 日本語 / **简体中文**。
- 安装方式：Yoko 没提供 deb，只有 IPA。本机做法是把 armv7 IPA 解包后把 `Payload/Yoko.app` 放到 `/Applications/Yoko.app`（131 MB，系统分区 `/` 只剩约 163 MB 可用），`chmod 755` 后 `su mobile -c uicache`。IPA 里的可执行文件自带 `get-task-allow`、`dynamic-codesigning` 授权，无需重签。
- 官方文档提到的限制（务必知道）：渲染器、网络服务、GPU 与 App **共用一个进程**，页面**没有独立沙箱**；标签间 Cookie 与站点数据共享。只用来逛普通网站，不要用它登录网银、主力账号。
- 风险备注：官方 Release + 开源，但同样属于「未经审计的第三方软件」。

### 1.3 网易云音乐：为什么没装官方 2.7.1，而装 KumoneIOS6

- 官方网易云最后支持 iOS 6 的版本是 **2.7.1**（`com.netease.cloudmusic`，`MinimumOSVersion` 6.0，带 zh-Hans）。旧版登录会提示「客户端版本太旧」，社区做法是配合登录修复插件 `NMLFix`（apt.gs 狗屎源，包名 `com.jjr.nmlfix`，已装但闲置）。
- 我找到的 2.7.1 IPA（ioshero.top → 蓝奏云，密码 `11`，文件名 `网易云音乐2.7.1.ipa`，47 MB）检查 Mach-O 后发现 `LC_ENCRYPTION_INFO cryptid=1` —— 它是 **App Store FairPlay 加密包**，越狱设备直接安装/运行会出问题，所以**没有采用**。网上不少「iOS 6 网易云 2.7.1」下载都是这种加密包，装前建议先检查 cryptid（见第 4 节命令）。
- 替代方案：**KumoneIOS6**（`echo-125/iOS6-Revival` 仓库的 `kumone-ios6` 子项目）
  - 仓库：<https://github.com/echo-125/iOS6-Revival>
  - 下载：Release tag `ios6-revival-2026.12.10` 的 `com.kumone.ios6_1.3.1_iphoneos-arm.deb`（399 KB，另附 `SHA256SUMS`）
  - 定位：面向已越狱 iPhone 4S（iOS 6.1.3 / armv7）的独立直连网易云客户端，Objective-C + C 编写，不用 Swift / Auto Layout / iOS 7+ API；无电脑端代理；内置 eapi 加解密与扫码登录（会话存 `/var/mobile/Library/Application Support/kumone_session.json`，权限 0600）；双 AVPlayer 预加载；每日推荐、私人 FM、心动模式、云盘、雷达歌单、本地音乐、三种歌词、睡眠定时、RTC 闹钟（`KumoneAlarmHook.dylib` 注入 SpringBoard）。
  - 安装：`dpkg -i com.kumone.ios6_1.3.1_iphoneos-arm.deb`。
  - 风险备注：**非官方**客户端，逆向网易云接口；可能被官方风控/限制，建议备用账号。仓库整体许可证标注「待维护者后续确定」，严格说不是规范开源授权。
- 如果你仍想用官方 2.7.1：需先拿到**已解密**的 IPA（cryptid=0）或直接在 App Store 已购下载；否则装了也跑不起来。NMLFix 只作用于官方包，Kumone 不需要它。

### 1.4 狂野飙车8 1.4.0（Asphalt 8: Airborne）

- 来源：Internet Archive 的 **iOS 6 Games Archive**：<https://archive.org/details/ios6games>  
  直链：`https://archive.org/download/ios6games/UPDATE/Asphalt%208%20Airborne-v1.4.0.ipa`（827.1 MB）
- 为什么选 1.4.0：该归档作者在 2024-05-10 的更新里明确写「Use Asphalt 8 1.4.0 for more stable」；归档里另一个 `Asphalt 8-v1.7.2`（1.15 GB）也能在 4S 上跑，但 1.4.0 更稳。
- 包体检结果：
  - `CFBundleIdentifier = com.gameloft.asphalt8`，`CFBundleVersion = 1.4.0`，`MinimumOSVersion = 5.0`，`UIDeviceFamily = [1, 2]`
  - 主程序 `Payload/Asphalt8.app/Asphalt8`：armv7 32 位，`LC_ENCRYPTION_INFO cryptid = 0`（已解密，可越狱直装）
  - 本地化：`ar de en es fr it ja ko pt ru tr zh-Hans` —— **含简体中文**；包内还有 `pvs/china_track_eventdef_chn_*.pvs` 中国赛道资源与 `wqy_zenhei.ttf` 文泉驿字体
  - 解包后约 1.41 GB（6443 个文件）
- 安装前准备：
  1. 系统分区 `/` 只有约 163 MB 剩余，而 `/private/var` 有 26 GB。1.4 GB 的游戏必须装进 `/var/mobile/Applications`（`ipainstaller` 默认如此），不要往 `/Applications` 里塞。
  2. 直接 `ipainstaller` 曾报 `Failed to install Asphalt8 (v1.4.0).`（4 分 22 秒后失败，无更多细节），原因是签名校验。安装 **AppSync Unified 116.0**（`apt.gs` 镜像的 `ai.akemi.appsyncunified`，依赖 firmware >= 5.0、mobilesubstrate >= 0.9.5100，官方作者 Karen/あけみ）后重启，再 `ipainstaller` 重试。
  3. 上传 827 MB IPA 到手机走 SFTP，本机约 1.4 MB/s，耗时约 10 分钟（`/var/mobile/Media/Downloads/ios6apps/Asphalt8-v1.4.0.ipa`）。
- 安装命令与结果：见 [3.5 安装记录](#asphalt-install) —— **已成功安装**。
- 风险备注：这是玩家归档的旧版 App Store 包（已解密），**不是官方分发**，包体无法与官方来源核对；只当怀旧单机游戏玩，不要用于登录/支付。

---

## 2. 美化与插件明细

### 2.1 主题（WinterBoard）

全部放在 `/Library/Themes`，在 **设置 → WinterBoard → Select Themes** 勾选后 respring 生效。

| 主题 | 包 ID / 版本 | 来源 | 状态 |
|---|---|---|---|
| **YXLIPA_Miku**（初音未来） | `com.88ipa.yxlmiku` 1.0.2 / `debs/564.deb` | apt.gs（第三方镜像） | ✅ 保留 |
| **Touhou Theme: Mokou**（东方 · 藤原妹红） | `com.iphonerepocenter.touhoumokoutheme` 1.01 / `iprc_touhoumokoutheme_theme_1.01.deb`（1.95 MB） | BigBoss 历史包直链 | ✅ 新装 |
| **Touhou Theme: Minoriko**（东方 · 秋穣子） | `com.iphonerepocenter.touhouminorikotheme` 1.0 / `iprc_touhouminorikotheme_theme_1.0.deb`（1.0 MB） | BigBoss 历史包直链 | ✅ 新装 |
| 小零の吉伊卡哇 | `com.88ipa.xiaolingjiyikawa` 1.0.0 | apt.gs `debs/587.deb` | ❌ 已删 |
| 猫要和你住-轻松熊 | `com.88ipa.catforrilakkuma` 1.0.0 | apt.gs `debs/583.deb` | ❌ 已删 |
| 芝士小鱼-三丽鸥 | `com.88ipa.cheesefishsanrio` 1.0.2 | apt.gs `debs/573.deb` | ❌ 已删 |
| YXLIPA_透明锁屏 | `com.88ipa.yxltransparentlockscreen` 1.0.2 | apt.gs `debs/569.deb` | ❌ 已删 |
| YXLIPA_状态栏 | `com.88ipa.yxlipastartbar` 1.0.1 | apt.gs `debs/554.deb` | ❌ 已删 |

- 东方主题下载直链（2027-01-01 实测仍 200 可下，虽然没有列进当年刷新出来的 BigBoss 主索引）：
  - `http://apt.thebigboss.org/repofiles/cydia/debs2.0/iprc_touhoumokoutheme_theme_1.01.deb`
  - `http://apt.thebigboss.org/repofiles/cydia/debs2.0/iprc_touhouminorikotheme_theme_1.0.deb`
  - 另有 ZodTTD & MacCiti 归档的 `Reiuji Utsuho Touhou (Theme)`（`com.codethemed.reiujiutsuhotouhoutheme9742`，灵乌路空），但 `cydia.zodttd.com` 主机已 TLS 报错，没装成；可在 <https://www.ios-repo-updates.com/> 搜 `touhou` 找历史包页面（会给出当年直链）。
- 卸载示例（删掉的五个主题就是这么卸的）：

  ```bash
  export PATH=/usr/bin:/bin:/usr/sbin:/sbin
  for p in com.88ipa.yxlipastartbar com.88ipa.yxltransparentlockscreen \
           com.88ipa.cheesefishsanrio com.88ipa.catforrilakkuma \
           com.88ipa.xiaolingjiyikawa; do dpkg -r "$p"; done
  su mobile -c uicache
  ```

- 若换主题后异常：按住**音量上 + 电源键**重启进安全模式，卸掉可疑主题即可；或者 `dpkg -r <包名>` 后 `killall -HUP SpringBoard`。

### 2.2 已装插件 / 依赖（均通过 `dpkg -i` 或 Cydia 装好）

| 包 | 版本 | 来源 | 备注 |
|---|---|---|---|
| `mobilesubstrate`（Cydia Substrate） | 0.9.6301 | `http://apt.saurik.com/debs/` | 插件注入的基础，需重启生效 |
| `com.saurik.substrate.safemode` | 0.9.6001 | Telesphoreo | 安全模式 |
| `preferenceloader` | 2.2.6 | BigBoss `debs2.0/` | 设置面板加载器 |
| `pincrush` | 0.9.2-1 | Telesphoreo `debs/` | PNG 优化，WinterBoard 依赖 |
| `winterboard` | 0.9.3919 | Telesphoreo `debs/` | 主题引擎 |
| `libactivator`（Activator） | 1.9.13~rc6 | `http://rpetri.ch/repo/debs/` | 手势/快捷键 |
| `com.a3tweaks.flipswitch` | 1.0.16~rc3 | rpetri.ch | Activator 依赖 |
| `com.rpetrich.rocketbootstrap` | 1.0.10~beta1 | rpetri.ch | 沙盒进程通信 |
| `libhide` | 2.4.1-1 | BigBoss | 隐藏图标库 |
| `com.autopear.installipa`（IPA Installer Console） | 3.4.1-1 | BigBoss | 提供 `/usr/bin/ipainstaller` |
| `ai.akemi.appsyncunified`（AppSync Unified） | 116.0 | apt.gs 镜像 `debs/621.deb`（原作者 Karen/あけみ） | 放宽安装签名校验 |
| `com.jjr.nmlfix`（NMLFix） | 1.2~beta2 | apt.gs `debs/719.deb` | 官方网易云登录修复；**目前闲置**，可 `dpkg -r com.jjr.nmlfix` 卸掉 |
| GameloftHook | 1.0 | apt.gs `debs/604.deb` | 已下载、**未安装** |

> 提醒：apt.gs（狗屎源 / iOSIPA软件网）是第三方镜像，里面混有破解版/付费插件。我们只从它取了免费主题、NMLFix 和 AppSync 一份副本；如果你介意来源，可以把 Miku 主题、NMLFix、AppSync 也换掉/卸掉（AppSync 卸载后 `ipainstaller` 装不了未签名 IPA，但已装好的 App 不受影响）。

---

## 3. 流程与命令速查（备忘录核心）

### 3.1 连接手机（越狱后 OpenSSH over Wi-Fi）

自定义固件自带 OpenSSH 6.7p1，手机连 Wi-Fi 后直接监听 22 端口；root 默认密码 `alpine`。

```bash
# 手机上：设置 → Wi-Fi → 点当前网络右边 (i) → 查看 IP（示例 192.168.1.20）
ssh root@192.168.1.20
# 首次会提示 host key，输入 alpine（不可见）回车

# 老算法放行（现代 OpenSSH 客户端需要；Windows 10 自带 ssh 也可以）
ssh -o HostKeyAlgorithms=+ssh-rsa \
    -o PubkeyAcceptedAlgorithms=+ssh-rsa \
    -o KexAlgorithms=+diffie-hellman-group1-sha1,diffie-hellman-group14-sha1 \
    -o Ciphers=+aes128-cbc,3des-cbc \
    root@192.168.1.20
```

Windows 上批量操作可以用 Python **paramiko 3.5.1**（注意：paramiko 5.x 已移除 ssh-rsa 主机密钥支持，会报 `Incompatible ssh peer (no acceptable host key)`；3.5.1 可用）。iOS 6 自带命令极少：`tail / head / awk / wc / sed / tr` 等多半没有，脚本里尽量只用 `ls cat grep df dpkg mkdir rm cp` 这类。

### 3.2 装 deb / 刷新桌面 / 重启

```bash
export PATH=/usr/bin:/bin:/usr/sbin:/sbin

# 装插件或 deb 应用
dpkg -i /var/mobile/Media/Downloads/ios6apps/xxx.deb

# 刷新桌面图标（以 mobile 身份跑）
su mobile -c uicache

# 重载桌面 / 重启（重启约 20 秒后 SSH 自动恢复）
killall -HUP SpringBoard
/sbin/reboot
```

- Substrate 首次安装、以及大改（AppSync 等）之后建议 **重启一次**。
- 主题、插件装完用 `/Library/Themes` 检查是否落地：`ls /Library/Themes`。
- 运行中的插件看 `/Library/MobileSubstrate/DynamicLibraries`（会列出 WinterBoard、Activator、NMLFix、Flipswitch、libhide 等 `.dylib`）。
- 存储：`df -h / /private/var` —— 系统分区 `/` 只有 1.5 GB（本次装完 Yoko 后约剩 163 MB），数据分区 `/private/var` 有 26 GB。

### 3.3 装 IPA 的两种方式

1. **`ipainstaller`（推荐，装到 `/var/mobile/Applications`）**

   ```bash
   # 需要先装 AppSync Unified（或 AppSync for iOS 6）并重启
   ipainstaller /var/mobile/Media/Downloads/ios6apps/xxx.ipa
   # 检查是否装上
   ipainstaller -i <bundle-id>
   ls /var/mobile/Applications
   ```

   - 第一次尝试 Asphalt 8 时报 `Failed to install Asphalt8 (v1.4.0).`（过程 4 分 22 秒后失败，退出码居然是 0），当时没装 AppSync；装好 `ai.akemi.appsyncunified` 116.0 并重启后重试 —— 见 [3.4](#asphalt-install)。
   - 也可给 `ipainstaller` 加 `-f` 强制（会跳过能力/系统版本检查，一般不推荐）、`-d` 装完删 IPA 等，参数见 `ipainstaller` 无参运行。

2. **手动解包到 `/Applications`（只适合小应用）**

   - 把 IPA 里的 `Payload/XXX.app` 整个解到 `/Applications/XXX.app`，`chmod 755` 主程序，必要时 `ldid -S` 重签，然后 `su mobile -c uicache`。
   - 本机 Yoko 就是这样装的（131 MB）。**大游戏不要这样装**，会把本就只剩 163 MB 的 `/` 塞爆。App Store 类应用的容器应放在 `/var/mobile/Applications`。

<a id="asphalt-install"></a>

### 3.4 判断 IPA 是「解密版」还是「加密版」

App Store 下载的 IPA 带 FairPlay 加密，越狱设备直接装通常跑不起来；社区归档（Clutch 等工具）过的包 `cryptid = 0` 才能直接跑。在电脑上读 Mach-O 即可判断（32 位 armv7）：

```python
import zipfile, struct
z = zipfile.ZipFile("xxx.ipa")
data = z.read("Payload/Asphalt8.app/Asphalt8")   # 换成实际可执行文件路径
magic = struct.unpack(">I", data[:4])[0]
if magic == 0xcafebabe:                             # FAT
    n = struct.unpack(">I", data[4:8])[0]
    slices = [struct.unpack(">IIIII", data[8+i*20:8+(i+1)*20]) for i in range(n)]
    # 每个 slice: (cputype, cpusubtype, offset, size, align)
    b = data[slices[0][2]:slices[0][2]+slices[0][3]]
else:
    b = data
ncmds = struct.unpack("<I", b[16:20])[0]
off = 28
for _ in range(ncmds):
    cmd, cmdsize = struct.unpack("<II", b[off:off+8])
    if cmd == 0x21:   # LC_ENCRYPTION_INFO
        cryptoff, cryptsize, cryptid = struct.unpack("<III", b[off+8:off+20])
        print("cryptid =", cryptid, "(0=已解密, 1=FairPlay 加密)")
    off += cmdsize
```

- 网易云 2.7.1 网传包：`cryptid = 1` → 放弃，改用 KumoneIOS6。
- Asphalt 8 v1.4.0：`cryptid = 0`，armv7，iOS 5.0+ → 可用。

### 3.5 Asphalt 8 安装记录（实测流水）

```text
1) 下载：archive.org ios6games / UPDATE / Asphalt 8 Airborne-v1.4.0.ipa（867,301,792 字节）
2) 体检：armv7，cryptid=0，MinOS 5.0，含 zh-Hans 与中文赛道
3) SFTP 上传到手机：/var/mobile/Media/Downloads/ios6apps/Asphalt8-v1.4.0.ipa（约 10 分钟，1.4 MB/s）
4) 首次 ipainstaller → Failed to install Asphalt8 (v1.4.0).（4 分 22 秒；当时无 AppSync）
5) 装 AppSync Unified 116.0（apt.gs debs/621.deb）→ 重启
6) 再次 ipainstaller →（结果见下）
```

**最终结果：成功。** `ipainstaller` 输出 `Installed Asphalt8 (v1.4.0) successfully.`（耗时约 5 分 23 秒；它最后打印的 `RC=1` 与成功信息矛盾，实际以 `ipainstaller -i` 查询为准）。

```text
$ ipainstaller -i com.gameloft.asphalt8
Identifier: com.gameloft.asphalt8
Version: 1.4.0
Name: Asphalt8
Display Name: Asphalt 8
Bundle: /private/var/mobile/Applications/<UUID>
Application: /private/var/mobile/Applications/<UUID>/Asphalt8.app
```

- 安装位置：`/var/mobile/Applications/<UUID>/Asphalt8.app`（容器内带 `Documents / Library / tmp`，属主 `mobile:mobile`），桌面图标缓存 `com.gameloft.asphalt8` 已生成；首次启动由玩家自己去桌面点开验证（含简体中文）。
- 安装成功后已删除手机上的 `Asphalt8-v1.4.0.ipa`（电脑上仍保留）以释放空间。

---

## 4. 资源链接汇总

### 4.1 应用与游戏

- **SkeuoBili（哔哩经典）**：<https://github.com/reimurin/SkeuoBili> — Release v0.2.6，deb 约 0.9 MB
- **Yoko 浏览器**：<https://github.com/sqmrak/yoko> — Release v1.4.0-stable，`Yoko-v1.4.0-stable-armv7.ipa`
- **iOS6-Revival（KumoneIOS6 等 6 个原生 App）**：<https://github.com/echo-125/iOS6-Revival> — Release `ios6-revival-2026.12.10`，`com.kumone.ios6_1.3.1_iphoneos-arm.deb`
- **狂野飙车8 等旧 IPA**：<https://archive.org/details/ios6games>（社区整理的 iOS 6 Games Archive，README 写「tested on iPhone 4S 64GB iOS 6.1.3 JB」；另有 Asphalt 8 v1.7.2、Asphalt 6/7、NFS 系列等）
- **Legacy Store**（旧 App Store 元数据档案，二进制托管在 Internet Archive）：<https://legacystore.app>；iOS 6 合集 <https://legacystore.app/collections/ios-6>
- **网易云音乐 2.7.1 IPA（加密包，仅作线索）**：<https://ioshero.top/real/7.html> → 蓝奏云 `wl888.lanzoul.com/iXiYs24nqjaf`，密码 `11`；文件名 `网易云音乐2.7.1.ipa`，47.1 MB
- **爱思助手旧版本下载**（未实机验证，社区常用）：<https://www.i4.cn>（PC 端）

### 4.2 源与插件

- **Telesphoreo（Saurik）**：`http://apt.saurik.com/`（索引：`dists/ios/793.00/main/binary-iphoneos-arm/Packages.bz2`）—— WinterBoard、Substrate、OpenSSH、pincrush 等；2027-01-01 可访问
- **rpetri.ch（Ryan Petrich）**：`http://rpetri.ch/repo/` — Activator、Flipswitch、RocketBootstrap、PreferenceLoader
- **BigBoss**：`http://apt.thebigboss.org/repofiles/cydia/`（Packages 在 `dists/stable/main/binary-iphoneos-arm/Packages.bz2`）—— 9985 个包，包括 libhide、PreferenceLoader、IPA Installer、东方主题历史包
- **apt.gs（狗屎源 / iOSIPA软件网）**：`http://apt.gs/` — ⚠️ 第三方镜像，含破解内容；要点：**必须用 Cydia 的 UA** 才会返回真正的 `Packages.bz2`（普通浏览器 UA 看到的是落地页）；debs 路径 `http://apt.gs/debs/<n>.deb`
- **iOS Repo Updates**：<https://www.ios-repo-updates.com> — 查历史包/折图（搜 `touhou` 能翻到东方主题页面与当年直链）
- ModMyi / ZodTTD 镜像：`modmyi.saurik.com`、`zodttd.saurik.com` 2027 年已 404/502，`cydia.zodttd.com` TLS 报错；`repo666.ultrasn0w.com` 502 —— Cydia 里这几个默认源可以忽略报错

### 4.3 教程与参考

- 降级主教程（本仓库）：[README.md](README.md) —— Carbon → OpenSSH → iocaste untether → Legacy iOS Kit → iOS 6.1.3
- 晴雨技术笔记《一台稀有的 iOS 6 系统 iPhone 5（二）》：<https://www.onmyodev.com/2026/09/ios-6-iphone-5-ii/> — 插件与老软件清单（WinterBoard、SBSettings、Graviboard、FiveStatus 源 `http://repo.legacyios.com`；网易云 2.7.1 + NMLFix 思路）
- 杏川铭心同系列（一）：<https://www.onmyodev.com/2026/09/iphone-5-ios-6/>
- 东方 Project iOS 移植索引（**未实机测试**）：<https://github.com/Ymgjdsh/Touhou-iOS-port>（含 TH06 红魔乡 iOS 6 兼容版，ARMv7）；另有 `Touhou Serene Retro History` 等东方同人游戏 IPA 散落在第三方站
- Legacy iOS Kit：<https://github.com/LukeZGD/Legacy-iOS-Kit>

---

## 5. 存储与维护小抄（本机实测数据）

- `/`（系统分区，1.5 GB）：刷机后剩 306 MB → 装 SkeuoBili / Kumone / Yoko（131 MB）/ 主题 / Substrate 后剩约 **163 MB**；`/private/var`（29 GB）：装完 Asphalt 8（游戏约 1.4 GB）、删掉手机上的 IPA 后约用 3.1 GB，剩约 **26 GB**。
- 以后要装大 App，优先用 `ipainstaller`（装 `/var/mobile/Applications`），别往 `/Applications` 塞。
- 手机里留的安装包：`/var/mobile/Media/Downloads/ios6apps/`（deb 与 tweaks，体积很小）；大 IPA（Asphalt 8 827 MB、Yoko 68 MB）装好后已从手机删除，电脑上保留原件。
- 本次用到的临时文件在电脑上：`iphone4s-downgrade\downloads\`（apps / theming / repo-index / ios6-projects）；备份在 `backup\`（iphone-backup-936.tar.gz、shsh-blobs.tar.gz）。

---

<a id="security"></a>

## 6. 安全与加固（务必读）

1. **iOS 6.1.3 没有安全更新**：不要用来登录网银/支付/主力 Apple ID/重要邮箱；当离线怀旧机最稳。
2. **SSH 默认 root 密码 `alpine`，且监听 Wi-Fi 22 端口** —— 同一 Wi-Fi 下任何人都能 root 登录。**本次实测（2027-01-01）已把 SSH 关闭**，做法和「重开的活口」如下：

   - 注意：这台 6.1.3 上从 SSH 会话里直接 `launchctl unload -w ...` 会报 `launch_msg(): Socket is not connected`（`launchctl list` 正常，但 load/unload 不生效），所以不能只靠那条命令。
   - 实际关闭步骤：把 `/Library/LaunchDaemons/com.openssh.sshd.plist` 移到 `/var/db/ssh-disabled/com.openssh.sshd.plist` 备份，然后 `/sbin/reboot`。开机时 launchd 看不到 sshd 的 plist，22 端口就不再监听（实测重启后 22 端口 `Connection refused`，手机 Wi-Fi 正常）。
   - 重开的「活口」：装了一个每 5 秒轮询的 launchd 守护进程 `com.clevsr.sshswitch`（`/Library/LaunchDaemons/com.clevsr.sshswitch.plist` + 脚本 `/usr/local/bin/sshswitch.sh`，`StartInterval=5`、`RunAtLoad=true`，开机由 launchd 直接加载，不走 SSH 会话的 launchctl）。它检查手机 `Media` 目录（`/var/mobile/Media/`，电脑通过 USB/AFC 可见，例如爱思助手/3uTools 等文件管理工具）里的两个空文件：

     | 在 `/var/mobile/Media/` 放一个空文件 | 作用 |
     |---|---|
     | `ENABLE_SSH` | 把 sshd plist 从备份拷回 `/Library/LaunchDaemons/`，执行 `launchctl load -w`，并兜底直接 `/usr/sbin/sshd`；约 5 秒后 SSH 恢复（root / `alpine`） |
     | `DISABLE_SSH` | `launchctl unload -w` + `killall sshd`，并把 plist 移回 `/var/db/ssh-disabled/`；再次关闭 |

     两个文件被处理后会被脚本自动删除；脚本每 5 秒往 `/var/mobile/Media/.sshswitch_heartbeat` 追加时间戳（可用来确认看门狗活着）。开启 SSH 后建议立刻 `passwd` 改掉 `alpine` 默认密码，或者用完再放 `DISABLE_SSH`。
   - 备用：若手机本地有终端（Cydia 装 Filza/MobileTerminal 等），也可手动 `launchctl load -w /Library/LaunchDaemons/com.openssh.sshd.plist`；但本机 2027-01-01 未装任何本地终端 App，所以以看门狗为准。
3. **越狱本身降低安全性**：Cydia Substrate 会向系统进程注入第三方 dylib；旧内核、旧 libc、旧 WebKit 都有公开漏洞。别用这台手机处理敏感事务。
4. **第三方 App 边界**：
   - 哔哩经典 / KumoneIOS6：非官方客户端，使用备用账号；Kumone 的会话明文（0600）存在 `/var/mobile/Library/Application Support/kumone_session.json`，root 或越狱插件可读取。
   - Yoko：无独立渲染沙箱、标签共享 Cookie，不用它登录重要网站。
   - Asphalt 8 等归档包：来源非官方，仅怀旧；不要在破解游戏里输入账号/支付信息。
5. **卸载/恢复**：不想要任何插件/主题：`dpkg -r <包名>` + `su mobile -c uicache`；想回到干净 6.1.3：重刷自定义固件（见主 README）或进安全模式卸载可疑插件。

---

## 7. 复现用到的命令/脚本（节选）

```text
# 在电脑上（Windows + 内置 Python + paramiko 3.5.1）通过 SFTP/SSH 操作手机
# 1) 安装 deb：上传到 /var/mobile/Media/Downloads/ios6apps/，再 dpkg -i
# 2) 安装 IPA：上传 .ipa，确认 AppSync Unified 已装并重启，再 ipainstaller <ipa>
# 3) 装完主题：dpkg -r <不需要的包>，只留想要的
# 4) 装完所有东西后关 SSH：mv /Library/LaunchDaemons/com.openssh.sshd.plist /var/db/ssh-disabled/ 然后 /sbin/reboot（实测 SSH 会话里 launchctl load/unload 报 Socket is not connected，不生效）
#    重开：电脑 USB 往 /var/mobile/Media/ 放空文件 ENABLE_SSH，等 5 秒（看门狗 com.clevsr.sshswitch 处理）
```

- 判断是否已安装：`dpkg -l | grep <关键字>`；`ipainstaller -l`；`ipainstaller -i <bundle-id>`；`ls /Applications`；`ls /var/mobile/Applications`。
- 看主题：`ls /Library/Themes`；看插件加载：`ls /Library/MobileSubstrate/DynamicLibraries`；看图标缓存：`ls /var/mobile/Library/Caches/com.apple.IconsCache | grep -i <名字>`。

---

## 8. 致谢与声明

- **作者**：clevsr_锶（机主，完成刷机实测与整理）
- **协作**：DeepSeek Harness（AI 助手，负责资料检索、命令执行与文档整理）
- 特别感谢：LukeZGD（Legacy iOS Kit）、reimurin（SkeuoBili）、sqmrak（Yoko）、echo-125（iOS6-Revival / KumoneIOS6）、Saurik、Ryan Petrich、AutoPearl、Karen/あけみ、以及所有仍在维护旧 iOS 生态的开发者与归档者。
- 本文为个人备忘录，不构成任何保证；所有第三方软件/镜像/归档包请自行评估风险。按本文操作造成的数据丢失、设备故障或账号问题，作者不承担责任。
