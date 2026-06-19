# 完整文件差异清单（修订版）：elish vs yudi vs port

> 基于 miui_ELISH_V14.0.5.0（小米平板5 PRO）与 miui_YUDI_V14.0.6.0（小米平板6 MAX）的移植对比  
> port 为移植后的产出物  
> 所有MD5均为APK/JAR文件的校验和（部分小文件使用完整内容MD5）

---

## 总览

| 分区 | elish文件数 | yudi文件数 | port文件数 | port来源 |
|------|-----------|-----------|-----------|---------|
| mi_ext | 4 | 11 | 11 | yudi（build.prop改mod_device） |
| odm | 18 | 49 | 18 | elish（build.prop有差异） |
| product/app | 67 | 67 | 64 | 混合（详见下文） |
| product/data-app | 23 | 31 | 23 | yudi（删除8个app） |
| product/etc | 61 | 81 | 84 | 混合 |
| product/overlay | 70 | 81 | 81 | 混合（5个elish + 余下yudi） |
| product/media | ~1264 | ~1264 | ~1267 | yudi（含主题修改） |
| product/priv-app | 28 | 22 | 22 | 混合（MiuiCamera=elish，余下yudi） |
| product/framework | 56 | 56 | 56 | yudi |
| system | 3118 | 3120 | 3120 | yudi（build.prop改mod_device） |
| system_ext | ~500 | ~530 | ~530 | yudi（build.prop有差异） |
| vendor | 2979 | 4329 | 2979 | elish（fstab去AVB） |
| config | 19 | 19 | 19 | 基于elish（有调整） |

---

## 一、mi_ext 分区（共11个唯一文件）

### 文件清单与MD5对比

| 文件 | elish | yudi | port | 状态 |
|------|-------|------|------|------|
| `etc/build.prop` | MD5:`c613ba64` 52B | MD5:`eb6346a5` 96B | MD5:`fd7bda8e` 97B | **三者不同** |
| `etc/init/init.miui.mi_ext.rc` | MD5:`2eab4850` 230B | MD5:`2eab4850` 230B | MD5:`2eab4850` 230B | 三者相同 |
| `etc/NOTICE.xml.gz` | — | MD5:`335f71c5` 4186B | MD5:`335f71c5` 4186B | yudi=port |
| `product/etc/permissions/platform-miui-uninstall.xml` | — | MD5:`63283033` 174B | MD5:`63283033` 174B | yudi=port |
| `product/etc/permissions/privapp-permissions-product-miext.xml` | MD5:`96c69345` 68B | MD5:`96c69345` 68B | MD5:`96c69345` 68B | 三者相同 |
| `product/framework/miui-uninstall-empty.jar` | — | MD5:`bd12e2c3` 1199B | MD5:`bd12e2c3` 1199B | yudi=port |
| `product/overlay/signed_PLATFORM_...overlay-release-unsigned.apk` | — | MD5:`1bf75654` 8645B | MD5:`1bf75654` 8645B | yudi=port |
| `root/bin/remount` | — | MD5:`76074e7c` 167400B | MD5:`76074e7c` 167400B | yudi=port |
| `root/userdebug_plat_sepolicy.cil` | — | MD5:`99d16820` 2099734B | MD5:`99d16820` 2099734B | yudi=port |
| `root/xbin/su` | — | MD5:`9f8958df` 41424B | MD5:`9f8958df` 41424B | yudi=port |
| `system/etc/permissions/privapp-permissions-system-miext.xml` | MD5:`96c69345` 68B | MD5:`96c69345` 68B | MD5:`96c69345` 68B | 三者相同 |

### build.prop 完整内容

**elish** (2行):
```
ro.product.mod_device=elish
ro.miui.build.region=cn
```

**yudi** (3行):
```
ro.miui.support.system.app.uninstall.v2=true
ro.product.mod_device=yudi
ro.miui.build.region=cn
```

**port** (3行):
```
ro.miui.support.system.app.uninstall.v2=true
ro.product.mod_device=elish
ro.miui.build.region=cn
```

port是yudi的build.prop + 将mod_device改为elish。

### 分类统计

- **三者相同**: 3个文件（init.miui.mi_ext.rc, privapp-permissions-product-miext.xml, privapp-permissions-system-miext.xml）
- **yudi=port, elish不同**: 1个文件（etc/build.prop — elish缺少uninstall.v2属性）
- **yudi+port独有**: 7个文件（NOTICE.xml.gz, platform-miui-uninstall.xml, miui-uninstall-empty.jar, overlay APK, remount, sepolicy.cil, su）
- **elish独有**: 无

---

## 二、odm 分区（共55个唯一文件）

### 三者共有的14个文件

| 文件 | elish MD5 | yudi MD5 | port MD5 | 状态 |
|------|-----------|----------|----------|------|
| `etc/audio_policy_engine_configuration_mi.xml` | `8dd544a1` 999B | `d8cc0a91` 990B | `8dd544a1` 999B | elish=port, yudi不同 |
| `etc/build.prop` | `5ab70325` 977B | `6c1f79f1` 1363B | `9e674ad8` 977B | **三者不同** |
| `etc/camera/camerabooster.json` | `27174f11` 4478B | `bce9fcd1` 3631B | `27174f11` 4478B | elish=port, yudi不同 |
| `etc/cit_param_config.json` | `00c59690` 17152B | `b313b1b1` 16964B | `00c59690` 17152B | elish=port, yudi不同 |
| `etc/fs_config_dirs` | 空 | 空 | 空 | 三者相同 |
| `etc/fs_config_files` | 空 | 空 | 空 | 三者相同 |
| `etc/group` | 空 | 空 | 空 | 三者相同 |
| `etc/NOTICE_GPL.xml.gz` | `4efaf9e1` 22434B | `3c404131` 68563B | `4efaf9e1` 22434B | elish=port, yudi不同 |
| `etc/NOTICE.xml.gz` | `08f8ada1` 777B | `08f8ada1` 777B | `08f8ada1` 777B | 三者相同 |
| `etc/passwd` | 空 | 空 | 空 | 三者相同 |
| `etc/selinux/precompiled_sepolicy` | `7caea281` 1190636B | `81e1f501` 1258124B | `7caea281` 1190636B | elish=port, yudi不同 |
| `etc/selinux/precompiled_sepolicy.plat_sepolicy_and_mapping.sha256` | `33e83191` 65B | `56ed4d21` 65B | `33e83191` 65B | elish=port, yudi不同 |
| `etc/selinux/precompiled_sepolicy.product_sepolicy_and_mapping.sha256` | `0a3b3331` 65B | `ac48a1c1` 65B | `0a3b3331` 65B | elish=port, yudi不同 |
| `etc/selinux/precompiled_sepolicy.system_ext_sepolicy_and_mapping.sha256` | `8a2cdc31` 65B | `4d724131` 65B | `8a2cdc31` 65B | elish=port, yudi不同 |

