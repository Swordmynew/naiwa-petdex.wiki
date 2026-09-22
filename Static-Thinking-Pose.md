# 静态思考姿势

## 行为定义

当 Codex 接收输入并正在思考或处理任务时，奶蛙显示静态托腮姿势：

- 一只深棕色手位于下巴；
- 手指靠近嘴部，形成思考手势；
- 另一只手横过腹部，托住手肘；
- 眼睛睁大，视线略微偏向上方；
- 嘴巴闭合、表情平静；
- 保持完整全身和稳定站姿。

![静态思考姿势](https://raw.githubusercontent.com/Swordmynew/naiwa-petdex/main/qa/previews/thinking.png)

## 对应状态

该姿势放置在图集第 7 行 `running` 状态。

这里的 `running` 指任务正在运行或处理中，不是角色向左、向右移动的跑步状态。方向性跑步分别由第 1 行 `running-right` 和第 2 行 `running-left` 负责。

## 为什么复制六格

Codex v2 契约为 `running` 状态预留六个有效格。用户要求不设置动画，因此六个格子全部使用同一张静态图像。

最终校验确认：

- 六格宽高均为 192×208；
- 六格非透明像素数量相同；
- 六格边界框相同；
- 六格最终解码像素完全相同；
- 第 7、8 个未使用格完全透明。

因此应用轮播时不会产生动作、缩放、位置变化或抖动。

## 设计约束

为了在桌宠尺寸下仍能读出“思考”，姿势只使用身体语言，不添加：

- 问号；
- 思考气泡；
- 文字；
- UI 面板；
- 书本、电脑等新道具；
- 阴影、光晕或动态线。

## 验证文件

- [静态帧检查报告](https://github.com/Swordmynew/naiwa-petdex/blob/main/qa/review-thinking.json)
- [完整图集验证](https://github.com/Swordmynew/naiwa-petdex/blob/main/validation.json)
- [运行摘要](https://github.com/Swordmynew/naiwa-petdex/blob/main/qa/run-summary.json)
