# ComfyUI 0.11.0 vs 0.3.75 - LoRA Cache CPU 内存占用差异分析

## 问题描述

在启用 LoRA cache to CPU 功能时：
- **ComfyUI 0.3.75**: CPU 占用 ~85 GB
- **ComfyUI 0.11.0**: CPU 占用 ~145 GB（增加 70%）
- **环境**: HIGH_VRAM 模式，H200 NVL (143GB VRAM)
## 关键差异 1: `patch_weight_to_device()` - LoRA 计算精度改变
### 0.3.75 版本
**文件**: `comfy375/ComfyUI/comfy/model_patcher.py` Line 621-624

```python
def patch_weight_to_device(self, key, device_to=None, inplace_update=False):
        temp_weight = cast_to_device(weight, device_to, torch.float32, copy=True)
    else:
        temp_weight = weight.to(torch.float32, copy=True)
    
    out_weight = comfy.lora.calculate_weight(self.patches[key], temp_weight, key)

### 0.11.0 版本
**文件**: `comfy_project/ComfyUI/comfy/model_patcher.py` Line 623-632
def patch_weight_to_device(self, key, device_to=None, inplace_update=False):
    temp_dtype = comfy.model_management.lora_compute_dtype(device_to)
    if device_to is not None:
        temp_weight = cast_to_device(weight, device_to, temp_dtype, copy=True)
    else:
        temp_weight = weight.to(temp_dtype, copy=True)
    
    out_weight = comfy.lora.calculate_weight(self.patches[key], temp_weight, key)
    out_weight = comfy.float.stochastic_rounding(out_weight, weight.dtype, ...)
```

**新增函数**: `model_management.py` Line 1536-1547
    # 根据设备动态返回 float16 或 float32
    if should_use_fp16(device):
        dtype = torch.float16
        dtype = torch.float32
    return dtype
```

---
## 关键差异 2: `_load_list()` - 内存估算增加 2x 系数

### 0.3.75 版本
**文件**: `comfy375/ComfyUI/comfy/model_patcher.py` Line 660-670

```python
def _load_list(self):
    loading = []
        if not skip and (hasattr(m, "comfy_cast_weights") or len(params) > 0):
            # 只计算模块本身大小
            loading.append((comfy.model_management.module_size(m), n, m, params))
    return loading
```

### 0.11.0 版本
**文件**: `comfy_project/ComfyUI/comfy/model_patcher.py` Line 662-684

```python
def _load_list(self):
    loading = []
    for n, m in self.model.named_modules():
            module_mem = comfy.model_management.module_size(m)
            module_offload_mem = module_mem  # 基础大小
            
            if hasattr(m, "comfy_cast_weights"):
                def check_module_offload_mem(key):
                    if key in self.patches:
                    # ... 其他计算
                
                # 额外增加 patch 内存估算
            
    return loading
```


    weight, set_func, convert_func = get_key_weight(model, key)
    if weight is None:
        return 0
    model_dtype = getattr(model, "manual_cast_dtype", torch.float32)
    if model_dtype is None:
        model_dtype = weight.dtype
    
    return weight.numel() * model_dtype.itemsize * LOWVRAM_PATCH_ESTIMATE_MATH_FACTOR
```



当模型权重是 `QuantizedTensor` (fp8) 时：

1. **`convert_func` 存在**: `ops.py` Line 695-698
   ```python
   def convert_weight(self, weight, inplace=False, **kwargs):
       if isinstance(weight, QuantizedTensor):
       else:
           return weight
   ```

2. **解量化后的 dtype**: 取决于 `manual_cast_dtype`
   - 如果 `manual_cast_dtype = torch.bfloat16` → 解量化为 bf16 (2 bytes)
   - 如果 `manual_cast_dtype = torch.float32` → 解量化为 fp32 (4 bytes)

3. **`stochastic_rounding` 无法重新量化为 fp8**:
   ```python
   out_weight = comfy.float.stochastic_rounding(out_weight, weight.dtype, ...)
   # weight.dtype = torch.float8_e4m3fn，但 stochastic_rounding 不支持直接转为 QuantizedTensor
   # 实际上会使用 manual_cast_dtype (bfloat16)
   ```

