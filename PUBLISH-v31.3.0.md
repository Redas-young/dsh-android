# v31.3.0 发布到 GitHub 的完整流程

> 适用仓库：`/home/jiangyan/Documents/dsh工作区2/dsh-android`（git 仓库，当前分支 `main`，无 remote）
> APK 本体不入 git，归档在仓库外 `_release-assets/dsh-android/v31.3.0/`。
> 下文 `<USER>` 换成你的 GitHub 用户名，`<REPO>` 换成仓库名（建议 `dsh-android`）。

---

## 0. 发布前检查（本机，1 分钟）

```bash
cd /home/jiangyan/Documents/dsh工作区2/dsh-android

# 1) 版本号与 tag 对得上
grep -n "versionCode\|versionName" app/build.gradle.kts | head -3   # 47 / 31.3.0
git log --oneline -3
git tag | grep v31.3.0

# 2) APK 校验与 releases 里记录一致
sha256sum ../_release-assets/dsh-android/v31.3.0/dsh-android-v31.3.0-arm64.apk
# 1930b44b2e87bc3a8d0ed838145d5418454910f1838a87f85bc202e30cbc8aea
cat releases/v31.3.0/SHA256SUMS
cat releases/v31.3.0/meta.txt

# 3) 工作区没有未提交的改动（README / RELEASE_NOTES / 本文件若刚改过）
git status --short
```

若第 3 步有改动，先提交（本文件、`README.md`、`releases/v31.3.0/RELEASE_NOTES.md`）：

```bash
git add README.md docs/PUBLISH-v31.3.0.md releases/v31.3.0/RELEASE_NOTES.md
git commit -m "docs: v31.3.0 GitHub 发布说明与 README 更新"
```

> 体积提醒：`app/src/main/assets/fonts.dat`（22 MB）会被 git 跟着走，`.git` 约 25 MB，低于 GitHub 100 MB/文件上限，
> 可以直接 push。若想瘦身：把 `app/src/main/assets/fonts.dat` 加进 `.gitignore`（它可由 `_build/fonts` 重打），再
> `git rm --cached app/src/main/assets/fonts.dat` 提交一次即可；**不要**提交 `bionic.bin`、`*.apk`（已在 `.gitignore`）。

---

## 1. 在 GitHub 建空仓库

网页路径：<https://github.com/new>

| 字段 | 填 |
| --- | --- |
| Repository name | `<REPO>`（如 `dsh-android`） |
| Description | `DeepSeek Harness 0.3.0-alpha.1 for Android — 无 PRoot/无 root 的原生 APK（bionic 运行时）` |
| Visibility | 自选（公开 / 私有） |
| Initialize | **全部不勾**（不要 README / .gitignore / license，避免首推冲突） |

建完得到地址：`https://github.com/<USER>/<REPO>.git`

---

## 2. 关联远程并推送代码 + 标签

```bash
cd /home/jiangyan/Documents/dsh工作区2/dsh-android

# SSH（推荐，已配密钥）
git remote add origin git@github.com:<USER>/<REPO>.git
# 或 HTTPS（推送时会要 PAT）
# git remote add origin https://github.com/<USER>/<REPO>.git

# 先推主分支，再推标签（本仓库有 40+ 个历史 tag）
git push -u origin main
git push origin --tags
```

只想推这一个标签也可以：`git push origin v31.3.0`。
本机没有 git-lfs、没有 `gh`，所以发布物用网页上传（见第 3 步）。

> ⚠️ **签名密钥**：仓库里 `keystore/debug.keystore` 与 `app/build.gradle.kts` 里的口令（`android`）是公开的 debug 签名。
> 对「侧载个人分发」够用；若想让 APK 可被校验来源，日后换独立 keystore 并**不要**把它提交进公开仓库。
> 另外，仓库目前没有 `LICENSE` 文件（README 声明 MIT），公开前建议补一份 `LICENSE`（MIT 全文）。

---

## 3. 创建 GitHub Release 并上传 APK

### 方式 A：网页（推荐，181 MB 直接拖）

1. 打开 `https://github.com/<USER>/<REPO>/releases/new`
2. **Choose a tag** → 选 `v31.3.0`（已由第 2 步推送；选不到说明 tag 没推上去）。
3. **Release title**：`v31.3.0 — Office 预览补全字体（宋体 / 黑体 / Times New Roman 等效）`
4. **Describe this release**：粘贴 `dsh-android/releases/v31.3.0/RELEASE_NOTES.md` 的全文。
5. **Attach binaries**：拖入
   `_release-assets/dsh-android/v31.3.0/dsh-android-v31.3.0-arm64.apk`
   （单文件上限 2 GB，181 MB 没问题）。
6. 勾选 **Set as the latest release** → **Publish release**。
7. （可选，建议）同一个 Release 再拖一个附件 `bionic.bin`（`app/src/main/assets/bionic.bin`，151 MB，sha256 `1b9db8a35cdcd0d5bbe2606d3da11a33ca8c4150822c7eeec43fa2d89c09881f`）：
   它被 `.gitignore` 排除在 git 之外（GitHub 单文件 100 MB 上限），但缺了它别人克隆仓库后只能得到壳子、拼不出 APK。

