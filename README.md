# ZWRT 固件构建仓库 — ZTE G7615AV5

本仓库是**你自己的 ZWRT 固件自动化构建仓库**，只针对 **ZTE G7615AV5（zte_g7615av5）** 一种机型。

- 源码跟随上游 **`fxfall/ZWRT@next`**（ImmortalWrt 25.12 系 + ZTE ZX279133 平台），每次运行工作流时 `git clone` 最新代码，不再跟随 vhu231 分支。
- 包清单与根文件系统叠加层（overlay）**照搬**你的另一个编译仓库 `liayme/ZWRT-G7615AV5`（vhu231 定制版）：iStore / AdGuardHome / SmartDNS / Samba4+vsftpd+CIFS / Diskman / Filetransfer / ZTE-Audit / UPNP / DDNS / RAMFREE / ZRAM / DIAG / TTYD / USB_STORAGE，外加 ZWRT 平台核心（`luci-app-zte-iptv` / `luci-app-prism` / `luci-app-flowproxy` / `luci-app-fwupdate`）与 **`kmod-mtd-rw`**。
- 编译产物（含自建 **kmod 软件源**）自动发布到本仓库的 **GitHub Releases** 与 **GitHub Pages**。

## 目录结构

```text
liayme-zwrt-g7615av5/
├── configs/
│   └── g7615av5.config          # 机型与软件包配置（唯一机型，包清单照搬 vhu231 定制版）
├── files/                       # 根文件系统叠加层（调优 / nftables / 语言包）
├── files-full/                  # Full 版专用叠加（FTTR master / DNS 链路 / 审计脚本 / mgmt vid）
└── .github/
    └── workflows/
        └── build-zwrt.yml       # 自动编译（ccache 加速）并发布 Releases + kmod 源
```

> `files/` 与 `files-full/` 在工作流里被合并（后者优先覆盖前者）后放入源码树 `zwrt/files/`，
> 语义与 vhu231 定制版的 `zwrt_stage_overlay files files-full` 一致，并额外确保 `/usr/bin/*.sh` 有执行位。

## 如何触发编译

仓库 **Actions** → 左侧 **Build ZWRT G7615AV5 (fxfall/ZWRT@next)** → **Run workflow**，三个输入：

| 输入 | 默认 | 说明 |
|---|---|---|
| `config_file` | `configs/g7615av5.config` | 配置文件路径（当前仅此一个，不要改） |
| `enable_ccache` | ✅ | 启用 ccache + dl 双缓存。首次建缓存（约 45–90 分钟），之后同步上游或增删插件通常 15–25 分钟 |
| `all_kmods` | ✅ | **勾选后**在 `.config` 追加 `CONFIG_ALL_KMODS=y`：所有内核模块编译为 `m` 而**不**打入固件镜像，并与当次固件**共享同一签名密钥与 vermagic**；产物里附带 `zwrt-kmods-packages.tar.zst` 与 GitHub Pages 上的 kmod 源 |

## 构建产物（GitHub Releases）

- `zwrt-zte-zx279133-zte_g7615av5-squashfs-sysupgrade.bin` — 主固件（1 MiB SquashFS XZ）
- `zwrt-zte-zx279133-zte_g7615av5-initramfs.itb` — 过渡内存镜像（救砖用，因配置开了 `CONFIG_TARGET_ROOTFS_INITRAMFS=y`）
- `zwrt-zte-zx279133-zte_g7615av5.manifest` — 包清单
- `zwrt-kmods-packages.tar.zst` — **kmod 软件源**（`all_kmods` 勾选时产出；解压得 `packages/`，含索引与全部 `kmod-*.apk`）
- `SHA256SUMS.txt`

## 自建专属 kmod 软件源（本仓库的核心用途）

勾选 `all_kmods` 后，Release 里的 `zwrt-kmods-packages.tar.zst` 与 GitHub Pages 都会提供一套与**当次固件完全匹配**（同签名密钥 + 同 vermagic）的内核模块，可直接 `apk add` 安装。

### 一次性启用 GitHub Pages（只做一次）

1. 本仓库 **Settings → Pages → Source** 选择 **Deploy from a branch** → 分支 **`gh-pages`**、目录 `/ (root)` → Save。
   （工作流每次构建会自动把最新 `packages/` 推到 `gh-pages` 分支。）

### 在路由器上配置源

```sh
# 写入自定义源（把仓库名换成你自己的）
echo 'https://liayme.github.io/liayme-zwrt-g7615av5/packages/packages.adb' > /etc/apk/repositories.d/customfeeds.list

# 刷新索引并安装需要的内核模块
apk update
apk add kmod-mtd-rw
```

> 也可手动从 Release 解压 `zwrt-kmods-packages.tar.zst` 到任意 HTTP 目录使用，URL 指向该目录下的 `packages/packages.adb`。

> **注意**：`all_kmods` 会把所有 `kmod-*` 编成 `m`（不进镜像）。若某次构建后你发现开机/上网异常（例如平台关键模块缺失），先**取消勾选 `all_kmods` 重编一版**（得到自包含固件）来排查；`apk add kmod-mtd-rw` 这类普通模块不受影响。

## 注意事项

- **不写 `CONFIG_ALL_KMODS` 进配置文件**：由工作流输入 `all_kmods` 控制，避免误把平台关键模块编成 `m`。
- `CONFIG_DEVEL=y` 与 `CONFIG_CCACHE=y` 必须成对出现（`CCACHE` 挂在 `if DEVEL` 下，漏写会被 `make defconfig` 静默清掉）。
- 需要新增/删除软件包：改 `configs/g7615av5.config`（`CONFIG_PACKAGE_<包名>=y` / `# CONFIG_PACKAGE_<包名> is not set`），commit 后重新 Run workflow。
- 需要自定义文件：放进 `files/` 或 `files-full/` 对应路径，commit 后重新 Run workflow。

## 上游与本地参考

- 上游源码：`https://github.com/fxfall/ZWRT`（分支 `next`）
- 教程原文：`https://github.com/fxfall/ZWRT/issues/269`
- 包清单来源：`https://github.com/liayme/ZWRT-G7615AV5`（vhu231 定制版，仅作初始照搬，之后不再跟随）
