<p align="center">
  <img src="https://aka.doubaocdn.com/s/4xYIehB2yv" width="150" alt="ENVX-102 定位环境模拟 App 图标">
</p>

<h1 align="center">ENVX-102 定位环境模拟</h1>

<p align="center">
  <b>Android 虚拟定位 · GPS 定位模拟 · WiFi 扫描模拟 · 基站/运营商模拟 · 蓝牙环境模拟</b>
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Android%2010%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Framework" src="https://img.shields.io/badge/Root-LSPosed%20API%20102-5B5BF5">
  <img alt="Language" src="https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&logoColor=white">
  <img alt="Version" src="https://img.shields.io/badge/Version-1.1.0-1F6FEB">
  <img alt="UI Languages" src="https://img.shields.io/badge/UI-6%20Languages-8B5CF6">
</p>

<p align="center">
  <a href="README_EN.md">English</a> | <b>简体中文</b>
</p>

<p align="center">
  <a href="https://api.envx.top/download/envx102-v1.1.0.apk"><b>⬇️ 下载 ENVX-102 v1.1.0 APK（约 3.5 MB，直接下载 .apk）</b></a>
</p>

> **下载说明**：点击上方按钮可直接下载 **.apk 安装包**（不是压缩包）；如果 GitHub 内打开无法下载，请在新浏览器标签中打开该链接。当前仓库用于软件介绍与安装包下载，源码暂未公开。
>
> **语言说明**：App 内置多语言界面，默认跟随系统语言，也可在「系统 → 语言」中手动切换 **简体中文 / English / 日本語 / 한국어 / Español / Русский**；系统语言不在列表内时回退简体中文。本 README 提供英文介绍页。

---

## 界面预览

<table>
  <tr>
    <td align="center"><img src="https://aka.doubaocdn.com/s/owHHmADGy7" width="220" alt="地图选点"><br><b>地图选点</b></td>
    <td align="center"><img src="https://aka.doubaocdn.com/s/XgOHjC9vUv" width="220" alt="功能页"><br><b>功能入口</b></td>
    <td align="center"><img src="https://aka.doubaocdn.com/s/hkjOoMrECp" width="220" alt="环境库"><br><b>环境库 / 位置库</b></td>
    <td align="center"><img src="https://aka.doubaocdn.com/s/CX4LCgV2Bq" width="220" alt="多语言设置"><br><b>多语言设置</b></td>
  </tr>
</table>

---

## 为什么选择 ENVX-102

- **双模式**：免 Root 基础模式开箱可用；Root + LSPosed 完整模式覆盖系统级定位、WiFi、基站与蓝牙环境
- **全链路环境模拟**：GPS / Fused Location、WiFi 扫描、基站与运营商、蓝牙名称/配对设备、路线轨迹联动切换
- **测试友好**：分应用伪造/放行、基站直通、隐藏 Mock 痕迹、环境 JSON 导入导出、位置历史回滚、系统服务一键自检
- **现代兼容**：支持 Android 10–16，适配 libxposed API 102，内置 6 种界面语言
- **安全加固**：APK 签名完整性校验、AndroidKeyStore AES-256-GCM 令牌加密、R8 混淆与 APK v3 签名

---

## 项目简介

**ENVX-102 定位环境模拟** 是一款面向 Android 的定位环境模拟与联调工具，用于在自有设备、自有 App 的测试、回归、演示和开发联调场景中，快速切换并模拟完整的位置环境，包括经纬度、精度、海拔、速度、GPS 卫星状态、WiFi 扫描列表、基站与运营商信息、蓝牙名称与已配对设备等。

应用采用 **Root + LSPosed（libxposed API 102）** 的系统级注入方式，同时提供 **免 Root 基础模式**。通过环境库、地图选点、路线模拟、分应用策略、位置历史快照等能力，可以高效复现不同城市、不同网络环境与不同移动轨迹下的 App 行为。

> 本项目仅用于合法的软件测试、开发联调、教学演示与自有设备环境模拟。请勿用于冒充他人、规避平台规则、欺诈或其他违法用途。

---

## 核心功能

### 1. Android 虚拟定位 / GPS 定位模拟
- 同时覆盖 **GPS、Network、Fused Location** 定位结果
- 支持修改 **经纬度、定位精度、海拔、速度、航向/轴承**
- 支持模拟 GNSS 卫星状态与 NMEA 数据
- 支持隐藏 Mock Location 痕迹，降低目标 App 的模拟定位检测概率
- 支持系统级 `system_server` 注入与 App 进程内 Hook 双链路

### 2. 位置库、地图选点与环境历史
- **位置库**：统一管理已保存位置与预置城市，点击即可切换当前环境
- **地图选点**：在地图上点选或拖动图钉选点，自动解析地名并生成对应 WiFi / 基站环境数据
- 支持 **高德 / Mapbox / OSM** 地图源与地名检索源切换
- **环境导入导出**：将位置环境导出为 JSON 文件，或从文件批量导入
- **位置历史**：保存每次成功发布的位置快照，支持一键回滚到历史位置
- 环境配置修改后实时下发，无需重复手动应用

