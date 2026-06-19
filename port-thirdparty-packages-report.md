# Port目录第三方软件包名硬编码完整报告

## 概述
在 `port/` 目录下共发现 **67个文件** 包含第三方软件包名的硬编码，包括配置文件、系统框架jar、原生库so、应用vdex等。本报告仅关注第三方应用（腾讯、字节跳动、网易、百度、阿里等），排除小米、谷歌、高通等系统包名。

---

## 一、mi_ext/ 分区
无第三方包名硬编码。

---

## 二、odm/ 分区

### 配置文件
| 文件 | 格式 | 用途 | 包名数 |
|------|------|------|--------|
| `etc/camera/camerabooster.json` | JSON | 相机性能优化配置（elish原版） | 0 |

---

## 三、product/ 分区

### XML配置文件
| 文件 | 用途 | 包名数 |
|------|------|--------|
| `etc/fixed_orientation_list.xml` | 固定屏幕方向应用列表 | 400+ |
| `etc/embedded_rules_list.xml` | Activity Embedding分屏规则 | 200+ |
| `etc/displayconfig/resolution_switch_process_list_backup.xml` | 分辨率切换进程保护/黑名单 | 50+ |
| `etc/device_features/elish.xml` | 设备特性配置（elish） | 5 |
| `etc/device_features/yudi.xml` | 设备特性配置（yudi） | 5 |
| `etc/mfz.xml` | 游戏专属模式 | 7 |
| `etc/autoui_list.xml` | AutoUI自动界面适配 | 3 |

### 属性配置文件
| 文件 | 用途 | 包名数 |
|------|------|--------|
| `etc/build.prop` | product分区系统属性 | 7 |

### 文本配置文件
| 文件 | 用途 | 包名数 |
|------|------|--------|
| `pangu/system/etc/ota_skip_apps` | OTA更新跳过应用列表 | 31 |

### 应用VDEX文件
| 文件 | 用途 | 包名数 |
|------|------|--------|
| `priv-app/MIUIMirrorSmartHub2/oat/arm64/MIUIMirrorSmartHub2.vdex` | MIUI镜像智能中心 | 70+ |
| `priv-app/QuickSearchBoxPad/oat/arm64/QuickSearchBoxPad.vdex` | 快速搜索框 | 25+ |
| `priv-app/MIUIPersonalAssistantPadTM80/oat/arm64/MIUIPersonalAssistantPadTM80.vdex` | MIUI个人助理 | 15+ |
| `priv-app/MIUIBarrageV2/oat/arm64/MIUIBarrageV2.vdex` | MIUI弹幕服务 | 10 |
| `priv-app/MiuiCamera/oat/arm64/MiuiCamera.vdex` | MIUI相机 | 4 |
| `priv-app/MISettingsPad/oat/arm64/MISettingsPad.vdex` | MIUI设置 | 1 |
| `priv-app/MIUIYellowPagePad/oat/arm64/MIUIYellowPagePad.vdex` | MIUI黄页 | 1 |

### 应用SO库文件
| 文件 | 用途 | 包名数 |
|------|------|--------|
| `app/SogouInput/lib/arm64/libSGMtlgShell.so` | 搜狗输入法腾讯游戏库 | 40+ |
| `app/SogouInput/lib/arm64/libweibosdkcore.so` | 搜狗输入法微博SDK | 1 |
| `priv-app/MiGameCenterSDKService/lib/arm64/libweibosdkcore.so` | 游戏中心微博SDK | 1 |

---

## 四、system/ 分区

### JAR框架文件
| 文件 | 用途 | 包名数 |
|------|------|--------|
| `framework/framework.jar` | Android系统框架 | 4 |
| `framework/NetworkBoost.jar` | 网络加速 | 19 |
| `framework/services.jar` | 系统服务 | 3 |

### SO原生库文件
| 文件 | 用途 | 包名数 |
|------|------|--------|
| `lib64/libmediautils.so` / `lib/libmediautils.so` | 媒体工具库 | 35+ |
| `lib64/libgui.so` / `lib/libgui.so` | GUI库 | 30+ |
| `lib64/libaudioflinger.so` / `lib/libaudioflinger.so` | 音频混音器 | 21 |
| `lib64/libaudioclient.so` / `lib/libaudioclient.so` | 音频客户端 | 17 |
| `lib64/libaudiopolicymanagerdefault.so` / `lib/libaudiopolicymanagerdefault.so` | 音频策略管理 | 13 |
| `lib64/libwilhelm.so` / `lib/libwilhelm.so` | OpenSL ES音频库 | 10 |
| `lib64/libmiaudiopolicymanager.so` / `lib/libmiaudiopolicymanager.so` | MI音频策略管理 | 4 |

---

## 五、system_ext/ 分区

