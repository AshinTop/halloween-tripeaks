# FreeCell 主站嵌入

## Player page and iframe source / 玩家页面与嵌入地址

- Player page / 玩家页面: [Crazy3D](https://crazy3d.org/halloween-tripeaks)
- Iframe source / iframe 地址: `https://crazy3d.org/embed/halloween-tripeaks/`

Use the game subdomain for iframe embedding, not the Crazy3D player page. 游戏嵌入请使用上面的独立子域名，不要嵌入 Crazy3D 游戏页面。


推荐站点 **freecell-game.top**。此游戏始终使用有界窗口，自行按 iframe 尺寸排布，主站不应强制锁定竖屏。

```html
<iframe src="https://crazy3d.org/embed/halloween-tripeaks/" title="Trick-or-Treat TriPeaks" width="100%" height="654" allow="fullscreen" scrolling="no" style="display:block;border:0"></iframe>
```

主站桌面游戏区基线 **1160×654 CSS px**；手机使用主站实际分配的高度，扣除外部工具栏。设计窗口：1160×654、390×794、390×650、844×340。原站的 `mobile` / `auto_mobile` 强制比例标志建议关闭。

棋盘按 `ResizeObserver` 自动计算纸牌宽度；短横屏把功能放左侧，让三峰居右。窄屏保留十张底牌的完整布局；450 px 以下窗口优先保留至少 13 px 的左上牌点和至少 10 px 的花色，隐藏重复的右下牌点。较宽窗口仍保留两个牌角。帮助窗口可内部滚动。游戏代码没有父窗口 DOM 访问或外部请求，存档键与其他游戏隔离。

权限：正常 iframe 仅需脚本；不用指针锁定、摄像头、麦克风或自动播放。若使用 sandbox，可按主站现有策略允许脚本及同源；存储受限时游戏仍能玩，但无法保留成绩。声音默认关闭。

本文件列出设计尺寸和集成方式，不把代码级验证等同于实际手机验收；实际浏览器窗口验收由合集 QA 报告提供。

浏览器验收已完成 1160×654 和 390×650 CSS px 的无文档溢出检查。首个营救牌局完整 28 张移除通关：2460 分、0 张备用牌、28 连击、三星；五连击奖励、月光桥跨点数移牌及撤销均已实际操作验证。此结果不代表物理手机测试。