### 3. WiFi、基站与运营商环境模拟
- **WiFi 扫描与连接模拟**：按当前位置生成确定性的 WiFi 列表（SSID / BSSID / 信号强度等），可替换目标 App 扫描结果与连接信息
- **基站与运营商模拟**：生成对应城市的 GSM / LTE / 5G 小区信息，支持修改 MCC / MNC / LAC / CID
- **SIM / 运营商切换**：支持移动、联通、电信、广电等运营商环境切换
- 支持按位置重新生成 WiFi / 小区数据
- 支持自建基站库自动补充与查询，提高离线与弱网环境下的模拟精度

### 4. 蓝牙环境模拟
- 按当前位置生成蓝牙本机名称与已配对设备列表
- 与定位、WiFi、基站环境联动切换
- 打开蓝牙模拟后，可为目标 App 提供一致的位置环境特征

### 5. 路线模拟
- 支持新建多点轨迹路线，设置移动速度与是否循环
- 启用路线后，模拟坐标按设定速度沿轨迹移动
- 适合跑步、通勤、配送、导航等与轨迹相关的测试场景
- 关闭路线后自动回到固定位置点

### 6. 分应用策略（Per-App）
- 按 App 单独设置「伪造 / 放行」
- 支持 **基站直通**：将 WiFi / 基站信息交给第三方定位服务端计算坐标
- 支持 **隐藏 Mock 痕迹** 开关
- 修改策略后立即下发，目标 App 强停并重新打开即可生效

### 7. 虚拟媒体与 EXIF 修改
- 批量选择最近照片
- 支持改写照片拍摄时间
- 支持按当前激活环境坐标写入照片 EXIF 的 GPS 位置
- Android 11+ 通过系统媒体修改确认框完成写入

### 8. 授权、设备绑定与安全加固
- 账号登录 / 卡密授权 / 到期提醒 / 单设备绑定
- 单点登录与旧会话踢下线保护
- APK 签名完整性校验，拒绝非官方签名安装包
- 本地授权令牌使用 AndroidKeyStore AES-256-GCM 加密存储
- 发布版本启用 R8 代码混淆、资源裁剪与 APK v3 签名
- 仅允许必要域名明文流量限制与最小化网络安全配置

### 9. App 内多语言界面
- 默认 **跟随系统语言**，无需手动配置即可匹配系统语言
- 支持热门语言手动切换：**简体中文、English、日本語、한국어、Español、Русский**
- 切换后立即生效，不退出登录、不丢失已保存位置、授权状态与模拟配置
- 系统语言不在支持列表时自动回退简体中文，缺少译文时使用英文兜底
- 入口：**系统 → 语言**

---

## 适用场景

- 自有 App 在不同城市、不同基站、不同 WiFi 环境下的功能测试与回归测试
- LBS、地图、打卡、导航、天气、本地生活类应用的开发联调
- 外勤、配送、跑步、通勤等路线类业务的模拟轨迹验证
- 需要验证 App 在弱网、异地、无真实基站环境下的兼容性
- 教学演示、Android 定位机制学习与自有设备环境模拟

---

## 环境要求

| 项目 | 要求 |
| --- | --- |
| 系统版本 | Android 10 及以上（API 29+） |
| 基础模式 | 免 Root，使用系统模拟位置能力，适合单点定位类测试 |
| 完整模式 | Root + LSPosed，支持 libxposed API 102 的 LSPosed 版本 |
| 作用域 | 需在 LSPosed 中勾选 `android`、`system` 及目标 App |
| 权限 | 定位、电话状态、蓝牙、媒体读取等按功能按需授权 |
| 网络 | 地图选点、地名解析、基站库更新需要网络连接 |

> 免 Root 基础模式无法模拟 WiFi 扫描、基站/运营商、蓝牙等系统级环境；部分 App 可能会提示「模拟位置」或检测到 Mock。

---

## 快速开始

1. **安装并登录**：安装 ENVX-102，登录账号并确认授权状态。
2. **选择语言**：默认跟随系统语言；如需修改，在「系统 → 语言」中选择并立即生效。
3. **选择位置**：在「地图选点」选择位置，或在「位置库」直接选择已保存位置 / 预置城市。
4. **确认模拟项**：回到主页，按需打开「定位（GPS / Fused）」「WiFi 扫描与连接」「基站 / 运营商」「蓝牙」。
5. **开始模拟**：点击「开始模拟」，确认顶部状态胶囊变为「模拟中」。
6. **重新打开目标 App**：第一次切换环境或修改分应用策略后，请先将目标 App 从后台划掉再重新打开。
7. **路线 / 分应用策略**：在「路线管理」创建多点轨迹；在「应用」中为目标 App 设置独立伪造策略。

