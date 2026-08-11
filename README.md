# 三块玻璃的配方 · Three Glass Recipes

**毛玻璃 · 磨砂玻璃 · 液态玻璃**（会把背景折弯的那种）——纯 CSS + 一片内联 SVG 滤镜。
Clear, frosted, and *refractive* liquid glassmorphism — pure CSS plus one inline SVG filter.

🎁 **Demo**：克隆后用浏览器打开 [`demo/index.html`](demo/index.html)，零依赖零图片，背景自带条纹图案——看条纹在液态玻璃后面弯曲。
Open `demo/index.html` in any browser — zero deps, zero image files. Watch the stripes bend behind the liquid pane.

[English version ⤵](#english)

---

同一个界面，三种玻璃质感：**毛玻璃**（通透高光的亮面）、**磨砂玻璃**（乳白颗粒的哑光面）、**液态玻璃**（会把壁纸折弯的水面）。本文是实战总结，所有代码可直接抄。

一句话区分三者：

| | 毛玻璃 | 磨砂玻璃 | 液态玻璃 |
|---|---|---|---|
| 气质 | 通透、亮 | 乳白、哑光 | 水润、会动 |
| 模糊量 | 中 (12–18px) | 大 (18–26px) | **小 (2–4px)** |
| 底色纱 | 薄 | 厚 | 极薄 |
| 独门绝技 | 高光 | 颗粒噪点 | **折射** |

## 0. 共同地基：backdrop-filter

玻璃感的核心是 `backdrop-filter`——它处理的是**元素背后**的内容（壁纸、页面），而不是元素自己：

```css
.glass{
  background: rgba(255,255,255,.15);      /* 一层"纱" */
  -webkit-backdrop-filter: blur(16px) saturate(1.5);
  backdrop-filter: blur(16px) saturate(1.5);
  border: 1px solid rgba(255,255,255,.3);
}
```

三个基础旋钮：

- `blur(N)` —— 磨得多细。**这个值决定了你做的是哪种玻璃**（见上表）
- `saturate(1.4~1.7)` —— 透过来的颜色更鲜，玻璃立刻"高级"
- 纱的透明度 —— 玻璃自己的底色浓度

**性能铁律**：`backdrop-filter` 不便宜。固定件（顶栏、底栏、输入框）随便用；**长列表里会滚动的卡片**要谨慎，量大时考虑退化为半透明纯色。

## 1. 毛玻璃：通透亮面

要点：中等模糊 + 薄纱 + 一道顶部高光，像刚擦过的窗。

```css
.glass-clear{
  background: linear-gradient(180deg,
    rgba(255,255,255,.22),
    rgba(255,255,255,.10));
  -webkit-backdrop-filter: blur(14px) saturate(1.6);
  backdrop-filter: blur(14px) saturate(1.6);
  border: 1px solid rgba(255,255,255,.35);
  box-shadow:
    inset 0 1px 0 rgba(255,255,255,.5),   /* 顶部受光线 */
    0 8px 24px rgba(20,30,50,.12);
  border-radius: 18px;
}
```

灵魂是那条 `inset 0 1px 0` 的白色内阴影——上缘一线高光，玻璃立刻"薄"起来。

## 2. 磨砂玻璃：乳白哑光

要点：大模糊 + 厚纱 + **颗粒噪点**。噪点用一张内联 SVG 的 feTurbulence 当背景图，不用任何图片文件：

```css
.glass-frost{
  background:
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='120' height='120'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2'/%3E%3CfeColorMatrix values='0 0 0 0 1 0 0 0 0 1 0 0 0 0 1 0 0 0 0.05 0'/%3E%3C/filter%3E%3Crect width='120' height='120' filter='url(%23n)'/%3E%3C/svg%3E"),
    linear-gradient(180deg, rgba(255,255,255,.55), rgba(255,255,255,.42));
  -webkit-backdrop-filter: blur(22px) saturate(1.35);
  backdrop-filter: blur(22px) saturate(1.35);
  border: 1px solid rgba(255,255,255,.5);
  border-radius: 18px;
}
```

纱厚到 40%~55%，背景只剩朦胧色块；那层 5% 透明度的噪点就是"磨砂"手感的来源。

**深色模式的教训**：深色下如果纱太薄，玻璃颜色会完全被背后内容左右——卡片后面暗就死黑、后面亮就发飘。厚纱（50%~70%）让玻璃**有自己的颜色**，才稳。

## 3. 液态玻璃：会折射的水

这是玻璃拟态的进化版，三件套：**折射**、**双色边框**、**动态响应**。

### 3.1 折射（灵魂）

把一片 SVG 位移滤镜藏进页面（必须内联在同一文档里，Chromium 不认外链滤镜）：

```html
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <defs>
    <filter id="lens" x="-20%" y="-20%" width="140%" height="140%"
            color-interpolation-filters="sRGB">
      <feTurbulence type="fractalNoise" baseFrequency="0.009 0.015"
                    numOctaves="2" seed="7" result="n"/>
      <feDisplacementMap in="SourceGraphic" in2="n" scale="26"
                         xChannelSelector="R" yChannelSelector="G"/>
    </filter>
  </defs>
</svg>
```

然后把它挂进 backdrop-filter，**写两行做优雅回落**（不支持 url() 滤镜的浏览器自动用上一行）：

```css
.glass-liquid{
  background: linear-gradient(135deg,
    rgba(255,255,255,.15),
    rgba(255,255,255,.09) 46%,
    rgba(255,255,255,.15));
  -webkit-backdrop-filter: blur(3px) saturate(1.55);   /* 兜底 */
  backdrop-filter: blur(3px) saturate(1.55);
  -webkit-backdrop-filter: url(#lens) blur(2px) saturate(1.55);
  backdrop-filter: url(#lens) blur(2px) saturate(1.55); /* 折射版 */
  border-radius: 22px;
}
```

**最重要的一课：模糊是折射的天敌。** blur 超过 6px，壁纸的形变就糊得看不见了，"水"直接死掉。液态玻璃必须把纱调到极薄（10%~15%）、模糊压到 2~4px，让背后的图案**清晰地扭动**。

两个折射旋钮：

- `scale` —— 扭曲力度。26 是"平静水面轻轻晃"，42 以上开始哈哈镜
- `baseFrequency` —— 波纹粗细。数值越小波越大越懒洋洋

### 3.2 双色边框（光线折射的暗示）

真实水滴上缘受光、下缘背光。用两道 inset 阴影模拟：

```css
box-shadow:
  inset 0  1.5px 1px -0.5px rgba(255,255,255,.62),  /* 上缘亮 */
  inset 0 -1.5px 1px -0.5px rgba(24,32,46,.22),     /* 下缘暗 */
  0 10px 30px rgba(18,28,44,.15);
```

再叠一道径向高光弧（多层 background 的第一层，不占伪元素）：

```css
background:
  radial-gradient(130% 78% at 16% -14%,
    rgba(255,255,255,.28), transparent 56%),   /* 顶部高光弧 */
  linear-gradient(135deg, ...);                 /* 液体渐变底 */
```

### 3.3 动态响应（"液"之所在）

按压回弹用一条弹簧曲线就够：

```css
.glass-liquid button{
  transition: transform .34s cubic-bezier(.34,1.56,.64,1);
}
.glass-liquid button:active{ transform: scale(.93); }
```

进阶：给流光层留出滑移余量（background-size 拉到 230%），按压时改 background-position，光会朝指尖方向流。

### 3.4 阅读面要退水

长文面板（弹窗、思考链这类）如果底下全是扭动的图案，读起来累。给它们单独一档"软水"：纱加厚、折射减半（再做一片 scale=12 的 `#lens-soft`）、必要时在滤镜链里加 `brightness(1.2)` 抵消弹层背后的压暗层。**装饰面全水感，阅读面浅水或退水**，这是舒适度的关键。

## 4. 踩坑记录

1. **url() 滤镜必须同文档内联**——`backdrop-filter: url(#id)` 只认当前 HTML 里的 SVG，外链和 data-URI 都不行（Chromium）
2. **iOS Safari 不支持 url() 型 backdrop-filter**——所以一定写两行做回落，苹果用户看到的是普通微模糊玻璃，不会裸奔
3. **深色模式的纱要厚、要有自己的颜色**，骨架件（侧栏/顶栏）和内容卡片最好各配一桶漆
4. **选区色和玻璃色会打架**——自定义 `::selection` 成一个明确不同的颜色，别让用户分不清"我选的"和"本来就有的"
5. **别忘了 `-webkit-` 前缀**，安卓 WebView 有些版本只认带前缀的

---

<a name="english"></a>
## English

Same interface, three glass finishes: **clear** (bright, see-through), **frosted** (milky, matte), and **liquid** (refractive, alive). All pure CSS; liquid borrows a single inline SVG filter. Every snippet below is copy-paste ready — see [`demo/index.html`](demo/index.html) for all three side by side.

| | Clear | Frosted | Liquid |
|---|---|---|---|
| blur | 12–18px | 18–26px | **2–4px** |
| veil | thin | thick | thinnest |
| signature | top highlight | grain noise | **refraction** |

**Foundation.** `backdrop-filter` processes what's *behind* the element. Three knobs: `blur` decides which glass you're making (see table); `saturate(1.4–1.7)` makes the colors showing through pop; the veil's alpha is the glass's own color density. Performance rule: fine on fixed chrome (top bars, composers), careful on long scrolling lists.

**1. Clear glass.** Medium blur, thin veil, and the soul — a 1px white inset highlight along the top edge (`inset 0 1px 0 rgba(255,255,255,.5)`). That single line makes the pane read as *thin*.

**2. Frosted glass.** Heavy blur, thick veil (40–55%), plus grain from an inline SVG `feTurbulence` used as a background-image — no image files needed. Dark-mode lesson: thin veils let the backdrop dictate the color (dead black over dark areas, washed out over light ones). A thick veil (50–70%) gives the glass *its own* color.

**3. Liquid glass** — refraction, dual-tone rim, springy response.

*Refraction:* inline an SVG displacement filter in the same document (Chromium rejects external references), then hang it on `backdrop-filter` with a two-line graceful fallback:

```css
-webkit-backdrop-filter: blur(3px) saturate(1.55);            /* fallback */
backdrop-filter: blur(3px) saturate(1.55);
-webkit-backdrop-filter: url(#lens) blur(2px) saturate(1.55); /* refractive */
backdrop-filter: url(#lens) blur(2px) saturate(1.55);
```

**The most important lesson: blur kills refraction.** Past ~6px the warp smears away. Liquid glass needs a nearly-invisible veil (10–15%) and 2–4px blur so the pattern behind *visibly bends*. Knobs: `scale` (26 = calm water, 42+ = funhouse mirror) and `baseFrequency` (smaller = bigger, lazier waves).

*Dual-tone rim:* a lit top edge and shaded bottom edge via two inset shadows, plus a radial specular arc stacked as an extra background layer — no pseudo-elements consumed.

*Springy press:* `transition: transform .34s cubic-bezier(.34,1.56,.64,1)` and `:active { transform: scale(.93) }`.

*Reading surfaces stay calm:* for long-text panels, thicken the veil, halve the displacement (a second `#lens-soft` at `scale=12`), and optionally add `brightness(1.2)` to counter dim overlays. Decorative surfaces get full water; reading surfaces get shallow water.

**Pitfalls**

1. `backdrop-filter: url(#id)` only accepts same-document inline SVG (Chromium)
2. iOS Safari doesn't support url() backdrop filters — always write the two-line fallback
3. Dark-mode veils must be thick enough to own their color; give chrome and content cards separate paint buckets
4. Style `::selection` distinctly so "what I selected" never gets confused with "what was already highlighted"
5. Keep the `-webkit-` prefix — some Android WebViews only honor it

---

*配方来自一个自建聊天站的皮肤系统实战，三块玻璃在真实壁纸、深浅双主题、安卓 WebView 上都验过。祝你的界面水灵灵。
Battle-tested on a self-hosted chat app: real wallpapers, light + dark themes, Android WebView. May your interfaces stay dewy.*

## License

MIT
