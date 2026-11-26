# ios-build — 共用的 iOS 云打包配置

这个仓库不放任何 App 代码，只放一份共用的打包配置。各条 App 线（VoiceBrain、番茄钟等）打包时都调用它，配方只写一份，改一处就全线生效。

## 各 App 怎么用

在 App 自己的仓库里加一个小文件 `.github/workflows/ios.yml`：

```yaml
name: iOS build
on:
  workflow_dispatch:   # 手动点一下就打包；也可以改成 push 到 main 就自动打
jobs:
  build:
    uses: lynliu1982-oss/ios-build/.github/workflows/build-ios.yml@main
    with:
      bundle-id: com.lennywang1331.voicebrain
      team-id: XXXXXXXXXX
      provisioning-profile-name: 'VoiceBrain Distribution'
    secrets: inherit
```

要填的三个参数：`bundle-id`（App 的包名）、`team-id`（苹果开发者 Team ID，10 位字符，在 App Store Connect 的 Membership 页能看到）、`provisioning-profile-name`（分发描述文件的名字）。

## 每个 App 仓库要配的 6 个 Secrets

在 App 仓库 → Settings → Secrets and variables → Actions → New repository secret：

| Secret | 内容 | 哪里来 |
|---|---|---|
| `ASC_KEY_ID` | App Store Connect API Key ID | 2026-11-23 建的 VoiceBrain Upload 密钥：`6YQ7HM3SAK` |
| `ASC_ISSUER_ID` | Issuer ID | 同上：`a9eaef22-8b75-4b24-a7f2-e3b2fdf90372` |
| `ASC_PRIVATE_KEY` | `.p8` 文件的全部内容 | 同上那把密钥的 `AuthKey_6YQ7HM3SAK.p8` 文件全文 |
| `SIGNING_CERT_P12` | 分发证书 .p12 的 base64 | 从 Mac 的钥匙串导出一次（见下） |
| `SIGNING_CERT_PASSWORD` | 导出 .p12 时设的密码 | 导出时自己设 |
| `PROVISIONING_PROFILE` | 分发描述文件 .mobileprovision 的 base64 | 从 Mac 的 Xcode / App Store Connect 下载 |

base64 转换（Mac 终端）：`base64 -i 文件名 | pbcopy`，粘贴进 Secret 即可。

## 证书和描述文件从 Mac 导出一次（只做一次）

1. Mac 上打开“钥匙串访问”，找到 Apple Distribution 证书，右键 → 导出，存为 .p12，设一个密码。
2. 到 App Store Connect → Certificates, Identifiers & Profiles → Profiles，下载对应 App 的 App Store 分发描述文件（.mobileprovision）。
3. 按上表把两个文件转 base64，放进各 App 仓库的 Secrets。

## 打包后怎么装到手机上

跑完自动传到 App Store Connect → TestFlight。手机装 TestFlight 应用，登录后就能看到新版本点安装，不用插线、不用同一个 Wi-Fi。

## 计费

GitHub Actions 的云 Mac 只在跑的时候计费，跑完就关，闲着不花钱。免费账号每月 2000 分钟，macOS 按 10 倍算，等于 200 分钟 macOS 时间；一次打包一般十几分钟。公开仓库不限时，私有仓库才扣额度。
