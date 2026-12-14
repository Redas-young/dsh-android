# DeepSeek Harness for Android

**在手机上原生运行官方 DeepSeek Harness（DSH）0.3.0-alpha.1 —— 无 PRoot、无 Debian、无 Termux、无 root。**

一个独立 APK 里同时装着：Android 原生运行时（bionic）、一套裁剪过的 Linux 用户态（bash / busybox / coreutils）、
Node.js 运行时、DSH 官方包及其 388 个 `@deepseek-ai/*` 插件包，以及一个把桌面端 Web UI 完整呈现的 WebView 外壳。
装完点开即用，DSH 的所有能力（对话、工具调用、终端、技能、插件市场、文件上传、局域网远程）都在手机本地跑。

| 项目 | 值 |
| --- | --- |
| 版本 | **v31.3.0**（versionCode 47） |
| APK | GitHub Releases 附件 `dsh-android-v31.3.0-arm64.apk` · 181,180,790 B |
| sha256 | `1930b44b2e87bc3a8d0ed838145d5418454910f1838a87f85bc202e30cbc8aea` |
| md5 | `0c1f048fa26fcecda12ec28dae9ad368` |
| ABI / 系统 | `arm64-v8a` · Android 8.0+（minSdk 26，targetSdk 28） |
| 运行时 | Node.js 26.14.0（bionic）+ npm 11.19.1 + pnpm 11.28.5 |
| 宿主 | `@deepseek-ai/dsh@0.3.0-alpha.1`，原样官方包 |
| 解压后占用 | 约 703 MB（首次启动一次性解压）+ 28 MB 字体（首次打补丁时解出） |

---

## 1. 它能做什么

| 能力 | 说明 |
| --- | --- |
| **完整 DSH Web UI** | 与桌面端同一套前端（`<div id="root">` 那个 SPA），不是精简版 |
| **本地终端** | `node-pty` 用 NDK 交叉编译成 bionic 版（`pty.node`，93 KB），Web UI 的终端是真 PTY（`/dev/pts/N`），不是管道模拟 |
| **文件 / 图片上传** | 走 DSH 自己的 `/api/session/uploadFileBinary`；图片在无 `sharp` 环境下用纯 JS 读文件头、原样直通 |
| **Office 文档预览** | 侧边栏原位预览 docx/xlsx/pptx/pdf：引擎是 LibreOffice WASM（首次启动后台按需下载 48 MB），宋体→Noto Serif CJK、黑体→Noto Sans CJK、Times New Roman→Liberation Serif |
| **插件市场** | 内置 `dsh-plugin-market` 1.3.0，索引源自动走 npmmirror + jsDelivr，安装插件用内置 pnpm，无需 corepack 联网 |
| **插件生态完整** | 388 个 `@deepseek-ai/*` 包 + 社区插件；只裁掉了 glibc-only 的 LibreOffice 包与 `sharp` |
| **登录 / 账号** | 可在 App 内完成 DeepSeek 账号登录（OAuth 需要独立弹窗，WebView 用真正的多窗口实现） |
| **局域网远程** | 手机开服务，电脑浏览器访问 `http://<手机IP>:3080/?token=…`，用同一套 UI |
| **后台运行** | 前台服务（`dataSync`）+ 通知栏一键停止；进程退出自动清理残留 |
| **离线可用** | 运行时全在 APK 内，无网也能启动；只有模型调用本身需要网络与 API Key |

---

## 2. 架构总览

整个系统分五层。**ASCII 架构树**如下（`#` 后是注释）：

