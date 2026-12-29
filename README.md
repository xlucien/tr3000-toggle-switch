# TR3000 Toggle Switch

为 **Cudy TR3000 256MB v1（R103）** 的 **ImmortalWrt 25.12（APK）** 提供 LuCI「系统 → 按键控制」页面。

- 侧边拨杆可控制双频 Wi-Fi、状态灯或已安装的代理服务。
- RESET 单击、双击和三击可分别配置。全新安装时，滑动开关和 RESET 自定义动作默认关闭。
- TR3000 MINI 可按需安装。加入「按键控制」的 NOPROXY、HONK、PW&猫咪和 DAED 固件已内置该组件。

## 下载与安装

从 [v1 发布页](https://github.com/xlucien/tr3000-toggle-switch/releases/tag/v1) 下载 [TR3000-256MB-v1-ImmortalWrt-25.12-Toggle-Switch-v1.apk](https://github.com/xlucien/tr3000-toggle-switch/releases/download/v1/TR3000-256MB-v1-ImmortalWrt-25.12-Toggle-Switch-v1.apk)。将文件上传到路由器的 `/tmp`，通过 SSH 安装：

```sh
apk --no-network add --allow-untrusted /tmp/TR3000-256MB-v1-ImmortalWrt-25.12-Toggle-Switch-v1.apk
```

安装后刷新 LuCI，进入 **系统 → 按键控制**。

SHA-256：`bb060e89474398ccd7aa6954f60fe01011314496993891ef1f13d58a259afa5d`

## 源码与编译

[源码包](tr3000-toggle-v1-source.tar.gz)包含 OpenWrt 软件包 Makefile、LuCI 页面、控制脚本和配置文件。使用 [chasey-dev 的 ImmortalWrt 25.12 构建树](https://github.com/chasey-dev/immortalwrt-mt798x-rebase/tree/25.12)或从同一构建树生成的 mediatek/filogic SDK。固件构建使用的源码提交为 `0d8b624d6d33f7ba371086734201870839bef5de`。

在 Linux 或 WSL 中，准备好已配置的构建树和工具链。将源码包解压到构建树的 `package/utils/`，然后在构建树根目录执行：

```sh
tar -xzf /path/to/tr3000-toggle-v1-source.tar.gz -C package/utils
./scripts/feeds update -a
./scripts/feeds install -a
make menuconfig
```

在 `Utilities → tr3000-toggle` 中将软件包选为 `M`（单独生成 APK）或 `Y`（同时内置到固件）。保存后编译：

```sh
make defconfig
make package/utils/tr3000-toggle/compile -j"$(nproc)"
find bin/packages -name 'tr3000-toggle-*.apk'
```

GitHub 发布标签为 `v1`，APK 内部包版本为 `7`，可以从旧包版本 `6` 正常升级。

