# Codex v2 图集规格

本页介绍奶蛙所使用的 Codex 宠物 v2 图集结构。

## 基本参数

| 项目 | 值 |
| --- | --- |
| 文件 | `spritesheet.webp` |
| 图像模式 | RGBA |
| 总宽度 | 1536 像素 |
| 总高度 | 2288 像素 |
| 列数 | 8 |
| 行数 | 11 |
| 单格宽度 | 192 像素 |
| 单格高度 | 208 像素 |
| 版本字段 | `spriteVersionNumber: 2` |

计算关系：

```text
8 × 192 = 1536
11 × 208 = 2288
```

## 坐标定位

第 `row` 行、第 `column` 列单元格的左上角：

```text
x = column × 192
y = row × 208
```

例如 `running` 状态位于第 7 行：

```text
y = 7 × 208 = 1456
```

它占用纵向范围 `1456–1663`。

## 标准行顺序

```text
row 0   idle
row 1   running-right
row 2   running-left
row 3   waving
row 4   jumping
row 5   failed
row 6   waiting
row 7   running / processing
row 8   review
row 9   look 000–157.5
row 10  look 180–337.5
```

## 透明背景要求

- 角色之外的像素必须透明；
- 完全透明像素的 RGB 也应归零，避免隐藏色彩残留；
- 未使用格必须全部透明；
- 不应出现白底、黑底、棋盘格、色键面板或地面阴影；
- 角色边缘不得残留青色或绿色色键。

## 安全边距

角色的头、手、脚和动作极值都应留在 192×208 单格内部。推荐保持稳定的脚部基线和左右安全边距，避免播放时出现裁切、跳动或跨格。

## 为什么静态状态仍有六格

应用按状态契约读取固定数量的格子。要让 `running` 看起来完全静止，同时保持格式兼容，正确方法是保留六个有效格，但让六格使用完全相同的 RGBA 像素。

只填第一格、把其他格留空可能导致闪烁；改变帧数也可能破坏应用对标准图集的读取。

## v2 字段的重要性

`pet.json` 必须包含：

```json
"spriteVersionNumber": 2
```

如果缺少该字段，应用可能按旧版 9 行图集解释资源，导致 11 行图集无法正确读取。

## 完整图集

![完整图集](https://raw.githubusercontent.com/Swordmynew/naiwa-petdex/main/qa/contact-sheet.png)