```
dsh-android/
|
+-- app/src/main/                                  # Android application (Kotlin, 2,097 lines)
|   |
|   +-- AndroidManifest.xml                        # singleTask activity + dataSync foreground service
|   |
|   +-- java/io/dsh/android/
|   |   |
|   |   +-- MainActivity.kt            (494 L)     # WebView shell: render probe, OAuth popup, file chooser
|   |   +-- RuntimeManager.kt          (1,106 L)   # boot orchestrator: extract, patch chain, spawn, token
|   |   +-- RuntimeService.kt           (94 L)     # foreground service; notification stop button
|   |   +-- LanBridge.kt               (146 L)     # 0.0.0.0:3080..3090 -> 127.0.0.1:<port> reverse bridge
|   |   +-- TarExtractor.kt            (257 L)     # streaming tar.gz extractor (GNU/PAX, symlink, hardlink)
|   |
|   +-- assets/
|   |   +-- bionic.bin            (157,809,657 B)  # gzip tar: the whole runtime (703 MB unpacked)
|   |   +-- fonts.dat               (22,464,649 B)  # gzip tar: Noto Serif CJK + Liberation + fontconfig aliases
|   |   +-- market-plugin.dat          (22,425 B)  # dsh-plugin-market 1.3.0 tarball
|   |   +-- office-engine.mjs           (7,579 B)  # on-demand LibreOffice WASM installer
|   |   +-- doctext.mjs                 (9,164 B)  # pure-JS docx/xlsx/pptx/pdf text extraction
|   |
|   +-- res/                                        # launcher icon, theme, strings
|
+-- releases/                                       # immutable, one dir per version
|   +-- INDEX.md                                    # every build: code, name, size, sha256, md5
|   +-- SHA256SUMS                                  # cumulative checksums
|   +-- v31.3.0/                                    # SHA256SUMS + meta.txt + RELEASE_NOTES.md
|
+-- tools/
|   +-- release.sh                                  # publish: refuses to overwrite, git commit + tag
|   +-- patch_dynstr.py                             # legacy: equal-length ELF dynstr patcher (v16 era)
|
+-- docs/optimization-plan.md                       # boot-time / index-source optimization notes
+-- README-v19.md .. README-v31.3.0.md              # per-release engineering notes (root cause + fix)
`-- README.md                                       # this file
```

### 2.1 运行时（APK 里 `bionic.bin` 解压后的样子）

```
filesDir/rootfs/                                    # <app data>/files/rootfs
|
+-- opt/
|   +-- node/                                       # Node.js 26.14.0, Android bionic build (138 MB)
|   |   +-- bin/node                                # /system/bin/linker64, no PT_INTERP tricks
|   |   +-- bin/npm  -> exec node ../lib/node_modules/npm/bin/npm-cli.js
|   |   +-- bin/pnpm -> exec node ../lib/node_modules/pnpm/bin/pnpm.cjs
|   |   +-- lib/                                    # libc++_shared, libicu79, libssl, libcares, libffi, sqlite
|   |
|   +-- dsh/                                        # official DSH host tree (533 MB)
|       +-- node_modules/@deepseek-ai/              # 388 packages, dsh 0.3.0-alpha.1
|       +-- node_modules/node-pty/build/Release/pty.node   # NDK r27c bionic build, real PTY
|       +-- node_modules/dsh-plugin-market/         # injected on first boot from market-plugin.dat
|
+-- usr/                                            # Linux userland, Termux bionic packages (14 MB)
|   +-- bin/                                        # bash, busybox, coreutils (137 commands)
|   +-- bin/sh -> ../usr/bin/bash
|   +-- lib/                                        # libpcre2-8, libandroid-support, ncurses, readline...
|
+-- etc/tls/cert.pem                                # CA bundle for outbound HTTPS
+-- root/
|   +-- .dsh/                                       # DSH_HOME: profiles, sessions, attachments, logs, cache
|   +-- workspace/                                  # default working directory
+-- tmp/                                            # TMPDIR
`-- var/lib/dsh-app/                                # patch markers, shm dir, empty dir
```

### 2.2 启动时序

