# Zijin × Blooming × 官方 Android 14：构建与 ABI 校验

这个目录是给 GitHub Actions 用的最小构建包。目标不是马上产出可刷 ROM，
而是先回答一个决定后续路线的静态问题：

> 以 Blooming 5.4.292 为源码主干，只把内核的 UTS release 设为官方
> Android 14 的 `5.4.274-qgki-g07a0d7446d58`，官方 A14 的启动显示模块
> `vendor_boot/msm_drm.ko` 所需的 736 个符号版本是否全部存在且 CRC 一致？

## 当前构建做了什么

- 固定使用 `hysearox/Miku_kernel_xiaomi_modina`（fork）的 `Blooming` 提交
  `8096b7f67029e88ebab416cbd882416090c475bc`。
- 用 `gki_defconfig -> lahaina_GKI.config (=m 改 =y) -> lahaina_QGKI.config
  -> zijin_QGKI.config` 重新生成目标配置，而不是直接信任树里可能过时的
  `lahaina-qgki_defconfig`。
- 使用官方 A14 同款 Android Clang `r383902b1`/clang 11.0.2 镜像。
- 只改运行所需配置：精确 release、关闭 git localversion、开启与 stock
  相同的 MODVERSIONS/SMP/preempt 等 ABI 选项，并把内建 cmdline 恢复为
  stock A14 的 `ramoops_memreserve=4M`。
- 应用一个仅影响 `scripts/mkcompile_h` 的小补丁，让 `uname -v` 的 builder、
  时间戳、编译器与 f2fs suffix 与官方 A14 镜像一致；它不改动任何硬件驱动。
- 编译 `Image.gz`，收集 `Module.symvers`，与从 `kernel-zijin` 分支的
  stock A14 `Image` 和模块里提取的 `__versions` 表比较。
- 不修改设备，不生成或刷写 boot/vendor_boot。

## 首次构建结果与第二轮的改动

2026-12-25 的第一次成功构建（run 51799720855）得到：

- `make kernelrelease`：`5.4.274-qgki-g07a0d7446d58`，与官方 A14 一致
- `Module.symvers`：13415 个导出符号
- 官方 `msm_drm.ko`：736 个版本符号中 261 个 CRC 相同、475 个不同
- 其它抽查的 stock 模块（触摸、充电、指纹、Wi-Fi、NFC、音频）也有 CRC 不匹配

因此不能依赖 stock 的 `msm_drm.ko` 等模块加载。不过 Blooming 的
`techpack/display` 由独立 `lahainadisp.conf` 打开，**已经编进 Image 本体**：
`System.map` 可见 `msm_drm_register`、`sde_kms_init`、`mi_disp_register_client`
等符号和 display initcall。这个做法与 Mi 11 参考内核把 stock 模块实现编入
Image.gz 相同。因此本轮已把触摸、指纹、充电、Wi-Fi、蓝牙、红外和闪光灯
等目标外设也从 `=m` 改为 `=y`，降低对任何 stock `.ko` 的依赖。

`stock-abi-report.txt` 的 `msm_drm` FAIL 仍然是真实的静态事实，但只说明
“stock 显示模块不能加载”，不再直接等于“这个 Image 不能显示”。

第二次构建（run 51804823998）把 `QCA_CLD_WLAN` 从模块改成内建后，在
`drivers/staging/qcacld-3.0/core/hdd/src/wlan_hdd_main.c` 碰到一个
`-Wunused-function` 被 `-Werror` 提升为错误（
`wlan_hdd_state_ctrl_param_create`，resident-driver 路径不调用它）。
后续的大批 “LLVM ERROR ... Broken pipe” 是 make 已经失败后的级联噪声。
构建脚本现在给 Kbuild 传入 `KCFLAGS=-Wno-error`；真正的编译错误仍会失败。

第三次构建（run 51807800065）已编译到最终 `LTO vmlinux.o` 链接阶段，但
`QCA_CLD_WLAN=y` 与 Blooming 树里已有的 IPA / cfg80211 实现发生重复符号：
`ipa_is_ready` 和 `nl80211hdr_put`。因此 qcacld Wi-Fi 驱动必须保持 `=m`，
不能像触摸/充电/指纹一样直接编入 Image。此轮改回 `CONFIG_QCA_CLD_WLAN=m`；
首次点亮测试先不依赖 Wi-Fi，之后单独编译并打包该模块。

第四次构建（run 51809782226）已经完成绝大多数对象的 LTO 和 `vmlinux.o`
modpost，但在最终 `.tmp_vmlinux.kallsyms1` 链接处缺少
`syna_tcm_bus_init` / `syna_tcm_bus_exit`。原因是 `synaptics_tcm/Kconfig`
与 `synaptics_s3908p/Kconfig` 重复定义了 `TOUCHSCREEN_SYNAPTICS_TCM_SPI`
等符号：把 S3908P core 设为内建后，olddefconfig 把 SPI 这个重复符号清成
未启用，`synaptics_tcm_spi.c` 因而没有参与链接。

