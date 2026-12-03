# Dunhuang-LLLite（敦煌白描 · 服饰与动作控制）

给 **Anima** 用的 ControlNet-LLLite。吃一张敦煌白描线稿，把**服饰结构与动作姿态**带进出图，**不改变画风、不学五官**。

配合画风 LoRA（如 [Moyun-Anima](https://github.com/Howard0524/Moyun-Anima)）使用：线稿给姿态与衣服，画风 LoRA 给笔触与设色，脸由模型自己生成。

[![Base](https://img.shields.io/badge/base-Anima%20DiT%202B-black)](https://huggingface.co/circlestone-labs/Anima)
[![Type](https://img.shields.io/badge/type-ControlNet--LLLite-blue)]()
[![Size](https://img.shields.io/badge/weights-46%20MB-informational)](https://github.com/Howard0524/Dunhuang-LLLite/releases/download/v1/Dunhuang-LLLite-v1.safetensors)

---

## 它是什么，不是什么

| | 说明 |
|---|---|
| ✅ 是 | 一个条件控制适配器。输入一张线稿，输出人物的**身体姿态、服饰结构（宽袖／飘带／璎珞／腰饰）、肢体走向** |
| ✅ 是 | 与 LoRA 并列加载的独立组件，不碰画风 |
| ❌ 不是 | 画风 LoRA。它改变不了画风，出了水墨还是彩绘完全看你挂什么 LoRA |
| ❌ 不是 | 人脸模型。训练时**脸部已被遮白**，所以不会把线稿的程式化五官带进出图 |
| ❌ 不是 | 触发词模型。**不需要触发词**，给控制图就行 |

## 为什么遮掉脸部

敦煌白描的五官是程式化的：眼大、眼距宽、鼻嘴挤在下半部。第一版训练时保留完整线稿，结果 LLLite 把「敦煌脸」学成了映射的一部分，出图的脸全是那副比例。

第二版把控制图的**头部区域（人物顶部 5%–25% 高度、水平居中 46% 宽度）涂白**，只留脖子以下的线条。这样 LLLite 学不到面部映射，脸完全由基座与画风 LoRA 决定。

实测：六张验证图的五官全部回到正常比例。

## 训练

| 项 | 值 |
|---|---|
| 基座 | `anima-base-v1.0.safetensors` + `qwen_3_06b_base` + `qwen_image_vae` |
| 训练数据 | **83 对**（敦煌舞姿白描线稿 → 水墨正稿） |
| 控制图 | 线稿，脸部涂白，832×1216 白底居中 |
| 目标图 | 由画风 LoRA 生成的同姿态正稿 |
| caption | `moyun, hanfu, (dunhuang style:1.3), (flowing ribbons:1.3), (ornate jewelry:1.25), (wide sleeves:1.25), dancing, full body` |
| 结构 | `cond_emb_dim 64` / `mlp_dim 64` / `cond_dim 64` / `cond_resblocks 4` / ASPP / `cond_in_channels 3` |
| 目标层 | `self_attn_q_pre, self_attn_kv_pre` |
| 超参 | lr 1e-4 / AdamW8bit / constant / bf16 / batch 1 / **20 epoch** / seed 20261202 |
| 训练量 | 1660 步，耗时 2 小时 49 分 |
| 末轮 avr_loss | **0.0387** |
| 输出 | 46 MB，828 张量 |

## 用法

### ComfyUI 节点链

```
UNETLoader(anima-base-v1.0)
  → ModelPatchLoader(Dunhuang-LLLite-v1.safetensors)
  → AnimaLLLiteApply(model, model_patch, image=线稿, strength=1.0, end_percent=0.85)
  → LoraLoader(画风 LoRA，如 Moyun_Anima_v5 @ 0.85)
  → KSampler
```

`AnimaLLLiteApply` 是 ComfyUI 内置节点（`comfy_extras/nodes_model_patch.py`），不需要装第三方插件。LLLite 权重放 `ComfyUI/models/model_patches/`。

### 参数

| 参数 | 建议 | 说明 |
|---|---|---|
| `strength` | **1.0** | 低于 0.7 姿态会飘 |
| `end_percent` | **0.85** | 前 85% 采样锁骨架，后段放开让画风生长 |
| `start_percent` | 0.0 | 默认从头生效 |

### 配套提示词

画风靠你挂的 LoRA，这里给的是**敦煌服饰与色彩**：

```
(dunhuang style:1.3), (tianyi:1.25), (flowing ribbons:1.3),
(ornate jewelry:1.2), (wide sleeves:1.2),
(cinnabar red:1.35), (azurite blue:1.3), (malachite green:1.25), (gold leaf:1.3),
(mineral pigments:1.3), (rich colors:1.3),
(auspicious clouds:1.3), (dunhuang clouds:1.25), (cloud pattern:1.2)
```

要背景有祥云，记得给画面留空：`(flowing ribbons:1.2)` 降一点，云才长得出位置。

## 案例

全部用 Anima + Moyun-Anima v5 画风 LoRA + 本 LLLite，832×1216，8 步 / CFG 1.5。控制图都是**没参与训练**的飞天线稿。

**腾空 · 双金祥云**

![飞天祥云](showcase/01-flying-clouds.png)

**石绿大袍 · 金黄飘带**

![绿金飘带](showcase/02-green-gold-ribbons.png)

| 持杖飞行 | 舞姿 · 石青飘带 |
|:---:|:---:|
| <img src="showcase/03-staff-flight.png" width="300"> | <img src="showcase/04-dance-green.png" width="300"> |

完整提示词见 [showcase/README.md](showcase/README.md)。

## 实测能力

| 能力 | 表现 |
|---|---|
| 姿态迁移 | 训练集外的飞天线稿（腾空、持杖、捧盘）姿态都能对上 |
| 服饰结构 | 宽袖、飘带走向、璎珞、腰饰跟着线稿走 |
| 画面留白 | 保留，不铺满背景 |
| 多人场景 | 第一版会塌成一人；本版未针对多人优化，建议一张线稿一个人 |
| 手部 | 保留线稿的手势，手指细节弱于无控制时 |

## 已知限制

1. **题字与墨点**：训练目标图（画风 LoRA 生成的）里带少量题款与墨点，被部分学入。出图负向里把墨点组提到 1.8–1.9 可压到只剩零星。
2. **多人线稿**：未训练多人场景，三人群像会塌成单人。
3. **头部朝向**：脸被遮掉了，转向、俯仰靠提示词控制（`profile` / `looking at viewer` / `from above`）。
4. **只配 Anima**：这是 `anima-preview/control-net-lllite` 格式，SDXL／SD1.5 用不了。

## 下载

**[⬇ Dunhuang-LLLite-v1.safetensors（46 MB）](https://github.com/Howard0524/Dunhuang-LLLite/releases/download/v1/Dunhuang-LLLite-v1.safetensors)**

体积 **48258912 字节**，SHA256 `62c6401d88fe428d0b7f3d2820d57937279006adb38e75aeea252f5dc95a1d45`。

放进 `ComfyUI/models/model_patches/`。

## 许可

**非商业 + 署名**。可以免费使用、公开发布生成的图、修改、非商业场景再分发；不可商用、转售、去掉署名与许可。

再分发请保留本仓库地址：<https://github.com/Howard0524/Dunhuang-LLLite>

底模 Anima 的许可另行适用，见 [circlestone-labs/Anima](https://huggingface.co/circlestone-labs/Anima)。

训练用的线稿素材来自公开的敦煌白描合集，仅用于研究；落地商用前请自行核实素材授权。
