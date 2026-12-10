# Lyne ADAS — 中文版改动说明 / zh-CN localization & fixes

测试版本：`2.4.1-zh`（versionCode 7）。在 Android 14 模拟器（x86_64, 2340×1080 横屏）上构建并实机验证。

## 这份补丁是什么 / What this is

Lyne ADAS 的简体中文分支：界面全量汉化、语音播报改用系统自带 TTS（zh-CN）、并修复了一个崩溃级缺陷——任何触发 `AdasController.restart()` 的设置改动之后，HUD 预览会永久黑屏。

补丁是针对 `main`（2026-12-10）的纯 `git diff`，已切分为 `docs/zh-CN/patches/part-01..part-32`，每片只改一个或几个文件，方便逐条 review。已验证：在 `main` 上按顺序应用后，源码与 2.4.1-zh 构建树一致。

```bash
git clone https://github.com/Sherin-SEF-AI/Lyne-ADAS.git && cd Lyne-ADAS
# 分片补丁的行数头有少量偏移，统一加 --recount 最稳
for f in docs/zh-CN/patches/part-*.patch; do git apply --recount "$f"; done
gradle assembleDebug   # 或 assembleRelease（需自备签名）
```

## 1) 修复：改设置/校准后 HUD 预览永久黑屏

**根因**：`MainActivity.Root` 用 `AnimatedContent` 切页，进入设置或校准页时 `HudScreen`（内含承载 `PreviewView` 的 `AndroidView`）被移出 composition，`SurfaceView` 随之销毁；之后 `AdasController.start()` 重建 Surface 失败。表现为管线仍在跑、Diag 有 4–8fps、`lane=` 正常，但画面全黑。logcat 证据：

```
SurfaceViewImpl: Surface destroyed
DeferrableSurface ... Surface terminated[total_surfaces=0]
```

**修复**（`MainActivity.kt`, `ui/HudScreen.kt`）：

- `HudScreen` 提升为常驻层：外层 `Box` 无条件渲染 HUD，其他页面用 `AnimatedContent` 叠在其上；新增 `interactive` 参数控制点击与底部控制栏是否响应，避免被上层页面误触。
- `maybeStart()` 改为 `previewView.post { controller.start(previewView) }`，等 View 挂载、Surface 就绪后再启管线。

**验证**：模拟器上依次改动灵敏度 / 主题 / 事件录像（都会触发 restart），返回 HUD；修复前必黑，修复后每次恢复出画。

## 2) 语音：改用系统自带中文 TTS

- `VoiceAnnouncer`：明确 `Locale.CHINA`，优先系统 TTS 引擎；初始化失败或语言不可用时有日志与降级路径；播报走 `USAGE_ASSISTANCE_NAVIGATION_GUIDANCE` 通道。
- 新增试听能力：`VoiceAnnouncer.preview()`、`AlertManager.previewVoice()`、`AdasController.previewVoice()`，设置页「试听语音」按钮可直接听到当前音色与音量。
- `SettingsScreen` 语音区显示播报状态（language / engine / result code），便于排查 TTS 问题。
- `AndroidManifest.xml` 增加 `<queries><intent><action android:name="android.intent.action.TTS_SERVICE"/></intent></queries>`（Android 11+ 包可见性要求）。

## 3) 汉化

226 处英文文案改为简体中文，覆盖：HUD 与仪表、首次引导、免责声明、设置页、行程页、片段页、校准页、事件横幅（行人 / 动物 / 车距 / 车道偏离 / 超速）等；`res/values/strings.xml` 同步。

## 4) 版本

`versionCode 7` / `versionName "2.4.1-zh"`（part-20 补丁）。

## 验证情况 / Validation

- `assembleRelease` 通过（R8 + shrinkResources），产物 34,023,632 字节，自签证书可安装运行。
- 模拟器 Android 14：冷启动 + 操作序列内存 115 轮（灵敏度、主题、语音、静音、行程、片段、校准、事件录像、合成演示、切后台、快速连切），0 失败。
- 冷启动平均 8.6s（8.0–9.8s）；启动后 HUD 画面中央区域灰度均值 91.5（判定阈值 >60），最低 91.3；每次操作后复检 115/115 通过；无 FATAL EXCEPTION、无 ANR；PSS 82MB → 72MB。
- 已知限制：本分支把中文直接写在 Compose 里，没有走 `values-zh-rCN` 资源本地化；如果上游希望资源化方案，可以再整理一版。

## 说明 / Note

改动主要在 UI 文案与预览生命周期，不涉及感知、融合、测距与标定算法。是否合并请作者评估；如果需要，我可以按上游最新 `main` 拆成更小的独立 PR（例如只保留 HUD 预览修复这一条）。