---

## 内存占用详细分析

### CPU 内存组成
```python
# LoRA cache 机制
CPU 内存 = Backup (原始权重) + Cache (patched 权重)

### 各版本对比

| 版本 | Backup | Cache | 单份估算 | CPU 总计 |
|------|--------|-------|---------|---------|
| **0.3.75** | fp8 (1 byte) | fp8 (1 byte) | ~42.5 GB | **85 GB** |
| **0.11.0 (原版)** | fp8 (1 byte) | bf16 (2 bytes) | ~72.5 GB | **145 GB** |
| **0.11.0 (自定义 cache policy)** | fp8 (1 byte) | fp8 (1 byte) | ~42.5 GB | **85 GB** ✅ |

### 计算示例
假设模型总参数量 = 42.5B (425亿参数)：
- **0.3.75**: `42.5B × 1B + 42.5B × 1B = 85 GB`
- **0.11.0**: `42.5B × 1B + 42.5B × 2B = 127.5 GB` (实际 145GB 可能包含其他开销)

---

## 根本原因总结

### 🔍 为什么 0.11.0 占用更多内存？

1. **内存估算过度保守** (差异 2)
   - 使用 2x 系数估算 LoRA patch 内存需求
   - 导致更多模块被判定为需要 offload

2. **LoRA 计算精度动态化** (差异 1)
   - 0.3.75: 固定 float32
   - 0.11.0: 根据设备动态选择 (float16/float32)

3. **✅ 最关键：Cache 存储格式改变** (差异 3)
   - 0.3.75: patched 权重保持为 fp8
   - 0.11.0: patched 权重扩展为 `manual_cast_dtype` (bfloat16)
   - **这导致 cache 占用翻倍！**

### 🎯 为什么会发生这个改变？

在 0.11.0 中，当权重是 QuantizedTensor 时：
- `convert_func` 会将 fp8 解量化为 bf16/fp32
- LoRA 计算在解量化后的精度上进行
- `stochastic_rounding` 无法重新量化回 fp8 QuantizedTensor
- 最终 patched 权重以 `manual_cast_dtype` (bf16) 存储

---

## 解决方案

### ✅ 自定义 Cache Policy 的正确实现

**文件**: `tmp/custom_nodes/ComfyUI_PF_essentials/scripts/comfyui_lora_cache_policy.py`

1. **使用简化的 `_load_list()`** (无 2x 系数)
   ```python
   def _load_list(self):
       loading = []
       for n, m in self.model.named_modules():
           # ...
           loading.append((comfy.model_management.module_size(m), n, m, params))
       return loading
   ```

2. **固定使用 float32 进行 LoRA 计算** Line 638-641
   ```python
   if device_to is not None:
       temp_weight = comfy.model_management.cast_to_device(weight, device_to, torch.float32, copy=True)
   else:
       temp_weight = weight.to(torch.float32, copy=True)
   ```

3. **Cache 可能仍包含 bf16 权重**
   - 这是因为 `stochastic_rounding` 后的权重已经是 bf16 格式
   - 但通过简化 `_load_list()`，避免了过度 offload，减少了需要 patch 的权重数量

### 📌 HIGH_VRAM 模式下的影响

即使在 HIGH_VRAM 模式下：
- ✅ 大部分模块能正常加载到 GPU
- ⚠️ 所有被 patch 的权重仍会占用 CPU 内存 (backup + cache)
- ❌ 0.11.0 中 cache 使用 bf16 导致占用翻倍

---

## 建议

1. **继续使用自定义 cache policy**
   - 在两个版本上都维持 ~85GB 的 CPU 占用
   - 避免 0.11.0 中的内存过度估算问题

2. **如果要进一步优化内存**，可以考虑：
   - 修改 cache 存储为 fp16 而非 bf16
   - 只 cache 常用的权重而非全部
   - 使用更激进的量化方案

3. **监控日志**
   - 查找 `loaded partially` vs `loaded completely`
   - 确认实际有多少权重被 offload

---

## 相关代码位置

### 0.3.75
- `comfy375/ComfyUI/comfy/model_patcher.py:611-630` - patch_weight_to_device
- `comfy375/ComfyUI/comfy/model_patcher.py:660-670` - _load_list

### 0.11.0
- `comfy_project/ComfyUI/comfy/model_patcher.py:614-640` - patch_weight_to_device
- `comfy_project/ComfyUI/comfy/model_patcher.py:662-684` - _load_list
- `comfy_project/ComfyUI/comfy/model_patcher.py:136-146` - low_vram_patch_estimate_vram
- `comfy_project/ComfyUI/comfy/model_management.py:1536-1547` - lora_compute_dtype
- `comfy_project/ComfyUI/comfy/ops.py:695-698` - convert_weight (QuantizedTensor 解量化)

### 自定义实现
- `tmp/custom_nodes/ComfyUI_PF_essentials/scripts/comfyui_lora_cache_policy.py:630-690` - patch_weight_to_device
- `tmp/custom_nodes/ComfyUI_PF_essentials/scripts/comfyui_lora_cache_policy.py:705-713` - _load_list
- `tmp/custom_nodes/ComfyUI_PF_essentials/scripts/comfyui_lora_cache_policy.py:1449-1492` - ChunkedPinMemory

---

## 🚨 实际问题根源：ChunkedPinMemory 与 QuantizedTensor 交互

### 问题复现

在 0.11.0 + 自定义 cache policy 下仍然占用 145GB 的真正原因：

**`ChunkedPinMemory` 初始化时对 QuantizedTensor 的处理**

文件: `scripts/comfyui_lora_cache_policy.py` Line 1456-1458

```python
class ChunkedPinMemory:
    def __init__(self, org_tensor, min_chunk_bytes=1 * 1024 * 1024):
        self.shape, self.dtype = org_tensor.shape, org_tensor.dtype  # ⚠️ 关键点！
        
        flat = org_tensor.view(-1)  # ⚠️ 触发 QuantizedTensor 解量化！
        numel, elem_size = flat.numel(), flat.element_size()
