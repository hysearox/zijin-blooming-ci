# Zijin × Blooming × 官方 Android 14：构建与 ABI 校验

这个目录是给 GitHub Actions 用的最小构建包。目标不是马上产出可刷 ROM，
而是先回答一个决定后续路线的静态问题：

> 以 Blooming 5.4.292 为源码主干，只把内核的 UTS release 设为官方
> Android 14 的 `5.4.274-qgki-g07a0d7446d58`，官方 A14 的启动显示模块
> `vendor_boot/msm_drm.ko` 所需的 736 个符号版本是否全部存在且 CRC 一致？

## 当前构建做了什么

- 固定使用 `Diva-Room/Miku_kernel_xiaomi_modina` 的 `Blooming` 提交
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