### JSON配置文件
| 文件 | 用途 | 包名数 |
|------|------|--------|
| `etc/camerabooster.json` | 相机性能优化配置（common版） | 15+ |
| `etc/camerascene.json` | 相机场景配置 | 14 |
| `etc/input/stylus_palm_reject_config.json` | 手写笔手掌误触抑制配置 | 574 |
| `etc/input/stylus_page_key_bw_config.json` | 手写笔翻页/按键功能白名单 | 10 |
| `etc/forcedarkconfig/ForceDarkAppSettings.json` | MIUI强制深色模式应用配置 | 132 |
| `etc/forcedarkconfig/*.json`（124个文件） | 单个应用强制深色模式配置 | 124 |

### JAR框架文件
| 文件 | 用途 | 包名数 |
|------|------|--------|
| `framework/miui-framework.jar` | MIUI系统框架 | 100+ |
| `framework/miui-services.jar` | MIUI系统服务 | 80+ |
| `framework/miui-wifi-service.jar` | MIUI WiFi服务 | 12 |
| `framework/miui-telephony-common.jar` | MIUI电话通用 | 12 |
| `framework/miui-embedding-window.jar` | MIUI嵌入式窗口 | 2 |
| `framework/miui-auto-ui.jar` | MIUI自动界面 | 3 |
| `framework/miui.car.server.jar` | MIUI车载服务器 | 3 |

### SO原生库文件（lib64和lib相同）
| 文件 | 用途 | 包名数 |
|------|------|--------|
| `lib64/libmediaimpl.so` / `lib/libmediaimpl.so` | 媒体实现库 | 35+ |
| `lib64/libvppvideobox.so` / `lib/libvppvideobox.so` | 视频后处理库 | 20+ |
| `lib64/libaudioclientimpl.so` / `lib/libaudioclientimpl.so` | 音频客户端实现库 | 13 |
| `lib64/libmigl.so` / `lib/libmigl.so` | MI GL图形库 | 5 |
| `lib64/libmigui.so` / `lib/libmigui.so` | MI GUI图形库 | 7 |
| `lib64/libsurfaceflingerinsptr.so` / `lib/libsurfaceflingerinsptr.so` | SurfaceFlinger检查器 | 6 |
| `lib64/libhwuiinsptrdl.so` / `lib/libhwuiinsptrdl.so` | HWUI检查器 | 2 |
| `lib64/libmisensorserviceimpl.so` / `lib/libmisensorserviceimpl.so` | MI传感器服务 | 2 |
| `lib64/libmisurfaceflinger.so` / `lib/libmisurfaceflinger.so` | MI SurfaceFlinger | 1 |
| `lib64/libavenhancements.so` / `lib/libavenhancements.so` | AV增强库 | 2 |
| `lib/liblmkdimpl.so` | LMKD低内存杀进程实现 | 1 |
| `lib/libmiuidiffpatcher.so` | MIUI增量更新 | 2 |

---

## 六、vendor/ 分区

### XML配置文件
| 文件 | 用途 | 包名数 |
|------|------|--------|
| `etc/magic_window_application_list.xml` | 小窗应用白名单 | 200+ |
| `etc/audio_cloud_control_white_list.xml` | 音频云控白名单 | 25+ |
| `etc/audio_karaoke_list.xml` | 音频卡拉OK应用白名单 | 20+ |

### CONF配置文件
| 文件 | 用途 | 包名数 |
|------|------|--------|
| `etc/sla/slad.conf` | SLA双通道加速配置 | 2 |

### SO原生库文件
| 文件 | 用途 | 包名数 |
|------|------|--------|
| `lib64/hw/audio.primary.kona.so` / `lib/hw/audio.primary.kona.so` | 音频主HAL库 | 30+ |
| `lib/com.qti.feature2.generic.so` | 高通特性库 | 1 |
| `lib/com.qti.feature2.rt.so` | 高通实时特性库 | 1 |
| `lib/camera/components/com.mi.node.gpu3rd.so` | MI GPU节点库 | 1 |
| `lib/hw/com.qti.chi.override.so` | 高通相机覆盖库 | 1 |

---

## 七、第三方应用分类汇总

### 腾讯系（com.tencent.*）
| 应用类别 | 包名示例 | 出现文件数 |
|----------|----------|------------|
| 社交通讯 | com.tencent.mm, com.tencent.mobileqq, com.tencent.tim, com.tencent.wework | 40+ |
| 视频娱乐 | com.tencent.qqlive, com.tencent.videolite.android, com.tencent.weishi | 20+ |
| 音乐音频 | com.tencent.qqmusic, com.tencent.qqmusiclite, com.tencent.karaoke | 15+ |
| 浏览器 | com.tencent.mtt | 10+ |
| 游戏 | com.tencent.tmgp.pubgmhd, com.tencent.tmgp.sgame, com.tencent.lolm, com.tencent.tmgp.cf, com.tencent.tmgp.speedmobile, com.tencent.jkchess, com.tencent.qt.qtl | 25+ |
| 办公工具 | com.tencent.androidqqmail, com.tencent.weread, com.tencent.qqpim, com.tencent.qqpimsecure | 10+ |
| 其他 | com.tencent.map, com.tencent.news, com.tencent.gamehelper.smoba, com.tencent.wemeet.app | 15+ |