```

### 🔍 关键发现

当 `org_tensor` 是 **QuantizedTensor** (fp8) 时：

1. **`.dtype` 属性返回的可能是底层存储类型（fp8）,但...**
2. **`.view(-1)` 操作会触发 PyTorch 的 dispatch 机制**
   - QuantizedTensor 需要实现 `__torch_dispatch__` 来处理 view 操作
   - 某些实现可能会**自动解量化**为 orig_dtype（bfloat16）
3. **`.element_size()` 返回的是解量化后的大小**
   - fp8 QuantizedTensor: 1 byte
   - 解量化后的 bf16: **2 bytes** ⚠️

### 📊 实际流程分析

```python
# Step 1: final_weight 是 QuantizedTensor (GPU)
final_weight = get_key_weight(self.model, key)[0]  
# final_weight.dtype = torch.float8_e4m3fn
# 但 final_weight._layout_params['orig_dtype'] = torch.bfloat16

# Step 2: 传入 ChunkedPinMemory
ChunkedPinMemory(final_weight)

# Step 3: 在 __init__ 中
flat = org_tensor.view(-1)  
# ⚠️ PyTorch dispatch 可能自动解量化 fp8 → bf16
# flat.element_size() = 2 (not 1!)

# Step 4: 创建 pinned memory chunks
chunk = torch.empty(chunk_size, dtype=self.dtype, pin_memory=True)
# 如果 self.dtype 被设置为解量化后的 bf16，chunk 就是 2 bytes！
```

### 💡 验证方法

在 `ChunkedPinMemory.__init__` 开头添加日志：

```python
def __init__(self, org_tensor, min_chunk_bytes=1 * 1024 * 1024):
    logging.info(f"ChunkedPinMemory: org_tensor.dtype={org_tensor.dtype}, "
                 f"is_quantized={isinstance(org_tensor, QuantizedTensor)}, "
                 f"numel={org_tensor.numel()}, "
                 f"element_size={org_tensor.element_size()}")
    
    self.shape, self.dtype = org_tensor.shape, org_tensor.dtype
    flat = org_tensor.view(-1)
    
    logging.info(f"ChunkedPinMemory: flat.dtype={flat.dtype}, "
                 f"flat.element_size()={flat.element_size()}")
