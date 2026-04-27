# FFmpeg-Builds 新手阅读指南

## 一、项目是什么？

这是一个**自动化构建 FFmpeg 静态二进制文件**的项目。它通过 Docker 容器化构建系统，为 Windows 和 Linux 平台生成包含大量依赖的 FFmpeg 完整静态编译版本。

核心特点：
- **每日自动构建**：每天 UTC 12:00 通过 GitHub Actions 自动运行
- **跨平台**：支持 win64/win32/linux64/linuxarm64 等目标
- **高度模块化**：每个依赖库都有独立的构建脚本，可灵活组合
- **完全静态链接**：生成的可执行文件不依赖系统动态库

---

## 二、目录结构一览

```
FFmpeg-Builds/
├── build.sh              # 核心：执行 FFmpeg 构建
├── makeimage.sh          # 构建 Docker 镜像（包含所有依赖）
├── generate.sh           # 生成 Dockerfile（编排依赖构建顺序）
├── download.sh           # 预下载所有依赖源码
│
├── scripts.d/            # ★ 每个依赖库的构建脚本（核心）
│   ├── 10-mingw.sh       # 数字前缀 = 构建优先级
│   ├── 20-zlib.sh
│   ├── 45-fonts/         # 子目录 = 相关依赖分组
│   │   ├── 25-freetype.sh
│   │   └── 35-fontconfig.sh
│   ├── 47-vulkan/        # Vulkan 相关
│   ├── 50-aom.sh         # AV1 编码器
│   ├── 50-dav1d.sh
│   └── ...               # 100+ 个依赖
│
├── variants/             # 构建变体配置（授权类型 + 平台安装方式）
│   ├── win64-gpl.sh      # Windows 64位 + GPL 授权
│   ├── linux64-lgpl.sh   # Linux 64位 + LGPL 授权
│   ├── defaults-gpl.sh   # 默认 GPL 配置
│   └── windows-install-static.sh  # Windows 静态文件打包方式
│
├── addins/               # 附加选项
│   ├── 4.4.sh ~ 8.1.sh   # 选择 FFmpeg 版本分支
│   ├── debug.sh          # 保留调试符号
│   └── lto.sh            # 启用链接时优化（实验性）
│
├── images/               # Docker 基础镜像定义
│   ├── base/             # 通用基础环境
│   ├── base-win64/       # Windows 64位交叉编译环境
│   ├── base-linux64/     # Linux 64位编译环境
│   └── ...
│
├── util/                 # 工具脚本
│   ├── vars.sh           # 全局变量解析（target/variant/addins）
│   ├── run_stage.sh      # 在容器内执行单个构建阶段
│   └── dl_functions.sh   # 下载相关函数
│
├── patches/              # 针对某些依赖的补丁
├── .github/workflows/    # GitHub Actions CI/CD 配置
│   ├── build.yml         # 主构建流程
│   └── pr.yml            # PR 测试流程
└── artifacts/            # 构建输出目录（运行后生成）
```

---

## 三、核心概念

### 3.1 Target（目标平台）

| Target | 说明 |
|--------|------|
| `win64` | x86_64 Windows |
| `win32` | x86 Windows |
| `winarm64` | ARM64 Windows |
| `linux64` | x86_64 Linux (glibc>=2.28) |
| `linuxarm64` | ARM64 Linux |
| `linuxmips64` | MIPS64 Linux |
| `linuxppc64` | PowerPC64 Linux |
| `linuxriscv64` | RISC-V 64 Linux |

### 3.2 Variant（构建变体）

| Variant | 说明 |
|---------|------|
| `gpl` | 包含所有依赖（含 GPL 库如 libx264、libx265） |
| `lgpl` | 排除纯 GPL 库，仅保留 LGPL 兼容库 |
| `nonfree` | 在 GPL 基础上加入 fdk-aac（不可再分发） |
| `gpl-shared` | 同 GPL，但输出动态链接库版本 |
| `lgpl-shared` | 同 LGPL，但输出动态链接库版本 |
| `nonfree-shared` | 同 Nonfree，但输出动态链接库版本 |

### 3.3 Addins（附加选项）

| Addin | 说明 |
|-------|------|
| `4.4` ~ `8.1` | 使用对应 FFmpeg  release 分支（默认是 master） |
| `debug` | 不剥离调试符号，产物增大约 250MB |
| `lto` | 启用 -flto=auto 链接时优化（实验性，Windows 可能失败） |

---

## 四、构建流程详解

### 4.1 整体流程

