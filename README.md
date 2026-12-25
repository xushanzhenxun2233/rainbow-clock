# 风轮时（FengLunShi）

专为老旧安卓设备（同时兼容现代设备）设计的纯黑桌面 / 床头数字时钟，**零第三方库依赖**，安装包仅约 **145 KB**，原生适配 **Android 4.0（API 14）~ Android 14（API 34）**。

> 本项目仅为个人自用整理，按「现状」提供；针对 Android 4.x 根证书过期做了 HTTPS → HTTP 回退，请在可信网络环境下使用天气功能。

---

## 基本信息

| 项目 | 说明 |
| --- | --- |
| 应用名 | 风轮时（FengLunShi） |
| 包名 | `com.fenglunshi.clock` |
| 最低系统 | Android 4.0（Ice Cream Sandwich，API 14） |
| 目标系统 | Android 14（API 34） |
| 依赖 | 零第三方库，纯原生实现 |
| 安装包 | 约 145 KB，已启用 v1 + v2 签名 |
| 主要权限 | 网络、定位、自启动、前台服务、通知、悬浮窗、忽略电池优化 |

---

## 核心功能与实现边界

### 1. 逐字流光彩虹渐变
- `#000000` 纯黑背景，省电护眼；支持 OLED 防烧屏每分钟微移保护与夜间亮度调节。
- 原生 `LinearGradient` 动态流光渲染，每个数字内部呈现多色渐变；内置 5 套色系（流光彩虹、北极光、日落霓虹、赛博朋克、自定义双色渐变）、24 小时昼夜色温渐变及 RGB 自定义纯色。

### 2. 布局自由自定义
- 对齐方式（居中 / 左 / 右）、时间排列（横向 `HH:mm` / 上下堆叠大字）、字号缩放（60%–135%）、4 种字体风格、日期位置（上 / 下 / 隐藏）、天气位置（主区域 / 四角 / 隐藏）、元素间距。

### 3. 角落日程倒计时
- 可置于屏幕任意角落，自定义标题与目标日期时间（附快捷预设）；大于 1 天显示 `XX天 XX时XX分`，24 小时内精确到秒。

### 4. 当地天气显示
- 自动 IP / 系统定位获取温度、天气、今日温差与湿度，每 30 分钟刷新；支持 16 个常用城市速选与自定义城市搜索。
- 针对老旧 Android 4.x 根证书过期问题内置 **HTTPS → HTTP 自动回退**（`WeatherManager`）。

### 5. 整点语音报时
- 优先调用系统中文 TTS，无 TTS 引擎时自动回退到纯代码 `AudioTrack` 合成的三音阶清脆钟声（100% 离线可用）。
- 支持整点 / 半点报时、夜间免打扰静音时段、后台保活报时与一键试听（`HourlyChimeManager`）。

### 6. 横竖屏与后台保活
- 一键切换横竖屏，支持自动感应 / 锁定横屏 / 竖屏 / 反向横屏。
- 前台常驻服务 + 开机自启动 + 可选充电自动打开时钟；支持可拖动纯黑悬浮迷你时钟与无障碍保活辅助服务（**不读取任何屏幕内容**）。

---

## 目录结构

```text
.
├── build_apk.ps1                 # 一键编译签名（无需下载 Gradle）
├── app/
│   ├── build.gradle / proguard-rules.pro
│   └── src/main/java/com/fenglunshi/clock/
│       ├── MainActivity.java
│       ├── SettingsDialog.java
│       ├── ClockPrefs.java
│       ├── ColorEngine.java          # 流光渐变与色温
│       ├── WeatherManager.java       # 天气与 HTTP 回退
│       ├── HourlyChimeManager.java   # TTS + AudioTrack 报时
│       ├── FloatingClockManager.java # 悬浮迷你时钟
│       ├── PermissionHelper.java
│       └── receiver/                 # 开机自启、充电、报时广播
└── app/src/main/res/
```

---

## 下载安装

前往本仓库右侧 **Releases** 下载已签名的 `风轮时-v1.0.0-api14.apk`（v1 + v2 签名，可直接安装到 Android 4.0 及以上设备）。

## 本地编译构建

### 方式一：一键脚本编译签名（无需下载 Gradle）
```powershell
powershell -ExecutionPolicy Bypass -File .\build_apk.ps1
```
产物：`build_out\风轮时-v1.0.0-api14.apk`。

### 方式二：Android Studio
打开项目目录，Sync 后点击 Build APK。

---

## 安全与隐私说明

- 时钟显示、倒计时、流光渲染与钟声播报均可完全离线运行；仅天气功能需要联网与定位。
- Android 4.x 的 HTTPS → HTTP 回退是为兼容过期根证书，HTTP 明文请求存在被中间人篡改的理论风险，建议仅在可信 Wi-Fi 下使用天气功能或关闭天气显示。
- 无障碍服务仅用于保活辅助，**不读取屏幕内容**；如不需要可在系统设置中关闭（可能影响后台稳定性）。

---

## 常见问题

<details>
<summary><b>Q1：为什么在老旧 Android 4.x 上天气刷不出来？</b></summary>

A：老系统根证书过期会导致 HTTPS 校验失败。`WeatherManager` 已内置 HTTPS → HTTP 自动回退；若仍失败，请检查网络与定位/城市设置，或改用 16 个常用城市速选手动指定。

</details>

<details>
<summary><b>Q2：手机没有 TTS 引擎，整点还会报时吗？</b></summary>

A：会。无系统 TTS 时自动回退到内置 `AudioTrack` 合成的三音阶钟声，100% 离线可用；夜间免打扰时段可在设置中开启静音。

</details>

<details>
<summary><b>Q3：放一段时间后时钟不报时 / 不刷新了？</b></summary>

A：多为厂商省电策略限制后台。建议允许本应用自启动、后台运行并忽略电池优化，同时保持前台常驻服务运行；悬浮窗与无障碍辅助服务可提升保活概率。

</details>

<details>
<summary><b>Q4：无障碍权限会不会读取我屏幕上的内容？</b></summary>

A：不会。无障碍服务仅作为保活辅助，代码中不读取窗口文本或屏幕内容；不需要时可在系统设置中关闭，但可能降低后台存活率。

</details>

<details>
<summary><b>Q5：OLED 烧屏怎么防护？</b></summary>

A：已内置每分钟微移保护与夜间亮度调节，可在设置中开启；纯黑底本身也减少发光像素负担。

</details>

---

## 免责声明

本项目仅供学习交流与个人桌面时钟使用，按「现状」提供，不保证适用于所有机型与系统版本。天气数据来自第三方接口，仅供参考；使用前请自行备份重要数据并了解相关风险。

## 许可证

本仓库暂未附带 `LICENSE` 文件，源码按「现状」提供，仅供学习参考。