```
App launch
  |
  +-- MainActivity.onCreate
  |     +-- startForegroundService(RuntimeService)      # survives backgrounding
  |     +-- build WebView, wire chrome client + file chooser + popup support
  |
  +-- RuntimeService.onStartCommand -> RuntimeManager.start()
        |
        +-- [1] ensureRootfs()          # first run only: extract bionic.bin, verify 6 required files
        +-- [2] patch chain (12 steps)  # idempotent, marker file per step, see section 4
        +-- [3] killStale()             # reap a previous node process still holding the port
        +-- [4] spawn:
        |         node --expose-internals <rootfs>/opt/dsh/.../dsh/lib/bin.js web
        |              --no-open --host 127.0.0.1 --port 0
        |              --trusted-host 127.0.0.1 --trusted-host localhost
        |         env: HOME, PATH, LD_LIBRARY_PATH, TMPDIR, SSL_CERT_FILE, NODE_COMPILE_CACHE,
        |              UV_USE_IO_URING=0, NARB_DISABLE_NATIVE_CACHE=1
        |
        +-- [5] parse stdout:  dsh web: http://127.0.0.1:<port>/?token=<one-shot>
        +-- [6] exchangeCookie(): GET token URL, read Set-Cookie: dsh-auth-<hash>=
        +-- [7] LanBridge.start(origin)  # optional LAN listener, reuses the same cookie
        +-- [8] setState(Ready) -> MainActivity loads origin with CookieManager
```

---

## 3. 每一层在做什么

### 3.1 Android 外壳（Kotlin）

- **`MainActivity`**：一个 WebView 加上加载界面。它负责把一次性 token 换成 cookie、把页面装进 WebView、
  在页面渲染不成功时给出可诊断的失败页（含服务端日志尾部），并处理三件 WebView 天生不擅长的事：
  **OAuth 弹窗**（`onCreateWindow` + 真正的第二个 WebView）、**文件选择器**（`onShowFileChooser`）、
  **渲染探针**（轮询执行 JS 取 `n=节点数;t=正文字数;h=HTML片段`）。
- **`RuntimeManager`**：整个启动流程的唯一入口。解压运行时、跑补丁链、拉起 `node`、抓 token、换 cookie、
  启局域网桥、监视进程退出、收集日志。所有补丁都带 marker 文件（`var/lib/dsh-app/*-vN`），幂等且可重放。
- **`RuntimeService`**：前台服务，保证切后台不被杀；通知栏「停止」会走 `RuntimeManager.stop()`。
- **`LanBridge`**：局域网反向桥（见 §5）。
- **`TarExtractor`**：流式 tar.gz 解包（GNU longname / PAX / 符号链接 / 硬链接），首启进度条就是它报的字节数。

### 3.2 运行时（bionic，贴内核）

没有 ptrace，没有 rootfs 重定向，没有 Debian。`opt/node/bin/node` 由 Android 的 `/system/bin/linker64`
直接加载，运行在 App 自己的 UID 下；`usr/bin/*` 是 Termux 的 bionic 二进制；`LD_LIBRARY_PATH` 指向
`opt/node/lib` 与 `usr/lib`。这就是「贴内核」：**进程直接跑在 Android 内核上，只是用户态是 Linux 工具集。**

为什么不用 PRoot：v16 用 PRoot + Debian 能跑（441 MB），但小米/MIUI 的 seccomp 白名单会把 musl 用户态
直接 `SIGSYS` 杀掉（退出码 159），且 PRoot 有 2–3× 系统调用开销。bionic 与普通 App 同 ABI，最稳。

### 3.3 DSH 宿主

官方 `@deepseek-ai/dsh@0.3.0-alpha.1` 原样运行，启动参数只有两处与桌面不同：

- `--host 127.0.0.1`：**必须**。DSH 的登录接口用 `loginOrigin()` 校验回调 origin，只接受
  `http://localhost|127.0.0.1|[::1]:<port>`；页面一旦跑在 `http://10.x.x.x:port`，点登录会抛 `PlatformAuthError("protocol")`。
