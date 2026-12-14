# RustDesk 桌面端编译指南（WSL2 / Ubuntu 20.04）

## 项目概述

RustDesk 是用 Rust 编写的远程桌面软件。桌面端在 `G:\project\deskcontrol\rustdesk`（Windows）下开发，通过 WSL2 Ubuntu-20.04 环境编译 Linux 版本。

---

## 前置条件

### 1. WSL2 + Ubuntu 20.04
- 在 Windows 上安装 WSL2 和 Ubuntu-20.04
- 确保 WSL2 有网络访问（GitHub/Gitee 可达）

### 2. Rust 工具链
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env
rustup component add rustfmt  # scrap crate 的 build.rs 需要 rustfmt
```
- 安装路径：`/root/.cargo/`（rustup 软链接 cargo/rustc 到 rustup）

### 3. 系统依赖
```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential cmake pkg-config \
  libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev \
  nasm \
  libxcb-randr0-dev \
  libgtk-3-dev libx11-dev libxfixes-dev libxtst-dev \
  libpulse-dev libdbus-1-dev \
  libssl-dev \
  zip unzip
```

---

## 依赖库安装（vcpkg）

### 1. 克隆 vcpkg（Gitee 镜像）
```bash
cd /opt
git clone https://gitee.com/mirrors/vcpkg.git vcpkg
cd /opt/vcpkg
./bootstrap-vcpkg.sh
```
- vcpkg 路径：`/opt/vcpkg`
- 设置环境变量：`export VCPKG_ROOT=/opt/vcpkg`

### 2. 安装 RustDesk 所需的 vcpkg 包
```bash
export VCPKG_ROOT=/opt/vcpkg
export PATH="$VCPKG_ROOT:$PATH"

cd /opt/vcpkg
./vcpkg install opus:x64-linux
./vcpkg install libvpx:x64-linux
./vcpkg install libyuv:x64-linux
./vcpkg install libjpeg-turbo:x64-linux
```
- 安装路径：`/opt/vcpkg/installed/x64-linux/`
  - 头文件：`/opt/vcpkg/installed/x64-linux/include/`
  - 库文件：`/opt/vcpkg/installed/x64-linux/lib/`

### 3. aom (AV1 Codec) — 需要 3.x 版本

RustDesk 的 `libs/scrap` crate 依赖 aom 3.x 的 API，但系统 Ubuntu 20.04 只提供 aom 1.0.0。需要从源码编译 aom 3.x：

```bash
# 从 Gitee 克隆 aom 源码
cd /tmp
git clone --depth 1 https://gitee.com/umu618/aom.git aom-src
cd /tmp/aom-src
mkdir -p build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/opt/aom
make -j4
make install
```

安装后复制到 vcpkg 目录（让 RustDesk 的 build.rs 能找到）：
```bash
# 复制头文件
rm -rf /opt/vcpkg/installed/x64-linux/include/aom
cp -r /opt/aom/include/aom /opt/vcpkg/installed/x64-linux/include/aom

# 复制库文件
cp /opt/aom/lib/libaom.a /opt/vcpkg/installed/x64-linux/lib/libaom.a
```
- aom 安装路径：`/opt/aom/`
- aom 头文件：`/opt/aom/include/aom/`
- aom 库文件：`/opt/aom/lib/libaom.a`

---

## 代码修改（aom 3.x 兼容）

`libs/scrap/src/common/aom.rs` 需要以下修改以适配 aom 3.x API：

1. **`aom_codec_control` → `aom_codec_control_`**（bindgen 生成的函数名带下划线）
   ```rust
   // 原：call_aom_allow_err!(aom_codec_control($ctx, $av1e as i32, $arg));
   // 改：call_aom_allow_err!(aom_codec_control_($ctx, $av1e as i32, $arg));
   ```

2. **`aom_codec_dec_cfg_t` 新增 `cfg` 字段**（aom 3.x 新增 `cfg_options_t` 成员）
   ```rust
   let cfg = aom_codec_dec_cfg_t {
       threads: codec_thread_num(64) as _,
       w: 0,
       h: 0,
       allow_lowbitdepth: 1,
       cfg: unsafe { std::mem::zeroed() },
   };
   ```

3. **注释掉 aom 3.x 头文件中不存在的控制常量**
   - `AV1E_SET_ENABLE_RECT_PARTITIONS`
   - `AV1E_SET_ENABLE_SMOOTH_INTERINTRA`
   - `AV1E_SET_ENABLE_TX64`
   - `AV1E_SET_MAX_REFERENCE_FRAMES`
   - `AV1E_SET_ENABLE_MASKED_COMP`
   - `AV1E_SET_ENABLE_PAETH_INTRA`

4. **`AOM_USAGE_REALTIME` → `1`**（bindgen 未暴露该宏）

5. **`aom_ffi.h` 包含 `aom_external_partition.h`**（aom 3.x 有此头文件）

---

## 编译命令

```bash
cd /mnt/g/project/deskcontrol/rustdesk
source /root/.cargo/env
export VCPKG_ROOT=/opt/vcpkg
export PATH=/opt/vcpkg:/root/.cargo/bin:/usr/bin:/bin
cargo build          # Debug 版本
cargo build --release  # Release 版本
```

编译产物：
- Debug：`target/debug/rustdesk`
- Release：`target/release/rustdesk`
- 共享库：`target/debug/deps/liblibrustdesk.so`

---

## 桌面端代码修改（受信设备自动接受）

### 1. `src/hbb_common/config.rs` — `PeerConfig`
- 新增 `is_cm_approved()` 和 `set_cm_approved()` 方法
- 通过 `options` HashMap 存储 `"approved": "true"` 标记

### 2. `src/server/connection.rs` — `force_accept_dialog()`
- 当对端已批准（`is_cm_approved()` 返回 true）时，自动授权连接，跳过手动确认对话框

---

## 目录结构速查

| 路径 | 说明 |
|------|------|
| `/opt/vcpkg` | vcpkg 包管理器 |
| `/opt/vcpkg/installed/x64-linux/` | 已安装的依赖库 |
| `/opt/aom/` | aom 3.x 编译安装目录 |
| `/opt/vcpkg/installed/x64-linux/include/aom/` | aom 头文件（复制自 /opt/aom） |
| `/opt/vcpkg/installed/x64-linux/lib/libaom.a` | aom 静态库（复制自 /opt/aom） |
| `/root/.cargo/` | Rust 工具链 |
| `/mnt/g/project/deskcontrol/rustdesk/` | RustDesk 源码目录 |

---

## 常见问题

### 1. `cannot find -lxcb-randr`
```bash
sudo apt-get install libxcb-randr0-dev
```

### 2. `rustfmt is not installed`
```bash
rustup component add rustfmt
```

### 3. `Couldn't find VCPKG_ROOT`
```bash
export VCPKG_ROOT=/opt/vcpkg
```

### 4. aom 头文件版本不匹配
确保 `/opt/vcpkg/installed/x64-linux/include/aom/` 下是 aom 3.x 的头文件（包含 `aom_external_partition.h`），不是系统 Ubuntu 20.04 自带的 1.0.0 版本。
