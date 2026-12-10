# UI 設計術語速查：85 個英文術語與中文說明

#ui-design #frontend #vibe-coding #knowledge

## 這是什麼

供介面設計、前端溝通與 AI 提示詞使用的術語表。術語保留英文原文，說明使用正體中文。

## 核心結論

共 8 類、85 個術語，涵蓋視覺風格、光影材質、動畫、滑鼠互動、捲動、文字、版面與使用者體驗。描述需求時，可搭配「作用對象、觸發條件、變化方式」，例如「卡片使用 Hover Lift，游標移入時微幅上浮並加深陰影」。

## 互動 Demo

[開啟 85 個術語互動實驗室](notes/ai/ui-design-glossary-demo.html)

- 8 個分類畫面，整合為 15 個可操作的共用場景；每個術語都有對應場景與中文解說。
- 搜尋英文術語或中文說明，即可跳到對應分類；點側欄術語會定位並標示展示區。
- 視覺卡片可切換有／無效果對照；動畫可重播；捲動故事在獨立視窗內操作。
- 手機提供觸控放大鏡、卡片互動、滑動操作與排序按鈕；桌機另支援游標效果與拖曳排序。
- 「減少動態」遵循裝置偏好，亦可手動開關；Glitch Effect 預設關閉。
- UX 場景的儲存、延遲、錯誤與資料操作均為頁面內模擬，不會連接帳號或寫入後端。
- Liquid Glass 是網頁近似，非作業系統原生材質；Backdrop SVG 折射支援度依瀏覽器而異。
- Infinite Scroll 教學場景最多 24 筆，會明確顯示結尾；Coyote Time 可調整寬限以便觀察。
- Variable Font Animation 隨頁附帶 Inter v4.1 可變字體，依 [SIL Open Font License 1.1](notes/ai/ui-design-glossary-demo-inter-license.txt) 使用；字體來源為 [Inter](https://github.com/rsms/inter/tree/v4.1)。

## 來源與範圍

- 整理日期：2026-12-09。
- 來源：使用者提供的同一篇社群貼文英文原圖與中文翻譯圖，原圖標題為「85 Vibe Coding terms worth knowing」。
- 說明以英文原圖為主，經中文整理及必要補充，並非逐字翻譯。
- 未提供原始貼文網址；不推定作者完整身分，未將圖片重新發布。
- 這是概念速查，不是 API 規格、實作教學或相容性驗證。部分名稱屬於描述性設計用語，沒有單一標準定義。
- 分類沿用原圖，因此混合了視覺風格、動畫技法、互動模式、程式處理概念與遊戲設計概念；例如 Debounce 是事件處理策略，Coyote Time 常見於遊戲。

## 1. Visual Styles｜視覺風格

| 術語 | 中文說明 |
| --- | --- |
| Bento Grid | 像便當盒一樣，以大小不同的卡片分區排列內容。 |
| Glassmorphism | 半透明、背景模糊的毛玻璃效果。 |
| Neumorphism | 用柔和高光與陰影，做出微微凸起或凹陷的介面。 |
| Claymorphism | 圓潤柔軟，像黏土塑形的立體效果。 |
| Neubrutalism | 粗框線、高對比配色，搭配明顯且硬邊的陰影。 |
| Mesh Gradient | 多個色彩區塊交融，形成網狀漸層。 |
| Aurora Gradient | 像極光般流動、交疊的漸層色彩。 |
| Film Grain | 加入細微顆粒，營造電影底片質感。 |
| Halftone | 用大小或密度不同的網點，呈現復古印刷效果。 |
| Duotone | 以兩種主要色彩重新呈現圖片。 |

## 2. Lighting & Texture｜光影與材質

| 術語 | 中文說明 |
| --- | --- |
| Glow Effect | 在物件邊緣或周圍加入發光效果。 |
| Inner Shadow | 在物件內側加入陰影，營造凹陷感。 |
| Layered Shadows | 疊加多層陰影，增加深度與層次。 |
| Ambient Shadow | 柔和、擴散的陰影，模擬環境光下的遮蔽。 |
| Backdrop Blur | 模糊元素後方的背景，元素本身保持清晰。 |
| Spotlight Effect | 以聚光燈式亮區，引導視線聚焦。 |
| Gradient Border | 讓邊框呈現漸層色彩。 |
| Specular Highlight | 模擬光滑表面的明亮反光。 |
| Chromatic Aberration | 讓不同色彩通道產生些微偏移，形成色散效果。 |
| Liquid Glass | 帶有折射與扭曲效果的液態玻璃質感。 |

## 3. Animation｜動畫

| 術語 | 中文說明 |
| --- | --- |
| Staggered Animation | 讓多個元素依序、錯開時間播放動畫。 |
| Spring Animation | 模擬彈簧運動，帶有回彈與震盪。 |
| Easing | 控制動畫加速、減速的節奏，讓動作更自然。 |
| Fade In | 從透明逐漸顯現。 |
| Slide In | 從畫面外或指定方向滑入。 |
| Scale Animation | 透過縮放改變元素大小。 |
| Morphing | 讓形狀平滑轉換成另一種形狀。 |
| Shared Element Transition | 讓兩個畫面中的共用元素連續變形、移動，銜接畫面切換。 |
| FLIP Animation | 記錄版面變動前後的位置與尺寸，再用位移、縮放補出過渡動畫；FLIP 為 First、Last、Invert、Play。 |
| Overshoot | 先超過目標位置或數值，再回到終點。 |
| Jitter | 小幅、快速抖動，製造緊張或活潑感。 |
| Impact Frame | 在動作關鍵瞬間插入短暫的強烈畫面，增加衝擊感。 |

## 4. Mouse Interactions｜滑鼠互動

| 術語 | 中文說明 |
| --- | --- |
| Magnetic Button | 游標靠近時，按鈕會朝游標方向微幅移動，像受到磁力吸引。 |
| 3D Tilt | 依游標位置改變元素傾斜角度，產生立體透視感。 |
| Hover Reveal | 游標移入時才顯示隱藏內容。 |
| Hover Lift | 游標移入時，元素上浮或增加陰影。 |
| Cursor Trail | 游標移動時，在後方留下軌跡。 |
| Custom Cursor | 以自訂造型取代預設游標。 |
| Image Magnifier | 在游標附近放大圖片局部。 |
| Ripple Effect | 點擊時產生向外擴散的漣漪。 |
| Particle Trail | 游標移動時留下粒子軌跡。 |
| Cursor-following Gradient | 讓漸層亮區或色彩中心跟隨游標移動。 |

## 5. Scrolling｜捲動效果

| 術語 | 中文說明 |
| --- | --- |
| Parallax Scrolling | 讓前景與背景以不同速度移動，營造景深。 |
| Scroll Reveal | 內容捲入可視範圍時，以動畫顯現。 |
| Scroll Snap | 捲動結束時，自動吸附到指定區塊或位置。 |
| Scroll-driven Animation | 讓動畫進度直接隨捲動位置變化。 |
| Sticky Scroll | 捲動過程中，讓指定元素維持固定位置一段距離。 |
| Horizontal Scroll | 以水平方向瀏覽內容。 |
| Scroll Progress | 顯示目前閱讀或捲動的進度。 |
| Scroll Scrubbing | 用捲動位置控制影片或動畫的播放進度，可前進也可倒退。 |
| Scrollytelling | 隨捲動逐步呈現文字、圖像或數據，推進敘事。 |
| Infinite Scroll | 接近頁面底部時，持續載入更多內容。 |

## 6. Typography｜文字與字體

| 術語 | 中文說明 |
| --- | --- |
| Kinetic Typography | 讓文字透過移動、縮放或旋轉等方式產生動態表現。 |
| Typewriter Effect | 逐字顯示文字，模擬打字過程。 |
| Text Scramble | 先顯示隨機字元，再逐步還原成目標文字。 |
| Gradient Text | 以漸層色彩填滿文字。 |
| Text Reveal | 透過遮罩、裁切等方式逐步顯示文字。 |
| Text Marquee | 讓文字持續橫向或縱向移動，形成跑馬燈。 |
| Count-up Animation | 讓數字由起始值逐步增加到目標值。 |
| Variable Font Animation | 動態調整可變字體的字重、字寬等軸線。 |
| Text Stroke | 只呈現文字輪廓，或為文字加上描邊。 |
| Glitch Effect | 以錯位、閃爍、破碎等效果，模擬數位訊號故障。 |

## 7. Layout｜版面配置

| 術語 | 中文說明 |
| --- | --- |
| Masonry Layout | 依內容高度緊密排列，形成像 Pinterest 的瀑布流版面。 |
| Split Screen | 將畫面分成兩個主要區域，並列呈現內容。 |
| Asymmetric Layout | 使用不對稱配置，透過大小、位置與留白維持視覺平衡。 |
| Hero Section | 頁面頂部的主要視覺區，用來呈現核心訊息與主要行動入口。 |
| Sticky Navigation | 頁面捲動時，導覽列仍固定在可操作的位置。 |
| Responsive Grid | 依螢幕寬度調整欄數、間距與排列方式。 |
| Floating Action Button | 浮在內容上方、提供主要操作的按鈕。 |
| Bottom Sheet | 從畫面底部滑出的面板，常用於手機介面。 |
| Drawer | 從側邊滑出的面板，常用於導覽或補充操作。 |
| Lightbox | 在遮暗背景上放大呈現圖片、影片等內容。 |

## 8. UX Patterns｜使用者體驗模式

| 術語 | 中文說明 |
| --- | --- |
| Command Palette | 透過搜尋式面板，快速執行全域指令或前往功能。 |
| Drag and Drop | 拖曳物件以移動、排序或放到指定位置。 |
| Autocomplete | 依已輸入的內容，自動提供可選建議。 |
| Debounce | 連續輸入或操作暫停一段時間後，才執行處理，避免過度觸發。 |
| Inline Editing | 直接在內容原本的位置編輯，不必切換頁面。 |
| Progressive Disclosure | 先顯示必要資訊，需要時再展開進階內容。 |
| Undo Pattern | 操作完成後提供復原機會。 |
| Long Press | 按住一段時間後觸發特定操作。 |
| Swipe Actions | 透過滑動項目，顯示或執行刪除、封存等操作。 |
| Rubber Banding | 捲動超出邊界時，呈現帶有阻力的拉伸與回彈。 |
| Coyote Time | 離開有效操作條件後，仍保留短暫寬限時間；常見例子是角色離開平台邊緣後，仍可短暫起跳。 |
| Optimistic UI | 先在介面呈現操作成功的結果，再等待伺服器確認；失敗時需回復或提示。 |
| Perceived Latency | 使用者主觀感受到的等待時間，可透過即時回饋、載入佔位等方式縮短等待感。 |

