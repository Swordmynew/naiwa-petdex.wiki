# 捧腹大笑动作与修复记录

## 目标

交互时让奶蛙表现为明显的捧腹大笑，而不是普通挥手或旧版跳跃动作。

## 曾经出现的问题

早期修复只修改了 `waving`（第 3 行）。实际运行时，指针进入宠物区域会使用 `jumping`（第 4 行），因此用户可能先看到新版大笑，随后又切回旧的跳跃动作。

这不是图集没有保存，而是两个不同应用状态先后被触发。

## 修复方法

当前版本同时覆盖两个相关状态：

- `waving`：4 帧捧腹大笑；
- `jumping`：5 帧捧腹大笑。

第 4 行动作顺序：

1. 双手捧腹起势；
2. 仰头张嘴大笑；
3. 身体前倾、弯腰捧腹；
4. 回弹并把一只手抬到头部附近；
5. 站立大笑并回到循环起点。

## 预览

### `waving`

![waving laugh](https://raw.githubusercontent.com/Swordmynew/naiwa-petdex/main/qa/previews/waving.gif)

### `jumping`

![jumping laugh](https://raw.githubusercontent.com/Swordmynew/naiwa-petdex/main/qa/previews/jumping.gif)

## 验收要点

- 第 4 行不能残留腾空、落地或普通跳跃姿势；
- 双脚基线在循环中保持稳定；
- 角色身份、腹部颜色、眼睛、手脚材质保持一致；
- 没有地面阴影、速度线、笑声文字或漂浮符号；
- 未使用格必须透明；
- 图集通过结构和透明背景验证。

## 相关证据

- [完整图集](https://github.com/Swordmynew/naiwa-petdex/blob/main/qa/contact-sheet.png)
- [交互帧检查](https://github.com/Swordmynew/naiwa-petdex/blob/main/qa/review-jumping.json)
- [修复记录](https://github.com/Swordmynew/naiwa-petdex/blob/main/qa/repair-notes.md)
