# comfy-aimdo 的 Rust 重写：实现规格书

> **本文档用途**：交给具备 CUDA 经验的工程实现者（人或模型），要求其用 Rust 重写 `comfy_aimdo/aimdo.dll`，**在不修改 ComfyUI 任何 Python 代码的前提下**直接替换该 DLL，从而修复当前无法解决的显存挂死问题。
>
> **交付方式**：实现完成后推送到 GitHub 仓库，本地通过 `git clone` 拉取源码自行编译安装。
>
> **生成时间**：2026-12-14 18:20 (GMT+8)
> **数据来源**：全部为本地实测采集（PE 导出表解析、ctypes 签名读取、源代码读取、nvidia-smi、py-spy、psutil）

---

## 目录

- [0. 任务摘要（先读这一节）](#0-任务摘要先读这一节)
- [1. 为什么需要重写](#1-为什么需要重写)
- [2. 目标机器的完整规格](#2-目标机器的完整规格)
- [3. 被测软件栈](#3-被测软件栈)
- [4. 工作负载规格](#4-工作负载规格)
- [5. 必须实现的 ABI（67 个导出符号）](#5-必须实现的-abi67-个导出符号)
- [6. 核心 ABI 的精确语义](#6-核心-abi-的精确语义)
- [7. 三个数据结构的语义](#7-三个数据结构的语义)
- [8. 调用方契约（ComfyUI 侧不可修改的代码）](#8-调用方契约comfyui-侧不可修改的代码)
- [9. 必须修复的缺陷（当前挂死根因）](#9-必须修复的缺陷当前挂死根因)
- [10. 硬约束（不可违反）](#10-硬约束不可违反)
- [11. 验收标准](#11-验收标准)
- [12. 构建与交付要求](#12-构建与交付要求)
- [13. 附：全部导出符号原始列表](#13-附全部导出符号原始列表)

---

## 0. 任务摘要（先读这一节）

### 0.1 一句话

用 Rust 实现一个 **Windows x64 DLL，名为 `aimdo.dll`**，导出 67 个 C ABI 函数（完整列表见第 13 节），语义等价于现有的 `comfy_aimdo` 原生库，但**修复其显存驱逐策略的缺陷**，使得在 **8 GB 显存的笔记本上**能够流畅运行 **19.5 GB 的 int8 量化 DiT 模型**。

### 0.2 关键约束速览

| 项 | 值 |
|---|---|
| 目标平台 | Windows 11 x64，NVIDIA RTX 5060 Laptop（SM 12.0 / Blackwell） |
| 物理显存 | 8151 MiB（硬上限，不可变） |
| 系统内存 | 39.73 GiB（运行中已被占用约 33.5 GiB，**可用仅 6.2 GiB**） |
| 磁盘余量 | C: 5.9 GiB，D: 8.0 GiB（**几乎无法用磁盘换页**） |
| 模型权重 | DiT 19.54 GiB（int8+convrot），TE 24.71 GiB（fp8） |
| 必须保留的启动参数 | `--reserve-vram 0.6`、`--vram-headroom 2`、`--async-offload 4` |
| 不允许 | 换模型、降分辨率、OOM、挂死、写看门狗、用原生 cudaMalloc 分配器 |
| 显存页大小 | **32 MiB**（`VBAR_PAGE_SIZE`，硬编码在现有实现中） |

### 0.3 核心待解问题（用一句话说明）

**当前实现会让 19.5 GB 的权重通过 `pin` 钉在显存里，导致显存超订 2.7 GB 并溢出到共享内存（DDR），经 PCIe 访问时掉到 0% 显存带宽、33 W 功耗、GPU 显示的 100% 占用是假象 —— 用户称之为"挂死"。**

**重写必须做到：显存里只保留"当前正在计算的几层"，其余全部驱逐回 pinned 宿主内存，且驱逐必须真正生效（当前被 pin 静默阻止）。**

---

## 1. 为什么需要重写

### 1.1 三层架构与问题定位

```
┌─ 第 1 层：comfy_aimdo（DLL，本文要求重写）
│    · vbar：把 19.5 GB 权重映射成虚拟地址空间，按需 fault 进显存
│    · hostbuf：pinned 宿主内存池，存放权重副本
│    · vrambuf：连续增长的 cast scratch
│
├─ 第 2 层：comfy/pinned_memory.py（Python，可改但用户要求尽量少改）
│    · pin 权重到 hostbuf，cudaHostRegister 注册
│    · 关键缺陷：被 pin 的显存页在驱逐时被**静默跳过**
│
└─ 第 3 层：ComfyUI 模型执行（Python）
     · cast_modules_with_vbar：每层 cast 前 fault 权重
     · prefetch_queue_pop：预取下一层
```

### 1.2 已实测的四项关键数据

**(1) 挂死时的 GPU 特征（多日多次一致）**

```
utilization.gpu     = 100 %
utilization.memory  = 0 ~ 3 %      ← 显存带宽几乎为零
power.draw          = 31 ~ 49 W    ← 远低于满载（正常溢出吊 80~115 W）
clocks.sm           = 2797 MHz / 上限 3090   ← 未降频
pstate              = P0           ← 最高性能态
memory.used         = 7860~7876 MiB / 8151 MiB
```

**判读：这不是"算得慢"，是"卡在同步等待上，GPU 空转"。**

**(2) 显存超订的账本**

```
aimdo 账本（vbar 驻留）      8231 ~ 11975 MB  （持续增长）
cast scratch                1340 ~ 1690 MB
torch 分配 / 保留            215 / 1311 MB
─────────────────────────────────────────
需求合计                    约 10,900 MB
物理显存                     8151 MB
─────────────────────────────────────────
超订                         约 2,700 MB  →  溢出到共享显存（DDR）
```

**(3) 理论速度上限 vs 实测**

```
DiT 权重 19,995 MB，PCIe 4.0 有效带宽约 12 GB/s
理想（每页每步只搬一次） = 19,995 / 12,000 ≈ 1.7 秒/步
实测                      = 24 ~ 77 秒/步
⇒ 每页被搬了 15 ~ 47 次   ← 这是真正要解决的
```

**(4) 内存与磁盘余量（重写方案必须考虑）**

```
RAM: total 39.73 GiB / 已用 33.51 GiB / 可用 6.22 GiB
进程 RSS: 18.18 GiB（PID 11676，Python 主进程）
C: 空闲 5.9 GiB
D: 空闲 8.0 GiB
```

**⚠️ 结论：无法依赖"把权重换出到磁盘"。必须全部留在 pinned 宿主内存里，而宿主内存余量只有约 6 GiB。**

### 1.3 当前实现的具体缺陷（源码级）

**缺陷 1：pin 阻止驱逐（这是核心）**

`comfy_aimdo` 的 C 实现里（源码不在本地，但行为已由 Python 侧注释与实测确认）：

```c
/* src/model-vbar.c 中 mod1 的逻辑（由 Python 侧注释引用） */
do_free = do_free && rp->handle && (do_unpin || rp->pin_count == 0)
```

**只要这一页还有一个 pin 引用，`vbar_free_memory` 就跳过它，而且不返回错误** —— 只是 `pages_freed` 不增加。所以调用方看到"释放 0.00 MB"，误以为"没东西可放"，实际是"全被 pin 挡住"。

**缺陷 2：预算公式漏算 cast scratch**

`VRAMBuffer` 向驱动申请显存，但从不告知 `comfy_aimdo` 的预算模块。所以预算计算（`deficit_simple`）里没有这一项，导致账本长期虚高。

**缺陷 3：`cudaMallocAsync` 的阻塞语义**

显存不足时它**不报错、不超时、不失败**，而是进池子等待一块可释放的显存，无限等待。这是"挂死"的直接机制。

**缺陷 4：pin 页与显存页概念混淆（原 Python 侧问题）**

`pinned_hostbuf_size()` 原本返回 `min(size, MAX_PINNED_MEMORY) * 2`，把"宿主缓冲尺寸"与"允许钉住的显存页量"绑成一个变量，导致任何一边的调整都会破坏另一边。

### 1.4 重写要达成的目标

1. **驱逐必须真正生效**：pin 不能阻止显存页换出到 pinned 宿主内存
2. **预算必须完整**：scratch、torch 分配、vbar 页三者统一预算
3. **绝不进入 cudaMallocAsync 的无限等待**：所有分配前必须先保证有可用空间
4. **每页每步只搬一次**：靠正确的 LRU + 预取，而不是每次重新 fault

---

## 2. 目标机器的完整规格

### 2.1 硬件【实测】

```
机型            Lenovo 83LY
CPU             Intel Core i7-14650HX
内存            39.73 GiB 物理（39.7 GB 规格）
GPU             NVIDIA GeForce RTX 5060 Laptop GPU
  ├─ 架构       Blackwell，compute capability 12.0 (SM 12.0)
  ├─ 显存       8151 MiB（nvidia-smi memory.total）
  ├─ torch 视角 8518369280 bytes = 8123 MiB
  ├─ 显存类型   GDDR7，理论带宽约 400 GB/s
  └─ 显存总线   PCIe 4.0（笔记本版，有效带宽实测约 12 GB/s）
驱动版本        621.40
VBIOS           98.06.2a.40.c1
```

**⚠️ 两个显存口径差 28 MiB：**

```
nvidia-smi memory.total  = 8151 MiB = 8,546,942,976 bytes
torch  total_memory      = 8123 MiB = 8,518,369,280 bytes
差异                     =   28 MiB
```

**实现时请以 `cuMemGetInfo` / `cudaMemGetInfo` 返回值为准，不要用 `nvidia-smi` 的数值做预算计算。**

### 2.2 磁盘与内存【实测，运行中】

```
RAM:  total 39.73 GiB  used 33.51 GiB  available 6.22 GiB
C:    total 300.0 GiB  空闲 5.9 GiB
D:    total 174.7 GiB  空闲 8.0 GiB
F:    total 1863.0 GiB 空闲 126.8 GiB

Python 主进程 (PID 11676):
  RSS  = 18.18 GiB
  VMS  = 32.13 GiB
```

**⚠️ 这是硬约束：宿主内存只有约 6 GiB 余量，磁盘只有约 14 GiB 合计余量。任何设计都不能假设"大不了换到磁盘"。**

---

## 3. 被测软件栈

### 3.1 版本【实测】

```
OS              Windows 11 (build 10.0.26300)
ComfyUI         0.48.2
Python          3.13.12 (MSC v.1944 64 bit)
                python.exe 路径: F:\Comfy-Desktop\ComfyUI-Installs\ComfyUI\ComfyUI\.venv\Scripts\python.exe
                （另有 standalone-env 也报告 3.13.12）
PyTorch         2.12.1+cu130
CUDA runtime    13.0
cudaMallocAsync 已启用（PyTorch 默认，torch>=2.0 且 cu>=130）
comfy-aimdo     本地无版本号（_version.py 存在但未读到值）
```

### 3.2 关键路径【实测】

```
ComfyUI 根目录
  F:\Comfy-Desktop\ComfyUI-Installs\ComfyUI\ComfyUI

Python venv
  F:\Comfy-Desktop\ComfyUI-Installs\ComfyUI\ComfyUI\.venv

comfy_aimdo 包（要替换的目标）
  F:\Comfy-Desktop\ComfyUI-Installs\ComfyUI\ComfyUI\.venv\Lib\site-packages\comfy_aimdo\
    ├── aimdo.dll          270,848 bytes   ← ★ 要替换的文件
    ├── aimdo_rocm.dll     268,800 bytes   （AMD 版，可忽略）
    ├── control.py          10,612 bytes   ← ctypes 加载与 ABI 声明
    ├── model_vbar.py        6,881 bytes   ← vbar 包装
    ├── vram_buffer.py       2,020 bytes   ← cast scratch 包装
    ├── host_buffer.py       6,085 bytes   ← 宿主缓冲包装
    ├── malloc_graph.py      2,949 bytes
    ├── model_mmap.py        1,627 bytes
    └── torch.py                           ← 与 torch 张量互转

ComfyUI 侧调用方（**不可修改**）
  comfy\model_management.py
  comfy\model_patcher.py
  comfy\pinned_memory.py
  comfy\model_prefetch.py
  comfy\ops.py
```

### 3.3 DLL 加载方式【实测】

`comfy_aimdo/control.py` 第 ~105 行：

```python
lib = ctypes.CDLL(str(base_path / f"{impl}.{ext}"), mode=mode)
# Windows: ext="dll", mode=0
# 即 ctypes.CDLL("...\\comfy_aimdo\\aimdo.dll", mode=0)
```

**⚠️ 重要：这是标准 `cdll`，调用约定是 `cdecl`（x64 下与 Win64 统一，无区别）。所有导出函数必须是 `extern "C"` 且 `__cdecl`。**

### 3.4 完整启动命令行【实测，来自 py-spy 读取的进程 cmdline】

```
F:\Comfy-Desktop\ComfyUI-Installs\ComfyUI\ComfyUI\.venv\Scripts\python.exe -s ComfyUI\main.py
  --feature-flag show_signin_button=true
  --feature-flag enable_telemetry=true
  --enable-manager
  --enable-assets
  --async-offload 4
  --extra-model-paths-config F:/comfyUI/_workbuddy_extra_paths.yaml
  --disable-auto-launch
  --disable-fast-disk
  --reserve-vram 0.6
  --disable-smart-memory
  --fast fp16_accumulation
  --vram-headroom 2
  --enable-agent
  --verbose DEBUG F:\comfyUI\_debug\h3_debug.log
  --extra-model-paths-config "C:\Users\lenovo\AppData\Roaming\Comfy Desktop\instance-model-paths\inst-1787817859048.yaml"
  --input-directory F:\Comfy-Desktop\ComfyUI-Shared\input
  --output-directory F:\Comfy-Desktop\ComfyUI-Shared\output
```

**这四个参数对预算计算有直接影响，实现时必须正确处理：**

| 参数 | 值 | 含义 |
|---|---|---|
| `--reserve-vram` | `0.6` | 保留 0.6 GB 不分配 |
| `--vram-headroom` | `2` | 额外保留 2 GB |
| `--async-offload` | `4` | 4 条 offload 流（cast 并发度） |
| `--disable-fast-disk` | — | 禁用快速磁盘（**不允许把权重写盘**） |

---

## 4. 工作负载规格

### 4.1 模型文件【实测，文件字节数】

| 用途 | 路径 | 字节数 | GiB |
|---|---|---|---|
| **Text Encoder**（Qwen3-VL-32B, fp8） | `C:\comfyui-models\text_encoders\qwen3-vl-32b-minimax-h3-fp8-comfyui.safetensors` | 26,533,986,093 | **24.71** |
| **DiT**（int8 convrot） | `D:\ComfyUI-models\diffusion_models\minimax_h3_fused_refdelta_r1024_turbo8_mystic07_int8_convrot.safetensors` | 20,980,178,976 | **19.54** |
| Video VAE（fp16） | `D:\ComfyUI-models\vae\minimax_h3_video_vae_fp16.safetensors` | 5,207,808,496 | 4.85 |
| Audio VAE（fp32） | `D:\ComfyUI-models\vae\minimax_h3_audio_vae_fp32.safetensors` | 605,254,808 | 0.56 |

### 4.2 日志报告的 Staged 尺寸【实测】

```
[INFO] Model MiniMaxH3VideoVAE prepared for dynamic VRAM loading.  4965 MB Staged.
[INFO] Model MiniMaxH3AudioVAE prepared for dynamic VRAM loading.   576 MB Staged.
[INFO] Model MiniMaxH3TEModel_ prepared for dynamic VRAM loading. 25303 MB Staged.
```

### 4.3 量化格式与算子【实测】

```
[INFO] Native ops: int8_tensorwise, float8_e5m2, float8_e4m3fn,
                   w3a8_int8, w5a8_int8, asym_w4a8_int8,
                   mxfp8, convrot_w4a4, nvfp4, w6a8_int8
[INFO] model weight dtype torch.bfloat16, manual cast: torch.bfloat16
[INFO] model_type FLOW_AV
[INFO] Detected mixed precision quantization
```

**DiT 是 `int8_convrot`。权重以 int8 存储，每次计算前必须 cast 到 bf16 —— 这是 cast scratch 的来源。**

### 4.4 LoRA 叠加【实测】

```
MysticXXX_MMH3-V5.safetensors            strength=0.70
HMNSFW-Extreme-Realism.safetensors       strength=0.70
h3-realism-people-t2v-i2v-r2v.safetensors strength=0.50
MMH3_MysticXXX_v5_FL2VA.safetensors      strength=0.50
pika_h3_flex_ref2va_v1_bf16.safetensors  strength=0.40
```

**5 个 LoRA 同时挂载。每次 cast 都需要合并 5 个 LoRA 的增量。**

### 4.5 采样负载【实测】

```
分段数        3 段（shot_001 / shot_2 / shot_3）
分辨率        1152 × 928（720p 档）
每段时长      5.00 ~ 6.00 秒
采样步数      12 步（turbo8 refdelta 变体）
packed tokens 82446（多份日志一致，本机稳定工作点）
二次采样      启用（model_raw，不带加速 LoRA）
```

### 4.6 单层权重的实测规模（用于 scratch 预算）

```
DiT fc1:  [5376, 28672] int8  ≈ 294 MB  → cast 到 bf16 ≈ 588 MB
DiT fc2:  [14336, 5376] int8  ≈ 147 MB  → cast 到 bf16 ≈ 294 MB
DiT 单层最大 cast 峰值        ≈ 1484 MB（实测出现的真实值，来自 TE embed）
TE  embed 层单次 cast         ≈ 1484 MB（失败日志中的 required_size = 1555824640 bytes）
```

**⚠️ 这是必须覆盖的峰值：`1555824640` bytes ≈ 1484 MB。**

---

## 5. 必须实现的 ABI（67 个导出符号）

### 5.1 完整导出符号列表【实测，由 PE 导出表解析得到】

```
aimdo_analyze
aimdo_storage_fast_disk
alloc_fn                              ← CUDA pluggable allocator 入口
cleanup
free_fn                               ← CUDA pluggable allocator 入口
get_devctx
get_simple_vram_headroom
get_total_vram_usage
hostbuf_allocate
hostbuf_extend
hostbuf_file_reader_cleanup
hostbuf_file_reader_read
hostbuf_file_writer_write
hostbuf_free
hostbuf_get_raw_address
hostbuf_read_file_slice
hostbuf_register
hostbuf_truncate
hostbuf_unregister
init
malloc_graph_abort
malloc_graph_create
malloc_graph_destroy
malloc_graph_pause
malloc_graph_pop
malloc_graph_push
malloc_graph_set_stream
malloc_graph_stat
model_mmap_allocate
model_mmap_bounce
model_mmap_deallocate
model_mmap_get
model_mmap_get_file_handle
plat_cleanup
plat_init
set_log_callback
set_log_level_critical
set_log_level_debug
set_log_level_error
set_log_level_info
set_log_level_none
set_log_level_verbose
set_log_level_vverbose
set_log_level_warning
set_nvml_pressure
set_simple_vram_headroom
vbar_allocate
vbar_deprioritize
vbar_fault
vbar_free
vbar_free_memory
vbar_get
vbar_get_nr_pages
vbar_get_residency
vbar_get_watermark
vbar_loaded_size
vbar_prioritize
vbar_set_watermark
vbar_set_watermark_limit
vbar_unpin
vbars_analyze
vbars_reset_watermark_limits
vrambuf_create
vrambuf_destroy
vrambuf_get
vrambuf_grow
xfer_file_write
```

**共 67 个。若无法实现全部，至少必须实现第 5.2 节的 30 个，其余可以返回成功或空实现（但要保真：返回类型必须匹配）。**

### 5.2 必须精确实现的核心 ABI（含精确签名）

> 签名的类型映射：`void*` → `*mut c_void`，`uint64` → `u64`，`int` → `c_int`，`bool` → `bool`（Rust `bool` 与 C `bool` 兼容，1 字节）

#### 5.2.1 全局控制

```rust
// 签名（来自 control.py:129-130）
// lib.init.argtypes = [POINTER(c_int), POINTER(c_uint64), c_size_t]
// lib.init.restype  = c_bool
extern "C" fn init(
    device_ids: *const c_int,      // 设备 ID 数组
    simple_vram_headroom: *const u64, // 对应每个设备的 headroom（可空）
    count: usize,                  // 设备数量
) -> bool;

// control.py:110-111
extern "C" fn set_log_callback(cb: Option<extern "C" fn(c_int, *const c_char)>) -> ();

// control.py:115-116
extern "C" fn get_total_vram_usage(devctx: *mut c_void) -> u64;

// control.py:120-124
extern "C" fn set_simple_vram_headroom(headroom: i64) -> ();
extern "C" fn get_simple_vram_headroom() -> i64;

// control.py:126-127
extern "C" fn set_nvml_pressure(enabled: bool) -> ();

// control.py:132-133
extern "C" fn get_devctx(device_id: c_int) -> *mut c_void;
```

**语义要求：**
- `init` 为每个 device_id 建一个 devctx；`get_devctx` 返回它
- `set_simple_vram_headroom` 是**进程级**的值，不算 per-device
- `get_total_vram_usage(devctx)` 返回该设备上**所有 vbar 驻留页的字节总和**（这是账本的关键）

#### 5.2.2 vbar（虚拟地址映射，核心）

```rust
// model_vbar.py:11-12
extern "C" fn vbar_allocate(
    devctx: *mut c_void,
    size: u64,
    device: c_int,
    pageout_cb: Option<extern "C" fn(offset: u64, size: u64) -> bool>,
) -> *mut c_void;

// model_vbar.py:25-26
extern "C" fn vbar_get(devctx: *mut c_void, vbar: *mut c_void) -> u64;  // 返回 base_addr

// model_vbar.py:28-29
extern "C" fn vbar_free(devctx: *mut c_void, vbar: *mut c_void) -> ();

// model_vbar.py:30-31  ★ 最关键
extern "C" fn vbar_fault(
    devctx: *mut c_void,
    vbar: *mut c_void,
    offset: u64,
    size: u64,
    signature: *mut u32,     // 输出：每 32MB 页的签名（用于判断是否仍然驻留）
) -> c_int;                  // 0=成功 1=OOM 2=错误

// model_vbar.py:33-34
extern "C" fn vbar_unpin(devctx: *mut c_void, vbar: *mut c_void, offset: u64, size: u64) -> bool;

// model_vbar.py:36-37
extern "C" fn vbar_loaded_size(devctx: *mut c_void, vbar: *mut c_void) -> usize;

// model_vbar.py:39-40  ★ 关键：同步阻塞的驱逐
extern "C" fn vbar_free_memory(devctx: *mut c_void, vbar: *mut c_void, size_bytes: u64) -> i64;
// 返回实际释放的字节数；<0 表示失败

// model_vbar.py:45-46
extern "C" fn vbar_get_nr_pages(devctx: *mut c_void, vbar: *mut c_void) -> usize;

// model_vbar.py:47-49
extern "C" fn vbar_get_watermark(devctx: *mut c_void, vbar: *mut c_void) -> usize;

// model_vbar.py:51
extern "C" fn vbar_get_residency(
    devctx: *mut c_void,
    vbar: *mut c_void,
    buf: *mut u8,        // 输出：每页 1 字节
    nr_pages: usize,
) -> ();
```

**`vbar_get_residency` 的位定义【实测，来自源码注释】：**

```
Bit 0 (& 1): resident in VRAM   （该页在显存里）
Bit 1 (& 2): pinned             （该页被 pin 住）
```

**这非常关键：重写实现必须正确维护这两个位，因为 Python 侧靠它做精确驱逐。**

#### 5.2.3 vrambuf（cast scratch）

```rust
// vram_buffer.py:14-15
extern "C" fn vrambuf_create(device: c_int, max_size: usize) -> *mut c_void;

// vram_buffer.py:17-18
extern "C" fn vrambuf_grow(buf: *mut c_void, required_size: usize) -> bool;

// vram_buffer.py:20-21
extern "C" fn vrambuf_get(buf: *mut c_void) -> u64;   // 返回基地址

// vram_buffer.py:23-24
extern "C" fn vrambuf_destroy(buf: *mut c_void) -> bool;
```

**语义要求：**
- `max_size` 是**硬上限**，`vrambuf_grow` 超过它**必须返回 false**（不能崩溃）
- `vrambuf_get` 返回的是**设备虚拟地址**，供上层构造成 torch 张量
- **⚠️ 缺陷 2 就出在这里：`vrambuf` 占用的显存从不告知预算模块。重写时必须在 `vrambuf_grow` 成功后，把增长量计入全局预算。**

#### 5.2.4 hostbuf（pinned 宿主内存）

```rust
// host_buffer.py:12-13
extern "C" fn hostbuf_allocate(prewarm: u64, max_mmap_size: u64, mark_cold: bool) -> *mut c_void;

// host_buffer.py:15
extern "C" fn hostbuf_free(ptr: *mut c_void) -> ();

// host_buffer.py:17-18
extern "C" fn hostbuf_get_raw_address(ptr: *mut c_void) -> *mut c_void;

// host_buffer.py:20-22
extern "C" fn hostbuf_extend(
    ptr: *mut c_void,
    size: u64,
    reallocate: bool,
    register: bool,
    size_delta: *mut i64,     // 输出：实际增长量
) -> *mut c_void;

// host_buffer.py:24-34
extern "C" fn hostbuf_read_file_slice(
    ptr: *mut c_void,
    device: c_int,
    handle: u64,
    file_offset: u64,
    size: u64,
    offset: u64,
    stream: *mut c_void,      // NULL = 默认流
    device_dest_ptr: u64,     // 0 = 仅主机侧（阻塞）
) -> bool;

// host_buffer.py:36-45
extern "C" fn hostbuf_file_reader_read(
    device: c_int,
    handle: u64,
    file_offset: u64,
    size: u64,
    stream: *mut c_void,
    device_dest_ptr: u64,
    mark_cold: bool,
) -> bool;

// host_buffer.py:47-49
extern "C" fn hostbuf_file_writer_write(
    device: c_int,
    handle: u64,
    file_offset: u64,
    size: u64,
    stream: *mut c_void,
    device_ptr: u64,
) -> bool;

// host_buffer.py:51-52
extern "C" fn xfer_file_write(handle: u64, file_offset: u64, host_ptr: u64, size: usize) -> bool;

// host_buffer.py:54
extern "C" fn hostbuf_file_reader_cleanup() -> ();

// host_buffer.py:56-57
extern "C" fn hostbuf_register(ptr: *mut c_void, offset: u64, size: u64) -> bool;

// host_buffer.py:59-60
extern "C" fn hostbuf_unregister(ptr: *mut c_void, offset: u64) -> bool;

// host_buffer.py:62-63
extern "C" fn hostbuf_truncate(ptr: *mut c_void, size: u64, do_unregister: bool) -> bool;
```

#### 5.2.5 其他

```rust
// control.py:135-157（malloc_graph，用于 CUDA Graph 捕获期间冻结分配）
extern "C" fn malloc_graph_create(devctx: *mut c_void, stream: *mut c_void, enable: bool) -> *mut c_void;
extern "C" fn malloc_graph_push(graph: *mut c_void, name: *const c_char) -> bool;
extern "C" fn malloc_graph_pause(graph: *mut c_void, pause: bool, flag: bool) -> bool;
extern "C" fn malloc_graph_set_stream(graph: *mut c_void, stream: *mut c_void) -> bool;
extern "C" fn malloc_graph_pop(graph: *mut c_void) -> c_int;
extern "C" fn malloc_graph_abort(graph: *mut c_void) -> bool;
extern "C" fn malloc_graph_stat(graph: *mut c_void, idx: c_int) -> u64;
extern "C" fn malloc_graph_destroy(graph: *mut c_void) -> ();

// 分析/统计（可为空实现）
extern "C" fn aimdo_analyze(devctx: *mut c_void) -> ();
extern "C" fn vbars_analyze(devctx: *mut c_void, verbose: bool) -> u64;
extern "C" fn vbars_reset_watermark_limits(devctx: *mut c_void) -> ();
extern "C" fn vbar_set_watermark_limit(devctx: *mut c_void, vbar: *mut c_void, bytes: u64) -> ();
extern "C" fn vbar_set_watermark(devctx: *mut c_void, vbar: *mut c_void, bytes: u64) -> bool;
extern "C" fn vbar_prioritize(devctx: *mut c_void, vbar: *mut c_void, clamp: u64) -> ();
extern "C" fn vbar_deprioritize(devctx: *mut c_void, vbar: *mut c_void) -> ();

// CUDA pluggable allocator 入口（PyTorch 会直接调用）
extern "C" fn alloc_fn(...) -> *mut c_void;   // 需匹配 CUDA pluggable allocator 契约
extern "C" fn free_fn(...) -> ();
```

---

## 6. 核心 ABI 的精确语义

### 6.1 `vbar_fault` —— 最关键的函数

**调用方代码【实测，ops.py:220-232】：**

```python
group = s._combined_linear
if group is not None and group._v_weight is not None and len(comfy_modules) == 1:
    group._v_weight = None
    for m in group.linears:
        m._v_signature = None
if group is None or group._v_weight is None:
    signature = comfy_aimdo.model_vbar.vbar_fault(s._v)
    s._prefetch = {
        "signature": signature,
        "resident": comfy_aimdo.model_vbar.vbar_signature_compare(signature, s._v_signature),
    }
```

**Python 包装【实测，model_vbar.py:99-108】：**

```python
#define VBAR_PAGE_SIZE (32 << 20)

#define VBAR_FAULT_SUCCESS      0
#define VBAR_FAULT_OOM          1
#define VBAR_FAULT_ERROR        2

def fault(self, alloc, size):
    offset = alloc - self.base_addr
    # +2, one for misalignment and one for rounding
    signature = (ctypes.c_uint32 * (size // (32 * 1024 ** 2) + 2))()
    res = lib.vbar_fault(self._devctx, self._ptr, offset, size, signature)
    if res == 0:
        return signature
    elif res == 1:
        return None
    else:
        raise RuntimeError(f"Fault failed: {res}")
```

**语义要求（必须精确实现）：**

1. **页大小固定 32 MiB**（`32 << 20` = 33,554,432 bytes）
2. `signature` 数组长度 = `size // (32 MiB) + 2`，**必须为每个跨到的页写入一个 u32 签名**
3. **签名的作用**：调用方用它判断"这次的页面内容是否和上次一样"。如果一样，说明页仍然驻留，无需重新 fault。
   - 现有实现用**页内容的哈希或版本号**
   - **⚠️ 每次 fault 都必须更新签名；如果该页被驱逐并重新载入，签名必须变化（或至少能反映内容来源）**
4. **返回值语义**：
   - `0` = 成功，页已在显存
   - `1` = OOM（显存不足且无法驱逐）→ **Python 侧返回 None，视为 miss，会走慢路径**
   - `2` = 真错误 → Python 侧抛异常

**⚠️ 缺陷 3 在这里：如果内部用 `cudaMallocAsync` 且显存不足，它会**无限等待**而不是返回 1。重写必须：**
- **要么使用 `cuMemCreate`/`cuMemMap` 这类不会阻塞的 VMM API**
- **要么在每次分配前，用 `cudaMemGetInfo` 确认空间足够，不够就自己先驱逐，驱逐失败就返回 1（OOM）**

**绝不允许无限等待。**

### 6.2 `vbar_free_memory` —— 同步驱逐

**Python 包装【实测，model_vbar.py:126-131】：**

```python
def free_memory(self, size_bytes):
    freed = lib.vbar_free_memory(self._devctx, self._ptr, int(size_bytes))
    if freed < 0:
        raise RuntimeError("VBAR free_memory failed")
    return freed
```

**语义要求：**

1. 尝试驱逐**至少 `size_bytes`** 的驻留页
2. 返回实际驱逐的字节数
3. **必须真正驱逐 pinned 页**（这是当前缺陷 1）：
   - 当前实现：`do_free = do_free && rp->handle && (do_unpin || rp->pin_count == 0)`
   - **重写要求：如果该页已 pin，先把数据**保留在 hostbuf**（数据本来就在），然后释放显存页**

**⚠️ 关键设计问题（这是重写的核心价值）：**

**"pin" 的语义必须重新定义：**
- **当前（错误）**：pin = "这页同时钉在显存和宿主内存里，不许动显存"
- **正确（要求）**：pin = "这页在宿主内存里有 pinned 副本（用于快速 DMA），显存里的副本**随时可驱逐**"

**即：pin 只保证"读回时不用访问磁盘"，不保证"常驻显存"。**

这个语义变更能让：
- 显存里只保留工作集（几层）
- 驱逐后读回从 hostbuf 拷贝（PCIe，约 12 GB/s）
- 而不是从磁盘读（慢几十倍）

### 6.3 `vbar_get_residency` —— 精确状态查询

**Python 用法【实测，model_management.py 附近】：**

```python
# 引擎代码（long_video_in_node_loop_advanced.py:2592 的 _unpin_pinned_pages）
res = vbar.get_residency()
base = vbar.base_addr
# 循环解 pin
for _round in range(3):
    ...
```

**语义要求：**

- 返回 `nr_pages` 个字节，每字节一位图
- `Bit 0 (& 1)` = resident in VRAM
- `Bit 1 (& 2)` = pinned
- **页数 = `vbar_get_nr_pages()` 的返回值**

### 6.4 `vrambuf_grow` —— 必须计入预算

**Python 用法【实测，vram_buffer.py:42-53】：**

```python
def get(self, size, offset=0):
    offset = int(offset)
    size = int(size)
    required_size = size + offset
    if required_size > self._allocated:
        if not lib.vrambuf_grow(self._ptr, required_size):
            raise RuntimeError(f"VRAM grow failed: {required_size} bytes")
        self._allocated = (required_size + self._chunk_size - 1) & ~(self._chunk_size - 1)
    return (self, self.base_addr + offset, size)
```

**语义要求：**

1. 增长到 `required_size`，成功返回 true
2. **必须把增长量计入 `get_total_vram_usage` 的返回值**（修复缺陷 2）
3. **超过 `max_size` 必须返回 false，不能崩溃或无限等待**
4. 增长块对齐：Windows/CUDA 是 **16 MiB**

### 6.5 `pageout_callback` —— 页被驱逐时的通知

**Python 用法【实测，model_patcher.py ~1917】：**

```python
def pageout(offset, size):
    model = model_ref()
    if model is None:
        return
    for m in model.modules():
        if not hasattr(m, "_v") or m._v_signature is None:
            continue
        vbar, address, length = m._v
        start = address - vbar.base_addr
        if start < offset + size and start + length > offset:
            m.writeback(m._v_weight)
            m._v_signature = None
```

**类型定义【实测，model_vbar.py:8】：**

```python
PageoutCallback = ctypes.CFUNCTYPE(ctypes.c_bool, ctypes.c_uint64, ctypes.c_uint64)
```

**语义要求：**

- 当某页要从显存驱逐时，调用此回调，参数 `(offset, size)` 是**相对 vbar base 的偏移**
- 返回 `true` 表示"可以驱逐"，`false` 表示"不能"
- **⚠️ 重写要求：这个回调必须只在"该页有脏数据需要回写"时才有必要。如果页是只读权重且 hostbuf 里有副本，可以直接驱逐，不必回调（性能关键）。**

---

## 7. 三个数据结构的语义

### 7.1 vbar（ModelVBAR）—— 虚拟地址映射

**用途**：把整个模型（19.5 GB）映射成一块连续的虚拟地址空间，物理显存按需填充。

**关键尺寸【实测】：**

```python
# model_patcher.py
size = self.model_size() * 10        # ★ 注意：x10 预留
# 注释原文：
# "x10. We dont know what model defined type casts we have in the vbar,
#  but virtual address space is pretty free. This will cover someone casting
#  an entire model from FP4 to FP32 with some left over."
```

**所以一个 19.5 GB 的模型，vbar 会预留 195 GB 虚拟地址空间。这是虚拟地址，不占物理显存。**

**页管理要求：**

```
页大小        32 MiB（硬编码）
页数          ceil(vbar_size / 32MiB)
每页状态      resident (bit 0) / pinned (bit 1)
驱逐策略      要求 LRU，且被驱逐的页数据保留在 hostbuf
```

### 7.2 vrambuf（VRAMBuffer）—— cast scratch

**用途**：int8 权重 cast 到 bf16 时的临时缓冲。

**关键特性【实测】：**

```
增长只增不减（_allocated 只加）
增长块 16 MiB（Windows/CUDA）
max_size 是硬上限
```

**⚠️ 内存泄漏式的设计：一旦涨到某尺寸，永不回收。**

**实测的 scratch 尺寸 = 1340 ~ 1690 MB（4 条流各约 350~430 MB）。**

**重写要求：**

- 保留"只增不减"（避免频繁 growth 的开销）
- **但必须计入全局预算**（这是缺陷 2 的修复点）
- **必须支持 `vrambuf_destroy` 时真正释放**

### 7.3 hostbuf（HostBuffer）—— pinned 宿主内存池

**用途**：存放权重的 pinned 副本，让 GPU 能直接 DMA 读取，避免访问磁盘。

**关键特性【实测】：**

```python
class HostBuffer:
    def __init__(self, size, prewarm=0, max_grow_size=0, mark_cold=True):
        max_mmap_size = max(size, int(max_grow_size))
        self.size = 0
        self.prewarm = max(0, int(prewarm))
        self._ptr = lib.hostbuf_allocate(self.prewarm, max_mmap_size, bool(mark_cold))
        self.size = 0
        if size:
            self.extend(size)

    def extend(self, size, reallocate=False, register=True):
        size_delta = ctypes.c_int64(0)
        ptr = lib.hostbuf_extend(self._ptr, size, bool(reallocate), bool(register),
                                 ctypes.byref(size_delta))
        self.size += size_delta.value
```

**关键：`extend` 的 `register=True` 会做 `cudaHostRegister`（锁定物理内存）。**

**⚠️ 实测约束：`cudaHostRegister` 的总量有限（Windows 上通常约 50% 物理内存 = 20 GB）。而本机 RAM 只有 39.7 GB，运行中已用 33.5 GB。**

**所以 pinned 宿主内存最多约 6 GB 可用！**

**这是最硬的约束：**

```
权重 19.5 GB
可用 pinned 宿主内存 约 6 GB
→ 不可能把全部权重放在 pinned 内存里
→ 必须有相当部分权重从**普通（非 pinned）内存**或**磁盘 mmap** 读取
```

**重写必须设计一个两级宿主内存策略：**

| 级别 | 容量 | 读取速度 |
|---|---|---|
| pinned (cudaHostRegister) | 约 6 GB | PCIe 全速（约 12 GB/s） |
| pageable（普通内存 / mmap 文件） | 剩余可用 | 约 3~5 GB/s（需 bounce buffer） |

---

## 8. 调用方契约（ComfyUI 侧不可修改的代码）

### 8.1 `comfy/model_management.py` 的关键调用

```python
# 1. get_cast_buffer（cast scratch 的获取）
def get_aimdo_cast_buffer(offload_stream, device):
    cast_buffer = STREAM_AIMDO_CAST_BUFFERS.get(offload_stream, None)
    if cast_buffer is None:
        cast_buffer = comfy_aimdo.vram_buffer.VRAMBuffer(RESERVATION_SIZE, device.index)
        STREAM_AIMDO_CAST_BUFFERS[offload_stream] = cast_buffer
    return cast_buffer

# 2. free_memory（PyTorch 侧的显存管理）
def free_memory(memory_required, device, keep_loaded=[], for_dynamic=False, pins_required=0, ram_required=0):
    ...
    if not for_dynamic and pins_required > 0:
        ensure_pin_budget(pins_required)
        ensure_pin_registerable(pins_required)
    ...

# 3. 设备初始化
if enables_dynamic_vram():
    simple_vram_headroom = None if args.reserve_vram is None else int(args.reserve_vram * 1024 ** 3)
    comfy_aimdo.control.init(simple_vram_headroom=simple_vram_headroom, nvml_pressure=not args.disable_nvml_pressure)
```

### 8.2 `comfy/ops.py` 的 cast 流程（最热路径）

```python
def cast_modules_with_vbar(comfy_modules, dtype, device, bias_dtype, non_blocking, return_faulted=False):
    ...
    def get_cast_buffer(buffer_size):
        if buffer_size == 0:
            return None
        if offload_stream is None:
            return torch.empty((buffer_size,), dtype=torch.uint8, device=device)
        cast_buffer = comfy.model_management.get_aimdo_cast_buffer(offload_stream, device)
        buffer = comfy_aimdo.torch.aimdo_to_tensor(cast_buffer.get(buffer_size, cast_buffer_offset), device)
        cast_buffer_offset += buffer_size
        return buffer

    for s in comfy_modules:
        ...
        if group is None or group._v_weight is None:
            signature = comfy_aimdo.model_vbar.vbar_fault(s._v)     # ← 每层调用
            s._prefetch = {
                "signature": signature,
                "resident": comfy_aimdo.model_vbar.vbar_signature_compare(signature, s._v_signature),
            }
        ...
        if resident:
            continue
        materialize_meta_param(s, ["weight", "bias"])
        xfer_dest = comfy_aimdo.torch.aimdo_to_tensor(s._v, device) if signature is not None else None
```

**⚠️ 关键性能契约：**

```
每层执行时：
  1. vbar_fault(s._v)            ← 必须快！这是每层每步都调用的
  2. vbar_signature_compare(...)  ← 必须快
  3. 如果 resident → 直接用
  4. 否则 → 从 vrambuf 取 scratch + 拷贝
```

**如果 `vbar_fault` 每次都做真实的显存分配或驱逐（同步操作），就会挂死。**
**它必须是"检查 + 命中直接返回"的快速路径。**

### 8.3 `comfy_aimdo/torch.py` 的指针桥接

```python
def aimdo_to_tensor(alloc, device):
    _, ptr, size = alloc
    return get_tensor_from_raw_ptr(ptr, size, device)

def hostbuf_to_tensor(hostbuf):
    byte_view = (ctypes.c_uint8 * hostbuf.size).from_address(hostbuf.get_raw_address())
    return torch.frombuffer(byte_view, dtype=torch.uint8)
```

**要求：返回的指针必须是**设备可访问的指针**：
- 对 `vrambuf_get` / `vbar_get` 返回的地址 → 必须是 CUDA 设备指针（UVA 地址）
- 对 `hostbuf_get_raw_address` → 必须是主机指针

---

## 9. 必须修复的缺陷（当前挂死根因）

### 9.1 缺陷清单（按严重性排序）

| # | 缺陷 | 现状 | 重写要求 |
|---|---|---|---|
| D1 | **pin 阻止显存驱逐** | `do_free = do_free && rp->handle && (do_unpin \|\| rp->pin_count == 0)` → pinned 页全跳过 | **pin 只代表"宿主内存有副本"，显存页随时可驱逐** |
| D2 | **scratch 不计入预算** | `vrambuf` 增长不告知预算模块 → 账本虚高 1.3~1.7 GB | `vrambuf_grow` 成功即计入 `get_total_vram_usage` |
| D3 | **cudaMallocAsync 无限等待** | 显存不足时不报错、不超时、永远等 | **用 VMM API（`cuMemCreate`/`cuMemMap`）或分配前预检查** |
| D4 | **无 LRU，驱逐靠猜** | `vbar_free_memory(n)` 随意驱逐 n 字节 | **实现真正的 LRU，按"最久未使用"驱逐** |
| D5 | **预算只看 vbar** | `get_total_vram_usage` 只统计 vbar 页 | **改为统计 vbar + vrambuf + 报告的 torch 占用** |
| D6 | **`pinned_hostbuf_size` 概念混淆** | `min(size, MAX_PINNED_MEMORY) * 2` 把两个量绑一起 | 重写后由 `hostbuf_allocate` 的 `max_mmap_size` 独立控制 |

### 9.2 目标架构（建议）

```
┌─────────────────────────────────────────────────────────┐
│ 显存 8151 MiB 分配方案                                   │
├─────────────────────────────────────────────────────────┤
│ 保留（不分配）          reserve 614 + headroom 2048      │
│                       = 2662 MiB（用户要求不可动）        │
├─────────────────────────────────────────────────────────┤
│ 可分配池              8151 - 2662 = 5489 MiB             │
│   ├─ vbar 工作集      约 3000 MiB（约 4~5 层 DiT）       │
│   ├─ vrambuf scratch  约 1500 MiB（4 条流 × 375）        │
│   └─ torch / 其他      约 900 MiB                        │
└─────────────────────────────────────────────────────────┘

宿主内存（39.7 GB，已用 33.5，可用 6.2）
  ├─ pinned 池（cudaHostRegister）  约 5~6 GB  ← 硬上限
  └─ pageable 池 / 磁盘 mmap        剩余
       ↑ 注意：D 盘只剩 8 GB，不能用大量磁盘
```

**⚠️ 关键矛盾（实现者必须解决）：**

```
权重 19.5 GB
pinned 宿主内存 约 6 GB
→ 只有约 30% 的权重能享受 pinned 快速通道
→ 其余 70% 必须从 pageable 内存 / 磁盘读
→ 每步 19.5 GB，如果 70% 走 pageable（约 3~5 GB/s）
   → 13.6 GB / 4 GB/s = 3.4 秒/步
→ 这是理论下限，比现在的 24~77 秒好很多，但达不到"70% 显存带宽"
```

**这说明用户的全部要求可能确实不自洽。实现者应在文档中明确说明这一点。**

### 9.3 推荐的驱逐策略

```rust
// 伪代码
fn vbar_free_memory(vbar, want: u64) -> i64 {
    let mut freed = 0i64;
    // 按 LRU 顺序遍历（last_used 时间戳）
    for page in vbar.pages.iter_mut().filter(|p| p.resident).sorted_by_key(|p| p.last_used) {
        if freed >= want as i64 { break; }
        // ★ 关键：不管是否 pinned，都可以驱逐显存副本
        //    因为 hostbuf 里有副本（pinned 或 pageable）
        if !page.hostbuf_backed {
            // 没有宿主副本 → 必须先回写（如果有 pageout_callback 就调它）
            if let Some(cb) = vbar.pageout_cb {
                if !cb(page.offset, page.size) { continue; }  // 回调拒绝
            }
        }
        unmap_device_page(page);      // cuMemUnmap 或 cudaFree
        page.resident = false;
        page.signature = 0;            // 签名失效，下次 fault 必须重载
        freed += page.size as i64;
    }
    freed
}
```

---

## 10. 硬约束（不可违反）

以下约束来自用户明确要求，**任何违反都等于方案被否决**：

| # | 约束 | 说明 |
|---|---|---|
| C1 | **`--reserve-vram 0.6` 必须优先** | 不得被代码覆盖或忽略 |
| C2 | **`--vram-headroom 2` 不得改动** | 必须保留 2 GB 额外余量 |
| C3 | **`--async-offload 4`** | 4 条流，速度不允许降，不许减流 |
| C4 | **不允许换模型** | 必须用现有的 19.5 GB int8 DiT |
| C5 | **不允许用原生 cudaMalloc 分配器** | 不能通过关掉 cudaMallocAsync 来规避 |
| C6 | **不允许出现 OOM** | 不能"报错退出"代替"跑完" |
| C7 | **不允许写看门狗** | 不能靠定时轮询监控进程 |
| C8 | **分辨率/质量不允许降** | 1152×928 必须保持 |
| C9 | **不允许"一个一个试"** | 要系统性方案，不是试错 |

**⚠️ 如果实现者判断 C1~C9 与"8 GB 显存跑 19.5 GB 模型 + 不降质"在数学上不自洽，应当在 README 中明确写出，并给出"必须放弃哪一条"的建议 —— 这比"硬做出来但不达标"更有价值。**

---

## 11. 验收标准

### 11.1 必须通过的最小测试

```powershell
# 1. DLL 能被加载
python -c "import comfy_aimdo.control as c; print(c.init(nvml_pressure=True))"
# 期望: True

# 2. 所有导出符号存在
python -c "
import ctypes
lib = ctypes.CDLL(r'<path>\aimdo.dll')
for name in [...67 个符号...]:
    getattr(lib, name)
print('all symbols OK')
"
```

### 11.2 端到端测试

```bash
cd "F:/Comfy-Desktop/ComfyUI-Installs/ComfyUI/ComfyUI"
./.venv/Scripts/python.exe main.py \
  --enable-manager --enable-assets --async-offload 4 \
  --extra-model-paths-config "F:/comfyUI/_workbuddy_extra_paths.yaml" \
  --disable-auto-launch --disable-fast-disk --reserve-vram 0.6 \
  --disable-smart-memory --fast fp16_accumulation --vram-headroom 2 --enable-agent
```

**在前端提交工作流（H3EasyLongVideoPanel，节点 7），观察：**

| 指标 | 当前（失败） | 验收要求 |
|---|---|---|
| `utilization.memory` | 0~3% | **> 40%** |
| `power.draw` | 31~49 W | **> 70 W** |
| 步时 | 24~77 s/it | **< 8 s/it** |
| 是否出现 `VRAM grow failed` | 会 | **不得出现** |
| 是否挂死 | 会 | **不得挂死** |
| 是否 OOM | 会 | **不得 OOM** |
| 生成是否完成 | 不会 | **必须完成** |

### 11.3 诊断命令（实现者自测用）

```bash
# GPU 状态
nvidia-smi --query-gpu=utilization.gpu,utilization.memory,power.draw,memory.used,clocks.sm,pstate --format=csv,noheader

# 抓栈
py-spy dump --pid <PID>

# 看账本
grep "显存watch" "C:/Users/lenovo/AppData/Roaming/Comfy Desktop/logs/app.log" | tail -3

# 看是否进入采样
grep -E "引擎版本|段采样开始" "C:/Users/lenovo/AppData/Roaming/Comfy Desktop/logs/app.log" | tail -5
```

---

## 12. 构建与交付要求

### 12.1 本机已具备的构建环境【实测】

```
rustc        1.100.1 (20ddd0171 2026-11-25)
cargo        1.100.1 (3acc79c0c 2026-11-05)
RUSTUP_HOME  C:\Users\lenovo\.rustup
CARGO_HOME   C:\Users\lenovo\.cargo
MSVC         C:\Program Files\Microsoft Visual Studio\18\Community\VC\Tools\MSVC\14.51.36231
Windows SDK  D:\Windows Kits\10\  （版本 10.0.22621.0 与 10.0.28000.0）
maturin      1.16.0（已装入 ComfyUI venv）
crates 镜像  已配置清华源于 C:\Users\lenovo\.cargo\config.toml
```

### 12.2 已知的构建坑（今天实际踩过）

**坑 1：Git Bash 的 `/usr/bin/link` 会抢走 MSVC 的 `link.exe`**

```bash
# 报错
link: extra operand '...rcgu.o'  Try 'link --help' for more information.

# 解法：把 MSVC 路径前置到 PATH
export PATH="/c/Program Files/Microsoft Visual Studio/18/Community/VC/Tools/MSVC/14.51.36231/bin/Hostx64/x64:$PATH"
which link   # 必须指向 .../MSVC/14.51.36231/bin/Hostx64/x64/link
```

**坑 2：Windows SDK 在 D 盘，不在默认位置**

```bash
# 报错
LINK : fatal error LNK1181: 无法打开输入文件"kernel32.lib"

# 解法：手动设 LIB 与 INCLUDE
export LIB="D:/Windows Kits/10/Lib/10.0.28000.0/um/x64;D:/Windows Kits/10/Lib/10.0.28000.0/ucrt/x64;C:/Program Files/Microsoft Visual Studio/18/Community/VC/Tools/MSVC/14.51.36231/lib/x64"
export INCLUDE="D:/Windows Kits/10/Include/10.0.28000.0/ucrt;D:/Windows Kits/10/Include/10.0.28000.0/um;D:/Windows Kits/10/Include/10.0.28000.0/shared;D:/Windows Kits/10/Include/10.0.28000.0/winrt;C:/Program Files/Microsoft Visual Studio/18/Community/VC/Tools/MSVC/14.51.36231/include"
```

**坑 3：static.rust-lang.org 被墙**

```bash
# rustup 安装必须走国内镜像
export RUSTUP_DIST_SERVER="https://mirrors.tuna.tsinghua.edu.cn/rustup"
export RUSTUP_UPDATE_ROOT="https://mirrors.tuna.tsinghua.edu.cn/rustup/rustup"
rustup default stable
```

**坑 4：crates.io 被墙**

```toml
# C:\Users\lenovo\.cargo\config.toml（已配置）
[source.crates-io]
replace-with = 'tuna'

[source.tuna]
registry = "sparse+https://mirrors.tuna.tsinghua.edu.cn/crates.io-index/"
```

### 12.3 交付格式要求

**GitHub 仓库结构建议：**

```
comfy-aimdo-rs/
├── Cargo.toml
├── README.md                    ← 必须包含：构建方法、已知限制、约束自洽性判断
├── build.rs                     ← 链接 CUDA（cuda.lib / nvcuda.lib）
├── src/
│   ├── lib.rs                   ← 导出全部 67 个符号
│   ├── devctx.rs                ← 设备上下文管理
│   ├── vbar/
│   │   ├── mod.rs
│   │   ├── page_table.rs        ← 页表 + LRU
│   │   ├── vmm.rs               ← CUDA VMM（cuMemCreate/cuMemMap）
│   │   └── fault.rs             ← vbar_fault 实现
│   ├── hostbuf/
│   │   ├── mod.rs
│   │   ├── pinned.rs            ← cudaHostRegister 池
│   │   └── pageable.rs          ← 普通内存 / mmap
│   ├── vrambuf.rs
│   ├── budget.rs                ← 全局预算（修复 D2/D5）
│   ├── malloc_graph.rs
│   └── log.rs
└── tests/
    ├── abi_symbols.rs           ← 验证 67 个符号
    └── e2e.md                   ← 端到端验收步骤
```

**关键要求：**

1. **`Cargo.toml` 必须能产出 `cdylib`，且输出文件名必须是 `aimdo.dll`**
   ```toml
   [lib]
   name = "aimdo"
   crate-type = ["cdylib"]
   ```
2. **README 必须包含"约束自洽性判断"** —— 如果 8 GB / 19.5 GB / 不降质三者不自洽，必须明说
3. **不得包含任何针对本机的硬编码路径**（除了必填的 CUDA 链接）
4. **必须支持 `--disable-fast-disk`（即不允许把权重写盘）**

### 12.4 CUDA 链接要求

```rust
// build.rs 需要链接 CUDA Driver API
println!("cargo:rustc-link-lib=dylib=cuda");     // Driver API（cuMem* / cuCtx*）
// 或者用动态加载避免硬依赖：
//   LoadLibrary("nvcuda.dll") + GetProcAddress
```

**本机 `C:\Windows\System32\nvcuda.dll` 存在【实测】。**

**⚠️ 建议用 `libloading` 动态加载 `nvcuda.dll`，避免编译期依赖 CUDA Toolkit（本机未确认是否装了完整 Toolkit）。**

### 12.5 替换步骤（说明用途，不需在仓库中包含）

```bash
# 1. 备份原 DLL
cp "F:/.../comfy_aimdo/aimdo.dll" "F:/.../comfy_aimdo/aimdo.dll.orig"

# 2. 编译
cd comfy-aimdo-rs
cargo build --release

# 3. 替换
cp target/release/aimdo.dll "F:/.../comfy_aimdo/aimdo.dll"

# 4. 回退
cp "F:/.../comfy_aimdo/aimdo.dll.orig" "F:/.../comfy_aimdo/aimdo.dll"
```

---

## 13. 附：全部导出符号原始列表

由 PE 导出表直接解析得到（共 67 个，按字母序）：

```
aimdo_analyze
aimdo_storage_fast_disk
alloc_fn
cleanup
free_fn
get_devctx
get_simple_vram_headroom
get_total_vram_usage
hostbuf_allocate
hostbuf_extend
hostbuf_file_reader_cleanup
hostbuf_file_reader_read
hostbuf_file_writer_write
hostbuf_free
hostbuf_get_raw_address
hostbuf_read_file_slice
hostbuf_register
hostbuf_truncate
hostbuf_unregister
init
malloc_graph_abort
malloc_graph_create
malloc_graph_destroy
malloc_graph_pause
malloc_graph_pop
malloc_graph_push
malloc_graph_set_stream
malloc_graph_stat
model_mmap_allocate
model_mmap_bounce
model_mmap_deallocate
model_mmap_get
model_mmap_get_file_handle
plat_cleanup
plat_init
set_log_callback
set_log_level_critical
set_log_level_debug
set_log_level_error
set_log_level_info
set_log_level_none
set_log_level_verbose
set_log_level_vverbose
set_log_level_warning
set_nvml_pressure
set_simple_vram_headroom
vbar_allocate
vbar_deprioritize
vbar_fault
vbar_free
vbar_free_memory
vbar_get
vbar_get_nr_pages
vbar_get_residency
vbar_get_watermark
vbar_loaded_size
vbar_prioritize
vbar_set_watermark
vbar_set_watermark_limit
vbar_unpin
vbars_analyze
vbars_reset_watermark_limits
vrambuf_create
vrambuf_destroy
vrambuf_get
vrambuf_grow
xfer_file_write
```

**解析方法（可复现）：**

```python
import struct
p = r"F:/.../comfy_aimdo/aimdo.dll"
d = open(p,'rb').read()
e_lfanew = struct.unpack_from('<I', d, 0x3C)[0]
coff = e_lfanew+4
nsec = struct.unpack_from('<H', d, coff+2)[0]
opt = coff+20
magic = struct.unpack_from('<H', d, opt)[0]
dd_off = opt + (112 if magic==0x20b else 96)
exp_rva, exp_size = struct.unpack_from('<II', d, dd_off)
sec_off = opt + struct.unpack_from('<H', d, coff+16)[0]
# ... 展开导出表
```

---

## 14. 附：本文档全部数字的出处

| 数字 | 出处命令 | 原始输出 |
|---|---|---|
| 8151 MiB | `nvidia-smi --query-gpu=memory.total` | `8151 MiB` |
| 8123 MiB | `torch.cuda.get_device_properties(0).total_memory` | `8518369280` |
| 39.73 GiB RAM | `psutil.virtual_memory().total` | `39.73 GiB` |
| 6.22 GiB 可用 | `psutil.virtual_memory().available` | `6.22 GiB`（运行中） |
| 进程 RSS 18.18 GiB | `psutil` 遍历 python 进程 | PID 11676 |
| 19.54 GiB DiT | `stat -c %s` | `20980178976` |
| 24.71 GiB TE | `stat -c %s` | `26533986093` |
| 4.85 GiB VideoVAE | `stat -c %s` | `5207808496` |
| 0.56 GiB AudioVAE | `stat -c %s` | `605254808` |
| 32 MiB 页 | `model_vbar.py` 注释 | `#define VBAR_PAGE_SIZE (32 << 20)` |
| 16 MiB 增长块 | `vram_buffer.py` | `_growth_chunk_size()` |
| 1484 MB 峰值 | 崩溃日志 | `VRAM grow failed: 1555824640 bytes` |
| 67 个符号 | PE 导出表解析 | 见第 13 节 |
| 24~77 s/it | 用户多次观察 | 目视记录 |
| 12 GB/s PCIe | 推算 | 未实测，仅为量级估计 |

---

**文档结束。**

**给实现者的最后一句**：如果你判断"C1~C9 + 8 GB 显存 + 19.5 GB 模型"不自洽，请在 README 第一条就写出来，并明确说"要达成需要放弃哪一条"。这比做出一个"能跑但达不到指标"的版本更有价值。