- `--port 0`：让 DSH 自己选空闲端口，避免与上一轮残留进程抢端口。

`--expose-internals` 是硬要求：`dsh-hmr` 在构造时校验 `ctx.loader.internal`，桌面前端宿主也是这么起的。

### 3.4 界面层（WebView）

DSH 的鉴权是「一次性 token → 303 → `Set-Cookie: dsh-auth-<authority 哈希>` → 之后靠 cookie」。
所以外壳按这个顺序做：

1. 从 stdout 抓 `http://127.0.0.1:<port>/?token=…`（正则支持 IPv4/IPv6/主机名）。
2. `RuntimeManager.exchangeCookie()` 用 `HttpURLConnection`（不在主线程）GET 那个 URL，拿到 cookie。
3. 打开 `CookieManager.setAcceptCookie(true)` + `setAcceptThirdPartyCookies(web, true)`，加载 `origin/`。
4. 渲染探针最多 12 次 × 700 ms，看到 `n>0 || t>0` 即认为成功；失败页直接印服务端日志尾部。
5. 登录点「DeepSeek 账号」时页面会 `window.open('about:blank')` 再 `location.replace(authorizeUrl)`，
   外壳必须开 `setSupportMultipleWindows(true)` 并在 `onCreateWindow` 里建独立弹窗，否则空壳会覆盖主文档
   （这正是 v25 白屏的真因）。

---

## 4. 启动补丁链（20 步，全部幂等）

Android 与桌面 Linux 的差异集中在文件系统语义、native addon、以及 DSH 自身对平台的白名单判断上。
这些补丁**不改 APK 里的运行时资产**，而是在每次启动时对已解压的 `node_modules` 就地打补丁并写 marker；
运行时资产版本（`ROOTFS_VERSION`）一变就整树重解压、补丁链自动重放，因此不会随 DSH 升级丢失。

