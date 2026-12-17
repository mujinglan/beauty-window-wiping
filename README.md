# 美女擦玻璃 · 女仆咖啡馆

一个互动擦玻璃小游戏：你在玻璃这边擦，她的白手套会跟着你擦的位置在玻璃另一边同步擦。

在线玩：https://mujinglan.github.io/beauty-window-wiping/

## 玩法

- 打开页面，玻璃先蒙满水雾，只能隐约看见她
- 按住鼠标或手指滑动，擦过的地方才会变透明
- 她会朝你擦的方向倾身，在另一边陪你一起擦
- 可以换抹布、海绵、刮水器
- 点「喷一喷」喷清洁剂，点「哈口气」重新蒙雾再玩一次
- 擦到 90% 以上，她会给你比心

## 本地运行

```bash
python3 -m http.server 8000
```

然后打开 http://localhost:8000

## 文件

- `index.html`：游戏页面（原生 HTML / CSS / JavaScript，无依赖）
- `maid-wide.webp`：横版画面
- `maid-portrait.webp`：竖版画面
