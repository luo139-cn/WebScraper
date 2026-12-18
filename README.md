# WebScraper 网页抓取

一个轻量的 Android 网页抓取工具：输入网址，自动提取网页标题、正文纯文字和页面链接，支持复制与系统分享。

## 功能

- 输入网址后一键抓取（未填写协议时自动补全 `https://`）
- 自动移除 `script`、`style`、`nav`、`header`、`footer`、`aside`、`iframe`、`form` 等非正文内容
- 展示页面标题、正文文本，以及最多 50 条带绝对地址的链接
- 结果可一键复制到剪贴板，或通过系统分享发送
- 兼容 Android 7.0（minSdk 24）及以上

## 环境要求

- JDK 17（AGP 7.4.2 / Gradle 8.2）
- Android SDK Platform 33、Android SDK Build-Tools
- Android Studio 或命令行构建工具

## 本地构建

```bash
# 克隆后进入项目目录
./gradlew assembleRelease
```

构建产物位于：

```
app/build/outputs/apk/release/app-release.apk
```

> 未配置正式签名时，release 包会使用 debug 签名，仅用于测试，不能用于应用商店上架。

## 正式签名

方式一：在项目根目录创建 `local.properties`（该文件已被 `.gitignore` 忽略）：

```properties
KEYSTORE_FILE=release.keystore
KEYSTORE_PASSWORD=你的密钥库密码
KEY_ALIAS=你的密钥别名
KEY_PASSWORD=你的密钥密码
```

把正式密钥库文件放到 `app/release.keystore`（同样被忽略，不会提交到仓库）。

方式二：通过环境变量传入，适用于 CI：

```bash
export KEYSTORE_FILE=release.keystore
export KEYSTORE_PASSWORD=...
export KEY_ALIAS=...
export KEY_PASSWORD=...
./gradlew assembleRelease
```

### GitHub Actions

在仓库 **Settings → Secrets and variables → Actions** 中配置：

| Secret | 说明 |
| --- | --- |
| `KEYSTORE_BASE64` | 正式 keystore 文件的 Base64 编码（`base64 -w0 release.keystore`） |
| `KEYSTORE_PASSWORD` | 密钥库密码 |
| `KEY_ALIAS` | 密钥别名 |
| `KEY_PASSWORD` | 密钥密码 |

配置 `KEYSTORE_BASE64` 后，CI 会自动解码密钥并签名；未配置时使用 debug 签名出测试包。

## 已知限制

- 依赖静态 HTML 解析，无法执行 JavaScript；动态渲染、需要登录或有验证码的页面可能抓取失败。
- 部分网站有反爬策略，可能返回错误页或要求验证。
- 抓取内容仅供个人学习与合理使用，请遵守目标网站的服务条款和相关法律法规。

## 许可证

当前仓库尚未声明开源许可证。如需开源，请自行添加 `LICENSE` 文件。
