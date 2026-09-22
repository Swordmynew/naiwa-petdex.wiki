# 安装与更新

本页说明如何在 Windows 上安装、选择和更新奶蛙桌宠。

## 环境要求

- 已安装支持自定义 Pets 的 Codex 桌面应用；
- 能够访问当前 Windows 用户的 `%USERPROFILE%\.codex\pets\` 目录；
- 使用本项目根目录中的 `pet.json` 和 `spritesheet.webp`。

## 方法一：下载 ZIP

1. 打开 [项目主页](https://github.com/Swordmynew/naiwa-petdex)。
2. 点击 **Code → Download ZIP**。
3. 解压下载文件。
4. 创建目录：

   ```text
   %USERPROFILE%\.codex\pets\naiwa-laugh-v4
   ```

5. 将以下文件复制到该目录：

   ```text
   pet.json
   spritesheet.webp
   ```

6. 打开 Codex 的 **Settings → Pets**。
7. 点击 **Refresh**。
8. 选择 **奶蛙 NaiWa（大笑与思考版）**。

## 方法二：Git + PowerShell

```powershell
git clone https://github.com/Swordmynew/naiwa-petdex.git

$target = Join-Path $env:USERPROFILE ".codex\pets\naiwa-laugh-v4"
New-Item -ItemType Directory -Force -Path $target | Out-Null
Copy-Item -LiteralPath ".\naiwa-petdex\pet.json" -Destination $target -Force
Copy-Item -LiteralPath ".\naiwa-petdex\spritesheet.webp" -Destination $target -Force
```

随后在 Codex 的宠物设置中刷新并选择奶蛙。

## 验证安装文件

目标目录应当是：

```text
%USERPROFILE%\.codex\pets\naiwa-laugh-v4\
├── pet.json
└── spritesheet.webp
```

`pet.json` 中的关键字段：

```json
{
  "id": "naiwa-laugh-v4",
  "displayName": "奶蛙 NaiWa（大笑与思考版）",
  "spriteVersionNumber": 2,
  "spritesheetPath": "spritesheet.webp"
}
```

## 从旧版本更新

建议把新版本安装到 `naiwa-laugh-v4`，不要直接覆盖仍在运行中的旧目录。这样可以避免桌面应用继续使用已经缓存的旧图集。

更新完成后：

1. 在 Pets 页面点击 **Refresh**；
2. 明确选择 v4；
3. 确认思考状态显示托腮姿势；
4. 确认鼠标交互仍能播放捧腹大笑。

旧版本如果不再需要，可以在确认 v4 正常后移除。

## 完整性校验

当前 `spritesheet.webp` 的 SHA-256：

```text
05401DBE6E75515B6EAB796C0D567D169E668A7AD3406871D95768BEBF993CC1
```

PowerShell 校验命令：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\spritesheet.webp"
```

如果哈希不同，可能是下载不完整、文件被重新编码，或者使用了其他版本。

## 仍显示旧动作怎么办

请依次执行：

1. 检查安装目录是否为 `naiwa-laugh-v4`；
2. 检查 `pet.json` 的 `id` 是否为 `naiwa-laugh-v4`；
3. 在 Settings → Pets 中点击 Refresh；
4. 重新选择 **奶蛙 NaiWa（大笑与思考版）**；
5. 如果当前 Codex 窗口仍缓存旧资源，完全退出并重新打开 Codex。

更多问题参见 [[故障排查|Troubleshooting]]。
