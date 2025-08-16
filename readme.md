# elish_V14.0.5_optimize

自用小米平板 5 Pro (elish) 的精简 MIUI ROM，资源来源于网络，仅供交流学习，不得用做任何商业用途，不提供任何技术支持

**此版本已放弃制作！请使用 [移植优化版 V14.0.6](https://github.com/jibukeshi/elish_optimize_MIUI_ROM/tree/elish_V14.0.6_port_optimize)** ，下面的仅为修改记录参考

## 底包来源

基于小米官方 V14.0.5 稳定版修改

- MIUI 版本：V14.0.5.0.TKYCNXM
- MIUI 代号：MIUI14
- 安卓版本：13.0
- 区域：国行版
- 设备型号：小米 pad 5 pro wi-fi
- 设备代号：elish
- 类型：稳定版

底包下载：<https://xiaomirom.com/download/xiaomi-pad-5-pro-wi-fi-elish-stable-V14.0.5.0.TKYCNXM/#china-fastboot>

## 修改记录

### product 分区

#### 精简系统应用列表

删除以下目录
- 快应用服务引擎 `/product/app/HybridPlatform`
- 智能服务 `/product/app/MSA`
- 自动连招 `/product/app/com.xiaomi.macro`
- 游戏高能时刻 `/product/app/MiGameService`
- 家人守护 `/product/app/MIUIgreenguard`
- 米币支付 `/product/app/PaymentService`
- 游戏服务 `/product/priv-app/MiGameCenterSDKService`

#### 精简可卸载 data 应用列表

这些应用本来就在系统中可卸载，卸载后可从应用商店-“我的”-“系统应用”下自行安装。

除了删除 apk，还需要在 `/product/etc/removable_apk_info.xml` 中删除对应配置。

删除以下目录
- 百度输入法小米版 `/product/data-app/BaiduIME`
- 讯飞输入法小米版 `/product/data-app/com.iflytek.inputmethod.miui`
- 钱包 `/product/data-app/MIpayPad_NO_NFC`
- 小米商城 `/product/data-app/MiShopPad`
- 多看阅读 `/product/data-app/MIUIDuokanReaderPad`
- 电子邮件 `/product/data-app/MIUIEmail`
- 游戏中心 `/product/data-app/MIUIGameCenterPad`
- 小米换机 `/product/data-app/MIUIHuanji`
- 小米社区 `/product/data-app/MIUIVipAccountPad`
- 小米有品 `/product/data-app/MIUIYoupin`
- 米家 `/product/data-app/SmartHome`

#### 内置 MIUI 完美图标

内置 MIUI 探·界主题模块，替换以下目录
- `/product/media/theme/miui_mod_icons`
- `/product/media/theme/default/icons`
- `/product/media/theme/default/dynamicicons`

#### 关闭内存扩展

修改 `/product/etc/build.prop`

```
persist.miui.extm.enable=0
```

### vendor 分区

**注意这个分区暂时不能动！否则会导致识别成插卡版本而且不能连接 WLAN！**

#### 内置音效增强模块

替换以下目录
- `/vendor/etc/dolby/dax-default.xml`
- `/vendor/lib/rfsa/adsp/libSuperSensor_skel.so`

修改 `/vendor/build.prop`

### cust 分区

该分区为单独的 975.9MB 大小的 ext4 格式的文件系统，用于存放定制版软件，一般的刷机包里面没有这个镜像，这里直接刷入一个空镜像也是可以的。

当前版本的定制版软件有 4 个，为 WPS Office、多看阅读（是的你没看错，它在 product 分区里也有这里也有，而且这里的还是老版本的，因为更新系统并不会更新这里的软件）、抖音、哔哩哔哩HD，卸载后如果还想要可以自行去我的资源站下载。

删除
- `/cust/app/customized`
- `/cust/cust`
- `/cust/etc`

## 感谢列表

- [ymdzq/Port_MIUI_ROM](https://github.com/ymdzq/Port_MIUI_ROM)
- [ymdzq/OFRP-device_xiaomi_elish](https://github.com/ymdzq/OFRP-device_xiaomi_elish)
- [ColdWindScholar/MIO-KITCHEN-SOURCE](https://github.com/ColdWindScholar/MIO-KITCHEN-SOURCE)
- [ColdWindScholar/TIK](https://github.com/ColdWindScholar/TIK)
- [pzcn/Perfect-Icons-Completion-Project](https://github.com/pzcn/Perfect-Icons-Completion-Project)