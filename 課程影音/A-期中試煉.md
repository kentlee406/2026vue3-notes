[🏠 回到首頁](../README.md)

# A-期中試煉 (第1~8單元重點整理+電商網站實作)

> 建議做法：先用第一部分快速複習，再照第二部分的題目自己做一次，卡住時才展開第三部分的參考解答。

- [第一部分：第 1~8 單元重點整理](#第一部分第-18-單元重點整理)
- [第二部分：實作題（電商網站）](#第二部分實作題電商網站)
- [第三部分：參考解答](#第三部分參考解答)

---

## 第一部分：第 1~8 單元重點整理

### 01 [JavaScript 必備基礎與程式設計觀念](<01-JavaScript 必備基礎與程式設計觀念/01-JavaScript 必備基礎與程式設計觀念.md>)

| 重點 | 一句話記憶 |
| --- | --- |
| 基本型別 vs 物件型別 | 基本型別複製「值」，物件型別複製「參考（位址）」 |
| 淺層 / 深層複製 | `{ ...obj }` 只複製第一層；`structuredClone(obj)` 完全獨立 |
| 修改 vs 重新賦值 | 改內容會影響所有持有同一參考的變數；重新賦值只影響自己 |
| `const` | 鎖住的是參考，不是物件內容 |
| 關注點分離 | 資料、畫面、事件分開思考 |
| 命令式 vs 宣告式 | 原生 JS 手動更新畫面；Vue 只改資料，`畫面 = f(資料)` |

### 02 [JavaScript 非同步處理與模組化](<02-JavaScript 非同步處理與模組化/02-JavaScript 非同步處理與模組化.md>)

| 重點 | 一句話記憶 |
| --- | --- |
| Event Loop | 同步程式做完，才輪到佇列中的回呼 |
| Promise | Pending → Fulfilled（`resolve`）或 Rejected（`reject`），狀態不可逆 |
| `.then` / `.catch` / `.finally` | 成功 / 失敗 / 一定執行 |
| `async` / `await` | Promise 的語法糖，用 `try...catch` 處理錯誤 |
| Axios | 回傳 Promise，資料在 `response.data` |
| ES Module | 具名匯出要 `{}`；預設匯出只能一個；`import * as ns` 是命名空間匯入 |

### 03 [Vue.js 核心架構與資料綁定](<03-Vue.js 核心架構與資料綁定/03-Vue.js 核心架構與資料綁定.md>)

| 重點 | 一句話記憶 |
| --- | --- |
| MVVM | Model（資料）⇄ ViewModel（橋樑）⇄ View（畫面） |
| 元件三部分 | 資料、功能、生命週期 |
| `{{ }}` / `v-model` | 單向顯示 / 雙向綁定 |
| 單筆 / 多筆資料 | 單一值用 `ref`，清單用 `ref([])` + `v-for` + `:key` |

### 04 [Vue.js 模板指令與互動應用](<04-Vue.js 模板指令與互動應用/04-Vue.js 模板指令與互動應用.md>)

| 重點 | 一句話記憶 |
| --- | --- |
| `v-html` | 會解析 HTML，只能用在可信任內容（XSS 風險） |
| `v-bind`（`:`） | 綁定屬性；`class`、`style` 可傳物件或陣列 |
| `v-for` | 陣列 `(item, index)`、物件 `(value, key, index)`、數字從 1 開始 |
| `v-if` / `v-show` | 移除 DOM / 只切換 `display` |
| `v-model` 修飾符 | `.lazy`、`.number`、`.trim` |
| 事件修飾符 | `.prevent`、`.stop`、`.self`、`.capture`、`.once`、`.passive` |
| 按鍵與滑鼠修飾符 | `.enter`、`.esc`、`.ctrl`、`.exact`、`.left`、`.right`、`.middle`；`.tab`、`.space`、`.delete`、方向鍵 |

### 05 [API 串接與 Vite 專案 GitHub Pages 部署](<05-API 串接與 Vite 專案 GitHub Pages 部署/05-API 串接與 Vite 專案 GitHub Pages 部署.md>)

| 重點 | 一句話記憶 |
| --- | --- |
| API | 前端發 Request，後端回 Response（常見格式 JSON） |
| 環境變數 | `.env` 通用；`.env.development`、`.env.production` 依環境載入；`VITE_` 開頭 |
| CI/CD | CI/CD 是觀念 → GitHub Actions 是工具 → Workflow 是流程設定 |
| 部署 | `base` 設為 `/Repo名稱/`；GitHub Actions 或 `gh-pages` 套件 |
| `npm run lint` | 用 ESLint 檢查語法錯誤與不合規範的寫法 |

### 06 [Composition API 基礎](<06-Composition API 基礎/06-Composition API 基礎.md>)

| 重點 | 一句話記憶 |
| --- | --- |
| `<script setup>` | 頂層宣告自動給模板使用，不用 `return` |
| 需不需要響應式 | 改變後畫面要更新才用 `ref` / `reactive` |
| `ref` | 任何型別，JS 要 `.value`，可整包替換 |
| `reactive` | 只限物件，不可整包替換，解構要用 `toRefs` |
| Method | 就是一般函式，不需要 `this` |

### 07 [Composition API 進階](<07-Composition API 進階/07-Composition API 進階.md>)

| 重點 | 一句話記憶 |
| --- | --- |
| `computed` | 要「值」用它；有快取；可寫 `get` / `set` |
| `watch` | 要「動作」用它；可取新舊值；`immediate`、`deep`、多來源 |
| `watchEffect` | 自動追蹤依賴，載入時立即執行 |
| 清除副作用 | `onCleanup` 清除上一次工作；`watch` 回傳停止函式 |
| `flush: "post"` | 讓監聽的回呼在 DOM 更新後才執行 |
| 生命週期 | `onMounted` 呼叫 API；`onUnmounted` 清除計時器與事件 |
| `<KeepAlive>` | 快取元件；搭配 `onActivated`、`onDeactivated`、`include`、`exclude`、`max` |

### 08 [Vite 開發環境與套件整合](<08-Vite 開發環境與套件整合/08-Vite 開發環境與套件整合.md>)

| 重點 | 一句話記憶 |
| --- | --- |
| Vite | 開發時快（即時轉換、HMR），上線時打包壓縮到 `dist/` |
| 專案結構 | `public/` 原封不動複製；`src/assets/` 會被處理 |
| Axios 整合 | `axios.create({ baseURL })` 集中放在 `src/api/` |
| `vite.config.ts` | `plugins`、`base`、`resolve.alias`、`server`、`build`、`proxy`、`loadEnv` |

---

## 第二部分：實作題（電商網站）

### 情境與參考資料

先完成 [Vue 課前試煉](https://github.com/kentlee406/2026vue3-preview?tab=readme-ov-file) 的產品清單（基礎題），再用同一組 API 把它擴充成有購物車與結帳流程的電子商務網站（進階題）。

| 參考資料 | 連結 |
| --- | --- |
| 題目與答案 Repo（每一題各有 commit） | [kentlee406/2026vue3-preview](https://github.com/kentlee406/2026vue3-preview) |
| 基礎題完成畫面 | [GitHub Pages](https://kentlee406.github.io/2026vue3-preview/) |
| API 文件 | [Swagger](https://hexschool.github.io/hexschoolliveswagger/) |

### 會用到的 API

網址前綴：`https://livejs-api.hexschool.io/api/livejs/v1/customer/{api_path}`

| 功能 | 方法與路徑 | Request body | 用在 |
| --- | --- | --- | --- |
| 產品列表 | `GET /products` | 無 | 基礎題 |
| 取得購物車 | `GET /carts` | 無 | 進階題 |
| 加入購物車 | `POST /carts` | `{ data: { productId, quantity } }` | 進階題 |
| 修改數量 | `PATCH /carts` | `{ data: { id, quantity } }` | 進階題 |
| 刪除單一品項 | `DELETE /carts/{id}` | 無 | 進階題 |
| 清空購物車 | `DELETE /carts` | 無 | 進階題 |
| 送出訂單 | `POST /orders` | `{ data: { user: { name, tel, email, address, payment } } }` | 進階題 |

- 產品欄位：`id`、`title`、`category`、`description`、`images`、`origin_price`、`price`。
- 購物車回應：`carts`（每筆為 `{ id, quantity, product }`）、`total`、`finalTotal`。
- `POST /carts` 重複加入同一商品時，數量會被**本次的 `quantity` 覆蓋**，不是累加。
- `PATCH`、`DELETE` 的 `id` 是**購物車品項 id**，不是產品 id。
- `api_path` 要先向課程平台申請。同一個 `api_path` 的購物車是**所有訪客共用**的，僅適合練習。
- Swagger 的 `admin` 訂單 API 需要金鑰，**不可以寫進前端**，本題不使用。

### 基礎題（對應 README 第一～五題）

| 題號 | 題目 | 主要單元 |
| --- | --- | --- |
| 一 | 建立 Vite 專案（Vue 3 + JavaScript），專案名稱 `2026vue3-preview`，並清空範本內容 | 08 |
| 二 | 建立串接 API 的環境變數；在 `src/api/axios.js` 集中建立 axios 實例與 API 函式，串接「客戶購物 - 產品」API | 02、05、08 |
| 三 | 在 `App.vue` 以 `li` 印出每個產品，折扣率 = 特價 ÷ 原價 × 100%（取小數點一位） | 03、04 |
| 四 | 新增下拉選單：全部、床架、收納、窗簾，預設全部，選擇後篩選該類別 | 04、07 |
| 五 | 部署至 GitHub Pages | 05 |

第三題的輸出格式：

> 產品類別：xxx，產品名稱：xxx，特價：???，折扣率：??.?%

### 進階題（電商網站擴充）

**限制：** 只使用第 1~8 單元的內容。頁籤切換用 `<component :is>`，不需要 Vue Router；跨元件共用資料用 ES Module 匯出 `ref` / `reactive`，不需要 `props`、`emit` 或 Pinia。第三題的輸出格式與第四題的下拉選單要保留。

#### 階段 1：專案整理（第 5、8 單元）

1. 安裝 `sass-embedded`，設定 `@` 別名、`server.port`、SCSS 全域變數、`loadEnv`。
2. 建立 `.env.development`、`.env.production`。
3. 安裝並設定 ESLint，讓 `npm run lint` 可以檢查 `.js` 與 `.vue`。

#### 階段 2：API 與共用資料（第 1、2、6、8 單元）

1. 在 `src/api/axios.js` 補上購物車與訂單的 API 函式。
2. 用 `async` / `await` + `try...catch...finally` 呼叫，要有「載入中」「失敗重試」狀態，並顯示 API 回傳的錯誤訊息。
3. 格式化函式放在 `utils/format.js`，同時練習**具名、預設、命名空間**三種匯入。
4. 在同一個檔案用 `new Promise` 寫一個 `wait(ms)`。

#### 階段 3：商品頁（第 3、4、6、7 單元）

1. 關鍵字搜尋（防抖 0.3 秒、按 Esc 清除）、價格排序；篩選區可收合。
2. 點商品開啟彈窗：圖片、描述、價格表、數量下拉；點背景或按 Esc 關閉。
3. 按「加入購物車」不可同時打開彈窗；按右鍵可收藏；按滑鼠中鍵可快速加入。收藏存到 `localStorage`。
4. 切到別的頁籤再回來，搜尋條件要保留，且游標回到搜尋框。
5. 鍵盤操作：搜尋框按 `Tab` 立即套用、`Shift + Esc` 重設條件；商品可聚焦，用 `↑` `↓` 移動、`←` `→` 切換類別、`空白鍵` / `Enter` 開啟彈窗、`Delete` 取消收藏。
6. 顯示「畫面上實際渲染的項目數」，必須在 DOM 更新後讀取。

#### 階段 4：購物車與結帳（第 2、4、6、7 單元）

1. 列出購物車、修改數量（至少 1）、刪除單筆、清空。
2. 重複加入同一商品時，數量要累加。
3. 顯示 API 回傳的 `total` 與 `finalTotal`。
4. 結帳表單：姓名、電話、Email、縣市（下拉）、地址、付款方式（單選）、同意條款（核取方塊）。
5. 必填未完成時送出鈕停用；送出用 `.then().catch().finally()`，成功後清空表單並重新取得購物車。

#### 階段 5：生命週期與版面（第 7 單元）

1. 活動橫幅有倒數計時，可開關；移除時清除計時器。
2. 在 Console 觀察橫幅的生命週期順序。
3. 「關於」頁顯示目前環境與視窗寬度，離開時移除 `resize` 監聽。
4. 網頁標題顯示購物車件數。
5. `<KeepAlive>` 用 `include` 快取商品頁與購物車，並用 `exclude` 排除「關於」頁。

#### 階段 6：部署（第 5 單元）

1. 部署前自動執行 `npm run lint` 與 `npm run build`，lint 沒通過就不部署。
2. 用 `npm run preview` 確認後，再用 `npm run deploy` 發布。

### 重點檢核表

| 單元 | 重點 | 解答中的位置 |
| --- | --- | --- |
| 01 | 參考與複製、`structuredClone` | `CartView.vue` |
| 01 | 關注點分離 | `api/`（請求）、`stores/`（資料）、`views/`（畫面與事件） |
| 02 | 自訂 Promise、`.then/.catch/.finally` | `utils/format.js`、`CartView.vue` |
| 02 | `async/await`、`try...catch` | `stores/` |
| 02 | 具名 / 預設 / 命名空間匯入 | `ShopView.vue`、`CartView.vue` |
| 03、06 | `ref`、`reactive`、一般變數、`toRefs` | `App.vue`、`CartView.vue` |
| 04 | `{{ }}`、`v-html`、`v-bind`、`:class`、`:style` | `ShopView.vue`、`CartView.vue` |
| 04 | `v-for`（陣列、物件、數字）、`v-if`、`v-show` | `ShopView.vue` |
| 04 | `v-model` 表單與修飾符 | `CartView.vue` |
| 04 | 事件、鍵盤、滑鼠修飾符 | `ShopView.vue`、`CartView.vue`、`PromoBanner.vue` |
| 05、08 | 環境變數、Axios 實例 | `.env*`、`api/axios.js` |
| 05 | `npm run lint`、GitHub Pages 部署 | `eslint.config.js`、`package.json` |
| 07 | `computed`（含 getter / setter） | `ShopView.vue`、`CartView.vue` |
| 07 | `watch`（多來源、`immediate`、`deep`、停止、`onCleanup`） | `ShopView.vue`、`CartView.vue` |
| 07 | `watchEffect`、`flush: "post"` | `App.vue`、`ShopView.vue` |
| 07 | 生命週期、`<KeepAlive>` | `PromoBanner.vue`、`App.vue`、`ShopView.vue` |
| 08 | `vite.config.js`、SCSS | `vite.config.js`、`assets/scss/` |

### 思考題

1. 這個網站中，哪些部分分別是 MVVM 的 Model、View、ViewModel？
2. `console.log("A"); wait(0).then(() => console.log("B")); console.log("C");` 的輸出順序是什麼？為什麼？
3. 購物車已有 2 件床邊桌，直接呼叫 `POST /carts` 帶 `quantity: 1` 會怎樣？
4. 為什麼 `products` 用 `ref`，結帳表單用 `reactive`？
5. 為什麼篩選結果用 `computed`，而寫入 `localStorage` 用 `watch`？
6. `.env` 沒有 commit 到 GitHub，部署後使用者就看不到 API Path 嗎？

---

## 第三部分：參考解答

> 參考解答不是唯一寫法。基礎題與進階題是同一個專案的兩個階段，進階題會覆蓋基礎題的 `App.vue`。

### A. 基礎題解答

<details>
<summary>展開第一題：建立專案</summary>

```bash
npm create vite@latest 2026vue3-preview   # 選 Vue → JavaScript
cd 2026vue3-preview
npm install
npm install axios
npm run dev
```

清空範本：刪除 `src/components/HelloWorld.vue`、`src/style.css`、`src/assets/` 內的圖片，`App.vue` 清空，`main.js` 改為：

```js
import { createApp } from "vue";
import App from "./App.vue";

createApp(App).mount("#app");
```

</details>

<details>
<summary>展開第二題：環境變數與 API</summary>

在專案根目錄建立 `.env`，並把 `.env` 加進 `.gitignore`：

```bash
VITE_API_URL=https://livejs-api.hexschool.io/api/livejs/v1/customer
VITE_API_PATH=你申請的API路徑
```

`src/api/axios.js`：

```js
import axios from "axios";

const { VITE_API_URL, VITE_API_PATH } = import.meta.env;

// 集中建立 axios 實例
const api = axios.create({
  baseURL: `${VITE_API_URL}/${VITE_API_PATH}`,
  timeout: 10000,
});

export const APIGetProducts = async () => {
  const response = await api.get("/products");
  return response.data.products;
};
```

> 💡 修改 `.env` 後要重新執行 `npm run dev`。
>
> 💡 錯誤交給呼叫端處理。若在 API 函式裡 `catch` 後只 `console.error`，函式會回傳 `undefined`，畫面上的 `products.filter` 就會出錯。

</details>

<details>
<summary>展開第三、四題：產品清單與類別篩選</summary>

`src/App.vue`：

```vue
<script setup>
import { computed, onMounted, ref } from "vue";
import { APIGetProducts } from "./api/axios.js";

const products = ref([]);
const selectedCategory = ref(""); // 空字串代表「全部」
const errorMessage = ref("");

onMounted(async () => {
  try {
    products.value = await APIGetProducts();
  } catch (error) {
    errorMessage.value = `商品載入失敗：${error.message}`;
  }
});

const filteredProducts = computed(() =>
  selectedCategory.value === ""
    ? products.value
    : products.value.filter(
        (product) => product.category === selectedCategory.value,
      ),
);

// 折扣率 = 特價 ÷ 原價 × 100%，取小數點一位
const discountRate = (product) =>
  ((product.price / product.origin_price) * 100).toFixed(1);
</script>

<template>
  <h1>產品資料</h1>
  <p v-if="errorMessage">{{ errorMessage }}</p>

  <select v-model="selectedCategory">
    <option value="">全部</option>
    <option value="床架">床架</option>
    <option value="收納">收納</option>
    <option value="窗簾">窗簾</option>
  </select>

  <ul>
    <li v-for="product in filteredProducts" :key="product.id">
      產品類別：{{ product.category }}，產品名稱：{{ product.title }}，特價：{{
        product.price
      }}，折扣率：{{ discountRate(product) }}%
    </li>
  </ul>
</template>
```

</details>

<details>
<summary>展開第五題：部署到 GitHub Pages</summary>

`vite.config.js` 的 `base` 要和 Repo 名稱一致：

```js
import vue from "@vitejs/plugin-vue";
import { defineConfig } from "vite";

export default defineConfig({
  base: "/2026vue3-preview/",
  plugins: [vue()],
});
```

```bash
npm install -D gh-pages
```

在 `package.json` 的 `scripts` 加入：

```json
"predeploy": "npm run build",
"deploy": "gh-pages -d dist"
```

1. 在 GitHub 建立 Repo `2026vue3-preview`，把原始碼推到 `main`。
2. 執行 `npm run deploy`，`dist/` 會推到 `gh-pages` 分支。
3. Repo 的 Settings → Pages → Source 選 **Deploy from a branch**，分支選 `gh-pages`。
4. 開啟 `https://帳號.github.io/2026vue3-preview/`。

</details>

### B. 進階題解答

安裝套件：

```bash
npm install -D sass-embedded eslint @eslint/js eslint-plugin-vue globals
```

專案結構：

```text
2026vue3-preview/
├─ src/
│  ├─ api/            axios.js
│  ├─ assets/scss/    _variables.scss、main.scss
│  ├─ components/     PromoBanner.vue
│  ├─ stores/         product.js、cart.js
│  ├─ utils/          format.js
│  ├─ views/          ShopView.vue、CartView.vue、AboutView.vue
│  ├─ App.vue
│  └─ main.js
├─ .env、.env.development、.env.production
├─ eslint.config.js
└─ vite.config.js
```

### 1. 環境變數、Vite 與 ESLint 設定

<details>
<summary>展開程式碼</summary>

#### `.env`

沿用基礎題的 `VITE_API_URL`、`VITE_API_PATH`，再加上：

```bash
VITE_APP_TITLE=家居選物店
```

#### `.env.development`

```bash
VITE_ENV_LABEL=開發環境
```

#### `.env.production`

```bash
VITE_ENV_LABEL=正式環境
```

#### `vite.config.js`

```js
import { fileURLToPath, URL } from "node:url";
import vue from "@vitejs/plugin-vue";
import { defineConfig, loadEnv } from "vite";

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), "");

  return {
    base: "/2026vue3-preview/",
    plugins: [vue()],
    resolve: {
      alias: { "@": fileURLToPath(new URL("./src", import.meta.url)) },
    },
    css: {
      preprocessorOptions: {
        scss: { additionalData: `@use "@/assets/scss/variables" as *;\n` },
      },
    },
    server: { port: 3000, open: true },
    build: { sourcemap: false },
    define: {
      __ENV_LABEL__: JSON.stringify(env.VITE_ENV_LABEL),
    },
  };
});
```

> 💡 這組 API 允許瀏覽器跨網域呼叫（參考頁面就是直接呼叫），所以不需要 `proxy`。

#### `eslint.config.js`

```js
import js from "@eslint/js";
import pluginVue from "eslint-plugin-vue";
import globals from "globals";

export default [
  { ignores: ["dist/**"] },
  js.configs.recommended,
  ...pluginVue.configs["flat/essential"],
  {
    languageOptions: {
      // __ENV_LABEL__ 是 vite.config.js 用 define 注入的常數
      globals: { ...globals.browser, __ENV_LABEL__: "readonly" },
    },
  },
  {
    files: ["vite.config.js"],
    languageOptions: { globals: globals.node },
  },
];
```

</details>

### 2. 樣式與進入點

<details>
<summary>展開程式碼</summary>

#### `src/assets/scss/_variables.scss`

```scss
$primary: #2f6f5e;
$danger: #c0392b;
$border: #ddd;
```

#### `src/assets/scss/main.scss`

```scss
body {
  max-width: 800px;
  margin: 0 auto;
  padding: 16px;
  font-family: system-ui, sans-serif;
}

button {
  cursor: pointer;

  &:disabled {
    cursor: not-allowed;
  }
}
```

#### `src/main.js`

```js
import { createApp } from "vue";
import App from "./App.vue";
import "@/assets/scss/main.scss";

createApp(App).mount("#app");
```

</details>

### 3. 工具、API 與共用資料

<details>
<summary>展開程式碼</summary>

#### `src/utils/format.js`

```js
// 具名匯出：一個檔案可以有多個
export function formatPrice(price) {
  return `NT$ ${Number(price).toLocaleString()}`;
}

export function discountRate(price, originPrice) {
  return `${((price / originPrice) * 100).toFixed(1)}%`;
}

// 自訂 Promise：ms 毫秒後才完成
export function wait(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

// 預設匯出：一個檔案只能有一個
export default formatPrice;
```

#### `src/api/axios.js`

```js
import axios from "axios";

const { VITE_API_URL, VITE_API_PATH } = import.meta.env;

const api = axios.create({
  baseURL: `${VITE_API_URL}/${VITE_API_PATH}`,
  timeout: 10000,
});

// 只回傳 response.data，錯誤交給呼叫端處理
const request = async (config) => (await api(config)).data;

export const APIGetProducts = async () =>
  (await request({ url: "/products" })).products;

export const APIGetCart = () => request({ url: "/carts" });

export const APIAddCart = (productId, quantity) =>
  request({
    method: "post",
    url: "/carts",
    data: { data: { productId, quantity } },
  });

export const APIUpdateCart = (id, quantity) =>
  request({ method: "patch", url: "/carts", data: { data: { id, quantity } } });

export const APIRemoveCart = (id) =>
  request({ method: "delete", url: `/carts/${id}` });

export const APIClearCart = () => request({ method: "delete", url: "/carts" });

export const APICreateOrder = (user) =>
  request({ method: "post", url: "/orders", data: { data: { user } } });

// 優先顯示後端的錯誤訊息
export const getErrorMessage = (error) =>
  error.response?.data?.message ?? error.message;
```

#### `src/stores/product.js`

```js
import { ref } from "vue";
import { APIGetProducts, getErrorMessage } from "@/api/axios.js";

// 寫在模組頂層：所有 import 的元件共用同一份資料
export const products = ref([]);
export const loading = ref(false);
export const errorMessage = ref("");

export async function loadProducts() {
  loading.value = true;
  errorMessage.value = "";
  try {
    // 整包替換，所以用 ref
    products.value = await APIGetProducts();
  } catch (error) {
    errorMessage.value = `商品載入失敗：${getErrorMessage(error)}`;
  } finally {
    loading.value = false;
  }
}
```

#### `src/stores/cart.js`

```js
import { computed, reactive, ref } from "vue";
import {
  APIAddCart,
  APIClearCart,
  APIGetCart,
  APIRemoveCart,
  APIUpdateCart,
  getErrorMessage,
} from "@/api/axios.js";

export const cart = reactive({ items: [], total: 0, finalTotal: 0 });
export const pending = ref(false);
export const cartError = ref("");

export const totalQuantity = computed(() =>
  cart.items.reduce((sum, item) => sum + item.quantity, 0),
);

// 每支購物車 API 都回傳最新購物車，共用同一套處理流程
async function run(apiCall) {
  if (pending.value) return false; // 避免連點送出多次請求
  pending.value = true;
  cartError.value = "";
  try {
    const data = await apiCall();
    // 替換 reactive 的「屬性」可以，替換整個 cart 不行
    cart.items = data.carts;
    cart.total = data.total ?? 0;
    cart.finalTotal = data.finalTotal ?? 0;
    return true;
  } catch (error) {
    cartError.value = getErrorMessage(error);
    return false;
  } finally {
    pending.value = false;
  }
}

export const loadCart = () => run(APIGetCart);

export function addToCart(productId, quantity = 1) {
  const found = cart.items.find((item) => item.product.id === productId);
  // POST 會覆蓋數量，所以要自己加上原本的數量
  return run(() => APIAddCart(productId, (found?.quantity ?? 0) + quantity));
}

export async function updateQuantity(id, quantity) {
  const ok = await run(() => APIUpdateCart(id, quantity));
  // 失敗時重新取得，讓畫面回到後端的實際數量
  if (!ok) {
    const message = cartError.value;
    await loadCart();
    cartError.value = message;
  }
}

export const removeFromCart = (id) => run(() => APIRemoveCart(id));
export const clearCart = () => run(APIClearCart);
```

</details>

### 4. 根元件與活動橫幅

<details>
<summary>展開程式碼</summary>

#### `src/App.vue`

```vue
<script setup>
import { onMounted, ref, shallowRef, watchEffect } from "vue";
import PromoBanner from "@/components/PromoBanner.vue";
import ShopView from "@/views/ShopView.vue";
import CartView from "@/views/CartView.vue";
import AboutView from "@/views/AboutView.vue";
import { loadProducts } from "@/stores/product.js";
import { loadCart, totalQuantity } from "@/stores/cart.js";

// 不會變動的資料：一般變數即可
const title = import.meta.env.VITE_APP_TITLE;
const tabs = [
  { name: "商品", component: ShopView },
  { name: "購物車", component: CartView },
  { name: "關於", component: AboutView },
];

const currentTab = shallowRef(ShopView);
const showBanner = ref(true);

// 依賴 totalQuantity，載入時就執行一次
watchEffect(() => {
  document.title = `(${totalQuantity.value}) ${title}`;
});

onMounted(() => {
  loadProducts();
  loadCart();
});
</script>

<template>
  <PromoBanner v-if="showBanner" />
  <button type="button" @click="showBanner = !showBanner">
    {{ showBanner ? "關閉" : "顯示" }}活動橫幅
  </button>

  <h1>{{ title }}</h1>

  <nav>
    <button
      v-for="tab in tabs"
      :key="tab.name"
      type="button"
      :class="['tab', { active: currentTab === tab.component }]"
      @click="currentTab = tab.component"
    >
      {{ tab.name }}
      <span v-if="tab.component === CartView">（{{ totalQuantity }}）</span>
    </button>
  </nav>

  <!-- 只寫 include 就夠了，exclude 是為了練習（兩者衝突時 exclude 生效） -->
  <KeepAlive include="ShopView,CartView" exclude="AboutView" :max="5">
    <component :is="currentTab" />
  </KeepAlive>
</template>

<style scoped lang="scss">
.tab {
  margin-right: 8px;
  padding: 8px 16px;
  border: 1px solid $border;
  background: white;

  &.active {
    background: $primary;
    color: white;
  }
}
</style>
```

#### `src/components/PromoBanner.vue`

```vue
<script setup>
import {
  onBeforeMount,
  onBeforeUnmount,
  onBeforeUpdate,
  onMounted,
  onUnmounted,
  onUpdated,
  ref,
} from "vue";

const seconds = ref(600);
const extended = ref(false);
const box = ref(null);
let timer = null; // 不顯示在畫面上，用一般變數

const extend = () => {
  seconds.value += 60;
  extended.value = true;
};

onBeforeMount(() => console.log("onBeforeMount", box.value)); // null
onMounted(() => {
  console.log("onMounted", box.value); // <div>
  timer = setInterval(() => {
    if (seconds.value > 0) seconds.value--;
  }, 1000);
});
onBeforeUpdate(() => console.log("onBeforeUpdate"));
onUpdated(() => console.log("onUpdated"));
onBeforeUnmount(() => console.log("onBeforeUnmount"));
onUnmounted(() => {
  console.log("onUnmounted");
  clearInterval(timer); // 誰建立的，誰清除
});
</script>

<template>
  <div ref="box" class="banner">
    限時活動剩下 {{ seconds }} 秒
    <!-- .once：只會觸發一次 -->
    <button type="button" :disabled="extended" @click.once="extend">
      加時 60 秒
    </button>
  </div>
</template>

<style scoped lang="scss">
.banner {
  padding: 8px;
  background: $primary;
  color: white;
}
</style>
```

</details>

### 5. 商品頁

<details>
<summary>展開程式碼</summary>

#### `src/views/ShopView.vue`

```vue
<script setup>
import {
  computed,
  nextTick,
  onActivated,
  onDeactivated,
  ref,
  watch,
  watchEffect,
} from "vue";
// 預設 + 具名一起匯入
import formatPrice, { discountRate } from "@/utils/format.js";
import {
  errorMessage,
  loadProducts,
  loading,
  products,
} from "@/stores/product.js";
import { addToCart, cartError, pending } from "@/stores/cart.js";

const categories = ["全部", "床架", "收納", "窗簾"];
const FAVORITE_KEY = "shop-favorites";

const keyword = ref("");
const debouncedKeyword = ref("");
const category = ref("全部");
const sortBy = ref("default");
const showFilters = ref(true);

const message = ref("");
const tip = ref("");
const addCount = ref(0);
const clickCount = ref(0);
const scrolled = ref(false);
const selected = ref(null); // 彈窗中的商品
const quantity = ref(1);
const favorites = ref(
  JSON.parse(localStorage.getItem(FAVORITE_KEY) ?? "[]"),
);
const searchInput = ref(null);
const listRef = ref(null);
const renderedCount = ref(0);

const filteredProducts = computed(() => {
  const text = debouncedKeyword.value.toLowerCase();
  const result = products.value.filter(
    (item) =>
      item.title.toLowerCase().includes(text) &&
      (category.value === "全部" || item.category === category.value),
  );

  if (sortBy.value === "default") return result;

  // 先複製再排序，不動到原陣列
  const direction = sortBy.value === "asc" ? 1 : -1;
  return [...result].sort((a, b) => (a.price - b.price) * direction);
});

// 物件：給彈窗的 v-for 使用
const priceTable = computed(() =>
  selected.value
    ? {
        原價: formatPrice(selected.value.origin_price),
        特價: formatPrice(selected.value.price),
        折扣率: discountRate(
          selected.value.price,
          selected.value.origin_price,
        ),
      }
    : {},
);

// 防抖：停止輸入 0.3 秒後才套用關鍵字
watch(keyword, (value, oldValue, onCleanup) => {
  const timer = setTimeout(() => {
    debouncedKeyword.value = value.trim();
  }, 300);
  onCleanup(() => clearTimeout(timer));
});

// 同時監聽多個來源
watch([category, sortBy], ([newCategory, newSort]) => {
  console.log("條件改變：", newCategory, newSort);
});

// deep 才能偵測陣列內容被 push / splice
watch(
  favorites,
  (list) => localStorage.setItem(FAVORITE_KEY, JSON.stringify(list)),
  { deep: true },
);

// flush: "post"：DOM 更新完才執行，讀到的是最新畫面
watch(
  filteredProducts,
  () => {
    renderedCount.value = listRef.value?.children.length ?? 0;
  },
  { flush: "post" },
);

// 第一次加入購物車時提示，之後停止監聽
const stop = watch(addCount, () => {
  tip.value = "提示：到「購物車」頁籤可以結帳";
  stop();
});

// 開啟彈窗時監聽 Esc；onCleanup 負責移除
watchEffect((onCleanup) => {
  if (!selected.value) return;
  const onKeydown = (event) => {
    if (event.key === "Escape") selected.value = null;
  };
  window.addEventListener("keydown", onKeydown);
  onCleanup(() => window.removeEventListener("keydown", onKeydown));
});

const open = (product) => {
  selected.value = product;
  quantity.value = 1;
};

const add = async (product, count = 1) => {
  const ok = await addToCart(product.id, count);
  if (!ok) return;
  addCount.value++;
  message.value = `已加入：${product.title}`;
};

const removeFavorite = (id) => {
  const index = favorites.value.indexOf(id);
  if (index !== -1) favorites.value.splice(index, 1);
};

const toggleFavorite = (id) => {
  if (favorites.value.includes(id)) removeFavorite(id);
  else favorites.value.push(id);
};

const clearKeyword = () => {
  keyword.value = "";
};

// 不等防抖，立刻套用關鍵字
const applyNow = () => {
  debouncedKeyword.value = keyword.value.trim();
};

const resetFilters = () => {
  keyword.value = "";
  debouncedKeyword.value = "";
  category.value = "全部";
  sortBy.value = "default";
};

// 把焦點移到清單中的第 index 個商品
const focusItem = (index) => {
  listRef.value?.children[index]?.focus();
};

// 往前或往後切換類別，頭尾相接
const stepCategory = async (step) => {
  const next =
    (categories.indexOf(category.value) + step + categories.length) %
    categories.length;
  category.value = categories[next];
  await nextTick();
  focusItem(0);
};

// KeepAlive：每次切回來都會執行
onActivated(async () => {
  await nextTick();
  searchInput.value?.focus();
});
onDeactivated(() => {
  selected.value = null;
  message.value = "";
});
</script>

<template>
  <!-- .capture：在捕獲階段先收到事件；.passive：不阻擋捲動 -->
  <section @click.capture="clickCount++" @wheel.passive="scrolled = true">
    <h2>產品資料</h2>

    <button type="button" @click="showFilters = !showFilters">篩選條件</button>

    <!-- 需要頻繁切換：v-show -->
    <div v-show="showFilters">
      <input
        ref="searchInput"
        v-model="keyword"
        placeholder="搜尋商品（Esc 清除）"
        @keyup.esc="clearKeyword"
        @keydown.shift.esc="resetFilters"
        @keydown.tab="applyNow"
      />
      <select v-model="category">
        <option v-for="item in categories" :key="item" :value="item">
          {{ item }}
        </option>
      </select>
      <select v-model="sortBy">
        <option value="default">預設排序</option>
        <option value="asc">價格低到高</option>
        <option value="desc">價格高到低</option>
      </select>
    </div>

    <p v-if="loading">載入中…</p>
    <p v-else-if="errorMessage">
      {{ errorMessage }}
      <button type="button" @click="loadProducts">重試</button>
    </p>
    <template v-else>
      <p>共 {{ filteredProducts.length }} 筆 {{ message }}</p>
      <small>畫面上實際渲染 {{ renderedCount }} 個項目</small>
      <p v-if="tip">{{ tip }}</p>
      <p v-if="cartError">{{ cartError }}</p>
      <p v-if="filteredProducts.length === 0">查無符合的商品</p>

      <!-- .self：焦點在內層按鈕時，不觸發商品項目的鍵盤事件 -->
      <ul ref="listRef">
        <li
          v-for="(product, index) in filteredProducts"
          :key="product.id"
          :class="{ favorite: favorites.includes(product.id) }"
          tabindex="0"
          @click.left="open(product)"
          @mousedown.right="toggleFavorite(product.id)"
          @contextmenu.prevent
          @mousedown.middle.prevent="add(product)"
          @keydown.enter.self="open(product)"
          @keydown.space.self.prevent="open(product)"
          @keydown.up.prevent="focusItem(index - 1)"
          @keydown.down.prevent="focusItem(index + 1)"
          @keydown.left.prevent="stepCategory(-1)"
          @keydown.right.prevent="stepCategory(1)"
          @keydown.delete="removeFavorite(product.id)"
        >
          {{ index + 1 }}. 產品類別：{{ product.category }}，產品名稱：{{
            product.title
          }}，特價：{{ product.price }}，折扣率：{{
            discountRate(product.price, product.origin_price)
          }}
          {{ favorites.includes(product.id) ? "★" : "" }}
          <!-- .stop：避免冒泡到 li 而打開彈窗 -->
          <button type="button" :disabled="pending" @click.stop="add(product)">
            加入購物車
          </button>
        </li>
      </ul>
    </template>

    <small>本頁點擊 {{ clickCount }} 次{{ scrolled ? "，已捲動" : "" }}</small>

    <!-- .self：點背景才關閉，點內容不關閉 -->
    <div v-if="selected" class="mask" @click.self="selected = null">
      <div class="modal">
        <h3 :style="{ borderBottom: '2px solid currentColor' }">
          {{ selected.title }}
        </h3>
        <img :src="selected.images" :alt="selected.title" width="240" />
        <!-- v-html 只能用在可信任的內容（自家後台資料） -->
        <div v-html="selected.description"></div>
        <ul>
          <li v-for="(value, key, index) in priceTable" :key="key">
            {{ index + 1 }}. {{ key }}：{{ value }}
          </li>
        </ul>
        <select v-model.number="quantity">
          <option v-for="n in 10" :key="n" :value="n">{{ n }}</option>
        </select>
        <button
          type="button"
          :disabled="pending"
          @click="add(selected, quantity)"
        >
          加入購物車
        </button>
        <button type="button" @click="selected = null">關閉</button>
      </div>
    </div>
  </section>
</template>

<style scoped lang="scss">
li {
  margin-bottom: 8px;
  cursor: pointer;
}

.favorite {
  color: $primary;
}

.mask {
  position: fixed;
  inset: 0;
  display: grid;
  place-items: center;
  background: rgb(0 0 0 / 50%);
}

.modal {
  max-width: 320px;
  max-height: 90vh;
  overflow: auto;
  padding: 16px;
  background: white;
}
</style>
```

</details>

### 6. 購物車與關於頁

<details>
<summary>展開程式碼</summary>

#### `src/views/CartView.vue`

```vue
<script setup>
import { computed, reactive, ref, toRaw, toRefs, watch } from "vue";
// 命名空間匯入
import * as format from "@/utils/format.js";
import { APICreateOrder, getErrorMessage } from "@/api/axios.js";
import {
  cart,
  cartError,
  clearCart,
  loadCart,
  pending,
  removeFromCart,
  totalQuantity,
  updateQuantity,
} from "@/stores/cart.js";

// 一組相關的表單欄位：reactive
const createForm = () => ({
  name: "",
  tel: "",
  email: "",
  city: "",
  street: "",
  payment: "ATM",
  agree: false,
});
const form = reactive(createForm());

// 解構 reactive 要用 toRefs 才不會失去響應式
const { name } = toRefs(form);

const sending = ref(false);
const result = ref("");
const emailHint = ref("");

// computed 的 getter / setter：電話只保留數字
const tel = computed({
  get: () => form.tel,
  set: (value) => {
    form.tel = value.replace(/\D/g, "");
  },
});

// immediate：一進頁面就先檢查一次
watch(
  () => form.email,
  (email) => {
    emailHint.value = /^\S+@\S+\.\S+$/.test(email) ? "" : "請輸入正確的 Email";
  },
  { immediate: true },
);

const canSubmit = computed(
  () =>
    cart.items.length > 0 &&
    form.name !== "" &&
    form.tel !== "" &&
    emailHint.value === "" &&
    form.city !== "" &&
    form.street !== "" &&
    form.agree &&
    !sending.value &&
    !pending.value,
);

// 用物件一次綁定多個屬性
const submitAttrs = computed(() => ({
  disabled: !canSubmit.value,
  title: canSubmit.value ? "送出訂單" : "購物車需有商品，且必填欄位要填完",
}));

const changeQuantity = (item) => {
  const quantity = Math.max(Math.floor(Number(item.quantity)) || 1, 1);
  updateQuantity(item.id, quantity);
};

const send = () => {
  if (!canSubmit.value) return;
  sending.value = true;
  result.value = "訂單處理中…";

  // 深層複製：之後修改表單，不會影響送出中的資料
  const { name, tel, email, city, street, payment } = structuredClone(
    toRaw(form),
  );
  const user = { name, tel, email, address: `${city}${street}`, payment };

  // wait：讓「處理中」至少顯示 0.8 秒，避免畫面閃爍
  Promise.all([APICreateOrder(user), format.wait(800)])
    .then(([order]) => {
      result.value = `訂單 ${order.id} 成立`;
      Object.assign(form, createForm()); // 修改內容，不重新賦值
      return loadCart();
    })
    .catch((error) => {
      result.value = getErrorMessage(error);
    })
    .finally(() => {
      sending.value = false;
    });
};
</script>

<template>
  <section>
    <h2>購物車（共 {{ totalQuantity }} 件）</h2>
    <p v-if="cartError">
      {{ cartError }}
      <button type="button" @click="loadCart">重新整理</button>
    </p>
    <p v-if="cart.items.length === 0">購物車是空的</p>

    <template v-else>
      <ul>
        <li v-for="item in cart.items" :key="item.id">
          {{ item.product.title }}／{{
            format.formatPrice(item.product.price)
          }}
          ×
          <input
            v-model.number="item.quantity"
            type="number"
            min="1"
            :disabled="pending"
            @change="changeQuantity(item)"
          />
          <!-- 按住 Ctrl 點擊才刪除，避免誤觸 -->
          <button
            type="button"
            :disabled="pending"
            @click.ctrl.exact="removeFromCart(item.id)"
          >
            Ctrl + 點擊刪除
          </button>
        </li>
      </ul>
      <button type="button" :disabled="pending" @click="clearCart">
        清空購物車
      </button>
    </template>

    <p>原價合計：{{ format.formatPrice(cart.total) }}</p>
    <p>
      <strong>應付金額：{{ format.formatPrice(cart.finalTotal) }}</strong>
    </p>

    <h3>結帳資料</h3>
    <form @submit.prevent="send">
      <p><input v-model.trim="form.name" placeholder="收件人（必填）" /></p>
      <p><input v-model="tel" type="tel" placeholder="電話（必填）" /></p>
      <p>
        <!-- .lazy：離開欄位才同步並檢查 -->
        <input v-model.lazy.trim="form.email" placeholder="Email（必填）" />
        <small>{{ emailHint }}</small>
      </p>
      <p>
        <select v-model="form.city">
          <option disabled value="">請選擇縣市（必填）</option>
          <option value="台北市">台北市</option>
          <option value="台中市">台中市</option>
          <option value="高雄市">高雄市</option>
        </select>
        <input v-model.trim="form.street" placeholder="地址（必填）" />
      </p>
      <p>
        <label><input v-model="form.payment" type="radio" value="ATM" />ATM</label>
        <label>
          <input v-model="form.payment" type="radio" value="信用卡" />信用卡
        </label>
      </p>
      <label><input v-model="form.agree" type="checkbox" />我同意購物條款</label>
      <button type="submit" v-bind="submitAttrs">送出訂單</button>
    </form>

    <p v-if="name">{{ name }} 您好</p>
    <p>{{ result }}</p>
  </section>
</template>

<style scoped lang="scss">
input[type="number"] {
  width: 60px;
}

strong {
  color: $danger;
}
</style>
```

#### `src/views/AboutView.vue`

```vue
<script setup>
import { onMounted, onUnmounted, ref } from "vue";

const envLabel = __ENV_LABEL__; // vite.config.js 的 define
const mode = import.meta.env.MODE;
const width = ref(window.innerWidth);
const updateWidth = () => {
  width.value = window.innerWidth;
};

onMounted(() => window.addEventListener("resize", updateWidth));
onUnmounted(() => window.removeEventListener("resize", updateWidth));
</script>

<template>
  <section>
    <h2>關於本站</h2>
    <p>目前環境：{{ envLabel }}（{{ mode }}）</p>
    <p>視窗寬度：{{ width }} px</p>
  </section>
</template>
```

</details>

### 7. 檢查與部署

<details>
<summary>展開設定與步驟</summary>

在基礎題第五題的基礎上，把 `package.json` 的 `scripts` 改為：

```json
"dev": "vite",
"build": "vite build",
"preview": "vite preview",
"lint": "eslint .",
"predeploy": "npm run lint && npm run build",
"deploy": "gh-pages -d dist"
```

```bash
npm run lint
npm run build
npm run preview
npm run deploy   # lint 沒通過就中止，不會部署
```

> ⚠️ `.env` 不會 commit，但部署是在自己電腦打包，所以本機要有 `.env`。若改用 GitHub Actions 打包，需另外把變數設定在 Repo 的 Settings → Secrets and variables。

</details>

### 8. 思考題參考答案

<details>
<summary>展開答案</summary>

1. **Model**：`stores/` 裡的商品與購物車資料。**View**：各元件的 `<template>`。**ViewModel**：Vue 的響應式系統與 `v-model`、事件綁定，負責讓兩邊同步。
2. `A` → `C` → `B`。`A`、`C` 是同步程式；即使延遲是 0 毫秒，`.then` 的回呼也要等 Call Stack 清空後才會執行。
3. 數量會變成 **1**，不是 3。所以 `addToCart` 要先找出原本的數量再相加。
4. `products` 會被 API 結果**整包替換**，`ref` 可以直接換 `.value`；表單是一組固定欄位，用 `reactive` 不必寫 `.value`。重設時用 `Object.assign` 修改內容。
5. 篩選是「由資料算出新資料」→ `computed`；寫入 `localStorage` 是「資料改變後做一件事（副作用）」→ `watch`。
6. **看得到**。所有 `VITE_` 變數都會打包進前端程式，瀏覽器的 Network 面板也看得到請求網址，**不能放密碼或金鑰**。

</details>

### 驗收方式

| 操作 | 預期結果 |
| --- | --- |
| 開啟首頁 | 顯示 8 筆商品，Antony 床邊桌折扣率為 `59.1%`（以 API 目前資料為準） |
| 類別選「床架」 | 剩 5 筆 |
| 同一商品加入兩次 | 購物車該品項數量為 2 |
| 重新整理 | 購物車與收藏仍在 |
| 搜尋後切到購物車再切回 | 搜尋條件仍在，游標在搜尋框 |
| 必填欄位未填完 | 送出鈕停用 |
| 正常送出訂單 | 顯示訂單編號，購物車清空 |
| 關閉活動橫幅 | Console 出現 `onBeforeUnmount`、`onUnmounted` |
| 聚焦商品後按 `↓`、`空白鍵` | 焦點移到下一筆並開啟彈窗 |
| 聚焦商品後按 `→` | 類別切到下一個，焦點在第一筆 |
| 搜尋框按 `Shift + Esc` | 全部篩選條件重設 |
| 改變篩選條件 | 「實際渲染」數字與筆數一致 |
| 執行 `npm run lint` | 沒有任何錯誤 |

---

[🏠 回到首頁](../README.md)