`patches/0002-synaptics-s3908p-link-bus-with-core.patch` 在 S3908P 的
Makefile 中处理这个重复符号边界：当 SPI 符号不可用而 TCM_CORE 已启用时，
把同一目录的 `synaptics_tcm_spi.o` 一并链接。它不改变与模块方式对应的
正常路径，也不修改触摸协议代码。

## 第六轮：把音频和相机直接编入 Image

`build_modules=true` 的 run 51826043542 已成功编出 78 个模块，其中包含
完整的音频模块集合和 `camera.ko`。但 Magisk 的 post-fs-data 约在启动
30 秒执行，而 vendor init 在约 3.8 秒就尝试加载音频模块，因此通过 Magisk
模块脚本补加载的时机偏晚，压缩包安装也不顺利。

`patches/0003-build-audio-camera-in-tree.patch` 把：

- `techpack/audio/config/lahainaauto.conf` 的音频组件由 `=m` 改为 `=y`
- `techpack/camera/config/lahainacamera.conf` 和 `yupikcamera.conf` 的
  `CONFIG_SPECTRA_CAMERA` 由 `=m` 改为 `=y`

这样下一轮只构建 `Image`（`build_modules=false`），音频与相机驱动会在
内核启动阶段直接注册，不依赖任何 stock `.ko` 或 Magisk 模块加载脚本。
WLAN 仍保持 `=m`（它编入 Image 会产生重复符号）。USB 和电量显示在刷入
这个内建音频/相机的 Image 后已经恢复正常。

## 第七轮：修正音频功放选择和震感

run 51834232406 的 Image 刷入后，USB、电量显示和相机恢复正常，ADSP 也
能成功启动，但声音和震动仍不行。日志给出两个具体原因：

- `lahaina-asoc-snd ... ASoC: failed to init link PRI_MI2S_RX: -517`
  说明扬声器功放的 codec 没注册。`techpack/audio/asoc/codecs/Kbuild` 只有在
  `TARGET_PRODUCT` 为 `zijin` 或 `mona` 时才加入 `aw88263s/` 目录；之前
  没有传这个变量，所以虽然 `CONFIG_SND_SOC_AW88263S=y`，`aw882xx` 驱动
  根本没被编进来。构建脚本现在导出并以 make 参数传入 `TARGET_PRODUCT=zijin`。
- `/sys/class/leds/vibrator` 被旧 `LEDS_QPNP_VIBRATOR_LDO` 驱动占用，
  init 写 `trigger transient` 报 `Invalid argument`。官方 A14 配置明确关闭
  这个选项，由 `INPUT_AW862XX_HAPTIC` 自己注册 vibrator LED class。构建脚本
  现在强制生成 `# CONFIG_LEDS_QPNP_VIBRATOR_LDO is not set`，并校验该结果。

手机日志中的 Awinic 驱动已成功探测到 `aw86224_5`，并成功从
`/vendor/firmware/aw8622x_haptic.bin` 加载 RAM 固件；不是固件缺失。

## 第八轮：跳过官方 A14 下失效的旧 MI2S 描述，并把触觉 LED 命名为 vibrator

刷入 run 12 后 `/proc/asound/cards` 仍是 `no soundcards`，`dmesg` 显示：

- `aw882xx 2032 detected`（两颗功放均已 probe 成功）
- `msm-dai-q6-mi2s ... probe failed with error -22`（六个 MI2S 设备全部失败）
- `ASoC: failed to init link PRI_MI2S_RX: -517` 一直无法恢复
- `/sys/class/leds` 只有 `awinic_vibrator`，没有官方 HAL 需要的
  `/sys/class/leds/vibrator`

官方 A14 DTB 将旧属性 `qcom,msm-mi2s-lines` 拆成了
`qcom,msm-mi2s-rx-lines` 与 `qcom,msm-mi2s-tx-lines`，并且节点名不再带
`rx/tx`。Zijin 实际的扬声器走 AW882XX TDM、麦克风走 CDC DMA，所以
`patches/0004-zijin-skip-mi2s-and-name-vibrator-led.patch` 暂时在
`TARGET_PRODUCT=zijin` 时跳过 legacy MI2S link，避免它拖住整张声卡；
同时把 Awinic 的 LED class 从 `awinic_vibrator` 改名为官方 HAL 使用的
`vibrator`。若后续需要恢复 MI2S，应从 Mi 11 5.4.302 分支移植 rx/tx-lines
解析和双方向 DAI 重构，而不是继续用旧的 `sd_lines` 结构。

## 第九轮：qcacld 的 WCNSS_qcom_cfg.ini 路径

用 run9 的 `wlan.ko` 手动 `insmod` 后模块能加载，但 qcacld 报：

```text
wlan: Loading driver v2.0.8.34Z +PANIC_ON_BUG
ueventd: firmware: could not find firmware for wlan/qca_cld/WCNSS_qcom_cfg.ini
icnss2: Driver probe failed: -1
```

设备上实际文件布局：

- `/vendor/firmware/wlan/qca_cld/WCNSS_qcom_cfg.ini` 是**指向不存在目标**的旧符号链接
- qca6750 的有效文件是 `/vendor/firmware/wlan/qca_cld/qca6750/WCNSS_qcom_cfg.ini`
  → `/vendor/etc/wifi/qca6750/WCNSS_qcom_cfg.ini`