### odm build.prop 完整对比

**elish** (29行):
```
ro.odm.build.date=Wed Sep 20 02:17:13 UTC 2023
ro.odm.build.date.utc=1695176233
ro.odm.build.fingerprint=Xiaomi/elish/elish:13/RKQ1.211001.001/V14.0.5.0.TKYCNXM:user/release-keys
ro.odm.build.version.incremental=V14.0.5.0.TKYCNXM
ro.odm.build.version.sdk=30
ro.product.odm.device=elish
ro.product.odm.model=M2105K81AC
ro.product.odm.name=elish
ro.product.odm.marketname=Xiaomi Pad 5 Pro
```

**port** (29行):
```
ro.odm.build.date=Mon Jul 31 04:31:47 UTC 2023
ro.odm.build.date.utc=1690777907
ro.odm.build.fingerprint=Xiaomi/elish/elish:13/RKQ1.211001.001/V14.0.23.7.31.DEV:user/release-keys
ro.odm.build.version.incremental=V14.0.23.7.31.DEV
ro.odm.build.version.sdk=30
ro.product.odm.device=elish
ro.product.odm.model=M2105K81AC
ro.product.odm.name=elish
ro.product.odm.marketname=Xiaomi Pad 5 Pro
```

port使用的是**开发版**V14.0.23.7.31.DEV（2023-07-31），而非elish的稳定版V14.0.5.0.TKYCNXM（2023-09-20）。其余25行完全相同。

### elish+port独有文件（4个，yudi没有）

| 文件 | 大小 |
|------|------|
| `etc/audio_policy_engine_default_stream_volumes_mi.xml` | 5400B |
| `etc/audio_policy_engine_product_strategies_mi.xml` | 5220B |
| `etc/audio_policy_engine_stream_volumes_mi.xml` | 12922B |
| `etc/media_profiles_V1_0.xml` | 30810B |

yudi使用无`_mi`后缀的同名文件（内容不同），且没有media_profiles_V1_0.xml。

### yudi独有文件（37个）

midevauthd, 3个audio policy XML（无_mi后缀）, 3个camera文件（ocr_aio, 2个dlc）, default_cloud.json, device_info_qr_config.yml, dolby/dax-default.xml, ueventd.rc, 17个vintf manifest, 4个midevauth相关库文件, libmiocr.so

---

## 三、product/app 分区（共67个唯一app，port有64个）

### elish完整列表（67个）

AiAsstVision, AnalyticsCore, CameraTools_beta, com.xiaomi.macro, ConferenceDialer, FidoAuthen, FusedLocationProvider, GoogleExtShared, GoogleLocationHistory, GooglePrintRecommendationService, **HybridPlatform**, MaintenanceMode, MetokNLP, MiBugReport, mi_connect_service_t, MiDevAuthService, MiGameService, MiLinkCirculate3, MiSound, MIUIAccessibility, MiuiBiometric3373, MiuiCit, MIUICloudService, **MIUIDeskClockPad**, MIUIFileExplorerPad, MIUIFrequentPhrase, MIUIgreenguard, MIUIGuardProvider, MiuiHandWriting-T, MiuiInputSettings, MIUIMiCloudSync, MIUINotificationCenterT, **MIUIPrivacyComputing**, MIUIReporter, MIUIScreenshotPad, MIUISecurityAdd, MIUISecurityInputMethod, MIUISuperMarketPad, MIUISystemUIPlugin, MIUIThemeManagerPad, MIUIVpnSdkManager, MIUIXiaomiAccount, ModuleMetadata, **MSA**, OtaProvisionPad, OTrPBroker, PaymentService, PowerOffAlarm, **remoteSimLockAuthentication**, remotesimlockservice, RideModeAudio, SecurityOnetrackService, SogouInput, talkback, TrichromeLibrary64, uimgbaservice, uimlpaservice, uimremoteclient, uimremoteserver, Updater, VoiceAssistAndroidT, VoiceTrigger, WallpaperT, WebViewGoogle64, WMService, XiaomiServiceFrameworkCN, XMSFKeeperAll

### yudi完整列表（67个）

AiAsstVision, AnalyticsCore, CameraTools_beta, com.xiaomi.macro, ConferenceDialer, **FidoAuthen2**, FusedLocationProvider, GoogleExtShared, GoogleLocationHistory, GooglePrintRecommendationService, **HybridPlatform**, MaintenanceMode, **MediaViewer**, MetokNLP, MiBugReport, mi_connect_service_t, MiDevAuthService, **MiGameService_8450**, MiLinkCirculate3, **MiSound_T**, MIUIAccessibility, **MIUIAICR**, **MiuiBiometric**, MiuiCit, MIUICloudService, MIUIFileExplorerPad, MIUIFrequentPhrase, MIUIgreenguard, MIUIGuardProvider, MiuiHandWriting-T, **MiuiInputSettings_M80**, MIUIMiCloudSync, MIUINotificationCenterT, MIUIReporter, **MIUIScreenshot**, MIUISecurityAdd, MIUISecurityInputMethod, MIUISuperMarketPad, MIUISystemUIPlugin, MIUIThemeManagerPad, MIUIVpnSdkManager, MIUIXiaomiAccount, ModuleMetadata, **MSA**, **MSLgRdp**, OtaProvisionPad, OTrPBroker, PaymentService, PowerOffAlarm, remotesimlockservice, RideModeAudio, SecurityOnetrackService, SogouInput, talkback, TrichromeLibrary64, uimgbaservice, uimlpaservice, uimremoteclient, uimremoteserver, Updater, VoiceAssistAndroidT, VoiceTrigger, WallpaperT, WebViewGoogle64, WMService, XiaomiServiceFrameworkCN, XMSFKeeperAll

### port完整列表（64个）

AiAsstVision, AnalyticsCore, CameraTools_beta, com.xiaomi.macro, ConferenceDialer, **FidoAuthen2**, FusedLocationProvider, GoogleExtShared, GoogleLocationHistory, GooglePrintRecommendationService, MaintenanceMode, **MediaViewer**, MetokNLP, MiBugReport, mi_connect_service_t, MiDevAuthService, **MiGameService_8450**, MiLinkCirculate3, **MiSound_T**, MIUIAccessibility, **MIUIAICR**, **MiuiBiometric3373**, MiuiCit, MIUICloudService, MIUIFileExplorerPad, MIUIFrequentPhrase, MIUIgreenguard, MIUIGuardProvider, MiuiHandWriting-T, **MiuiInputSettings**, MIUIMiCloudSync, MIUINotificationCenterT, MIUIReporter, **MIUIScreenshot**, MIUISecurityAdd, MIUISecurityInputMethod, MIUISuperMarketPad, MIUISystemUIPlugin, MIUIThemeManagerPad, MIUIVpnSdkManager, MIUIXiaomiAccount, ModuleMetadata, OtaProvisionPad, OTrPBroker, PaymentService, PowerOffAlarm, remotesimlockservice, RideModeAudio, SecurityOnetrackService, SogouInput, talkback, TrichromeLibrary64, uimgbaservice, uimlpaservice, uimremoteclient, uimremoteserver, Updater, VoiceAssistAndroidT, VoiceTrigger, WallpaperT, WebViewGoogle64, WMService, XiaomiServiceFrameworkCN, XMSFKeeperAll