### 字节跳动系（com.ss.android.*）
| 应用类别 | 包名示例 | 出现文件数 |
|----------|----------|------------|
| 短视频 | com.ss.android.ugc.aweme, com.ss.android.ugc.aweme.lite, com.ss.android.ugc.live, com.ss.android.ugc.trill | 30+ |
| 资讯 | com.ss.android.article.news, com.ss.android.article.lite, com.ss.android.article.video | 25+ |
| 办公 | com.ss.android.lark, com.ss.android.lark.kami, com.ss.android.lark.lite | 15+ |
| 汽车 | com.ss.android.auto | 5+ |

### 网易系（com.netease.*）
| 应用类别 | 包名示例 | 出现文件数 |
|----------|----------|------------|
| 音乐 | com.netease.cloudmusic | 15+ |
| 游戏 | com.netease.dwrg, com.netease.hyxd, com.netease.mrzh, com.netease.party.mi | 10+ |
| 其他 | com.netease.cbg, com.netease.gl, com.netease.mobimail, com.netease.newsreader.activity, com.netease.uu, com.netease.xyqcbg | 5+ |

### 百度系（com.baidu.*）
| 应用类别 | 包名示例 | 出现文件数 |
|----------|----------|------------|
| 搜索 | com.baidu.searchbox, com.baidu.searchbox.lite, com.baidu.searchcraft | 10+ |
| 输入法 | com.baidu.input_mi | 8+ |
| 地图 | com.baidu.BaiduMap, com.baidu.map.location | 5+ |
| 视频 | com.baidu.haokan, com.baidu.video, com.baidu.youavideo | 8+ |
| 其他 | com.baidu.browser.apps, com.baidu.tieba, com.baidu.netdisk, com.baidu.homework | 8+ |

### 阿里系
| 应用类别 | 包名示例 | 出现文件数 |
|----------|----------|------------|
| 购物 | com.taobao.taobao, com.tmall.wireless, com.xunmeng.pinduoduo | 15+ |
| 二手 | com.taobao.idlefish | 3+ |
| 浏览器 | com.UCMobile | 10+ |
| 地图 | com.autonavi.minimap | 8+ |
| 其他 | com.taobao.etao, com.taobao.live, com.taobao.litetao, com.taobao.trip | 5+ |

### 快手系
| 应用类别 | 包名示例 | 出现文件数 |
|----------|----------|------------|
| 短视频 | com.smile.gifmaker, com.kuaishou.nebula | 20+ |
| 直播 | com.kwai.thanos, com.huya.kiwi | 3+ |

### 哔哩哔哩系
| 应用类别 | 包名示例 | 出现文件数 |
|----------|----------|------------|
| 视频 | tv.danmaku.bili, tv.danmaku.bilibilihd, com.bilibili.app.in | 10+ |
| 漫画 | com.bilibili.comic | 3+ |

### 游戏类
| 应用类别 | 包名示例 | 出现文件数 |
|----------|----------|------------|
| 米哈游 | com.miHoYo.Yuanshen, com.miHoYo.ys.mi, com.miHoYo.ys.bilibili, com.miHoYo.GenshinImpact | 10+ |

### 其他第三方应用
| 应用类别 | 包名示例 | 出现文件数 |
|----------|----------|------------|
| 微博 | com.sina.weibo | 20+ |
| 知乎 | com.zhihu.android | 8+ |
| 小红书 | com.xingin.xhs | 8+ |
| 爱奇艺 | com.qiyi.video, com.qiyi.video.lite, com.qiyi.video.pad, com.qiyi.i18n | 15+ |
| 优酷 | com.youku.phone, com.youku.international.phone | 10+ |
| 喜马拉雅 | com.ximalaya.ting.android | 5+ |
| 大众点评 | com.dianping.v1 | 5+ |
| 搜狗输入法 | com.sogou.inputmethod.mi, com.sohu.inputmethod.sogou.xiaomi | 8+ |
| 多看阅读 | com.duokan.reader, com.duokan.fiction, com.duokan.hdreader | 5+ |
| 58同城 | com.wuba, com.wuba.zhuanzhuan | 3+ |
| 作业帮 | com.zuoyebang.knowledge | 2+ |
| 得物 | com.shizhuang.duapp | 2+ |

---

## 八、统计总结

| 分区 | 文件数 | 总包名条目 |
|------|--------|------------|
| mi_ext/ | 0 | 0 |
| odm/ | 1 | 0 |
| product/ | 20 | 900+ |
| system/ | 10 | 150+ |
| system_ext/ | 25 | 500+ |
| vendor/ | 9 | 100+ |
| **总计** | **65** | **1650+** |