```
makeimage.sh                    →  构建包含所有依赖的 Docker 镜像
    ├── download.sh             →     预下载所有依赖源码到缓存
    ├── generate.sh             →     生成 Dockerfile（解析依赖树）
    └── docker buildx build     →     实际构建镜像

build.sh                        →  在镜像内编译 FFmpeg
    ├── 克隆 FFmpeg 源码
    ├── ./configure（带上所有依赖的编译参数）
    ├── make -j$(nproc)
    └── 打包为 zip/tar.xz → artifacts/
```

### 4.2 关键脚本解析

#### `makeimage.sh` — 构建 Docker 镜像

1. 创建 buildx builder（优化并行度）
2. 构建基础镜像（`images/base` → `images/base-{target}`）
3. 运行 `download.sh` 预下载依赖
4. 运行 `generate.sh` 生成 Dockerfile
5. 执行 docker build 生成最终镜像

#### `generate.sh` — 生成 Dockerfile（最复杂的部分）

这是整个项目的**核心引擎**：

1. 遍历 `scripts.d/` 中所有脚本
2. 解析每个脚本的依赖关系（`ffbuild_depends()`）
3. 使用拓扑排序确定构建顺序
4. 为每个依赖生成独立的 Docker layer
5. 收集所有 `ffbuild_configure()` / `ffbuild_cflags()` 等输出
6. 最终生成完整的 FFmpeg 编译参数

#### `build.sh` — 编译 FFmpeg

1. 加载 variant 和 addins 配置
2. 在 Docker 容器内克隆 FFmpeg 源码
3. 执行 `./configure`（传入所有累积的参数）
4. 编译并安装
5. 打包产物到 `artifacts/`

### 4.3 依赖脚本结构 (`scripts.d/`)

每个 `.sh` 文件对应一个依赖库，文件名格式：`NN-name.sh`

**数字前缀**表示构建阶段（从小到大）：
- `10-`：工具链（mingw、交叉编译环境）
- `20-`：基础库（zlib、libiconv）
- `25-`：常用库（openssl、xz、gmp）
- `45-`：中型库（字体、X11、vulkan）
- `50-`：编解码库（aom、dav1d、x264 等）

**每个脚本需要实现的函数**：

```bash
# 可选：判断是否启用（根据目标平台/版本等）
ffbuild_enabled() {
    return 0  # 返回 0 启用，非 0 禁用
}

# 可选：声明依赖
ffbuild_depends() {
    echo base zlib
}

# 必需：构建逻辑
ffbuild_dockerbuild() {
    mkdir build && cd build
    meson --prefix="$FFBUILD_PREFIX" --cross-file=/cross.meson ..
    ninja -j$(nproc)
    DESTDIR="$FFBUILD_DESTDIR" ninja install
}

# 可选：为 FFmpeg configure 添加参数
ffbuild_configure() {
    echo --enable-libdav1d
}

# 可选：禁用时的参数
ffbuild_unconfigure() {
    echo --disable-libdav1d
}

# 可选：添加编译/链接标志
ffbuild_cflags() { echo "-I/path" }
ffbuild_ldflags() { echo "-L/path" }
ffbuild_libs() { echo "-ldav1d" }
```

**关键环境变量**：
- `$FFBUILD_PREFIX` — 安装前缀（如 `/ffbuild/prefix`）
- `$FFBUILD_DESTDIR` — 构建目标目录
- `$TARGET` — 当前目标平台（如 `win64`）

---

## 五、如何使用

### 5.1 前置条件

```bash
# 需要安装
- bash (Git Bash / WSL / Linux)
- Docker (支持 buildx)
```

### 5.2 构建步骤

```bash
# 步骤 1：构建 Docker 镜像（包含所有依赖）
./makeimage.sh win64 gpl

# 步骤 2：编译 FFmpeg
./build.sh win64 gpl

# 产物位置
artifacts/ffmpeg-<version>-win64-gpl.zip
```

### 5.3 常用组合

```bash
# Windows 64位，包含所有编解码器（含 x264/x265）
./makeimage.sh win64 gpl
./build.sh win64 gpl

# Windows 64位，使用 FFmpeg 7.1 分支 + 调试符号
./makeimage.sh win64 gpl 7.1 debug
./build.sh win64 gpl 7.1 debug

# Linux 64位，LGPL 版本（不含 GPL 库）
./makeimage.sh linux64 lgpl
./build.sh linux64 lgpl

# Windows ARM64
./makeimage.sh winarm64 gpl
./build.sh winarm64 gpl
```

### 5.4 快速构建（跳过缓存重建）