### elish有但port没有的app（9个）

| App | 说明 |
|-----|------|
| `FidoAuthen` | 被yudi的FidoAuthen2替代 |
| `HybridPlatform` | 快应用服务引擎，elish和yudi都有，**port已删除** |
| `MiGameService` | 被yudi的MiGameService_8450替代 |
| `MiSound` | 被yudi的MiSound_T替代 |
| `MIUIDeskClockPad` | elish独有，port已删除 |
| `MIUIPrivacyComputing` | elish独有，port已删除 |
| `MIUIScreenshotPad` | 被yudi的MIUIScreenshot替代 |
| `MSA` | 智能服务，elish和yudi都有，**port已删除** |
| `remoteSimLockAuthentication` | elish独有，port已删除 |

### yudi有但port没有的app（5个）

| App | 说明 |
|-----|------|
| `HybridPlatform` | 快应用服务引擎，**port已删除** |
| `MiuiBiometric` | 6max人脸识别，port用elish的MiuiBiometric3373替代 |
| `MiuiInputSettings_M80` | 6max手写笔设置，port用elish的MiuiInputSettings替代 |
| `MSA` | 智能服务，**port已删除** |
| `MSLgRdp` | PC版WPS RDP后端，port已排除 |

### port中的app来源

#### 保留elish版的app（3个）

| App | elish MD5 | elish大小 | port MD5 | port大小 |
|-----|-----------|----------|----------|---------|
| `AiAsstVision` | `562e4e4c` | 24,099,562 | `562e4e4c` | 24,099,562 |
| `MiuiBiometric3373` | `b5c9a866` | 52,954,053 | `b5c9a866` | 52,954,053 |
| `MiuiInputSettings` | `93d9738c` | 13,461,029 | `93d9738c` | 13,461,029 |

#### 来自yudi版的app（58个，yudi与port MD5完全相同）

CameraTools_beta, FidoAuthen2, FusedLocationProvider, MaintenanceMode, MediaViewer, MiBugReport, MiGameService_8450, MiLinkCirculate3, MiSound_T, MIUIAICR, MIUIFileExplorerPad, MIUIFrequentPhrase, MIUIgreenguard, MIUINotificationCenterT, MIUIScreenshot, MIUISecurityAdd, MIUISecurityInputMethod, MIUISystemUIPlugin, MIUIThemeManagerPad, MIUIVpnSdkManager, PaymentService, SogouInput, talkback, TrichromeLibrary64, VoiceAssistAndroidT, VoiceTrigger, WebViewGoogle64, XMSFKeeperAll + 30个两者相同的app

#### 三者APK完全相同的app（28个）

AnalyticsCore, com.xiaomi.macro, ConferenceDialer, GoogleExtShared, GoogleLocationHistory, GooglePrintRecommendationService, MetokNLP, mi_connect_service_t, MiDevAuthService, MIUIAccessibility, MiuiCit, MIUICloudService, MIUIGuardProvider, MiuiHandWriting-T, MIUIMiCloudSync, MIUIReporter, MIUISuperMarketPad, MIUIXiaomiAccount, ModuleMetadata, OtaProvisionPad, OTrPBroker, PowerOffAlarm, remotesimlockservice, RideModeAudio, SecurityOnetrackService, uimgbaservice, uimlpaservice, uimremoteclient, uimremoteserver, Updater, WallpaperT, WMService, XiaomiServiceFrameworkCN

---

## 四、product/data-app 分区（共36个唯一app，port有23个）

### elish完整列表（23个）

BaiduIME, com.iflytek.inputmethod.miui, MIMediaEditor, MIpayPad_NO_NFC, MiShopPad, MIUICalculatorPad, MIUICleanMasterPad, MIUIDuokanReaderPad, MIUIEmail, MIUIGameCenterPad, MIUIHuanji, MIUIMiDrive, MIUINotes, MiuiScanner, MIUIScreenRecorderLite, MIUISoundRecorderTargetSdk30, **MIUIVipAccountPad**, MIUIWeather, MIUIXiaoAiSpeechEngine, MIUIYoupin, SmartHome, ThirdAppAssistant, wps-lite

### yudi完整列表（31个）

Creation, DownloadProviderUiPad, Gallery_T_CN, MiMediaEditor, MIpayPad, MIServicePad, MiShopPad, Mitukid, MIUICalculatorPad, MIUICalendarPad, MIUICleanMasterPad, MIUIDeskClockPad, MIUIDuokanReaderPad, MIUIEmail, MIUIGameCenterPad, MIUIHuanji, MIUIMiDrive, MIUIMusicPAD, MIUINotes, MiuiScanner, MIUIScreenRecorderLite, MIUISecurityManager, MIUISoundRecorderTargetSdk30, MIUIVideoPad, **MIUIVipAccountPad**, MIUIWeather, MIUIXiaoAiSpeechEngine, SmartHome, ThirdAppAssistant, WpsLauncher, wps-lite

### port完整列表（23个）

Creation, DownloadProviderUiPad, Gallery_T_CN, MiMediaEditor, MIpayPad, MIServicePad, MIUICalculatorPad, MIUICalendarPad, MIUICleanMasterPad, MIUIDeskClockPad, MIUIHuanji, MIUIMusicPAD, MIUINotes, MiuiScanner, MIUIScreenRecorderLite, MIUISecurityManager, MIUISoundRecorderTargetSdk30, MIUIVideoPad, **MIUIVipAccountPad**, MIUIWeather, MIUIXiaoAiSpeechEngine, ThirdAppAssistant, wps-lite

### elish有但port没有的app（11个）

| App | 大小 | 说明 |
|-----|------|------|
| `BaiduIME` | 54.9MB | 百度输入法 |
| `com.iflytek.inputmethod.miui` | 65.9MB | 讯飞输入法 |
| `MIMediaEditor` | 180.3MB | 媒体编辑器（注意首字母大写MI不同于yudi的Mi） |
| `MIpayPad_NO_NFC` | 72.1MB | 小米支付（无NFC版），目录名不同于yudi的MIpayPad |
| `MiShopPad` | 216.0MB | 小米商城 |
| `MIUIDuokanReaderPad` | 53.7MB | 多看阅读 |
| `MIUIEmail` | 23.8MB | 电子邮件 |
| `MIUIGameCenterPad` | 38.8MB | 游戏中心 |
| `MIUIMiDrive` | 5.3MB | 小米云盘 |
| `MIUIYoupin` | 125.7MB | 小米有品 |
| `SmartHome` | 117.3MB | 米家 |

### yudi有但port没有的app（8个）

