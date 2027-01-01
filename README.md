# 2027 年 iPhone 4S 降级回 iOS 6.1.3 实录

[![Device](https://img.shields.io/badge/device-iPhone%204S-blue)](#)
[![Result](https://img.shields.io/badge/result-iOS%206.1.3%20%2810B329%29-success)](#)
[![Platform](https://img.shields.io/badge/platform-Linux%20%2F%20macOS-lightgrey)](#)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

> **English:** In a test on 2027-01-01, an iPhone 4S (32 GB) was successfully downgraded from iOS 9.3.6 to iOS 6.1.3 using Carbon, iocaste untether and Legacy iOS Kit in an Ubuntu 22.04 VM on Windows 10. This is a Chinese-language guide.

> 作者：**clevsr_锶** · 协作整理：**DeepSeek Harness（AI 助手）**
>
> 刷机成功后的应用、主题、插件与资源汇总见进阶篇：[APPS-THEMES-RESOURCES.md](APPS-THEMES-RESOURCES.md)（哔哩经典 / Yoko 浏览器 / KumoneIOS6 网易云 / 狂野飙车8 / WinterBoard / 东方主题 / 源与直链）

> 测试日期：2027-01-01 · 设备：iPhone 4S 32GB（日版 au，无 SIM 卡）· 原系统：iOS 9.3.6 (13G37) → 结果：**iOS 6.1.3 (10B329)**  
> 主机环境：Windows 10 LTSC 1809 + VirtualBox 7.0.26 + Ubuntu 22.04 虚拟机 · Legacy iOS Kit v26.12.32

本文记录一次真实的降级过程，包括最终成功的路线和踩过的坑。不是官方教程，按此操作风险自负。

![2027 年 iPhone 4S 降级流程](images/flow-2027.png)

---

## 目录

- [0. 先看结论（TL;DR）](#tldr)
- [1. 环境与准备](#env)
  - [1.1 备份](#backup)
- [2. 第一步：Carbon 越狱](#carbon)
- [3. 取得 root 与 OpenSSH](#root)
  - [3.1 通过 MTerminal 取得 root shell](#mterminal)
  - [3.2 准备 OpenSSH / OpenSSL 的 deb](#sshdeb)
  - [3.3 在虚拟机里通过 USB 使用 SSH](#ssh-iproxy)
- [4. 关键坑：kloader 报 kernel_base 错误](#untether)
  - [4.1 安装 iocaste untether](#iocaste)
- [5. Legacy iOS Kit 刷机](#restore)
  - [5.1 获取工具](#kit)
  - [5.2 firmware keys 下载失败时的手动绕法](#keys)
  - [5.3 菜单选项（本次实际选择）](#options)
- [6. 验证](#verify)
- [7. 降级之后：如何安装应用](#apps)
- [8. 2027 年踩坑清单](#pitfalls)
- [9. 参考链接](#links)
- [10. 免责声明](#disclaimer)
- [进阶篇：降级之后的应用、主题与资源（单独文档）](APPS-THEMES-RESOURCES.md)
- [License](#license)

---

<a id="tldr"></a>

## 0. 先看结论（TL;DR）

- 在 2027-01-01，iPhone 4S 的 **iOS 6.1.3 OTA 签名仍然可用**，Legacy iOS Kit 可以自动获取并保存 6.1.3 的 OTA SHSH 凭证，**不需要提前保存 blobs**。
- 核心路线：**Carbon 越狱 → 取得 root/OpenSSH → 安装 iocaste untether 并重启 → Legacy iOS Kit 进入 kDFU → 刷入自定义 iOS 6.1.3**。
- 8GB 版 iPhone 4S 有 NAND/文件系统兼容问题，不能刷 iOS 6；本文设备是 32GB，16GB/32GB/64GB 可用（8GB 的坑见文末参考）。
- 2027 年实测的主要坑：
  1. Cydia 默认的 `apt.saurik.com` 源已经不可用，直接添加其他源还容易让这个老版本 Cydia 崩溃闪退；
  2. Carbon 越狱下 kloader 会报 `failed to get kernel_baseel base...`，需要安装/更新 **iocaste untether** 并重启；
  3. 如果虚拟机访问不了 `raw.githubusercontent.com`，Legacy iOS Kit 的 firmware keys 下载会失败，需要手动放置索引文件。

---

<a id="env"></a>

## 1. 环境与准备

本次选择 **Linux 虚拟机**，因为 Legacy iOS Kit 只支持 Linux 和 macOS，没有 Windows 原生版。Windows 主机需要让虚拟机通过 USB 直通接管 iPhone。

- 虚拟机：VirtualBox + Ubuntu 22.04（云镜像即可）
- USB：VirtualBox Extension Pack + USB 2.0；给虚拟机添加一条匹配 Apple 设备（USB 厂商 ID `05ac`）的 USB 过滤器
- 手机连接后可用 `lsusb` 看到 `05ac:12a0 Apple, Inc. iPhone 4S`；越狱和进入 kDFU 后会变成不同的 PID（如 DFU 设备 `05ac:1227`）
- 把 iPhone 的 USB 设备重新挂载到虚拟机时，USB 控制传输在 VirtualBox 下偶尔会失败（usbmuxd 报 `Failed to request lang ID`）。本次通过**重启虚拟机 / 重新插拔数据线**恢复；USB 过滤器能自动重新接管设备。

建议准备：

- 一台能正常访问 GitHub（尤其是 `raw.githubusercontent.com`）的 Linux/macOS 环境，可以少踩很多网络坑
- 数据线、足够的电量；刷机过程中不能断电
- 至少 10GB 磁盘空间；虚拟机内存建议 4GB（本次只有 2GB，也能完成，但要关闭 Memory Option）

<a id="backup"></a>

### 1.1 备份

刷机会清空所有数据。本次在越狱前通过虚拟机里的 `idevicebackup2` 做了完整备份：

```bash
idevicebackup2 backup --full ~/iphone-backup-936
```

备份的是 iOS 9.3.6 的数据，**不能直接恢复到 iOS 6.1.3**，仅用于保留照片、文件或以后恢复 9.3.6 时使用。

---

<a id="carbon"></a>

## 2. 第一步：Carbon 越狱

在 iPhone 4S（iOS 9.3.6）上：

1. 连接 Wi‑Fi，确保手机能上网。
2. 打开 **Safari**，访问 `http://carbon.sep.lol`（注意是 HTTP）。
3. 点击页面上的 **Run**。可能需要重试；成功时桌面出现 **Cydia**。

Carbon 在 iOS 9.3.5/9.3.6 上是半不受限越狱：重启后越狱会失效，需要重新打开该网页点 Run，直到安装 iocaste untether 后才持久。安装 Cydia 只代表越狱环境已装好，**此时还没有 OpenSSH**。

---

<a id="root"></a>

## 3. 取得 root 与 OpenSSH

iOS 9.3.6 的 Cydia 版本较老，2027 年实测：

- 真正的 **OpenSSH** 主包原本在 Telesphoreo 源（`apt.saurik.com`），该源已不可访问；Cydia 搜索只能搜到 BigBoss 里的 `OpenSSH Settings`、`OpenSSH CC Toggle`、`SSHswitch` 等附属包，装它们仍然依赖缺失的 `openssh`。
- 手动在 Cydia「软件源 → 添加」里输入源地址，多次出现：
  - 添加 `file://` 本地源时闪退，系统日志显示 `-[NSURLResponse statusCode]: unrecognized selector sent to instance`（Cydia 把本地文件响应当 HTTP 响应取 `statusCode`，这是 Cydia 的 bug）；
  - 添加 HTTP 源时偶发直接段错误（SIGSEGV，网络回调线程里空指针）；
  - 手动输入 BigBoss 地址有时提示「未找到软件源」。
- 试过自建 Cydia 源（本地 HTTP / 公网隧道），均不稳定，不推荐把大量时间花在修 Cydia 源上。

<a id="mterminal"></a>

### 3.1 通过 MTerminal 取得 root shell

BigBoss 源里的 **MTerminal** 在 iOS 9.3.6 上可安装（`com.officialscheduler.mterminal` 1.4-5，依赖很少）。2027 年时：

- 直接手动输入 BigBoss 地址可能失败；
- 通过 Cydia 底部 **Cydia 首页 → 下拉 → 更多软件源（More Sources）→ BigBoss** 可以重新添加 BigBoss（这是本次成功安装 MTerminal 的路径）。

安装 MTerminal 后，回到桌面打开它：

```text
iPhone:~ mobile$ su
Password:
iPhone:~ root#
```

- `su` 后面的 root 密码默认是 `alpine`；**密码输入时不显示任何字符（没有星号），这是正常的**，盲打 6 个小写字母后回车。
- 成为 `root#` 后，执行脚本安装 OpenSSH。

<a id="sshdeb"></a>

### 3.2 准备 OpenSSH / OpenSSL 的 deb

Legacy iOS Kit 的仓库里自带这两个安装包：

```text
resources/jailbreak/sshdeb.tar
├── private/var/root/Media/Cydia/AutoInstall/1-openssl_0.9.8zg-13_iphoneos-arm.deb
└── .../2-openssh_6.7p1-13_iphoneos-arm.deb
```

把这两个 deb 复制到手机可读的位置（例如 `/var/mobile/Media/Cydia/AutoInstall/`），然后准备一个 root 可执行的安装脚本，例如保存为 `/var/mobile/Media/a.sh`：

```bash
#!/bin/bash
export PATH=/usr/bin:/bin:/usr/sbin:/sbin
echo "Installing OpenSSL and OpenSSH..."
dpkg -i /var/mobile/Media/Cydia/AutoInstall/1-openssl_0.9.8zg-13_iphoneos-arm.deb \
       /var/mobile/Media/Cydia/AutoInstall/2-openssh_6.7p1-13_iphoneos-arm.deb
/bin/launchctl unload /Library/LaunchDaemons/com.openssh.sshd.plist 2>/dev/null
/bin/launchctl load -w /Library/LaunchDaemons/com.openssh.sshd.plist
echo "DONE_OPENSSH"
```

在 MTerminal 的 `root#` 提示符下运行：

```bash
bash /var/mobile/Media/a.sh
```

看到 `DONE_OPENSSH` 后，OpenSSH 就在 22 端口监听了。

<a id="ssh-iproxy"></a>

### 3.3 在虚拟机里通过 USB 使用 SSH

本次用 `libimobiledevice` 的 `iproxy` 把手机 22 端口映射到虚拟机的本地端口：

```bash
iproxy 2222 22 &
ssh -p 2222 root@127.0.0.1
# 密码：alpine
```

旧版 iOS 的 OpenSSH 只提供旧算法，现代 OpenSSH 客户端需要显式放行：

```bash
ssh -p 2222 root@127.0.0.1 \
  -o HostKeyAlgorithms=+ssh-rsa \
  -o PubkeyAcceptedAlgorithms=+ssh-rsa \
  -o KexAlgorithms=+diffie-hellman-group1-sha1,diffie-hellman-group14-sha1 \
  -o Ciphers=+aes128-cbc,3des-cbc
```

或者用 Legacy iOS Kit 自带的 `sshpass`。

---

<a id="untether"></a>

## 4. 关键坑：kloader 报 kernel_base 错误

装了 OpenSSH 之后，在 Legacy iOS Kit 里选 kDFU，工具会用 SSH 把 `kloader` 和打补丁的 iBSS 上传到手机，然后运行 kloader。本次第一次失败：

```text
failed to get kernel_baseel base...
[Error] Failed to find device in kDFU mode.
```

这是 kloader 无法取得 kernel base；在 Legacy iOS Kit 的 issue 里，这类错误通常说明当前越狱的内核补丁不完整，需要**更新 untether / 换兼容的越狱版本**（例如 Pangu 的 untether、或换 socket 等）。对于 Carbon iOS 9.3.5/9.3.6，解决方案是安装 **iocaste untether** 并重启。

<a id="iocaste"></a>

### 4.1 安装 iocaste untether

`iocaste untether`（包名 `com.staturnz.iocaste`，维护者 staturnz）是 Carbon 9.3.5/9.3.6 的 untether，Legacy iOS Kit 维护者 LukeZGD 的源 `https://lukezgd.github.io/repo/` 里有：

```text
debs/com.staturnz.iocaste_1.0_iphoneos-arm.deb
```

正常情况可以在 Cydia 里添加 LukeZGD 的源，搜索 `iocaste untether` 安装并重启。但本次 Cydia 的 HTTPS 源在这台 iOS 9.3.6 上握手失败，所以用了手动方式：

1. 在电脑上下载 `com.staturnz.iocaste_1.0_iphoneos-arm.deb`。
2. 本次 iOS 上的老 `dpkg` 不认识这个 deb 的控制包压缩格式（报错 `contains ununderstood data member control.tar`），需要在 Ubuntu 上重新打包：

   ```bash
   dpkg-deb -R com.staturnz.iocaste_1.0_iphoneos-arm.deb iocaste_dir
   dpkg-deb -Zgzip --root-owner-group -b iocaste_dir iocaste_old.deb
   ```

3. 把 `iocaste_old.deb` 放到手机 `/var/mobile/Media/`，通过 SSH 以 root 安装：

   ```bash
   export PATH=/usr/bin:/bin:/usr/sbin:/sbin
   dpkg -i /var/mobile/Media/iocaste_old.deb
   ```

4. 重启手机（本次通过 SSH 执行了 `/sbin/reboot`）。
5. 重启后如果虚拟机里看不到设备，重启 Linux 虚拟机或重新插拔数据线让 USB 重新识别；手机自动回到越狱状态，SSH（端口 22，密码仍为 `alpine`）恢复。

> 另外，本次还尝试过在手机里直接运行 kDFUApp（tihmstar）来进 kDFU：安装成功、iBSS 的 Find/Pwn 都显示成功，但点 `enter kDFU` 得到 `ERROR`，同样是 Carbon 内核补丁不支持导致的。装完 iocaste untether 重启后，直接用 Legacy iOS Kit 自己的 kloader 就成功了，不需要 kDFUApp。

---

<a id="restore"></a>

## 5. Legacy iOS Kit 刷机

<a id="kit"></a>

### 5.1 获取工具

- 项目：<https://github.com/LukeZGD/Legacy-iOS-Kit>
- 本次使用版本：v26.12.32（63179c3）
- 正常按官方 README / wiki 下载 release 或 `git clone --filter=blob:none`，首次运行会安装依赖（apt 等）。
- Linux 上建议首次运行时用 `--disable-usbmuxd`，让工具使用系统的 usbmuxd，而不是它自带的 usbmuxd；本次自带 usbmuxd 在 VirtualBox USB 环境下识别设备有问题。

```bash
git clone --filter=blob:none https://github.com/LukeZGD/Legacy-iOS-Kit
cd Legacy-iOS-Kit
./restore.sh --old-menu --no-color --disable-usbmuxd
```

<a id="keys"></a>

### 5.2 firmware keys 下载失败时的手动绕法

kDFU 需要获取 iPhone4,1 的固件密钥索引（例如 8.4.1 的 `12H321`、目标 6.1.3 的 `10B329`）。本次在虚拟机里 `raw.githubusercontent.com` 被 TLS 重置，Legacy iOS Kit 尝试用 `wikiproxy-go` 代理时又遇到 HTTP 403：

```text
search request failed with HTTP 403: 403 Forbidden
[Error] Failed to download firmware keys.
```

绕过方法：在**能访问 raw.githubusercontent.com 的网络**下载对应的 `index.html`，放到虚拟机中工具期望的位置：

```text
Legacy-iOS-Kit/saved/firmware/iPhone4,1/<build>/index.html
```

工具日志会打印它正在尝试的 URL，例如：

```text
https://raw.githubusercontent.com/LukeZGD/Legacy-iOS-Kit-Keys/033cbc09511de587e1ea4255e26662be543cbb51/iPhone4,1/12H321/index.html
```

本次手动下载了 `12H321`、`10B329`、`13G37` 三个 build 的 `index.html` 分别放到：

```text
saved/firmware/iPhone4,1/12H321/index.html
saved/firmware/iPhone4,1/10B329/index.html
saved/firmware/iPhone4,1/13G37/index.html
```

然后重新运行工具即可。`index.html` 是 Legacy-iOS-Kit-Keys 仓库里的 JSON 固件密钥索引（不是网页）。

> 本次还遇到过 release zip 只有 `resources/new`、首次运行试图通过 git 更新并缺完整 resources 的情况；如果你下载的 release 包不完整，直接用 `git clone --filter=blob:none` 更省事。

<a id="options"></a>

### 5.3 菜单选项（本次实际选择）

在 Legacy iOS Kit 主菜单（old-menu 模式）：

1. `Restore/Downgrade` → 选择 **iOS 6.1.3**（工具会自动下载/校验 `iPhone4,1_6.1.3_10B329_Restore.ipsw`）
2. `Start Restore`
3. 选项：
   - **Jailbreak Option：Y**（启用越狱，自定义固件会带 Cydia/Melder、OpenSSH 等）
   - **Hacktivate Option：Y**（本次设备无 SIM 卡，工具会提示激活问题。若你有可用 SIM 并需要蜂窝服务，请按自己的情况选择）
   - **Memory Option：N**（虚拟机只有 2GB 内存，工具建议内存不足 8GB 时关闭）
   - **Stashing：N**（默认关闭；官方也不推荐）
4. 保存 6.1.3 OTA blobs：工具输出 `iOS 6.1.3 for device iPhone4,1 IS being signed!` 并生成 `.shsh2`。
5. 选择 **kDFU**。
6. 工具会下载 8.4.1 的 iBSS、解密并打补丁，启动本地 iproxy 等待 SSH。提示输入设备 root 密码时，**直接按 Enter** 使用默认密码 `alpine`（也可以手动输入，输入不可见）。
7. 装了 iocaste untether 后，这次 kloader 正常输出：

   ```text
   Kernel base is 0x98e00000.
   ...
   Magic happening now. (attempted!)
   ```

   手机随后黑屏/断开，进入 kDFU。
8. 按工具提示**拔掉 USB 线再重新插回**（或按一下 Home/电源键），让虚拟机重新识别处于 kDFU 模式的 iPhone（USB 设备会变成 `05ac:1227` 这样的 DFU 设备）。
9. 工具继续执行：
   - 生成自定义固件 `iPhone4,1_6.1.3_10B329_CustomHJ.ipsw`（HJ = Hacktivate + Jailbreak；本次还包含 OpenSSH/OpenSSL 和基带更新）；
   - 调用 `idevicerestore ... --cache-path . "iPhone4,1_6.1.3_10B329_CustomHJ.ipsw"`；
   - 自动完成分区、发送文件系统、更新基带、恢复完成。

最终输出：

```text
Status: Restore Finished
DONE
[Log] Restoring done!
...
EXIT=0
```

---

<a id="verify"></a>

## 6. 验证

首次启动可能比较慢。本次完成后：

- 设置 → 通用 → 关于本机：**版本 6.1.3（10B329）**
- 手机能够进入桌面并连接 Wi‑Fi
- 桌面上的 **Cydia 可以正常进入**（越狱环境可用；2027-01-01 由机主确认）

刷机后注意：

- **不要在手机上点系统更新**，保持 iOS 6.1.3。
- 本次基带也一并更新；日版 au 机型的**网络锁不会因为刷机解除**。由于无 SIM 卡且用了 Hacktivate，本次**只验证了 Wi‑Fi 可用，未验证电话/蜂窝网络**。
- **越狱后 OpenSSH 默认监听 22 端口、root 密码是 `alpine`**。本次在装完所需内容后已关闭 SSH（把 sshd 的 LaunchDaemon plist 移出 `/Library/LaunchDaemons/` 并重启），并在进阶篇 [APPS-THEMES-RESOURCES.md](APPS-THEMES-RESOURCES.md) 记录了关闭方式与重新开启的开关（往 `/var/mobile/Media/` 放空文件 `ENABLE_SSH` / `DISABLE_SSH`，由看门狗 `com.clevsr.sshswitch` 处理）。
- 恢复后如果虚拟机内的 `libimobiledevice` 提示配对记录过期/无法配对，这只是本次 Linux 端配对问题，不影响手机正常使用；重新插拔或在正常桌面系统（如 Finder/iTunes）里重新配对即可。
- iOS 6 已非常老旧，现代 App 基本无法使用，且没有安全更新，建议把这台机器当作离线 Retro 设备/播放器/相机使用。

---

<a id="apps"></a>

## 7. 降级之后：如何安装应用（iOS 6.1.3）

> 这一节是一般性做法，供降级成功后参考；本次实测只覆盖到刷机与系统验证，**没有在 iOS 6.1.3 上逐一实测下面的安装途径**。iOS 6 只支持 32 位应用，且旧软件源随时可能失效。

### 7.1 先确认越狱环境

自定义固件选了 **Jailbreak Option：Y**，工具会往系统里集成 Cydia 等越狱组件。打开桌面上的 **Cydia** 能正常进入，说明越狱环境可用。自定义固件也一并集成了 OpenSSH（构建命令里含 `sshdeb`/`openssh`/`openssl`），所以理论上刷完就能 SSH，不必再装一次；没确认前可以先在 Cydia 里看看。

### 7.2 方式 A：App Store（官方，最简单）

- 打开 App Store 登录 Apple ID，下载仍兼容 iOS 6 的应用；在「已购」里可以重新下载以前买过的应用。
- 应用必须还允许 iOS 6（32 位、最低系统版本 ≤ 6.1），现代 App 会直接提示需要更高版本的系统，装不上也无法用。
- **双重认证（2FA）**：开启了 2FA 的 Apple ID 在 iOS 6 这种老系统上很可能登录失败，这是常见现象，不是手机坏了。可以换一个没有开启 2FA 的 Apple ID 来下载旧应用。
- 也可以在电脑上用旧版 iTunes（带 App 同步的 12.x）把自己已购的 `.ipa` 同步到设备。

### 7.3 方式 B：Cydia 源 / deb 包

1. 打开 Cydia，添加或刷新可用的软件源。默认的 Telesphoreo 源已失效；2027-01 实测 BigBoss 源在 iOS 9.3.6 上仍可访问（这次是经 Cydia 首页「更多软件源」重新添加的），在 iOS 6 上可以优先试它。
2. 在 Cydia 里搜索并安装支持 iOS 6 的应用或插件。
3. 如果某个源已经不可用，可以手动装 `.deb`：把它放到手机的 `/var/mobile/Media/`，取得 root 后执行：

   ```bash
   export PATH=/usr/bin:/bin:/usr/sbin:/sbin
   dpkg -i /var/mobile/Media/xxx.deb
   ```

   iOS 6 的 `dpkg` 更老，如果报 `contains ununderstood data member`，同样在 Linux 里用 `dpkg-deb -R` 解开、再用 `dpkg-deb -Zgzip --root-owner-group -b` 重打包。
4. 装完如果桌面没出现图标，重启手机或 `respring` 即可。

### 7.4 方式 C：侧载 IPA（越狱路线）

现代侧载工具（AltStore、Sideloadly 等）主要面向较新的 iOS 和 64 位应用，对 iOS 6 基本无能为力；越狱后有经典做法：

1. 在 Cydia 里安装 **AppSync Unified**（angelxwind 的源 `https://cydia.angelxwind.net/`，用于让系统接受未签名 IPA）。
2. 安装一个 IPA 安装器：在 Cydia 里搜 **ipainstaller**（命令行工具）或 **iFile**（文件管理器，点 IPA 即可安装）。
3. 把 `.ipa` 传到手机（SSH / 文件共享），然后在 root shell 里：

   ```bash
   ipainstaller /var/mobile/Media/xxx.ipa
   ```

4. IPA 必须包含 **armv7** 架构且最低系统版本 ≤ 6.1；纯 arm64 的现代应用即使装上也无法运行。
5. 请只安装你有权使用的应用（自己购买、自己打包或开源的 IPA）。

> 第三方助手（如 Windows 上的爱思助手等）对老设备也能识别并安装 IPA，但它们不属于本次实测范围，安全性和可用性请自行评估。

---

<a id="pitfalls"></a>

## 8. 2027 年踩坑清单

1. **8GB 版 iPhone 4S 不能刷 iOS 6**。8GB 机型的 NAND 控制器/分区方案与 16GB 以上不同，iOS 6 恢复会卡在 NAND 阶段；社区 issue 已确认。本文是 32GB。
2. **OTA 签名不等于永久**。Apple 历史上曾短暂撤销/恢复部分旧版签名，写本文时能成功，不代表以后一定可以；想刷就尽早，并保存好工具生成的 SHSH。
3. **Cydia 默认 Telesphoreo 源已失效**，不要指望 Cydia 搜索直接出现 OpenSSH；`file://` 源还会触发 Cydia 的 `NSURLResponse statusCode` 崩溃。
4. **Carbon 下 kloader 报 `failed to get kernel_baseel base...`**：先安装/更新 iocaste untether 并重启，再试 Legacy iOS Kit 的 kDFU；否则换兼容的越狱环境。参考 Legacy iOS Kit issue #612、#782。
5. **VirtualBox USB 直通需要重新插拔/重启虚拟机**：如果 usbmuxd 报 `Failed to request lang ID`，通常不是手机问题，是 USB passthrough 状态坏了。重启虚拟机最省事。
6. **GitHub raw 访问受限时的 firmware keys**：手动把对应 build 的 `index.html` 放到工具期望的 `saved/firmware/iPhone4,1/<build>/`，可跳过 wikiproxy。
7. 本次还尝试过通过 jailbreaks.app 的企业签名直接安装 EverPwnage，iOS 9.3.6 上提示「无法验证」未能使用；也试过自建 Cydia 源/临时公网源，最终都放弃了。对公众更可复现的做法是 **Carbon → iocaste untether → Legacy iOS Kit**。

---

<a id="links"></a>

## 9. 参考链接

- Legacy iOS Kit：<https://github.com/LukeZGD/Legacy-iOS-Kit>
  - Restore/Downgrade wiki：<https://github.com/LukeZGD/Legacy-iOS-Kit/wiki/Restore-Downgrade>
  - OTA Downgrade：<https://github.com/LukeZGD/Legacy-iOS-Kit/wiki/OTA-Downgrade>
  - Troubleshooting：<https://github.com/LukeZGD/Legacy-iOS-Kit/wiki/Troubleshooting>
  - issue #612（kernel_baseel / kDFU）：<https://github.com/LukeZGD/Legacy-iOS-Kit/issues/612>
  - issue #782（iPhone 4S kDFU）：<https://github.com/LukeZGD/Legacy-iOS-Kit/issues/782>
- Carbon 越狱（使用说明）：<https://ios.cfw.guide/using-carbon/>；入口 `http://carbon.sep.lol`
- LukeZGD 的 Cydia 源（iocaste untether）：<https://lukezgd.github.io/repo/>
- AppSync Unified（angelxwind 源）：<https://cydia.angelxwind.net/>
- 8GB iPhone 4S 与 iOS 6 不兼容记录：<https://github.com/howwohmm/iphone4s-ios9-setup>

---

<a id="disclaimer"></a>

## 10. 免责声明

本文仅记录一次个人设备的实验过程，不保证适用于所有 iPhone 4S、网络环境或未来版本的 Legacy iOS Kit / Carbon。刷机会清空数据、可能失败或让设备暂时无法使用；操作前请备份并自行评估风险。Apple 可能随时更改 OTA 签名；第三方越狱工具、企业签名和旧软件源均有安全风险，请只使用你信任的来源。

---

<a id="license"></a>

## License

[MIT](LICENSE) © 2027 clevsr_锶 and contributors（协作整理：DeepSeek Harness）