| # | 补丁 | marker | 目标 | 为什么 |
| --- | --- | --- | --- | --- |
| 1 | `ensureAddonLayout` | `addon-shim-v1` | `node-addon-require-builtin` | 无可用的 bionic 预编译；改成「先原生、失败回落纯 JS `require('internal/...')`」，依赖 `--expose-internals` |
| 2 | `ensureSessionPersistenceFix` | `session-dirfix-v1` | `dsh-session-persistence-jsonl` | `open(path,'a')` 前补 `mkdir(dirname)`，避免首写 ENOENT |
| 3 | `ensureSessionRenameFix` | `session-renamefix-v1` | 同上 | Android 拒硬链接；会话发布 `link(tmp, final)` 改 `rename` |
| 4 | `ensureAttachmentPublishFix` | `attachment-renamefix-v1` | `dsh-attachment-local` | 同上：暂存对象发布改 `rename` |
| 5 | `ensureFlockShim` | `flock-shim-v1` | `node-addon-system/lib/flock.js` | 官方只认 `linux`/`darwin`，android 抛 `ERR_FLOCK_UNSUPPORTED_PLATFORM`；换成 `O_CREAT\|O_EXCL` lockfile 独占锁 |
| 6 | `ensureSharplessImages` | `sharpless-images-v1` | `dsh-attachment-local` | 没有 bionic 版 `sharp`；改成纯 JS 读文件头取尺寸、图片原样直通 |
| 7 | `ensureSharplessProbe` | `sharpless-probe-v1` | `dsh-attachment-local` | `probeImage()` 是读附件的入口，漏了回退会让 `require("sharp")` 在整轮末尾炸成 `transport failed` |
| 8 | `ensureMarketPlugin` | `market-plugin-v2` | profile `node_modules` | 解出内置 `dsh-plugin-market`，写 `bundles` + `dependencies`，registry 换 npmmirror、精选数据换 jsDelivr |
| 9 | `ensureMarketNetworkFix` | `market-network-v1` | 插件市场 / fetch | 国内网络：IPv4 优先、跟随 302、60 s 超时、jsDelivr 换 gcore 镜像 |
| 10 | `ensureDocTools` | `doctools-v1` | `usr/lib/dsh-tools/doctext.mjs` | 纯 JS 的 docx/xlsx/pptx/pdf 文本抽取（无 poppler / python-docx） |
| 11 | `ensureUploadTransportFix` | `upload-transport-v1` | `dsh-client-file-upload` | blob Worker 不可用时回落主线程 `fetch`，并记 `[upload] status=…` |
| 12 | `ensureAndroidDurabilityFix` | `durable-sync-v1` | `dsh-attachment-local` | 祖先目录 fsync 会 open `/data/user/0`（0711）→ EACCES；遇到权限失败跳过 |
| 13 | `ensureAndroidLinkFallback` | `link-fallback-v1` | `dsh-attachment-local` | 硬链接被拒 → 复制到 `.<uuid>.copy-` → 校验 sha256 → chmod 0400 → rename |
| 14 | `ensureUploadDiagV2` | `upload-diag-v2` | `dsh-client-file-upload` | 取证日志写到 handler 入口，`entry` / `result` 两行进 `~/.dsh/upload-debug.log` |
| 15 | `ensureTransportDiag` | `transport-diag-v1` | `dsh-llm-deepseek` | `transport failed` 文案带上 `[code] message <- cause`，并写 `~/.dsh/transport-error.log` |
| 16 | `ensureOfficeKitTuning` | `office-tune-v1` | `libreoffice-kit` | 调整 kit 的转换超时/限制，适配手机 WASM 引擎的慢启动 |
| 17 | `ensureOfficeFonts` | `office-fonts-v1` | `usr/share/fonts/dsh-extra` | 解出 `fonts.dat`：Noto Serif CJK（宋体等效）+ Liberation Serif/Sans/Mono（Times New Roman/Arial/Courier 等效） |
| 18 | `ensureSameWindowLogin` | `same-window-login-v1` | 账号登录页 | 登录在同一个 WebView 内完成，避免弹窗渲染进程被回收时丢会话 |
| 19 | `ensureOfficeEngineTool` | `office-engine-tool-v1` | `usr/lib/dsh-tools/office-engine.mjs` | 把按需安装 LibreOffice WASM 引擎的脚本落到 rootfs |
| 20 | `ensurePnpmAsync` | `pnpm-ready-v1` | `opt/node` | 异步备好 pnpm（插件安装需要），失败只记 `pnpm-bootstrap.log`，不阻塞主服务 |

> 设计原则：**每个补丁只在「Android 明确不支持」的 errno / 平台分支上退化**，其它错误照旧上抛，绝不吞异常；
> 所有补丁都先做「已打过就跳过」的检测，避免二次改写。

---

## 5. 网络与远程访问

```
PC browser  ----HTTP---->  0.0.0.0:3080        (LanBridge: accept, read head)
                               |
                               |  rewrite  Host: 127.0.0.1:<port>
                               |  inject   Cookie: dsh-auth-<hash>=...
                               v
                          127.0.0.1:<port>     (DSH webserver, loopback only)
                               ^
                               |  WebView (same device) loads this directly with CookieManager cookie
                               |
                          phone screen
```

- **DSH 只监听 loopback**：这是为了登录能用（见 §3.3），不是为了「安全起见藏起来」。
- **远程由 `LanBridge` 提供**：监听 `3080..3090`（占用则顺延），把请求转发到 loopback，并把 `Host` 改写成
  loopback authority —— 这样 DSH 的 Host/Origin 校验和 cookie 名（按 authority 哈希）都保持一致。
- 用法：手机与电脑同一 Wi-Fi，电脑打开 `http://<手机IP>:3080/?token=…`（token 见 App 日志或局域网桥日志）。
- 跨公网需要自己加隧道（Tailscale / ZeroTier / frp 等），App 不内置穿透。

