# 故障排查

## Pets 列表中看不到奶蛙

检查：

1. 安装目录是否为 `%USERPROFILE%\.codex\pets\naiwa-laugh-v4`；
2. 目录中是否同时存在 `pet.json` 和 `spritesheet.webp`；
3. `pet.json` 是否为有效 JSON；
4. `spritesheetPath` 是否为 `spritesheet.webp`；
5. 是否在 Settings → Pets 中点击了 Refresh。

## 仍然播放旧版动作

常见原因是旧 ID 或资源缓存。

处理顺序：

1. 确认选择的是 **奶蛙 NaiWa（大笑与思考版）**；
2. 确认 ID 是 `naiwa-laugh-v4`；
3. 刷新 Pets；
4. 完全退出并重新打开 Codex；
5. 检查旧的 `naiwa-laugh-v3` 是否仍被选中。

## 大笑后又出现旧跳跃

检查第 4 行 `jumping` 是否仍含旧姿势。只修改第 3 行 `waving` 不足以覆盖指针进入等交互路径。

当前 v4 已同时修改 `waving` 和 `jumping`。

## 思考姿势仍然在动

第 7 行前六格必须完全相同。请查看 [`qa/review-thinking.json`](https://github.com/Swordmynew/naiwa-petdex/blob/main/qa/review-thinking.json) 中：

```json
"static_cells_identical": true
```

如果自行修改图集，请比较最终 WebP 解码后的六个格子，而不只是比较源 PNG 文件。

## 出现白色或青色矩形背景

说明背景未正确转换为透明通道，或者色键面板被保留在图集中。

应检查：

- 图像模式是否为 RGBA；
- 背景 Alpha 是否为 0；
- `opaque_chroma_key_pixels` 是否为 0；
- `chroma_fringe_pixels` 是否为 0。

## 角色边缘发青

这是色键去除后残留的边缘颜色污染。需要运行边缘去色键处理，而不是简单把完全匹配的青色像素设为透明。

## 动作被裁切或跨格

每格尺寸固定为 192×208。检查角色非透明边界框是否留有安全边距，尤其是头顶、脚底、张开的手臂和大幅弯腰姿势。

## 图集尺寸错误

v2 图集必须是：

```text
1536 × 2288
```

如果高度是 1872，说明只有 9 行，缺少 v2 的两行注视方向。

## 图集正确但应用无法识别

确认 `pet.json` 包含：

```json
"spriteVersionNumber": 2
```

并检查 `spritesheetPath` 与实际文件名一致。

## 如何报告问题

建议在 Issue 中提供：

- Codex 桌面应用版本；
- 使用的宠物 ID；
- 触发问题的具体操作；
- 截图或录屏；
- `pet.json`；
- `spritesheet.webp` 的 SHA-256；
- 问题是否在刷新或重启后仍存在。