---

## 常见问题 FAQ

### ENVX-102 必须 Root 吗？
不是。免 Root 基础模式可通过系统模拟位置修改本机定位；但要使用 WiFi 扫描、基站/运营商、蓝牙名称与已配对设备、深度环境模拟等完整能力，需要 Root + LSPosed。

### 支持哪些 Android 版本？
支持 Android 10 及以上（API 29+），完整功能需要 Root 与兼容 libxposed API 102 的 LSPosed 环境。

### 支持哪些语言？如何切换？
App 默认跟随系统语言，也支持在「系统 → 语言」手动切换简体中文、English、日本語、한국어、Español、Русский；切换不影响登录、授权、位置数据与模拟配置。

### 为什么切换环境后目标 App 没有变化？
请确认：LSPosed 作用域已勾选目标 App；目标 App 已在 ENVX-102 中设置为「伪造」；修改后已将目标 App 强停并重新打开；目标 App 未缓存旧位置。部分 App 还需打开「基站直通」或检查隐藏 Mock 痕迹设置。

### 地图选点空白或地名解析失败怎么办？
请检查网络连接，在「系统 → 数据源」中切换地图底图或地名检索源（高德 / Mapbox / OSM），稍后重试；使用商业底图或检索服务时请填写自己的 Key。

### 定位模拟会被目标 App 检测到吗？
定位模拟效果受手机系统、ROM、目标 App 检测策略影响，无法保证在所有 App 上生效，也无法保证不被识别。请仅在合法合规的自有测试场景中使用。

### 为什么需要电话状态和蓝牙权限？
完整模式需要读取与模拟基站、运营商和蓝牙环境；相关权限仅用于对应模拟功能，可按需授权或随时在系统设置中撤销。

---

## 关键词 / Keywords

**中文关键词**：ENVX-102、ENVX、安卓虚拟定位、Android 定位模拟、GPS 定位模拟、位置伪装、虚拟位置、模拟位置、Mock Location、LSPosed 定位模块、Xposed 定位模块、Root 虚拟定位、免 Root 模拟定位、WiFi 扫描模拟、WiFi 伪装、基站模拟、运营商模拟、SIM 运营商切换、蓝牙环境模拟、蓝牙名称修改、地图选点、位置库、环境库、路线模拟、轨迹模拟、分应用策略、隐藏 Mock 痕迹、照片 EXIF 修改、Android 16 定位模块、多语言界面、跟随系统语言、App 多语言、中文 英文 日文 韩文 西班牙文 俄文

**English Keywords**：ENVX-102, Android location simulator, Android mock location, fake GPS, GPS spoofer, location spoofer, LSPosed module, Xposed module, libxposed API 102, rooted Android location spoofing, WiFi scan simulator, WiFi spoofer, cell tower simulator, telephony operator simulator, Bluetooth environment simulator, route simulation, per-app location mock, mock location hider, location history, environment library, Android LBS testing tool, multilingual app, follow system language, multi-language UI, Chinese English Japanese Korean Spanish Russian

---

## 版本信息

- 当前版本：`v1.1.0`（Android 构建号 `408`）
- 直链下载：`https://api.envx.top/download/envx102-v1.1.0.apk`
- APK SHA-256：`9A933F439F85F4F1847E49023A68D1DABBB1F9E1AF6A438B0DDFEB46C38BCE7B`
- 包名：`com.vmock.envx102`
- 模块框架：libxposed API 102（LSPosed）
- 2026-12-21：ENVX-102 v1.1.0 发布，新增 App 内多语言界面（默认跟随系统，支持简体中文、English、日本語、한국어、Español、Русский 手动切换），新增语言设置页，保持原有登录、授权、位置数据与模拟配置
- 2026-12-21：ENVX-102 v1.0.0 首次发布，包含全新应用图标、免 Root 基础模式、完整 Root + LSPosed 环境模拟、地图选点、位置库、路线模拟、分应用策略、虚拟媒体 EXIF 与安全加固

---

## 合规声明

- 本项目仅用于合法的软件测试、开发联调、教学演示与自有设备环境模拟。
- 请勿将本工具用于冒充他人、规避平台规则、欺诈、侵犯他人隐私或其他违法违规场景。
- 模拟效果受系统版本、ROM、目标 App 检测策略等因素影响，不保证在所有设备或 App 上生效，也不保证不被识别；因使用本工具产生的任何后果由使用者自行承担。
- Android、LSPosed、Xposed、高德、Mapbox、OpenStreetMap 等名称归其各自权利人所有。

---

## 反馈

欢迎通过本仓库的 **Issues** 反馈问题或提出功能建议。提交问题时建议附上：手机型号、Android 版本、LSPosed 版本、目标 App 版本、复现步骤与系统服务状态诊断结果。