---

## 6. 构建

### 6.1 环境

- JDK 21、Android SDK（platform 35 + build-tools 36.0.0）
- Gradle 8.9、AGP 8.7.3、Kotlin 2.0.21
- `targetSdk = 28` 是**刻意**的：Android 10+ 的 W^X 会阻止在应用数据目录执行二进制；`extractNativeLibs=true` 同理

```bash
export ANDROID_HOME=$HOME/Android/Sdk
export GRADLE_USER_HOME=<workspace>/_gradle-home
export JAVA_HOME=<workspace>/_tools/jdk21
<gradle-8.9>/bin/gradle assembleDebug --console=plain
```

### 6.2 重打运行时资产

运行时目录（示例：`_build/bionic`）准备就绪后：

```bash
cd _build/bionic
tar --numeric-owner --owner=0 --group=0 -czf ../../dsh-android/app/src/main/assets/bionic.bin .
```

- **asset 名字不能以 `.tar.gz` 结尾**：AGP 会把它当压缩资源再解一层，APK 会从 143 MB 膨胀到 1.4 GB。
- 改了资产内容要把 `RuntimeManager.ROOTFS_VERSION` 加一档（`…_v2` → `_v3`），否则老安装不会重新解压。
- `REQUIRED_FILES` 会在解压后逐项校验（node / pnpm / pty.node / bash / busybox / cert.pem），缺一个就报错重装。

### 6.3 发布

```bash
bash tools/release.sh                    # version + label come from app/build.gradle.kts
```

脚本会：把 APK 复制到 `releases/v<versionName>/` → 写 `SHA256SUMS` / `meta.txt` → 追加 `releases/SHA256SUMS`
与 `INDEX.md` → `git commit` → `git tag`。**目录已存在时直接 `exit 2`，物理上不可能覆盖历史版本。**

---

## 7. 版本与发布物

- 版本号规则：`31.1.x` 递增，patch 到 9 进位 `31.2.0`；`versionCode` 单调 +1（两者都写在 `app/build.gradle.kts`）。
- 每个版本一个独立目录，**永不覆盖**：

```
releases/                      # 入 git 的只有元数据
  INDEX.md          # versionCode | versionName | branch | size | sha256 | md5 | built_at
  SHA256SUMS        # cumulative checksums for every version
  v31.2.0/
    SHA256SUMS
    meta.txt
_release-assets/dsh-android/   # 仓库外（.gitignore），APK 本体
  v31.2.0/
    dsh-android-v31.2.0-arm64.apk
```

- 校验：`cd releases/v31.2.0 && sha256sum -c SHA256SUMS`（对照 `_release-assets` 里的 APK）
- **APK 不入 git**：一个 143–260 MB，23 个版本曾把 `.git` 撑到 3.8 GB。2026-12-14 用
  `git filter-branch --index-filter 'git rm --cached --ignore-unmatch "*.apk" …'` + `gc` 重写历史，
  `.git` 瘦身到 628 KB（全部 commit 与 tag 保留）。此后 22 MB 的 `fonts.dat` 进了 git，`.git` 现在约 25 MB，
  仍远低于 GitHub 单文件 100 MB 上限。对外发布把 `_release-assets` 里的 APK 传成 GitHub Releases 附件。
- 历史重写后旧的 commit hash 全部变化，**没有 remote 所以无需 force-push**；若之后已推到远端，
  再发布历史需 `git push --force-with-lease --tags`。

### 版本线