| App | 大小 | 说明 |
|-----|------|------|
| `MiShopPad` | 215.7MB | 小米商城 |
| `Mitukid` | 32.6MB | 米兔儿童 |
| `MIUIDuokanReaderPad` | 52.5MB | 多看阅读 |
| `MIUIEmail` | 23.8MB | 电子邮件 |
| `MIUIGameCenterPad` | 44.4MB | 游戏中心 |
| `MIUIMiDrive` | 5.3MB | 小米云盘 |
| `SmartHome` | 117.5MB | 米家 |
| `WpsLauncher` | 2.2MB | PC版WPS前端 |

### elish与yudi/port都有但版本不同的app（11个）

| App | elish大小 | yudi/port大小 | 说明 |
|-----|----------|--------------|------|
| `MIUICalculatorPad` | 8,674,108 | 7,708,782 | |
| `MIUICleanMasterPad` | 16,824,512 | 17,357,193 | |
| `MIUINotes` | 66,815,360 | 66,835,840 | |
| `MIUIScreenRecorderLite` | 5,315,007 | 5,327,226 | |
| `MIUIVipAccountPad` | 53,486,403 | 39,179,751 | elish版51MB, yudi/port版37MB |
| `MIUIWeather` | 24,976,908 | 24,092,087 | |
| `wps-lite` | 14,372,057 | 14,431,376 | |
| `MiShopPad` | 226,486,946 | 226,204,172 | 两者都删除 |
| `MIUIDuokanReaderPad` | 56,290,601 | 55,096,033 | 两者都删除 |
| `MIUIGameCenterPad` | 40,667,597 | 46,512,335 | 两者都删除 |
| `SmartHome` | 122,982,344 | 123,263,048 | 两者都删除 |

### 三者APK完全相同的app（5个）

MIUIHuanji, MiuiScanner, MIUISoundRecorderTargetSdk30, MIUIXiaoAiSpeechEngine, ThirdAppAssistant

### port中仍存在的、port.md建议精简但未删除的app

| App | 大小 | port.md说明 |
|-----|------|------------|
| `Creation`（小米创作） | 58.5MB | 列入精简列表但未删除 |
| `MIUIVipAccountPad`（小米社区） | 37.4MB | 列入精简列表但未删除 |

---

## 五、product/etc 分区（共88个唯一文件，port有84个）

### 三者均不同的文件（1个）

| 文件 | elish MD5/大小 | yudi MD5/大小 | port MD5/大小 |
|------|--------------|--------------|--------------|
| `build.prop` | `3582de95` 4408B/118行 | `24ff135e` 6311B/166行 | `3b1b242e` 6336B/167行 |

#### product/etc/build.prop 关键属性对比

| 属性 | elish | yudi | port | port.md要求 |
|------|-------|------|------|------------|
| `ro.product.product.name` | `miproduct_elish_cn` | `yudi` | `elish` | elish ✅ |
| `ro.product.build.fingerprint` | `...V14.0.5.0.TKYCNXM` | `...V14.0.6.0.TMHCNXM` | `...V14.0.6.0.TMHCNXM` | 混合 ✅ |
| `ro.product.mod_device` | `elish` | `yudi` | `elish` | elish ✅ |
| `ro.sf.lcd_density` | 360 | 未设置 | 360 | 360 ✅ |
| `persist.miui.density_v2` | 360 | 400 | 360 | 360 ✅ |
| `persist.miui.extm.enable` | **1** | **1** | **1** | **应为0 ❌** |
| `ro.miui.product.home` | `com.miui.home` | 不存在 | 不存在 | — |
| `ro.config.miui_desktop_mode_enabled` | 不存在 | `true` | `true` | — |

port的`persist.miui.extm.enable=1`，但port.md要求设为0。

### device_features 文件

| 文件 | elish MD5/大小 | yudi MD5/大小 | port MD5/大小 | 状态 |
|------|--------------|--------------|--------------|------|
| `device_features/elish.xml` | `d9ec0d3e` 31065B/631行 | — | `d9ec0d3e` 31065B/631行 | elish=port ✅ |
| `device_features/yudi.xml` | — | `bb133a69` 37901B/818行 | **`d9ec0d3e` 31065B/631行** | **port≠yudi ❌** |

**⚠️ 严重问题**: port的`yudi.xml`实际内容是`elish.xml`的副本（MD5 `d9ec0d3e`完全一致），而非yudi原版的`yudi.xml`（MD5 `bb133a69`）。port.md说"把elish.xml复制两份一个叫elish.xml一个叫yudi.xml"，port确实这么做了，但这意味着：

- port中两个设备功能文件内容完全相同
- yudi原版的818行配置（含`support_mi_keyboard`, `stylus_quick_note`, `support_cpu_doze`, `support_audio_share`, `battery_capacity_typ=5000`, `paper_mode_min_level=50.0`等yudi专有特性）完全丢失
- 如果用户切换到yudi代号，设备功能配置将不正确

### displayconfig 文件

| 文件 | elish | yudi | port |
|------|-------|------|------|
| `displayconfig/display_id_19260527152667265.xml` | 517B ✅ | — | — | 仅elish |
| `displayconfig/display_id_4630946481717202305.xml` | 517B ✅ | — | — | 仅elish |
| `displayconfig/display_id_4630946545580055169.xml` | 517B ✅ | — | — | 仅elish |
| `displayconfig/display_id_4630946932993367170.xml` | — | 1881B(54行) | **619B(21行)** | yudi≠port |
| `displayconfig/resolution_switch_process_list_backup.xml` | — | 9439B | 9439B | yudi=port |
| `displayconfig/thermal_brightness_control.xml` | — | 2692B | 2692B | yudi=port |
| `displayconfig/display_settings.xml` | 213B | 213B | 213B | 三者相同 |

#### display_id_4630946932993367170.xml 亮度配置对比

**yudi原版** (54行):
- 3个亮度点: 0.0017→2nits, 0.4997→500nits, 1.0→600nits
- 包含完整HBM（高亮度模式）配置
- thermal限制: minLux 6001, transitionLux 6001

**port修改版** (21行):
- 3个亮度点: 0.0017→2nits, 0.4997→400nits, 1.0→500nits
- **HBM部分已完全移除**
- 无thermal限制配置

port的亮度值已按port.md要求调整为5Pro参数。

### elish与yudi/port不同的文件（10个）

| 文件 | elish大小 | yudi/port大小 |
|------|----------|--------------|
| `apns-conf.xml` | 998,447B | 1,008,522B |
| `eccdata` | 1,515B | 1,507B |
| `embedded_rules_list.xml` | 97,731B | 119,381B |
| `fixed_orientation_list.xml` | 27,191B | 32,470B |
| `NOTICE.xml.gz` | 129,457B | 129,391B |
| `permissions/privapp-permissions-google-product.xml` | 30,914B | 31,747B |
| `permissions/privapp-permissions-product.xml` | 13,648B | 11,691B |
| `removable_apk_info.xml` | 2,614B | 3,426B |
| `selinux/product_sepolicy_and_mapping.sha256` | 65B | 65B(不同MD5) |
| `selinux/product_sepolicy.cil` | 59,692B | 60,368B |

