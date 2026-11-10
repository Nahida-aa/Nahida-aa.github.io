---
title: Hyprland
---

## ⚠️ 包冲突记录

**`garuda-hyprland-settings` 与 `garuda-mokka`  等 KDE/桌面主题包互斥。**

- `garuda-hyprland-settings` 的 `PKGBUILD` 里声明 `conflicts=(garuda-mokka garuda-dr460nized garuda-kde-settings ...)`
- 安装 `garuda-hyprland-settings` 时 **pacman 会强制卸载** 已安装的 `garuda-mokka`，导致：
  - Plasma Look-and-Feel 主题文件被删除（`/usr/share/plasma/look-and-feel/Mokka/` 消失）
  - 用户 `~/.config/kdeglobals` 仍指向 `LookAndFeelPackage=Mokka` → 启动报错 "couldn't find config: mokka.jsonc"、标题栏消失、剪贴板失效、GTK/Qt 主题回退

**恢复方法**：

```bash
sudo pacman -S garuda-mokka          # 装回主题包
lookandfeeltool --apply Mokka        # 重新应用全局主题, # 部分软件需要关闭重新打开
nohup plasmashell --replace &>/dev/null & disown     # 热重载 Plasma
```

> **教训**：在已有 Garuda KDE 主题的系统上尝试 Hyprland，请**先备份/记录主题包**，或改用 `garuda-hyprland` 独立 ISO，不要在主力 KDE 系统上混装。

## 桌面