| 版本 | 分支 | 关键变化 |
| --- | --- | --- |
| v16 | PRoot + Debian 12 | 首个能跑通 DSH 的版本（441 MB） |
| v17–v18 | bionic / Alpine musl | 去 PRoot 的两条实验路线（Termux bionic / Alpine musl） |
| v19 | Alpine musl + 贴内核 | 补上真 PTY（Zig 交叉编译 `pty.node`）；在 MIUI 被 SIGSYS 杀掉（退出码 159） |
| v20 | bionic | 回归 Android 原生 ABI，NDK 编 `pty.node` |
| v21–v23 | bionic-lite | 裁剪 685→495 MB；修 LAN 地址/`--trusted-host`/一次性 token 误用/JS 返回值二次编码 |
| v24–v28 | bionic | 去掉自动重载、修 OAuth 弹窗、代理方案试错后回滚 |
| v29–v30 | bionic | 修登录：DSH 只绑 loopback；cookie 交换移出主线程 |
| v31 / v31.1.0 | bionic | flock shim、插件安装（pcre2 + `usr/bin/dsh`）、版本号转语义化 |
| v31.1.1–v31.1.3 | bionic | 无 sharp 图片直通、上传传输层兜底与取证日志 |
| v31.1.4 | bionic | 祖先目录 fsync 的 `EACCES`（`/data/user/0` 不可读） |
| v31.1.5 | bionic | 硬链接被拒 → 附件别名发布退化为「校验复制 + rename」 |
| v31.1.6 | bionic | 插件索引：IPv4 优先 + 跟随 302 + 60 s 超时 + jsDelivr 换 gcore 镜像 |
| v31.1.7 | bionic | 登录提速（弹窗 WebView 预热 + 账号服务预连接）；`docx-text` 纯 JS 文档抽取 |
| v31.1.8 | bionic | Office 真预览：LibreOffice WASM 引擎 + 内置 CJK 字体（APK 143 → 224 MB） |
| v31.1.9 | bionic | Office 引擎改按需安装：首启后台拉 48 MB，APK 224 → 176 MB（功能不减） |
| **v31.2.0** | bionic | **修 v31.1.9 回归：登录弹窗渲染进程被回收时接管 `onRenderProcessGone`，不再杀 App；引擎补齐改到后台低内存压力时** |
| v31.2.1 | bionic | 登录改在同一个 WebView 内完成（`same-window-login-v1`） |
| v31.2.2 | bionic | 运行时树换回完整版：插件装不上的真因是缺 `libpcre2-8.so` / `usr/bin/dsh` 入口 |
| v31.2.3 | bionic | `transport failed` 取证：错误文案带 code/cause，并写 `~/.dsh/transport-error.log` |
| v31.2.4 | bionic | 真因：`probeImage` 漏了 sharpless 回退 → 补上，修掉伪装成 `transport failed` 的 sharp 加载错误 |
| **v31.3.0** | bionic | **Office 预览补字体：Noto Serif CJK + Liberation（22.4 MB `fonts.dat`，只加文件、不动既有逻辑）** |

每个版本的根因、验证方法与回滚方式都写在对应的 `README-v<version>.md`。

---

## 8. 已知限制

| 限制 | 说明 / 绕法 |
| --- | --- |
| 体积 | 首装解压约 703 MB + 字体 28 MB；APK 181 MB（Node + 388 包 + 字体包 22.4 MB）；Office 引擎 146 MB 首次启动后台下载 |
| 图片缩放 | 没有 bionic 版 `sharp`：图片原样直通，不重编码、不修 EXIF 方向；超过目标尺寸时服务端会拒绝 |
| Office 引擎按需装 | 首次启动后台拉 48 MB（`~/.dsh/office-engine.log` 有进度）；没下完就点预览会显示「Office 预览不可用」，等一会或重开即可 |
| Office 首次预览慢 | WASM 引擎要编译 128 MB 字节码并装载 23 MB 数据：桌面 x64 冷启 9.3 s / 暖机 5.2 s，手机预计 15–40 s；之后同进程复用 |
| Office 内存 | LibreOffice WASM 实例常驻，峰值约 1 GB 量级；6 GB 机型可能被系统回收，重开 App 即可 |
| Office 缩略图 | `renderImages` 仍依赖 poppler（`pdftoppm`），bionic 没有；侧边栏 PDF 预览走 pdf.js，不受影响 |
| 复制退化开销 | 大附件首次发送多一次同盘拷贝（约 100 MB/s 量级） |
| WebView 控制台日志 | `setWebChromeClient` 在日志装饰器之前接入，`onConsoleMessage` 未串联，客户端错误只能靠服务端日志反推 |
| 沙箱 | 无内核级 Landlock；`landlock-run` 用直通 shim，探测永远成功，等同关闭 |
| targetSdk 28 | 为了能在数据目录执行二进制；应用商店的 targetSdk 门槛会拒绝上架，只能侧载/自建分发 |
| 跨公网远程 | 需自备隧道（Tailscale/ZeroTier/frp），App 不内置 |

