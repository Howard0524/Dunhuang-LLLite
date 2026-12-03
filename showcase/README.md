# 案例图

全部用 **Anima + Moyun-Anima v5 画风 LoRA + Dunhuang-LLLite v1** 出图，832×1216，8 步 / CFG 1.5 / euler + simple。
控制图都是**未参与训练**的敦煌飞天线稿。

| 文件 | 内容 | 色彩 |
|---|---|---|
| `01-flying-clouds.png` | 腾空飞行，双臂展开，背景双金祥云 | 石绿 + 金 + 石青 |
| `02-green-gold-ribbons.png` | 空中舞姿，金黄飘带成波浪铺满下半幅 | 石绿 + 金黄 + 朱砂 |
| `03-staff-flight.png` | 持杖飞掠，飘带绕身成环 | 石绿 + 朱砂 |
| `04-dance-green.png` | 舞姿，石青双飘带交叉 | 石青 + 石绿 |

## 提示词（四张共用）

```
moyun, 1girl, (artistic:1.35), (expressive brush strokes:1.45), (dry brush:1.3),
(ink texture:1.3), (ink and color wash:1.45), (ink outline:1.4), (clean lineart:1.35),
(lineart:1.35), (flat coloring:1.35), (flat color:1.3), (minimal shading:1.3),
(two tone shading:1.25), (dynamic pose:1.3), (flying:1.3), (flowing ribbons:1.35),
(dunhuang style:1.3), (tianyi:1.25), (ornate jewelry:1.2), (wide sleeves:1.2),
(cinnabar red:1.4), (azurite blue:1.35), (malachite green:1.3), (gold leaf:1.35),
(mineral pigments:1.3), (rich colors:1.3), (vivid colors:1.25),
(auspicious clouds:1.3), (dunhuang clouds:1.25), (cloud pattern:1.2), full body
```

## 负向（四张共用）

```
worst quality, low quality, lowres, blurry, bad anatomy, bad hands, extra digits,
fewer digits, 3d, realistic, photo,
(text:1.6), (chinese text:1.8), (calligraphy:1.7), (seal:1.7), (red seal:1.8),
(stamp:1.7), (signature:1.7), (kanji:1.6), (writing:1.6), (inscription:1.6),
(lettering:1.6), (vertical text:1.6), (brush writing:1.6), (watermark:1.6), (logo:1.5), scroll,
(screentone:1.6), (halftone:1.6), (dot pattern:1.5), (paper grain:1.3),
(ink splatter:1.9), (ink drop:1.8), (ink stain:1.8), (ink blot:1.7),
(black dots:1.8), (ink spot:1.8), (black fluid:1.6),
(speech bubble:1.6), (comic panel:1.6),
(white outline:1.7), (outline:1.3),
(multiple views:1.5), (collage:1.45),
(half-closed eyes:1.4), (dead eyes:1.45),
(realistic skin:1.5), (3d render:1.45), (gradient shading:1.35)
```

墨点组（`ink splatter` 到 `black fluid`）提到 1.7–1.9 是为压训练集带出的墨点。

## 参数

| 项 | 值 |
|---|---|
| 尺寸 | 832×1216 |
| 步数 / CFG | 8 / 1.5 |
| 采样 / 调度 | euler / simple |
| LoRA | `Moyun_Anima_v5.safetensors` @ 0.9 |
| LLLite | `Dunhuang-LLLite-v1.safetensors` strength **1.0** / end_percent **0.85** |
| seed | 997001 – 997004 |

## 关于题字

`01`、`04` 原图干净；`02`、`03` 出图时带题款与朱印，已用补纸处理。根因是训练目标图里带的，本版未清理。