```bash
QUICKBUILD=1 ./makeimage.sh win64 gpl
```

### 5.5 保留构建目录（调试用）

```bash
NOCLEAN=1 ./makeimage.sh win64 gpl
```

---

## 六、进阶理解

### 6.1 依赖解析机制

`generate.sh` 中的依赖解析是项目的精髓：

```
入口脚本（最后一个）→ 递归解析依赖 → 拓扑排序 → 生成构建顺序
```

例如 `libass.sh` 依赖 `freetype`、`harfbuzz`、`fontconfig`，这些又各自有更底层的依赖。系统会自动解决依赖顺序。

### 6.2 Docker Layer 优化

每个依赖构建为独立的 Docker layer，利用缓存机制：
- 第一次构建：完整编译所有依赖（可能 1-2 小时）
- 后续构建：只重新编译变化的部分

### 6.3 跨平台交叉编译

- **Windows 构建**：使用 MinGW-w64 工具链在 Linux 上交叉编译
- **Linux 构建**：直接使用 RHEL/CentOS 8 兼容环境
- **ARM64 构建**：使用 QEMU 模拟或原生 ARM 构建器

### 6.4 版本控制机制

`ffbuild_ffver()` 函数将版本字符串映射为数字：
- `4.4` → `404`
- `7.1` → `701`
- `master` → `99999999`

依赖脚本可以用此判断兼容性：
```bash
ffbuild_enabled() {
    (( $(ffbuild_ffver) >= 404 )) || return -1  # 仅 FFmpeg 4.4+ 启用
}
```

---

## 七、常见问题

### Q：构建失败怎么办？

1. 检查 Docker 是否正常运行且有足够磁盘空间（建议 50GB+）
2. 使用 `NOCLEAN=1` 保留中间产物方便调试
3. 检查网络是否能访问所有依赖的源码仓库

### Q：如何添加新的依赖库？

1. 在 `scripts.d/` 创建 `NN-newlib.sh`
2. 实现 `ffbuild_dockerbuild()` 和 `ffbuild_configure()`
3. 如有依赖，实现 `ffbuild_depends()`
4. 运行 `./makeimage.sh` 测试

### Q：如何修改 FFmpeg 编译参数？

- 全局参数：修改 `variants/defaults-*.sh` 中的 `FF_CONFIGURE`
- 单个依赖：修改对应 `scripts.d/` 脚本中的 `ffbuild_configure()`

### Q：构建产物在哪里？

```
artifacts/
├── ffmpeg-<version>-win64-gpl.zip
├── ffmpeg-<version>-win64-gpl-7.1.zip
└── ...
```

---

## 八、学习路径建议

**入门阶段**：
1. 阅读本文档，理解整体架构
2. 阅读 `README.md` 了解基本用法
3. 尝试运行一次 `makeimage.sh` + `build.sh`

**理解阶段**：
1. 阅读 `scripts.d/50-dav1d.sh` — 一个简单的依赖脚本示例
2. 阅读 `variants/win64-gpl.sh` — 理解 variant 组合机制
3. 阅读 `util/vars.sh` — 理解参数解析逻辑

**深入阶段**：
1. 阅读 `generate.sh` — 理解 Dockerfile 生成和依赖解析
2. 阅读 `images/base-win64/Dockerfile` — 理解交叉编译环境搭建
3. 尝试添加一个新的依赖库

**进阶阶段**：
1. 阅读 `.github/workflows/build.yml` — 理解 CI/CD 流程
2. 研究 `patches/` 目录 — 了解如何修复依赖兼容性问题
3. 研究 `util/dl_functions.sh` — 理解源码下载缓存机制

---

## 九、关键文件速查表

| 文件 | 作用 | 新手是否需要读 |
|------|------|:---:|
| `README.md` | 项目说明 | ✓ |
| `build.sh` | 编译 FFmpeg | ✓ |
| `makeimage.sh` | 构建 Docker 镜像 | ✓ |
| `generate.sh` | 生成 Dockerfile（核心） | 后期 |
| `download.sh` | 预下载依赖 | 了解即可 |
| `util/vars.sh` | 参数解析 | ✓ |
| `util/run_stage.sh` | 执行构建阶段 | 后期 |
| `scripts.d/*.sh` | 依赖构建脚本 | ✓（挑几个看） |
| `variants/*.sh` | 变体配置 | ✓ |
| `addins/*.sh` | 附加选项 | 了解即可 |
| `images/*/Dockerfile` | Docker 镜像定义 | 后期 |
| `.github/workflows/build.yml` | CI/CD 流程 | 后期 |