### yudi/port独有文件（elish没有，8个）

| 文件 | 大小 |
|------|------|
| `autoui_list.xml` | 1,743B |
| `gpulut.txt` | 3,145,728B |
| `gpunoise.txt` | 720,896B |
| `mfz.xml` | 445B |
| `shader_cache/com.sina.weibo/*` (2文件) | 242,752B |
| `shader_cache/com.smile.gifmaker/*` (2文件) | 297,944B |
| `shader_cache/com.ss.android.article.news/*` (2文件) | 280,252B |
| `shader_cache/com.ss.android.ugc.aweme/*` (2文件) | 227,456B |
| `shader_cache/com.taobao.taobao/*` (2文件) | 272,588B |
| `shader_cache/com.tencent.mm/*` (2文件) | 175,948B |
| `shader_cache/tv.danmaku.bili/*` (2文件) | 457,812B |

### 三者完全相同的文件（40+个）

包括: auto-install.json, display_settings.xml, init/*.rc (3个), NOTICE_GPL.html.gz, 所有sysconfig文件, 所有selinux/mapping文件, 所有permissions文件(除2个), security/fsverity文件, vintf文件, qvirtmgr.json, preferred-apps/google.xml等。

---

## 六、product/overlay 分区（共81个唯一APK，port有81个）

### elish完整列表（54个APK + 13个目录）

AospBluetoothResOverlay.apk, AospFrameworkResOverlay.apk, AospWifiResOverlay.apk, CarrierConfigResCommon_Sys.apk, CellBroadcastReceiverResCommon_Sys.apk, DevicesAndroidOverlay.apk, DevicesOverlay.apk, ElderlyNavigationBarOverlay.apk, FrameworksResCommon_Sys.apk, FrameworksResCommonQva_Sys.apk, GestureLineOverlay.apk, GmsCnConfigOverlay.apk, GmsCnSettingsOverlay.apk, GmsCnSystemUIOverlay.apk, GmsCnTelecommOverlay.apk, GmsContactProviderOverlay.apk, GmsMiCSPTelecommOverlay.apk, GmsMiCSPTelephonyOverlay.apk, GmsSettingProviderOverlay.apk, GoogleExtServicesConfigOverlayCn.apk, InCallUIResOverlay.apk, ManagedProvisioningResOverlay.apk, MccMncOverlay.apk, MiuiBiometricResOverlay.apk, MiuiBtRRODeviceConfigOverlay.apk, MiuiCarrierConfigOverlay.apk, MiuiCellBroadcastReceiverOverlay.apk, MiuiCellBroadcastServiceOverlay.apk, MiuiCustomizeLockscreenOverlay.apk, MiuiCustomizeWallpaperOverlay.apk, MiuiDefaultLockscreenOverlay.apk, MiuiDefaultWallpaperOverlay.apk, MiuiFrameworkResOverlay.apk, MiuiHomeLauncherResOverlay.apk, MiuiInputSettingsOverlay.apk, MiuiLundunLockscreenOverlay.apk, MiuiLundunWallpaperOverlay.apk, MiuiPocoLauncherResOverlay.apk, MiuiPOCOLockscreenOverlay.apk, MiuiPOCOWallpaperOverlay.apk, MiuiProcessResOverlay.apk, MiuiSettingsResOverlay.apk, MiuiStkResOverlay.apk, MiuiSystemSdkResOverlay.apk, MiuiSystemUIResOverlay.apk, MiuiTelecomOverlay.apk, MiuiTelephonyResOverlay.apk, NetworkStackOverlay.apk, SettingsProviderCustResOverlay.apk, SettingsResCommon_Sys.apk, SettingsRroDeviceConfigOverlay.apk, SettingsRroDeviceSystemUiOverlay.apk, SettingsRroDeviceTypeOverlay.apk, SystemUIResCommon_Sys.apk, TelecommResCommon_Sys.apk, TelephonyResCommon_Sys.apk, WifiResCommon_Sys.apk

### yudi/port独有overlay（11个，elish没有）

MiuiRivercnLockscreenOverlay.apk, MiuiRivercnWallpaperOverlay.apk, MiuiRiverglLockscreenOverlay.apk, MiuiRiverglWallpaperOverlay.apk, MiuiRiverjpLockscreenOverlay.apk, MiuiRiverjpWallpaperOverlay.apk, MiuiSkycnLockscreenOverlay.apk, MiuiSkycnWallpaperOverlay.apk, MiuiSkyinLockscreenOverlay.apk, MiuiSkyinWallpaperOverlay.apk, SafetyCenterMiuiConfigOverlay.apk

### 5个关键overlay MD5对比

| APK | elish MD5 | yudi MD5 | port MD5 | 状态 |
|-----|-----------|----------|----------|------|
| `DevicesAndroidOverlay.apk` | `4c7c9492` 16892B | `fbe05543` 12796B | `4c7c9492` 16892B | **elish=port, yudi不同** |
| `DevicesOverlay.apk` | `c1808344` 36107850B | `0be06c46` 36103754B | `c1808344` 36107850B | **elish=port, yudi不同** |
| `MiuiBiometricResOverlay.apk` | `ed68a468` 8542B | `ed68a468` 8542B | `ed68a468` 8542B | **三者相同** |
| `MiuiFrameworkResOverlay.apk` | `3395c0eb` 12638B | `94a45a51` 16886B | `3395c0eb` 12638B | **elish=port, yudi不同** |
| `MiuiInputSettingsOverlay.apk` | `cded7f14` 619226B | `174ffa19` 4881177B | `cded7f14` 619226B | **elish=port, yudi不同** |

### overlay来源分类

- **来自elish（4个）**: DevicesAndroidOverlay, DevicesOverlay, MiuiFrameworkResOverlay, MiuiInputSettingsOverlay
- **三者相同（1个）**: MiuiBiometricResOverlay
- **yudi=port, elish不同（22个）**: AospFrameworkResOverlay, AospWifiResOverlay, CarrierConfigResCommon_Sys, ElderlyNavigationBarOverlay, FrameworksResCommon_Sys, GestureLineOverlay, InCallUIResOverlay, MccMncOverlay, MiuiBtRRODeviceConfigOverlay, MiuiSystemUIResOverlay, MiuiTelephonyResOverlay, SettingsProviderCustResOverlay, SettingsRroDeviceConfigOverlay, SettingsRroDeviceSystemUiOverlay, SettingsRroDeviceTypeOverlay, TelephonyResCommon_Sys, WifiResCommon_Sys等
- **yudi/port独有（11个）**: River*和Sky*系列 + SafetyCenterMiuiConfigOverlay
- **三者相同（约35个）**: 所有8542B的小overlay + GmsCnConfigOverlay + MiuiTelecom + SettingsResCommon_Sys等

---

## 七、product/media 分区

yudi与port在media上**完全相同**（diff -rq返回0差异），差异全在elish与yudi/port之间。

### bootanimation

| 文件 | elish | yudi | port |
|------|-------|------|------|
| `bootanimation.zip` | 143KB MD5:`eecde12` | 73KB MD5:`d728202` | 73KB MD5:`d728202` |
| `bootanimation01.zip` | — | 167KB MD5:`35a63f7` | 167KB MD5:`35a63f7` |
| `bootanimation02.zip` | — | 171KB MD5:`83ec8cb` | 171KB MD5:`83ec8cb` |
| `bootanimation03.zip` | — | 171KB MD5:`7030ae8` | 171KB MD5:`7030ae8` |
| `bootanimation04.zip` | — | 177KB MD5:`a6fe4fa` | 177KB MD5:`a6fe4fa` |

elish只有1个较大的bootanimation.zip（143KB），yudi/port有5个（73KB + 4个编号zip）。

### elish独有文件（3个）

| 文件 | 说明 |
|------|------|
| `theme/default/dynamicicons` | 13.2MB |
| `theme/default/wallpaper_default_dark.jpg` | 1.5MB |
| `theme/miui_mod_icons/dynamic/com.google.android.apps.nbu.` | **注意末尾有句点**（拼写错误） |

### yudi/port独有文件（2个）

| 文件 | 说明 |
|------|------|
| `theme/.data/preview/default/en_US_preview_icons_4x3_0.png` | 额外预览图 |
| `theme/miui_mod_icons/dynamic/com.miui.videoplayer` | elish中为`com.miui.videoplaye`（缺少末尾r） |

### com.google.android.apps.nbu 图标（port.md记录的修改）

| 设备 | 目录名 | 0.png | 1.png |
|------|--------|-------|-------|
| elish | `com.google.android.apps.nbu.` (末尾有点号) | 1661B | 2748B |
| yudi | 不存在 | — | — |
| port | `com.google.android.apps.nbu` (正确) | 2355B | 3620B |

port的图标文件与elish不同（更大），确认是从6Pro提取并修改包名的。

### theme/default/ 差异

| 文件 | elish | yudi/port |
|------|-------|-----------|
| `icons` | 609B | 9,342,502B (15倍大) |
| `lock_wallpaper` | 2,217,815B | 2,139,471B |
| `maml/pad_maml_weather_2x2.mtz` | 不同 | 不同 |
| `dynamicicons` | 13.2MB | 不存在 |
| `wallpaper_default_dark.jpg` | 1.5MB | 不存在 |

### 主题/图标差异（~500个文件）

elish与yudi/port之间约500个图标PNG文件内容不同：
- 39个静态图标（com.android.*, com.miui.*, com.xiaomi.*等）
- 6个图标框架文件（icon_background.png, icon_border.png, icon_folder*.png, icon_mask.png）
- 6个状态栏开关图标（bluetooth_on, data_on, flight_mode_on, torch_on, wifi_ap_on, wifi_on）
- ~445个动态应用图标（dynamic/下所有包的0.png和1.png）
- 20个预览mask/图标PNG
- MILanProVF.mtz
- wallpaper0.jpg, wallpaper13.jpg
- 2个wallpaper_config.json
- 3个铃声（MiHouse.ogg, MiJazz.ogg, MiRemix.ogg）

---

## 八、product/priv-app 分区（共29个唯一app，port有22个）

### elish完整列表（28个）

ConfigUpdater, **DownloadProviderUiPad**, **Gallery_T_CN**, GmsCore, GoogleOneTimeInitializer, GooglePlayServicesUpdater, InCallUIPad, MiGameCenterSDKService, **MIServicePad**, MISettingsPad, MIShare, MIUIBarrageV2, MIUIBrowserPad, **MIUICalendarPad**, MiuiCamera, MIUICloudBackup, MIUIContactsPad, MiuiExtraPhoto, MiuiHomePadT, MIUIMirrorSmartHub2, **MIUIMusicPAD**, MIUIPackageInstallerVariants, **MIUIPersonalAssistantPadT**, MIUISecurityCenterPad, **MIUIVideoPad**, MIUIYellowPagePad, QuickSearchBoxPad, SettingsIntelligence

### yudi完整列表（22个）

ConfigUpdater, GmsCore, GoogleOneTimeInitializer, GooglePlayServicesUpdater, InCallUIPad, MiGameCenterSDKService, MISettingsPad, MIShare, MIUIBarrageV2, MIUIBrowserPad, MiuiCamera, MIUICloudBackup, MIUIContactsPad, MiuiExtraPhoto, MiuiHomePadT, MIUIMirrorSmartHub2, MIUIPackageInstallerVariants, **MIUIPersonalAssistantPadTM80**, MIUISecurityCenterPad, MIUIYellowPagePad, QuickSearchBoxPad, SettingsIntelligence

### port完整列表（22个）

ConfigUpdater, GmsCore, GoogleOneTimeInitializer, GooglePlayServicesUpdater, InCallUIPad, MiGameCenterSDKService, MISettingsPad, MIShare, MIUIBarrageV2, MIUIBrowserPad, MiuiCamera, MIUICloudBackup, MIUIContactsPad, MiuiExtraPhoto, MiuiHomePadT, MIUIMirrorSmartHub2, MIUIPackageInstallerVariants, **MIUIPersonalAssistantPadTM80**, MIUISecurityCenterPad, MIUIYellowPagePad, QuickSearchBoxPad, SettingsIntelligence

**port与yudi的app列表完全相同（22个）。**

### elish有但port没有的app（7个）

| App | 说明 |
|-----|------|
| `DownloadProviderUiPad` | 下载管理 |
| `Gallery_T_CN` | 图库 |
| `MIServicePad` | 小米服务 |
| `MIUICalendarPad` | 日历 |
| `MIUIMusicPAD` | 音乐 |
| `MIUIPersonalAssistantPadT` | 个人助理（注意port用yudi的TM80版本） |
| `MIUIVideoPad` | 视频 |

### MiuiCamera MD5对比

| 设备 | MD5 | 大小 | 说明 |
|------|-----|------|------|
| elish | `4a1c396f` | 94,542,067B | 有oat预编译 |
| yudi | `ea01bdb` | 177,561,412B | APK only，无oat |
| port | `4a1c396f` | 94,542,067B | 有oat预编译 |

port的MiuiCamera**字节级完全等于elish**，正确。

### 所有priv-app APK MD5对比

| App | elish MD5 | yudi MD5 | port MD5 | 来源 |
|-----|-----------|----------|----------|------|
| ConfigUpdater | `3d288ff5` 8.2MB | `e0637c01` 8.4MB | `e0637c01` 8.4MB | yudi |
| GmsCore | `5d928eae` 112MB | `62d5c8ef` 131MB | `62d5c8ef` 131MB | yudi |
| GoogleOneTimeInitializer | `98d394cb` | `98d394cb` | `98d394cb` | 三者相同 |
| GooglePlayServicesUpdater | `d3732527` **14.7MB** | `28dc5f52` **25KB** | `28dc5f52` 25KB | yudi |
| InCallUIPad | `34b9469d` | `e1824b0a` | `e1824b0a` | yudi |
| MiGameCenterSDKService | `46f64316` | `46f64316` | `46f64316` | 三者相同 |
| MISettingsPad | `d479845d` | `3a23fd00` | `3a23fd00` | yudi |
| MIShare | `19332d2b` | `19332d2b` | `19332d2b` | 三者相同 |
| MIUIBarrageV2 | `1b7ad045` | `12e221eb` | `12e221eb` | yudi |
| MIUIBrowserPad | `db5e112d` | `db5e112d` | `db5e112d` | 三者相同 |
| **MiuiCamera** | **`4a1c396f` 94.5MB** | `ea01bdb` **177.6MB** | **`4a1c396f` 94.5MB** | **elish** |
| MIUICloudBackup | `dc1f19e0` | `dc1f19e0` | `dc1f19e0` | 三者相同 |
| MIUIContactsPad | `636264f8` | `72b8b2b4` | `72b8b2b4` | yudi |
| MiuiExtraPhoto | `a6191f35` | `ab71ffa7` | `ab71ffa7` | yudi |
| MiuiHomePadT | `2761ac13` | `c98af9b6` | `c98af9b6` | yudi |
| MIUIMirrorSmartHub2 | `a7934fed` | `f1c8d98a` | `f1c8d98a` | yudi |
| MIUIPackageInstallerVariants | `68808e4b` | `4089beaa` | `4089beaa` | yudi |
| MIUIPersonalAssistantPad(TM80) | `3f150eba`(PadT) | `88e94a95`(TM80) | `88e94a95`(TM80) | yudi |
| MIUISecurityCenterPad | `1eb27a08` | `2f5f5533` | `2f5f5533` | yudi |
| MIUIYellowPagePad | `015fa051` | `a0fb3107` | `a0fb3107` | yudi |
| QuickSearchBoxPad | `72c9cc61` | `afe7833f` | `afe7833f` | yudi |
| SettingsIntelligence | `fcd2934f` | `eaeba123` | `eaeba123` | yudi |

---

## 九、product/framework 分区（共56个文件，port完全来自yudi）

### JAR文件 MD5对比

| JAR | elish MD5 | yudi MD5 | port MD5 | 状态 |
|-----|-----------|----------|----------|------|
| `com.qti.snapdragon.sdk.display.jar` | `6941a139` | `6941a139` | `6941a139` | 三者相同 |
| `extphonelib-product.jar` | `c19ed3a7` 1,535,282B | `37b6e539` 1,536,826B | `37b6e539` 1,536,826B | **yudi=port, elish不同** |
| `ims-ext-common.jar` | `e57832e7` | `96bee85b` | `96bee85b` | **yudi=port, elish不同** |
| `qti-telephony-hidl-wrapper-prd.jar` | `a64df09a` | `a64df09a` | `a64df09a` | 三者相同 |
| `qti-telephony-utils-prd.jar` | `b18f798e` | `b18f798e` | `b18f798e` | 三者相同 |
| `remotesimlockmanagerlibrary.jar` | `cc2868ab` | `cc2868ab` | `cc2868ab` | 三者相同 |
| `uimgbalibrary.jar` | `27cf24ea` | `27cf24ea` | `27cf24ea` | 三者相同 |
| `uimgbamanagerlibrary.jar` | `9f4d830c` | `9f4d830c` | `9f4d830c` | 三者相同 |
| `uimremoteclientlibrary.jar` | `14525c9b` | `14525c9b` | `14525c9b` | 三者相同 |
| `uimremoteserverlibrary.jar` | `a73b2ffb` | `a73b2ffb` | `a73b2ffb` | 三者相同 |
| `uimremotesimlocklibrary.jar` | `f8f9e20e` | `f8f9e20e` | `f8f9e20e` | 三者相同 |
| `uimservicelibrary.jar` | `77502063` | `86cae739` | `86cae739` | **yudi=port, elish不同** |

3个JAR来自yudi而非elish：extphonelib-product.jar, ims-ext-common.jar, uimservicelibrary.jar

### oat编译产物差异

elish有26个odex/vdex文件与yudi/port不同（DEX字节码不同），包括extphonelib-product.vdex(+4B)等。

---

## 十、product 其他子目录

### product/bin/ — 三者完全相同

init.qti.display.sh, qseelogd, qvirtmgr — MD5一致。

### product/lib/ 和 product/lib64/ — 三者均为空

### product/pangu/

| 文件 | elish MD5 | yudi/port MD5 | 状态 |
|------|-----------|--------------|------|
| `Joyose.apk` | `77398479` | `011008f8` | elish≠yudi=port |
| `privapp-permissions-pangu.xml` | `96c69345` | `96c69345` | 三者相同 |
| `ota_skip_apps` | — | `fc909aa2` | yudi=port |

### product/prebuilts/

com.android.deskclocklib.res20190812.apk — 三者相同。

---

## 十一、system 分区（yudi与port完全相同，仅build.prop 1行差异）

### 文件数量

| 设备 | 文件数 |
|------|--------|
| elish | 3,118 |
| yudi | 3,120 |
| port | 3,120 |

### yudi vs port 唯一差异

`system/system/build.prop` 第53行:
```
yudi: ro.product.mod_device=yudi
port: ro.product.mod_device=elish
```

其余3,119个文件**字节级完全相同**。

### elish vs port/system/system/build.prop 关键差异

| 属性 | elish | port |
|------|-------|------|
| `ro.build.version.incremental` | V14.0.5.0.TKYCNXM | V14.0.6.0.TMHCNXM |
| `ro.build.id` | TKQ1.221013.002 | TKQ1.221114.001 |
| `ro.build.flavor` | missi_padext4_cn-user | missi_pad_cn-user |
| `ro.product.mod_device` | elish | elish |

### elish独有文件（28个）

`system/app/ModemTestBox/`, `system/app/NetworkBoost/`, `system/app/Stk/`, 4个wifi.supplicant JAR + 16个odex/vdex, 2个graphics.common .so, 2个task_profiles JSON

### yudi/port独有文件（33个）

`system/bin/poweroff_charger_log.sh`, `system/bin/remount`, `system/bin/setup_fct`, 3个spkcal二进制, `system/bin/SwapNativeService`, 2个android_dm_table, audio/video MP4, cgroups_8250_t_stune.json, 2个init rc, task_profiles_8250_t_stune.json, NetworkBoost.jar + odex/vdex, 6个.so, 2个.idc, 2个.kl

### elish与yudi/port不同的文件（~745个）

包括不同版本的.so(256个), .odex(161个), .vdex(62个), .art(37个), .apk(32个), .oat(22个), .capex(14个), .jar(12个), .xml(10个), .apex(9个), .rc(8个), 二进制(~90个), 配置(~18个)。

---

## 十二、system_ext 分区

### 文件数量

| 设备 | 约文件数 |
|------|---------|
| elish | ~500 |
| yudi | ~530 |
| port | ~530 |

### yudi vs port 差异（仅1个文件）

`system_ext/etc/build.prop` 第25行:
```
yudi: persist.vendor.dpm.feature=1
port: persist.vendor.dpm.feature=11
```

其余文件**完全相同**。

### elish vs port/system_ext/etc/build.prop 差异

| 属性 | elish | port |
|------|-------|------|
| `ro.system_ext.build.date` | Wed Sep 20 02:02:27 UTC 2023 | Fri Sep 15 11:54:48 UTC 2023 |
| `ro.system_ext.build.fingerprint` | ...V14.0.5.0.TKYCNXM... | ...V14.0.6.0.TMHCNXM... |
| `ro.system_ext.build.version.incremental` | V14.0.5.0.TKYCNXM | V14.0.6.0.TMHCNXM |
| `persist.vendor.dpm.feature` | 11 | 11 |
| `ro.miui.product.home` | `com.miui.home` | **不存在** |
| `ro.hwui.max_texture_allocation_size` | 不存在 | **209715200** |

### elish独有文件（12个）

libDiagService.so, libloc2jnibridge.so, libdashdatasource.so, libdashsamplesource.so, libxrvd.qti.so, sxrauxd_ext.rc, izat.xt.srv.xml, qti_supplicant_interface.xml, 3个forcedarkconfig JSON

### yudi/port独有文件（18+个）

xiaomi-telephony-common.jar, vendor.qti.ims.datachannelservice-V1-java.jar, libmiinput.so, libtimecheckimpl.so, libvideotimecheck.so, vendor.qti.ims.datachannelservice-V1-ndk.so, libfsutils.so, libnative-jni.so, libqxrsplitauxservice.qti.so, libxiaomi_modemdump_jni.so, libxiaomi_modemdumpsdx55_jni.so, init.resleak.rc, miui_dynamic_log_configs.xml, 多个permissions XML, 多个forcedark JSON, priv-app/Provision/lib/等

### elish与yudi/port不同（~120+个文件）

~80+ .so, ~40+ .jar/.odex, ~25+ priv-app APK及odex/vdex, ~40个forcedark JSON, 多个init脚本, SELinux策略, permissions, sysconfig等。

---

## 十三、vendor 分区

### elish vs port（2979个文件）

**唯一差异**: `etc/fstab.qcom`

```
elish (AVB启用):
system   /system    ext4 ... wait,slotselect,avb=vbmeta_system,logical,first_stage_mount,avb_keys=/avb/q-gsi.avbpubkey:/avb/r-gsi.avbpubkey:/avb/s-gsi.avbpubkey
vendor   /vendor    ext4 ... wait,slotselect,avb,logical,first_stage_mount
mi_ext   /mnt/vendor/mi_ext ext4 ... wait,slotselect,avb=vbmeta,logical,first_stage_mount,nofail

port (AVB已移除):
system   /system    ext4 ... wait,slotselect,logical,first_stage_mount
vendor   /vendor    ext4 ... wait,slotselect,logical,first_stage_mount
mi_ext   /mnt/vendor/mi_ext ext4 ... wait,slotselect,logical,first_stage_mount,nofail
```

6个分区的AVB引用全部移除：system, system_ext, product, vendor, odm, mi_ext。其余2978个文件字节级完全相同。

`vendor/build.prop` — elish=port，完全相同。

### yudi vs port（结构性完全不同）

- yudi: 4329文件（SM8450/taro平台）
- port: 2979文件（SM8250/kona平台）
- 不同SoC、不同camera传感器、不同固件、不同HAL

### port中不存在的mslgservice相关文件（确认正确）

mslgservice, losetup.sh, start-rootfs.sh, tar-rootfs.sh, mslgoptimg, mslgusrimg, rootfs-23.09.08.tgz, mslgservice.rc, libext2_uuid.so, vendor.xiaomi.mslg.keeper@1.0.so — **全部不存在于port/vendor**。

---

## 十四、config 分区（19个文件，三者均不同）

### 文件命名差异

| 文件类型 | elish | yudi | port |
|----------|-------|------|------|
| 分区大小 | `*_size.txt` (6个) | `*_fs_options` (6个) | `*_size.txt` (6个) |

### parts_info 完整内容

**elish**:
```json
{"product":"ext","odm":"ext","system":"ext","system_ext":"ext","vendor":"ext","mi_ext":"ext","vbmeta_system":"vbmeta","vbmeta":"vbmeta"}
```

**yudi**:
```json
{"product":"erofs","odm":"erofs","system":"erofs","system_ext":"erofs","vbmeta":"vbmeta","vbmeta_system":"vbmeta","vendor":"erofs","mi_ext":"erofs"}
```

**port**:
```json
{"product":"ext","odm":"ext","system":"ext","system_ext":"ext","vendor":"ext","mi_ext":"ext"}
```

port缺少`vbmeta`和`vbmeta_system`条目。

### 分区大小差异（elish → port）

| 分区 | elish | port | 变化 |
|------|-------|------|------|
| mi_ext | 282,624 | 2,600,960 | +2.3MB |
| odm | 134,217,728 | 1,449,984 | -132.8MB |
| product | 4,519,030,784 | 4,307,234,816 | -211.8MB |
| system_ext | 717,209,600 | 837,885,952 | +120.7MB |
| system | 1,165,512,704 | 1,343,410,176 | +177.9MB |
| vendor | 1,503,268,864 | 1,784,803,328 | +281.5MB |

### 文件内容差异

| 文件 | elish vs yudi | elish vs port | yudi vs port |
|------|--------------|--------------|--------------|
| `odm_file_contexts` | 不同 | **相同** | 不同 |
| `odm_fs_config` | 不同 | **相同** | 不同 |
| `vendor_file_contexts` | 不同 | **相同** | 不同 |
| `vendor_fs_config` | 不同 | 不同(同大小不同MD5) | 不同 |
| `mi_ext_file_contexts` | 不同 | 不同 | 不同 |
| `mi_ext_fs_config` | 不同 | 不同 | 不同 |
| `product_file_contexts` | 不同 | 不同 | 不同 |
| `product_fs_config` | 不同 | 不同 | 不同 |
| `system_ext_file_contexts` | 不同 | 不同 | 不同 |
| `system_ext_fs_config` | 不同 | 不同 | 不同 |
| `system_file_contexts` | 不同 | 不同 | 不同 |
| `system_fs_config` | 不同 | 不同 | 不同 |
| `parts_info` | 不同 | 不同 | 不同 |
| `*_size.txt` | 无 | N/A | 值不同 |