---

## 9. 排障

| 现象 | 先看 | 判读 / 处理 |
| --- | --- | --- |
| 卡在「正在解压运行时」 | 存储空间 ≥ 1000 MB？ | 空间不足会在解压阶段失败；失败页有具体条目 |
| 「DSH 服务已退出（退出码 159）」 | 159 = 128+31（SIGSYS） | 说明跑的不是 bionic 分支；换回本分支（v20+） |
| 白屏 / 「界面没有渲染出来」 | 日志里 `n=` `t=` 与 URL | `about:blank` → 弹窗没接住；`401` 文本 → cookie 没换到 |
| 点登录报 `PlatformAuthError("protocol")` | 启动参数里的 `--host` | 必须是 `127.0.0.1`；远程走 LanBridge，不要直绑 LAN IP |
| 发消息报 `flock is not supported on android-arm64` | marker `flock-shim-v1` 是否存在 | 缺补丁；覆盖安装本版即可 |
| 上传失败 | `~/.dsh/upload-debug.log` | `result.error.code`：`ATTACHMENT_WRITE_FAILED` = 链接/权限；`gateway/internal` = 服务端异常 |
| 插件装不上 | `files/logs/pnpm-bootstrap.log` | pnpm 未就绪或 registry 不通（内置 npmmirror 镜像） |
| 终端空白 | `pty.node` 是否存在 | `REQUIRED_FILES` 校验会在启动时报「运行时缺少终端组件」 |

日志位置：`filesDir/logs/dsh.log`（服务端 stdout）、`root/.dsh/upload-debug.log`（上传取证）。
App 失败页提供「复制日志」与「分享日志」。

---

## 10. 许可与致谢

- 本工程是**外壳与运行时装配**，DSH 本体与全部 `@deepseek-ai/*` 包版权归 DeepSeek，按其原始许可使用。
- Node.js 运行时、bash/busybox 等用户态来自 Termux 构建的 bionic 包，遵循各自许可证（Node MIT、busybox GPLv2 等）。
- `dsh-plugin-market` 为第三方插件，遵循其仓库许可。
- 设计上参考了 [dsh-Go](https://github.com/) 的移动端经验（`targetSdk=28` 的必要性、从 stdout 抓 token 入口），
  未拷贝其代码（其许可为 AGPL-3.0）。
- 本仓库自有代码（Kotlin 外壳、启动补丁链、打包/发布脚本）按 MIT 发布。

---

## 附：为什么这么绕（一句话版）

Android 既不让随便执行数据目录里的二进制（W^X），又拒绝硬链接、拒绝 fsync 系统祖先目录、
把 App 关进只有 `--x` 的 `/data/user/0`，还要求所有 native addon 用 bionic ABI 重新编译。
DSH 是按桌面 Linux 写的：它要 link、要 fsync 到 `/`、要 `flock`、要 `sharp`、要一个 loopback origin。
这个 APK 干的事，就是把这五件事一件件在启动时补回来 —— 补丁链的 20 步就是这五件事的清单。