### 方式 B：`gh` CLI（装了 gh 并 `gh auth login` 之后）

```bash
cd /home/jiangyan/Documents/dsh工作区2/dsh-android
gh release create v31.3.0 \
  ../_release-assets/dsh-android/v31.3.0/dsh-android-v31.3.0-arm64.apk \
  --title "v31.3.0 — Office 预览补全字体（宋体 / 黑体 / Times New Roman 等效）" \
  --notes-file releases/v31.3.0/RELEASE_NOTES.md \
  --latest
```

### 方式 C：curl（没有 gh 但要用命令行）

```bash
export GH_TOKEN=<你的 Personal Access Token，勾 repo 权限>
cd /home/jiangyan/Documents/dsh工作区2/dsh-android
curl -sL -X POST \
  -H "Authorization: Bearer $GH_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  "https://api.github.com/repos/<USER>/<REPO>/releases" \
  -d "$(python3 -c '
import json,sys
print(json.dumps({
  "tag_name": "v31.3.0",
  "name": "v31.3.0 — Office 预览补全字体（宋体 / 黑体 / Times New Roman 等效）",
  "body": open("releases/v31.3.0/RELEASE_NOTES.md").read(),
  "draft": False, "prerelease": False, "make_latest": "true"
}))')"

# 上传附件（--upload-file，上传源文件路径）
curl -sL -X POST \
  -H "Authorization: Bearer $GH_TOKEN" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @../_release-assets/dsh-android/v31.3.0/dsh-android-v31.3.0-arm64.apk \
  "https://uploads.github.com/repos/<USER>/<REPO>/releases/<RELEASE_ID>/assets?name=dsh-android-v31.3.0-arm64.apk"
```

---

## 4. 发布后自检

```bash
# 1) 下载回来核对（GitHub 会重定向到 objects.githubusercontent.com）
curl -L -o /tmp/v31.3.0.apk \
  https://github.com/<USER>/<REPO>/releases/download/v31.3.0/dsh-android-v31.3.0-arm64.apk
sha256sum /tmp/v31.3.0.apk   # 应等于 1930b44b2e87bc3a8d0ed838145d5418454910f1838a87f85bc202e30cbc8aea

# 2) 网页上确认
#    - README 首屏版本表显示 v31.3.0 / 181,180,790 B / 该 sha256
#    - Releases 页有 v31.3.0 且带附件 + 说明
#    - 标签列表有 v31 系列
```

清单：

- [ ] `git push -u origin main` 成功，仓库首页有 README
- [ ] 所有 tag 在远端：`git ls-remote --tags origin | wc -l`
- [ ] Release 附件是 181,180,790 B 的 APK，sha256 一致
- [ ] Release notes 显示正常（中文、表格）
- [ ] 顺手把仓库 About 栏的 Description 填上，加 `android` `deepseek-harness` 等 topics

---

## 5. 发出去的简介（可直接粘贴）

**一句话版（Repo Description / 推文）**

> DeepSeek Harness 0.3.0-alpha.1 on Android — 原生 APK，无 PRoot、无 Debian、无 Termux、无 root。bionic 运行时 + Node 26 + 388 个官方包，完整 Web UI / 真 PTY 终端 / 插件市场 / 文件上传 / Office 文档预览，全部在手机本地跑。

**短介绍版（Release 顶部或 README 开头）**

> 把官方 DeepSeek Harness 原样装进 Android App：APK 内置 bionic Node.js 26 运行时、一套精简 Linux 用户态（bash/busybox/coreutils）和 388 个 `@deepseek-ai/*` 包，WebView 外壳完整呈现桌面端界面。
> v31.3.0 补齐 Office 预览字体：宋体 → Noto Serif CJK、黑体 → Noto Sans CJK、Times New Roman → Liberation Serif（OFL 授权，只加文件不改既有逻辑，覆盖安装不丢数据）。

---

## 6. 之后每一次发版（固定套路）

```bash
cd /home/jiangyan/Documents/dsh工作区2/dsh-android
# 1. 改 app/build.gradle.kts 的 versionCode(+1)/versionName，构建
# 2. bash tools/release.sh app/build/outputs/apk/release/app-release.apk bionic vX.Y.Z
#    → 写 releases/vX.Y.Z/、commit、tag，APK 落 ../_release-assets/dsh-android/vX.Y.Z/
# 3. 写 README-vX.Y.Z.md 与 releases/vX.Y.Z/RELEASE_NOTES.md，提交
# 4. git push origin main && git push origin --tags
# 5. gh release create vX.Y.Z <apk> --notes-file releases/vX.Y.Z/RELEASE_NOTES.md --latest
#    （或网页 Releases → New release，拖 APK）
```
