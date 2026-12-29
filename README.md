# TR3000 Toggle Switch

为 **Cudy TR3000 256MB v1（R103）** 的 **ImmortalWrt 25.12（APK）** 提供 LuCI「系统 → 按键控制」页面。

- 侧边拨杆可控制双频 Wi-Fi、状态灯或已安装的代理服务。
- RESET 单击、双击和三击可分别配置。全新安装时，滑动开关和 RESET 自定义动作默认关闭。
- TR3000 MINI 可按需安装。加入「按键控制」的 NOPROXY、HONK、PW&猫咪和 DAED 固件已内置该组件。

## 下载与安装

从 [v1 发布页](https://github.com/xlucien/tr3000-toggle-switch/releases/tag/v1) 下载 [tr3000-toggle-7.apk](https://github.com/xlucien/tr3000-toggle-switch/releases/download/v1/tr3000-toggle-7.apk)。将文件上传到路由器的 `/tmp`，通过 SSH 安装：

```sh
apk --no-network add --allow-untrusted /tmp/tr3000-toggle-7.apk
```

安装后刷新 LuCI，进入 **系统 → 按键控制**。

SHA-256：`bb060e89474398ccd7aa6954f60fe01011314496993891ef1f13d58a259afa5d`