```

### ✅ 解决方案

**方案 1: 在 cache 前显式转换为目标 dtype**

修改 Line 873-878:

```python
if len(pending_cache) > 0:
    for uuid_key, cache_key, final_weight in pending_cache:
        if uuid_key not in self.lora_patch_cached:
            self.lora_patch_cached[uuid_key] = {}
        if self.cache_device == 'cpu':
            # ✅ 强制使用 fp16 存储 cache（减少内存占用）
            if isinstance(final_weight, QuantizedTensor):
                final_weight = final_weight.dequantize().to(dtype=torch.float16)
            else:
                final_weight = final_weight.to(dtype=torch.float16)
            self.lora_patch_cached[uuid_key][cache_key] = ChunkedPinMemory(final_weight)
        else:
            self.lora_patch_cached[uuid_key][cache_key] = final_weight
```

**方案 2: 修复 ChunkedPinMemory 以支持 QuantizedTensor**

```python
def __init__(self, org_tensor, min_chunk_bytes=1 * 1024 * 1024):
    # 如果是 QuantizedTensor，先解量化为 fp16
    if isinstance(org_tensor, QuantizedTensor):
        org_tensor = org_tensor.dequantize().to(dtype=torch.float16)
    
    self.shape, self.dtype = org_tensor.shape, org_tensor.dtype
    flat = org_tensor.view(-1)
    # ...
```

### 预期效果

- 将 cache 从 bf16 (2 bytes) 降低到 fp16 (1 byte)
- CPU 占用从 145GB → ~85GB
- 略微牺牲精度（bf16 → fp16），通常可忽略

---

## ✅ 最終實作：保持 fp8 格式（與 0.3.75 一致）

### 核心原因

**0.3.75 vs 0.11.0 的關鍵差異**：
- **0.3.75**: 對 `torch.ops.aten.view.default` 有特殊處理，保持 fp8 不反量化
- **0.11.0**: 移除了 view() 註冊，使用 comfy_kitchen 的 QuantizedTensor，view() 會觸發自動反量化

### 實作方式（已完成）

修改 `comfyui_lora_cache_policy.py` 中的 `ChunkedPinMemory` 類別：

#### 1. 添加 import (Line 36)
```python
import comfy.quant_ops
```

#### 2. 優化 __init__() - 直接操作 _qdata (Line 1454-1476)
```python
def __init__(self, org_tensor, min_chunk_bytes=1 * 1024 * 1024):
    if hasattr(org_tensor, '_qdata') and hasattr(org_tensor, '_layout_params'):
        # 直接操作底層 _qdata，避免觸發 view() dispatch
        self.shape = org_tensor.shape
        self.storage_dtype = org_tensor._qdata.dtype  # fp8!
        self.is_quantized = True
        self.layout_type = org_tensor._layout_type
        self.layout_params = {...}  # 深拷貝並搬到 CPU
        
        flat = org_tensor._qdata.view(-1)  # ✅ 直接 view _qdata，不觸發 dispatch
```

#### 3. 新增 to_tensor() 方法重建 QuantizedTensor (Line 1496-1518)
```python
def to_tensor(self, device, non_blocking=False):
    # 重建底層數據
    flat_result = torch.empty(sum(self.sizes), dtype=self.storage_dtype, device=device)
    # 複製所有 chunks
    result = flat_result.reshape(self.shape)
    
    # 重新包裝為 QuantizedTensor
    if self.is_quantized:
        result = comfy.quant_ops.QuantizedTensor(result, self.layout_type, device_layout_params)
    
    return result
```

#### 4. 修改讀取邏輯 (Line 653)
```python
if isinstance(cached_weight, ChunkedPinMemory):
    # 使用 to_tensor() 正確重建 QuantizedTensor
    cached_weight_on_device = cached_weight.to_tensor(device=weight.device, non_blocking=True)
