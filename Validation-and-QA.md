# 验证与质量保证

项目同时使用确定性检查和视觉复核，避免只凭“看起来差不多”判断图集是否可用。

## 当前验证结果

| 检查项 | 结果 |
| --- | --- |
| v2 图集结构 | PASS |
| 尺寸 1536×2288 | PASS |
| RGBA 透明背景 | PASS |
| 使用格非空 | PASS |
| 未使用格透明 | PASS |
| 不透明色键残留 | 0 |
| 色键边缘残留 | 0 |
| 透明像素 RGB 残留 | 0 |
| 思考状态六格一致性 | PASS |
| 独立视觉 QA | PASS |
| 错误 | 0 |
| 警告 | 0 |

## 自动验证覆盖范围

### 图集结构

- 宽度、高度；
- 8×11 网格；
- `spriteVersionNumber: 2`；
- 每个状态的有效帧数量；
- 使用格与未使用格。

### 透明背景

- 完全透明区域；
- 色键泄漏；
- 角色边缘的青色色溢；
- 透明像素中不可见的 RGB 残留。

### 单格安全性

- 角色是否触碰边缘；
- 是否跨入相邻格；
- 是否缺失身体部分；
- 是否出现异常空洞；
- 非透明像素数量是否异常。

### 静态思考状态

最终 WebP 解码后直接比较第 7 行前六格。六格必须逐像素相同，第七和第八格必须为空。

## 视觉复核范围

- 同一角色身份是否贯穿全部 11 行；
- 头身比例、眼睛、腹部、手脚是否一致；
- 大笑动作是否还原为完整动作序列；
- 思考姿势是否明显且完全静止；
- 跑步方向是否正确；
- 是否存在阴影、漂浮特效、文字或背景；
- 播放时是否出现尺寸跳变、裁切或位置抖动。

## QA 文件

- [`validation.json`](https://github.com/Swordmynew/naiwa-petdex/blob/main/validation.json)：完整图集验证；
- [`qa/review-jumping.json`](https://github.com/Swordmynew/naiwa-petdex/blob/main/qa/review-jumping.json)：大笑交互帧；
- [`qa/review-thinking.json`](https://github.com/Swordmynew/naiwa-petdex/blob/main/qa/review-thinking.json)：静态思考帧；
- [`qa/chroma-despill.json`](https://github.com/Swordmynew/naiwa-petdex/blob/main/qa/chroma-despill.json)：边缘去色键；
- [`qa/run-summary.json`](https://github.com/Swordmynew/naiwa-petdex/blob/main/qa/run-summary.json)：版本与安装摘要；
- [`qa/contact-sheet.png`](https://github.com/Swordmynew/naiwa-petdex/blob/main/qa/contact-sheet.png)：完整视觉检查表。

## 发布前最低要求

1. `validation.json` 中 `ok` 必须为 `true`；
2. `errors` 和 `warnings` 必须为空；
3. 接触表中所有有效格都属于同一角色；
4. 未使用格完全透明；
5. 修改过的状态经过独立视觉复核；
6. `pet.json` 与 `spritesheet.webp` 一起发布。
