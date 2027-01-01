[←回到第二堂直播講義](02-非同步與API串接.md)

# AI 分享：商品頁做好了，還能怎麼動？

> 本篇重點：用 **GSAP Skill** 做出自己的動畫圖鑑、認識其他**動畫 Skill**、看看 AI 還能做哪些應用，以及「**先寫規格再實作**」的協作流程。

> 💡 **核心觀點**：AI 讓實作門檻變低，所以**發想、觀察需求、把想法變成有價值的應用**更重要。不必追每個技術趨勢，先挑有興趣的方向動手試，過去的經驗都會成為養分。

## 1. GSAP 與動畫圖鑑

**起因**：加動畫時常常只想得到 hover 浮起和淡入，所以講者用 GSAP Skill 做了 [GSAP 動畫圖鑑](https://gsap.antonio-ling.com/)，看到喜歡的效果就收成小範例，當作自己的動畫工具箱。

### CSS 還是 GSAP？

| 情境 | 建議工具 |
| --- | --- |
| 簡單的位移、淡入（例如 hover 時卡片浮起） | CSS |
| 多個元素要接續演出（例如標題 → 卡片依序滑入 → 按鈕） | GSAP 的 `timeline` |

`timeline` 就像剪影片的時間軸，可以調整每段動畫的先後與重疊時間。

### 值得認識的兩個功能

- **[ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/)**：讓動畫跟著捲動進度走，例如往下捲時卡片橫移，停止捲動時卡片也跟著停。
- **Flip**：讓元素從舊位置滑到新位置，適合商品排序，使用者能看出卡片移動到哪裡。

### 學習方式

不用全部學完。先知道有哪些功能，看到想要的效果時，再請 AI 搭配 Skill 實作，放到自己的頁面上看看效果。

## 2. Side project 的價值

第一版現在很快就能做出來，價值在於**做完後自己還會不會回來用**。講者後來還替圖鑑加了重播和慢速播放，做網站缺靈感時也會回去翻。

## 3. 其他動畫 Skill

| 技術 | Skill | 來源 | 適合用途 |
| --- | --- | --- | --- |
| p5.js | [algorithmic-art](https://github.com/anthropics/skills/tree/main/skills/algorithmic-art) | Anthropic 官方 | 互動畫面、粒子效果 |
| 原生 CSS | [modern-web-guidance：motion](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/ui-behaviors/motion.md) | Google Chrome 官方 | hover、載入圖示 |
| View Transition API | [modern-web-guidance：same-document-transitions](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/ui-behaviors/same-document-transitions.md) | Google Chrome 官方 | 列表小圖放大成詳情大圖 |
| Anime.js v4 | [animejs-skills](https://github.com/BowTiedSwan/animejs-skills) | 社群 | 用 `stagger()` 讓卡片依序進場 |
| Animate.css | [animate-css-skill](https://github.com/msrbuilds/animate-css-skill) | 社群 | 現成的淡入、彈跳、晃動（例如加入購物車後讓數量跳一下） |

## 4. AI 還能做什麼？

- **遊戲**：[霆空航線](https://thunder-sky.antonio-ling.com/)（飛機射擊）、[星軌方塊](https://orbit-drop.qd513020.workers.dev/)（方塊對戰）
- **3D 室內佈置**：用一張平面圖生成的[新家擺擺看](https://room.antonio-ling.com/)
- **行銷影片**：以 [Vue Conf 官網](https://v-conf.vue.tw/)為例，生成 1 分鐘的 3D 風格動畫，並附 Codex 和 Claude Code 兩個版本
- **股票與量化分析**：講者較少涉獵，只簡短提到

## 5. 值得學的流程：先寫規格再實作

以「霆空航線」為例：

1. **寫規格**：先請 AI 寫遊戲設計文件（GDD，Game Design Document），自己看過再開始做。
2. **做第一版**：完成後實際試玩。
3. **列出具體問題**：例如玩法單調、難度沒有區分、死亡時沒有結算分數。
4. **改版規格**：提供參考資料，請 AI 重寫 GDD v2，**先審查再製作**。

GDD 的內容不只有玩法：

| 版本 | 重點內容 |
| --- | --- |
| V1 | 玩法、操作、各項數值、畫面流程、開發順序與驗收條件 |
| V2 | 區分難度、增加武器與 Boss 戰、死亡也結算分數，並補上製作前的風險審查與測試結果 |

> 💡 這套做法也能用在一般網頁專案：先寫清楚需求與**驗收條件**，再請 AI 實作，之後依試用結果逐步修正。

## 本章重點

- 簡單動畫用 **CSS**，多段接續的動畫用 **GSAP `timeline`**。
- **ScrollTrigger** 處理捲動動畫，**Flip** 處理位置變化。
- 工具不必全部學完，**知道有哪些功能**，需要時再請 AI 搭配 Skill 實作。
- 好的 side project 是**自己會想回來用**的作品。
- 與 AI 協作時，**先寫規格、審查後再製作**。