- `/vendor/firmware/wlan/qca_cld/qca6750/wlan_mac.bin`
  → `/mnt/vendor/persist/wlan/wlan_mac.bin`

Blooming 默认把 qcacld 模块命名为 `wlan`（`MODNAME=wlan`），所以 `PREFIX`
为空，仍找旧的 `wlan/qca_cld/WCNSS_qcom_cfg.ini`。官方按 qca6750 的目录前缀
布局。`patches/0005-qcacld-use-qca6750-config-path.patch` 把 `WLAN_INI_FILE` 和
`WLAN_MAC_FILE` 改为 `wlan/qca_cld/qca6750/...`。

为了拿新模块，本次 push 自动把 `BUILD_MODULES` 设为 1；`build.sh` 在打包前用
`llvm-strip --strip-debug` 处理 `.ko`，避免 694MB 的调试版 wlan.ko。

后续还需要解决开机自动加载 wlan（目前 stock vendor init 在 ~32s 尝试加载的
`qca_cld3_wlan` 仍因 CRC 不匹配失败），手动 insmod 只用于验证路径修复。

## 第十轮：把 qcacld WLAN 直接编入 Image

新的 stripped `wlan.ko`（14.98MB，482 个 CRC 全部匹配）在设备上手动加载后
Wi-Fi 工作正常。为了不再依赖模块加载脚本，现在尝试把 `QCA_CLD_WLAN` 改成
`=y` 直接内建。上次内建（run 51807800065）只差两个链接冲突：

- qcacld 的 `components/ipa/.../wlan_ipa_obj_mgmt_api.c` 定义了全局
  `ipa_is_ready`，与 `drivers/platform/msm/ipa_fmwk/ipa_fmwk.c` 冲突。
  `0006` 把 qcacld 内部实现及其调用改名为 `wlan_ipa_is_ready`，并让
  `qca-wifi-host-cmn` 的两个入口继续调用这个内部实现。
- `qca-wifi-host-cmn/utils/nlink/src/wlan_nlink_srv.c` 定义了全局
  `nl80211hdr_put`，与 `net/wireless/nl80211.c` 冲突；改名为
  `wlan_nl80211hdr_put`（只在 WLAN 内部使用）。

`build.sh` 里 `QCA_CLD_WLAN` 改为 `--enable` 并在 olddefconfig 后检查
`CONFIG_QCA_CLD_WLAN=y`；本轮再次使用 `build_modules=false`，只要 Image。
如果内建版 Wi-Fi probe 正常，就不再需要 `zijin_wlan_autoload` Magisk 模块。

## 运行

1. 新建一个 GitHub 仓库（private 或 public 均可）。
2. 把本目录的全部内容上传到仓库根目录，**保留隐藏的 `.github/` 目录**。
3. 打开仓库的 **Actions → Build Blooming A14-ABI candidate → Run workflow**。
4. 第一次保持 `build_modules=false`（只需 Image.gz、Module.symvers 和 ABI
   报告；Blooming 自带模块不是这一步的测试对象）。
5. 构建通常需要几十分钟。完成后下载 `zijin-blooming-<运行号>` artifact，
   重点看 `stock-abi-report.txt`、`stock-abi-report.json` 和 `build.log`。

如果失败，也请下载 `zijin-blooming-failure-<运行号>`，里面是完整编译日志
和失败时的 `.config`。

## 结果怎么读

`stock-abi-report.txt` 会列出每个已采集 stock 模块的：

- `vermagic` 是否与目标 release 相同；
- `__versions` 中需要的符号有多少个在本次 `Module.symvers` 中 CRC 完全一致；
- 哪些符号缺失，或 CRC 不一致。

第一项最关键是 `boot/msm_drm.ko`。它是官方 `vendor_boot` 第一阶段加载的
显示驱动。如果它有缺失或 CRC 不一致的符号，就不能期待 stock vendor_boot
可以直接启动；需要先补接口/调整基线。其它 `vendor/` 模块用于了解后续的
触摸、充电、Wi-Fi、指纹等模块兼容性，它们不在启动的第一瞬间全部加载。

该结果是静态的必要条件检查，不等于“已经能开机”。最终仍需要在官方 A14
底包上刷入只替换 kernel payload 的测试 boot 并验证。

## 数据来源

- `data/stock_a14_modules.json`：从公开的 Civi 1S PixelOS 设备仓库
  `mseoje05-cell/civi1s` 的 `kernel-zijin` 分支所存档的 stock A14 模块
  提取；共先纳入 12 个代表模块，其中 `msm_drm` 来自 vendor_boot。
- `data/stock_a14.config`：从同一分支的 stock A14 `Image` 内嵌
  `IKCONFIG` 解出，用于对照（构建脚本不直接替换成它）。

这些都是第三方搬运的 stock 文件，最终仍应以官方
`OS1.0.12.0.ULPCNXM` 包中的对应文件逐字节/哈希核对。
