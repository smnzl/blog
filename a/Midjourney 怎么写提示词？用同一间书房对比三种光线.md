# Midjourney 怎么写提示词？用同一间书房对比三种光线

[阅读博客版](https://smnzl.github.io/posts/17/)

想学会控制 Midjourney 的光线，不必每次重写整间房间。先固定书房的陈设和机位，只更换照明，再用阴天窗光、傍晚斜阳和夜间台灯做对照。观察桌面哪里最亮、书页偏冷还是偏暖、影子落向哪一侧，就能看出哪些词值得保留。


---

**推广**

**[特别推荐 · Roogoo 注册入口](https://bit.ly/bewildcard)**

---



## 先固定房间和机位

“安静、温馨的书房”过于宽泛，模型可能自行加上壁炉、沙发或暖色灯光，光线便无法单独比较。把容易变化的部分写具体：相机在门口平视，正对靠后墙的橡木书桌；左墙一扇高窗，右墙一座书柜；桌中央是一本摊开的书，右侧一盏黄铜台灯；白灰泥墙，原木地板。

固定段如下，三次都完整沿用，末尾加逗号后再接光线：

```text
Interior photograph of a small study, eye-level view from the doorway, looking straight at an oak desk against the back wall, a tall window on the left wall, a bookcase on the right wall, an open book in the center of the desk, a brass desk lamp on the right side of the desk, white plaster walls, natural wood floor
```

## 阴天窗光：看阴影边缘

```text
soft diffused daylight from the left window, overcast sky, desk lamp off, gentle shadows with soft edges, neutral colors, visible detail in the bookcase --ar 3:2 --seed 2468
```

阴天接近一大片柔光。`soft diffused daylight` 指从左窗进入的漫射日光，`shadows with soft edges` 要求影子没有清晰边界。看书页与桌面相接处：理想情况是能感到书的厚度，边缘却逐渐淡出。书柜应比窗边暗，书脊颜色仍可辨认。若画面发灰、层次消失，先删去 `neutral colors`，其余不动。

## 傍晚斜阳：写明光落在哪里

```text
low-angle golden sunlight through the left window, desk lamp off, a bright patch of sunlight across the open book, long sharply defined shadows stretching to the right, warm highlights --ar 3:2 --seed 2468
```

只写 `golden hour`，画面可能整体偏暖，桌上却看不到阳光。这里补充两个可见结果：一块光斑横过书页，细长影子向右延伸。对比时先忽略色调，看有没有明确的明暗分界。整面墙被染成橙色时，删掉 `golden` 和 `warm highlights`，只保留低角度、光斑位置和投影方向。

## 夜间台灯：控制照亮范围

```text
night, dark window, the brass desk lamp as the only light source, a small pool of warm light on the open book, light fading toward the edges of the desk, bookcase in deep shadow --ar 3:2 --seed 2468
```

夜景容易全屋亮如白昼，或灯罩以外一片漆黑。`a small pool of warm light` 把亮区收在书页附近，并写明光线向桌边减弱。书柜若消失得太彻底，把 `bookcase in deep shadow` 换成 `faintly visible books on the shelves`，一次只改这一处。

## 让三张图可以对照

三组都使用 `--ar 3:2` 和同一个 `--seed`，并保持模型版本、风格参考与个性化设置一致。相同种子只能减少随机起点的差异，不能锁住房间；改写光线后，窗户大小和家具位置仍可能变化。

更在意同一布局时，可先选定一张满意的阴天窗光图作为图像参考，再配上另两组光线描述。参考图会带入原有明暗，从反差较弱的一张开始，能减少强烈光影的干扰。每次只改一个光线短语，并记下亮区、色温和影子方向的变化。