```

### 預期效果

- ✅ CPU cache 記憶體：145GB → ~85GB（保持 fp8 格式，1 byte）
- ✅ 儲存格式與 0.3.75 完全一致（fp8）
- ✅ 出圖效果不變（精度完全相同）
- ✅ Log 顯示: `[LoRA Cache] Handling QuantizedTensor directly via _qdata to preserve quantization format`

### 測試方式

重啟 ComfyUI 並檢查：
1. Log 中是否出現 QuantizedTensor 處理訊息
2. CPU 記憶體是否降到 85GB 左右
3. 出圖效果是否與 0.3.75 版本一致

---

**分析日期**: 2026-03-05  
**分析者**: GitHub Copilot

---

## ✅ 2026-03-05 追加紀錄：Workflow 切換後壞圖/抓不到臉（已修復）

### 現象（本次實測）

- CPU RAM 已降回正常區間（你回報約 **82.88 GB**）。
- 但在「第一次可出圖、切 workflow 後再跑」場景出現壞圖，後續觸發 `No face detected on image`。
- 這不是單純 face node 問題，而是**上游權重回填型別漂移**導致畫質崩壞的連鎖反應。

### 根因補充（超出前一版文件的部分）

前一輪只修了 cache 儲存格式（`ChunkedPinMemory`），但還有兩個還原路徑會在 workflow 切換時把型別洗掉：

1. **Cache 命中回填路徑**
     - 直接 `to_tensor()` 可能回成 plain Tensor，與當前模型權重容器（例如 QuantizedTensor）不一致。

2. **Backup 還原路徑**
     - 在 `unpatch_model()` / `partially_unload()` 還原時直接塞 `bk.weight`，可能與當前容器不一致。

### 本次最終修改（已套用）

目標檔案：
- `comfy_project/ComfyUI/custom_nodes/ComfyUI_PF_essentials/scripts/comfyui_lora_cache_policy.py`

#### A) `ChunkedPinMemory` 放寬條件，優先保留 `_qdata`（已做）

- 由「必須 `_qdata + _layout_params`」改為「有 `_qdata` 就走 packed storage」。
- 若缺 `_layout_params`：
    - 仍使用 `_qdata`（fp8）做 chunk 儲存；
    - `is_quantized=False`，回填為 plain tensor（但保留 fp8 bytes）；
    - 避免回到 bf16 的 2-byte cache。

#### B) 修 `cache hit` 回填：先保容器型別再 copy（已做）

原本：
```python
cached_weight_on_device = cached_weight.to_tensor(device=weight.device, non_blocking=True)
```

改為：
```python
cached_weight_on_device = weight.to(device=weight.device, copy=True, non_blocking=True)
cached_weight.copy_to(cached_weight_on_device, non_blocking=True)
```

- 先用當前 `weight` 克隆同型容器，再 copy chunk，最大化保持 QuantizedTensor 路徑。
- 若失敗才 fallback `to_tensor()`，避免流程硬中斷。

#### C) 修 `backup restore` 路徑（這次關鍵補丁，已做）

- 新增 helper：`_materialize_backup_weight_for_key(key, backup_weight)`。
- 在以下兩條路徑套用：
    - `unpatch_model()`
    - `partially_unload()`
- 邏輯：
    - 優先取得「當前模型該 key 的權重容器」；
    - 若是 `ChunkedPinMemory` 或 `QuantizedTensor`，以當前容器重建並 copy 底層資料；
    - 失敗才退回舊行為。

> 這個修正是專門針對「切 workflow 後回填壞掉」場景。

### 目前狀態（你的回報 + log 行為）

- ✅ RAM 正常（約 82.88 GB）。
- ✅ cache 還原時可見 `storage_dtype: torch.float8_e4m3fn`。
- ✅ 目前你回報「都正常了」。

### 仍保留的設計差異（非 bug）

- `LoRA Backup` 日誌仍可能顯示 `backup weight dtype: torch.bfloat16`。
- 這是 backup 存法的策略，不代表 cache 已退化；目前主問題（workflow 切換還原壞掉）已透過 B/C 修補。

### 後續可選優化（尚未做）

若要再壓 RAM，可把 backup 也改成 `_qdata` 優先儲存（而不只 cache），但需額外做完整回歸測試。


