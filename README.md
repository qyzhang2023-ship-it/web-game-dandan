# 弹弹格斗场

一个无需安装依赖、无需构建的 HTML Canvas 像素风格格斗小游戏。玩家对战电脑 AI。

## 本地运行

直接用浏览器打开 `index.html` 即可。

## 操作

| 按键 | 动作 |
|---|---|
| A / D | 向左 / 向右移动 |
| W | 跳跃 |
| S | 蹲下 |
| S + A / D | 向左 / 向右翻滚 |
| J | 普通拳击 |
| L | 踢击 |
| J + K | 远程手炮 |
| I + K | 地面地刺 |
| 空格 | 对局结束后重新开始 |

## 攻防规则

- 蹲下和翻滚可以躲避普通拳脚攻击与手炮。
- 跳跃可以躲避地刺。
- 拳脚攻击需要靠近对手。
- 电脑对手会根据距离尝试接近、跳跃、蹲防和反击。

## 发布到 GitHub Pages

1. 打开仓库 **Settings → Pages**。
2. 在 **Build and deployment** 中选择 **Deploy from a branch**。
3. Branch 选择 `main`，目录选择 `/(root)`，点击 **Save**。
4. 等待 GitHub Pages 完成部署。

发布地址通常为：

https://qyzhang2023-ship-it.github.io/web-game-dandan/

如果 Pages 设置已经完成，等待首次构建完成后即可访问上面的地址。
