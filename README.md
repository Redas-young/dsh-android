# releases —— 版本化发布物（永不覆盖）

## 铁律

1. 每个版本一个目录：`releases/v<label>/`（label 默认取 `versionName`，如 `v31.1.9`）。
2. 目录一旦存在，**不再写入**：`tools/release.sh` 检测到同名目录会直接 `exit 2`。
3. 要改这一版就 **bump `versionCode`**（`app/build.gradle.kts`），重新发一版。
4. 每次发布同时留：`SHA256SUMS`、`meta.txt`（版本/大小/哈希/构建时间）、顶层 `releases/SHA256SUMS` 汇总行、`releases/INDEX.md` 表格行；**APK 本体不入 git**。
5. APK 归档到仓库外：`../_release-assets/dsh-android/<label>/dsh-android-<label>-arm64.apk`（`RELEASE_ROOT` 可覆盖）。
6. 发布脚本最后自动 `git add` + `commit` + `tag v<label>`，元数据可随时 `git checkout v31.1.9 -- releases/` 取回。

> **为什么 APK 不入库（2026-12-14 起）**：一个 APK 143–260 MB，23 版累积把 `.git` 撑到 **3.8 GB**，
> 既推不上 GitHub（单文件 100 MB 限制），也没法 clone。历史已用 `git filter-branch` 重写并 `gc`，
> `.git` 从 3.8 GB 压到 **628 KB**；同时 `.gitignore` 加 `releases/**/*.apk`。
> 要对外发版：把 `_release-assets/` 里的 APK 上传成 **GitHub Releases 附件**（或 `git lfs track`），
> 仓库内保留 `SHA256SUMS`/`meta.txt` 供校验。

## 用法

```bash
cd dsh-android
export ANDROID_HOME=/home/jiangyan/Android/Sdk \
       GRADLE_USER_HOME=/home/jiangyan/Documents/dsh工作区2/_gradle-home \
       JAVA_HOME=/home/jiangyan/Documents/dsh工作区2/_tools/jdk21
/home/jiangyan/.gradle/wrapper/dists/gradle-8.9-bin/90cnw93cvbtalezasaz0blq0a/gradle-8.9/bin/gradle assembleDebug --console=plain

# 版本号取自 app/build.gradle.kts 的 versionCode
tools/release.sh                              # 默认取 app/build/outputs/apk/debug/app-debug.apk，分支标签 alpine
NO_COMMIT=1 tools/release.sh path/to.apk       # 只落盘不提交
tools/release.sh path/to.apk bionic           # 指定分支标识
```

## 校验

```bash
cd releases/v19 && sha256sum -c SHA256SUMS
git tag -l            # 看所有已发布版本
git show v19 --stat   # 看这一版都动了什么
```

## 体积说明

单版 APK 143–260 MB（bionic 分支 176 MB，内置运行时的老版本 440 MB）。仓库里只放元数据：

| 内容 | 位置 | 是否入 git |
| --- | --- | --- |
| APK | `../_release-assets/dsh-android/<label>/` | 否（`.gitignore`） |
| `SHA256SUMS` / `meta.txt` | `releases/<label>/` | 是 |
| 汇总 `SHA256SUMS` / `INDEX.md` | `releases/` | 是 |

对外发布走 GitHub Releases 附件；要纳入 git 就上 `git lfs`。

## 历史

| 版本 | 状态 | 说明 |
|---|---|---|
| v16 | 已丢失 | PRoot + Debian 12，实际发布过但 APK 被 v17 覆盖，未纳入 git（只有 `dist/v16-assets/rootfs.bin` 运行时镜像可恢复） |
| v17 | 已丢失 | bionic 原生 node（无终端） |
| v18 | 已丢失 | Alpine musl 首版（无终端），260,291,278 B |
| v19 | 已入库 | Alpine musl + Zig 编 musl `pty.node` + landlock 直通 shim，276,433,566 B |
