[🏠 回到首頁](../../README.md)

# 04-Vue 元件化

> 本堂重點：認識**元件**與拆分時機，用 **Props** 把資料往下傳、用 **Emit** 把事件往上送，維持**單向資料流**；再用**生命週期**管理計時器等資源，並比較 `v-if`、`v-show` 與 `<KeepAlive>` 的差異。

> 另請參閱：[AI 分享：從開 Issue 到合併，工程師要判斷什麼？](AI分享.md)

## 4.1 認識元件

### 1. 什麼是元件？

**元件（Component）** 是一塊可以獨立運作的畫面，擁有自己的**模板、資料與互動邏輯**。像積木一樣，把小元件組起來就是完整的網頁。

元件可大可小：

| 類型     | 例子                                          | 說明                                           |
| -------- | --------------------------------------------- | ---------------------------------------------- |
| 根元件   | `App.vue`                                     | 整個應用程式的起點                             |
| 頁面元件 | `HomeView.vue`、`ProductView.vue`             | **一整個頁面也是元件**，由 Vue Router 負責切換 |
| 區塊元件 | `Header.vue`、`Sidebar.vue`、`Footer.vue`     | 頁面中的某個區塊                               |
| 小型元件 | `ProductCard.vue`、`Pagination.vue`           | 會重複出現，或有獨立功能的單位                 |

元件裡使用了另一個元件，就形成**父子關係**；一層一層往下展開，就是**元件樹（Component Tree）**：

```
App.vue（根元件）
├─ Header.vue
├─ HomeView.vue（頁面元件，顯示在 <RouterView> 的位置）
│  ├─ ProductCard.vue
│  └─ ProductCard.vue
└─ Footer.vue
```

### 2. 為什麼需要元件化？

| 階段           | 拆分依據                                | 遇到的問題                               |
| -------------- | --------------------------------------- | ---------------------------------------- |
| 全部寫在一起   | 沒有拆分                                | 結構混亂，變成「義大利麵式程式碼」       |
| 拆成三種檔案   | **技術類型**：HTML、CSS、JavaScript     | 專案變大後，改一個功能要在多個檔案間來回 |
| 元件化         | **功能與職責**：同一功能的三者放在一起 | 需要判斷怎麼拆才合適                     |

> 💡 元件化仍然是第一堂提到的**關注點分離**，只是「關注點」從**技術類型**換成了**功能**。好處是容易閱讀、維護，也能重複使用。

### 3. 命名與撰寫慣例

- 檔名與標籤都用**大駝峰（PascalCase）**，例如 `ProductCard.vue`、`<ProductCard />`，一眼就能和 HTML 原生標籤區分。
- 在 `.vue` 檔中，不需要放入內容的元件用**自閉合標籤**；要搭配 **slot** 傳入內容時，才用完整的開關標籤。

```vue
<script setup>
import ProductCard from "./components/ProductCard.vue";
import BaseCard from "./components/BaseCard.vue";
</script>

<template>
  <!-- 沒有內容：自閉合 -->
  <ProductCard />

  <!-- 有內容（slot）：開關標籤 -->
  <BaseCard>
    <p>放進 slot 的內容</p>
  </BaseCard>
</template>
```

> slot 的用法請見課前影音：[10-元件核心](../../課程影音/10-元件核心/10-元件核心.md)

### 4. 元件的兩種註冊方式

**區域註冊**：哪裡要用，就在哪裡 `import`。在 `<script setup>` 匯入後，模板可以直接使用。

```vue
<script setup>
import ProductCard from "./components/ProductCard.vue";
</script>

<template>
  <ProductCard />
</template>
```

**全域註冊**：在 `main.js` 用 `app.component()` 註冊一次，所有元件都能直接使用。

```js
import { createApp } from "vue";
import App from "./App.vue";
import BaseToast from "./components/BaseToast.vue";

const app = createApp(App);

app.component("BaseToast", BaseToast); // 要在 mount 之前註冊
app.mount("#app");
```

| 比較     | 區域註冊                             | 全域註冊                                    |
| -------- | ------------------------------------ | ------------------------------------------- |
| 使用前   | 每個檔案各自 `import`                | 註冊一次即可                                |
| 來源     | 看 `import` 就知道                   | 不容易看出元件從哪裡來                      |
| 打包     | 沒用到的元件可被移除（Tree Shaking） | 就算沒用到，也可能被打包進去                |
| 適合     | **大多數情況（建議優先）**           | 到處都會用到的共用元件，如 Toast、Modal     |

### 5. 什麼時候該拆元件？

原則是**先求完成，再求改善**：先把畫面和功能做出來，再回頭觀察哪些地方值得拆。

| 觀察重點                 | 例子             | 可以拆成                      |
| ------------------------ | ---------------- | ----------------------------- |
| 畫面是否**重複出現**？   | 每筆商品的卡片   | `ProductCard.vue`             |
| 是否有**獨立的功能**？   | 搜尋列、購物車   | `SearchBar.vue`、`Cart.vue`   |
| **其他頁面**也會用到嗎？ | 導覽列、頁尾     | `Header.vue`、`Footer.vue`    |

> ⚠️ **元件不是拆得越細越好**。為拆而拆，會讓簡單的功能散落在多個檔案，反而更難讀。拆完後也要確認原本的功能仍然正常。

### 6. 每個元件都有自己的作用域

父、子元件各自宣告同名的 `message`，看看會不會互相影響：

```vue
<!-- App.vue（父元件） -->
<script setup>
import { ref } from "vue";
import ChildBox from "./components/ChildBox.vue";

const message = ref("我是父元件");
</script>

<template>
  <h2>{{ message }}</h2>
  <ChildBox />
</template>
```

```vue
<!-- components/ChildBox.vue（子元件） -->
<script setup>
import { ref } from "vue";

const message = ref("我是子元件");
</script>

<template>
  <p>{{ message }}</p>
  <button type="button" @click="message = '子元件改變了'">修改</button>
</template>
```

按下按鈕後，**只有子元件的文字改變**，父元件不受影響。因為每個元件都有**獨立的作用域（Scope）**，名稱相同也是兩份不同的資料，父元件也不能直接讀取子元件內部的變數。

那元件之間要怎麼溝通？靠接下來的 **Props** 與 **Emit**。

## 4.2 Props：父元件傳資料給子元件

### 1. 單向資料流

**Props** 讓父元件把資料交給子元件，並遵守**單向資料流（One-Way Data Flow）**：

- 資料只會由**父 → 子**傳遞，父元件的資料更新時，子元件收到的 Props 也會跟著更新。
- 子元件**不應該直接修改** Props。

這樣資料的來源只有一個，出問題時才知道要去哪裡找。

### 2. 實戰應用：商品清單

#### Step 1. 先在 `App.vue` 完成功能

```vue
<script setup>
import { ref } from "vue";

const products = ref([
  { id: 1, name: "馬克杯", price: 320 },
  { id: 2, name: "筆記本", price: 150 },
  { id: 3, name: "帆布袋", price: 480 },
]);
</script>

<template>
  <ul>
    <li v-for="product in products" :key="product.id">
      <h3>{{ product.name }}</h3>
      <p>編號：{{ product.id }}</p>
      <p>NT$ {{ product.price }}</p>
    </li>
  </ul>
</template>
```

每個 `<li>` 的結構都一樣，很適合拆成 `ProductCard.vue`。但如果只把 `<li>` 搬過去，子元件會找不到 `product`，因為**作用域不同**，必須由父元件傳進來。

#### Step 2. 父元件傳入 Props

```vue
<!-- App.vue -->
<script setup>
import { ref } from "vue";
import ProductCard from "./components/ProductCard.vue";

const products = ref([
  { id: 1, name: "馬克杯", price: 320 },
  { id: 2, name: "筆記本", price: 150 },
  { id: 3, name: "帆布袋", price: 480 },
]);
</script>

<template>
  <ul>
    <ProductCard
      v-for="item in products"
      :key="item.id"
      :name="item.name"
      :product="item"
    />
  </ul>
</template>
```

> 💡 口訣「**前內後外**」：等號**前面**是子**元件內**宣告的 Props 名稱，等號**後面**是**外層**父元件的資料。例如 `:product="item"`，子元件收到的名稱是 `product`。

#### Step 3. 子元件接收 Props

用 `defineProps()` 宣告要接收的名稱與型別：

```vue
<!-- components/ProductCard.vue -->
<script setup>
defineProps({
  name: String,
  product: Object,
});
</script>

<template>
  <li>
    <h3>{{ name }}</h3>
    <p>編號：{{ product.id }}</p>
    <p>NT$ {{ product.price }}</p>
  </li>
</template>
```

| Props     | 型別               | 子元件怎麼用                    |
| --------- | ------------------ | ------------------------------- |
| `name`    | `String`（原始型別） | 直接使用 `name`                 |
| `product` | `Object`（物件型別） | 取出屬性，例如 `product.price` |

> 💡 `name` 其實已包含在 `product` 裡，這裡同時傳入只是為了示範兩種型別，**實務上擇一即可**。
>
> ⚠️ `defineProps()` 是編譯器巨集，不需要 `import`。傳數字要加 `:`，`:price="320"` 是數字，`price="320"` 是字串。

### 3. 在 Script 與 Template 中使用 Props

| 位置             | 寫法                                                     |
| ---------------- | -------------------------------------------------------- |
| `<template>`     | 直接寫名稱：`{{ name }}`                                 |
| `<script setup>` | 先把回傳值存進變數，再讀取：`props.name`（不用 `.value`） |

```vue
<script setup>
import { computed } from "vue";

const props = defineProps({
  name: String,
  price: Number,
});

const memberPrice = computed(() => Math.round(props.price * 0.9));
</script>

<template>
  <p>{{ name }} 會員價：NT$ {{ memberPrice }}</p>
</template>
```

### 4. 為什麼不能直接修改 Props？

Props 是**淺層唯讀（Shallow Readonly）**，只保護第一層：

```js
const props = defineProps({
  name: String,
  product: Object,
});

props.name = "新名稱"; // ❌ 修改無效，Console 出現警告
props.product.price = 1; // ⚠️ 不會被擋下，但父元件的資料也被改掉了
```

| 操作                   | 結果           | 原因                                                 |
| ---------------------- | -------------- | ---------------------------------------------------- |
| 替換 Props 本身        | 被擋下並警告   | 第一層是唯讀                                         |
| 修改物件／陣列**內部** | 會成功，**不建議** | 父子拿到的是**同一個物件參考**（第三堂的物件參考觀念） |

第二種最危險：沒有任何警告，父元件的資料卻悄悄改變，之後很難追查是誰改的。ESLint 的 `vue/no-mutating-props` 規則可以幫忙檢查。

> 💡 **資料由誰擁有，就由誰修改**。子元件想更新資料時，用 4.3 的 Emit 通知父元件。

### 5. 延伸應用：用 `watch` 監聽 Props

父元件切換商品 ID，子元件在 ID 改變時找出對應的商品：

```vue
<!-- App.vue -->
<script setup>
import { ref } from "vue";
import ProductDetail from "./components/ProductDetail.vue";

const selectedId = ref(1);
</script>

<template>
  <button type="button" @click="selectedId = 1">馬克杯</button>
  <button type="button" @click="selectedId = 2">筆記本</button>

  <ProductDetail :product-id="selectedId" />
</template>
```

```vue
<!-- components/ProductDetail.vue -->
<script setup>
import { ref, watch } from "vue";

const props = defineProps({ productId: Number });

// 模擬資料，實務上會換成呼叫 API
const products = [
  { id: 1, name: "馬克杯", price: 320 },
  { id: 2, name: "筆記本", price: 150 },
];

const product = ref(null);

watch(
  () => props.productId,
  (newId) => {
    product.value = products.find((item) => item.id === newId) ?? null;
  },
  { immediate: true },
);
</script>

<template>
  <p v-if="product">{{ product.name }}：NT$ {{ product.price }}</p>
</template>
```

| 重點                    | 說明                                                                              |
| ----------------------- | --------------------------------------------------------------------------------- |
| `() => props.productId` | 直接寫 `props.productId` 只會傳入**當下的數字**，Vue 無法追蹤，所以要包成 getter |
| `immediate: true`       | 建立時先執行一次，否則第一次進入畫面時不會有資料                                  |
| `:product-id`           | 模板用 kebab-case，會自動對應到 `productId`（寫成 `:productId` 也可以）           |

**不是每個 Props 變化都需要 `watch`：**

| 需求                                       | 建議做法       |
| ------------------------------------------ | -------------- |
| 只是顯示 Props                             | 直接寫在模板   |
| 根據 Props **算出新資料**（折扣價、篩選）  | `computed()`   |
| Props 改變後**執行額外操作**（呼叫 API 等） | `watch()`      |

> 💡 上面的範例只是從陣列找資料，其實用 `computed()` 更簡潔；等到要依 ID **呼叫 API** 時，才真正需要 `watch()`。

## 4.3 Emit：子元件通知父元件

子元件不能直接改父元件的資料，但可以**發出事件**，請父元件處理。

| 比較     | Props              | Emit                       |
| -------- | ------------------ | -------------------------- |
| 方向     | 父 → 子            | 子 → 父                    |
| 傳遞內容 | 資料               | 事件（可附帶資料）         |
| 子元件   | `defineProps()`    | `defineEmits()` + `emit()` |
| 父元件   | `:名稱="資料"`     | `@事件="函式"`             |

### 1. 實戰應用：刪除商品

**子元件**：宣告事件，點擊按鈕時把商品 ID 一起送出。

```vue
<!-- components/ProductCard.vue -->
<script setup>
defineProps({ product: Object });

const emit = defineEmits(["delete-product"]);
</script>

<template>
  <li>
    {{ product.name }}：NT$ {{ product.price }}
    <button type="button" @click="emit('delete-product', product.id)">
      刪除
    </button>
  </li>
</template>
```

**父元件**：監聽事件，由自己修改資料。

```vue
<!-- App.vue -->
<script setup>
import { ref } from "vue";
import ProductCard from "./components/ProductCard.vue";

const products = ref([
  { id: 1, name: "馬克杯", price: 320 },
  { id: 2, name: "筆記本", price: 150 },
  { id: 3, name: "帆布袋", price: 480 },
]);

const removeProduct = (id) => {
  products.value = products.value.filter((item) => item.id !== id);
};
</script>

<template>
  <ul>
    <ProductCard
      v-for="item in products"
      :key="item.id"
      :product="item"
      @delete-product="removeProduct"
    />
  </ul>
</template>
```

整個流程：

```
點擊刪除 → 子元件 emit('delete-product', id)
        → 父元件執行 removeProduct(id)，更新 products
        → 新資料透過 Props 往下傳 → 畫面自動更新
```

- 「**前內後外**」同樣適用：`@delete-product` 是子元件發出的事件，`removeProduct` 是父元件的函式。
- `emit()` 的第二個參數，會成為父元件函式收到的參數，所以模板寫 `removeProduct` 即可，不用自己加 `(id)`。

> ⚠️ **Emit 只是通知，不會自動修改資料**。父元件沒有監聽或沒有處理，就什麼事都不會發生。
>
> 💡 事件名稱寫成 `deleteProduct` 也可以，Vue 會自動對應兩種寫法；重點是專案內保持一致。

## 4.4 生命週期

### 1. 認識生命週期函式

元件從**建立 → 掛載到畫面 → 更新 → 卸載**的過程，稱為**生命週期（Lifecycle）**。Vue 提供對應的函式（Lifecycle Hooks），讓我們在特定時間點執行程式。

| 階段 | 函式                | 執行時機                 | 常見用途                         |
| ---- | ------------------- | ------------------------ | -------------------------------- |
| 掛載 | `onBeforeMount()`   | 掛載之前，DOM 尚未建立   | 掛載前的準備                     |
| 掛載 | **`onMounted()`**   | 掛載完成，**DOM 已存在** | 操作 DOM、初始化第三方套件       |
| 更新 | `onBeforeUpdate()`  | 資料已變，DOM 更新前     | 取得更新前的 DOM 狀態            |
| 更新 | `onUpdated()`       | DOM 更新完成             | 處理更新後的 DOM                 |
| 卸載 | `onBeforeUnmount()` | 卸載之前                 | 卸載前的清理                     |
| 卸載 | **`onUnmounted()`** | 卸載完成                 | **清除計時器、移除事件監聽**     |

> 💡 初學先掌握 **`onMounted()`** 與 **`onUnmounted()`** 就夠用。

### 2. 實戰應用：計時器元件

```vue
<!-- components/Timer.vue -->
<script setup>
import { onMounted, onUnmounted, ref } from "vue";

const seconds = ref(0);
let timerId = null; // 不需要顯示在畫面上，用一般變數即可

onMounted(() => {
  timerId = setInterval(() => {
    seconds.value++;
  }, 1000);
});

onUnmounted(() => {
  clearInterval(timerId);
});
</script>

<template>
  <p>已經過 {{ seconds }} 秒</p>
</template>
```

```vue
<!-- App.vue -->
<script setup>
import { ref } from "vue";
import Timer from "./components/Timer.vue";

const isVisible = ref(true);
</script>

<template>
  <button type="button" @click="isVisible = !isVisible">切換計時器</button>
  <Timer v-if="isVisible" />
</template>
```

| 操作     | 發生什麼事                                             |
| -------- | ------------------------------------------------------ |
| 第一次顯示 | 元件掛載 → `onMounted()` → 開始計時                    |
| 隱藏     | 元件卸載 → `onUnmounted()` → 清除計時器                |
| 再次顯示 | 建立**全新的元件**，從 0 開始計時                      |

> ⚠️ 忘記 `clearInterval()` 的話，元件消失後計時器**仍會在背景執行**；反覆切換就會越積越多，造成記憶體洩漏。**在 `onMounted` 開啟的資源，記得在 `onUnmounted` 關閉。**

### 3. 什麼時候需要使用生命週期？

| 情境                                     | 需要嗎？ | 做法                               |
| ---------------------------------------- | -------- | ---------------------------------- |
| 宣告 `ref()`、一般函式                   | 不需要   | 直接寫在 `<script setup>`          |
| 資料改變時更新畫面                       | 不需要   | 響應式系統會自動處理，不用 `onUpdated()` |
| 操作 DOM、初始化需要 DOM 的套件（圖表等） | 需要     | `onMounted()`                      |
| 清除計時器、`addEventListener` 等        | 需要     | `onUnmounted()`                    |

### 4. `v-if` 與 `v-show` 的生命週期差異

```vue
<Timer v-if="isVisible" />
<Timer v-show="isVisible" />
```

| 比較             | `v-if`                                | `v-show`                     |
| ---------------- | ------------------------------------- | ---------------------------- |
| 隱藏的方式       | 真的**移除元件**                      | 只切換 CSS `display: none`   |
| 切換時的生命週期 | 執行 `onUnmounted()` / `onMounted()` | **不會**執行                 |
| 元件狀態         | 重置                                  | 保留                         |
| 隱藏時的計時器   | 被清除                                | **繼續計時**                 |
| 適合             | 不常切換                              | 頻繁切換                     |

> 💡 `v-show` 就算一開始是 `false`，元件仍會掛載並執行 `onMounted()`，只是看不到而已。

### 5. 用 `<KeepAlive>` 保留元件狀態

想用 `v-if` 切換元件，又希望保留狀態，可以用 `<KeepAlive>` 包起來。元件不會被卸載，而是**放進快取**。

```vue
<KeepAlive>
  <MemberForm v-if="currentTab === 'member'" />
  <ProductList v-else />
</KeepAlive>
```

例如會員表單填到一半，切到商品分頁再切回來，**輸入的內容還在**。

被快取的元件切換時，會改用另外兩個生命週期函式：

| 函式              | 執行時機                              |
| ----------------- | ------------------------------------- |
| `onActivated()`   | 元件顯示時（**第一次掛載也會執行**） |
| `onDeactivated()` | 元件被切走、放進快取時                |

> ⚠️ 放進快取的元件**不會執行 `onUnmounted()`**。若計時器元件包在 `<KeepAlive>` 裡，離開時仍會繼續計時；想暫停就要改在 `onDeactivated()` 清除、`onActivated()` 重新啟動。

**三種切換方式比較**

| 方式                   | 元件狀態 | 隱藏時執行          | 再次顯示時執行  |
| ---------------------- | -------- | ------------------- | --------------- |
| `v-if`                 | 重置     | `onUnmounted()`     | `onMounted()`   |
| `v-show`               | 保留     | 無                  | 無              |
| `<KeepAlive>` + `v-if` | 保留     | `onDeactivated()`   | `onActivated()` |

## 4.5 第四堂課主線任務與預習

### 1. 主線任務：把第三堂的後台拆成元件

| 元件／功能 | 做法                                                               | 用到的觀念                |
| ---------- | ------------------------------------------------------------------ | ------------------------- |
| 分頁元件   | 接收分頁資料，換頁時通知父元件                                     | Props、Emit               |
| 商品 Modal | 開放「打開」與「關閉」方法給父元件呼叫                             | `defineExpose()`          |
| 編輯商品   | 先**複製一份**再編輯，按下確認後才交給父元件呼叫 API               | 拷貝、單向資料流、Emit    |

> ⚠️ 編輯時如果直接綁定傳進來的商品物件，還沒按確認，列表上的資料就已經跟著變了。淺拷貝 `{ ...product }` 只複製第一層，若商品含有**圖片陣列**等巢狀資料，要使用深拷貝。
>
> 💡 `structuredClone()` 無法直接複製 Vue 的響應式物件（會拋出 `DataCloneError`），可先用 `toRaw()` 取得原始物件：`structuredClone(toRaw(product))`。

### 2. 補充：用 `defineExpose()` 公開子元件的方法

使用 `<script setup>` 的元件**預設是封閉的**，父元件取得子元件後，也讀不到裡面的變數與函式。要用 `defineExpose()` 指定公開的內容。

```vue
<!-- components/InfoModal.vue -->
<script setup>
import { useTemplateRef } from "vue";

const dialogRef = useTemplateRef("dialog");

const open = () => dialogRef.value.showModal();
const close = () => dialogRef.value.close();

defineExpose({ open, close });
</script>

<template>
  <dialog ref="dialog">
    <p>這是 Modal 的內容</p>
    <button type="button" @click="close">關閉</button>
  </dialog>
</template>
```

```vue
<!-- App.vue -->
<script setup>
import { useTemplateRef } from "vue";
import InfoModal from "./components/InfoModal.vue";

const modalRef = useTemplateRef("infoModal");
</script>

<template>
  <button type="button" @click="modalRef.open()">開啟</button>
  <InfoModal ref="infoModal" />
</template>
```

| 語法                          | 說明                                                                     |
| ----------------------------- | ------------------------------------------------------------------------ |
| `useTemplateRef("infoModal")` | 取得模板中 `ref="infoModal"` 的元素或元件（**Vue 3.5 以上**）            |
| `defineExpose({ open })`      | 公開 `open`，父元件才能呼叫                                              |
| `showModal()` / `close()`     | 原生 `<dialog>` 提供的開啟、關閉方法                                     |

> ⚠️ 元件**掛載後**才取得到 `modalRef.value`，所以要在事件函式或 `onMounted()` 中使用。
>
> 💡 一般的資料傳遞仍以 **Props / Emit** 為主，`defineExpose()` 適合「打開 Modal」這類**命令式的操作**。

### 3. 下堂課預習

- 觀看錄影課程的 **Vue Router** 章節（可搭配 [09-Vue Router](<../../課程影音/09-Vue Router/09-Vue Router.md>) 筆記）。

---

## 本章重點

1. **元件**是擁有自己模板、資料與邏輯的畫面單位，頁面也是元件；層層組合形成**元件樹**，根元件是 `App.vue`。
2. 元件化是以**功能與職責**劃分的關注點分離。命名用 **PascalCase**；優先使用**區域註冊**，到處都會用到的元件才考慮 `app.component()` 全域註冊。
3. **先求完成，再求改善**：依「重複出現、獨立功能、跨頁共用」判斷是否拆分，**不是越細越好**。
4. 每個元件有**獨立的作用域**，同名變數也互不影響，要靠 Props 與 Emit 溝通。
5. **Props（父 → 子）**：父元件用 `:名稱="資料"`，子元件用 `defineProps()`；模板直接寫名稱，Script 中用 `props.名稱`。口訣「**前內後外**」。
6. Props 是**淺層唯讀**：替換會被擋下，修改物件內部不會被擋，但**違反單向資料流**，不要這樣做。
7. `watch` 監聽 Props 要寫成 getter `() => props.xxx`；只是顯示就直接用模板，計算新資料用 `computed()`，執行額外操作才用 `watch()`。
8. **Emit（子 → 父）**：`defineEmits()` 宣告、`emit('事件', 資料)` 發送、父元件用 `@事件="函式"` 監聽。Emit 只通知，**由父元件修改資料**。
9. **`onMounted()`** 時 DOM 已存在；**`onUnmounted()`** 用來清除計時器與事件監聽，避免記憶體洩漏。
10. `v-if` 會卸載元件並重置狀態；`v-show` 只切換 `display`；**`<KeepAlive>`** 會快取元件並保留狀態，改用 `onActivated()` / `onDeactivated()`。
11. `defineExpose()` 公開子元件的方法，父元件用 `useTemplateRef()` 取得後呼叫，適合 Modal 的開關。

---

## 📝 練習題

> 範圍：4.1 認識元件、4.2 Props、4.3 Emit、4.4 生命週期、4.5 `defineExpose()`
> 建議做法：先自己作答，再展開「答案與詳解」對照。

---

### 一、選擇題（共 15 題）

#### Q1. 關於元件的敘述，何者**錯誤**？

- (A) 每個元件可以有自己的模板、資料與邏輯
- (B) 一整個頁面也可以是一個元件
- (C) 元件裡可以再使用其他元件
- (D) 元件拆得越細，程式碼一定越好維護

<details>
<summary>答案與詳解</summary>

**答案：(D)**

為拆而拆會讓簡單的功能散落在多個檔案，反而難以閱讀。應該先完成功能，再依重複性、獨立功能與共用需求決定是否拆分。

</details>

#### Q2. 關於元件註冊方式，何者**正確**？

- (A) 在 `<script setup>` 中 `import` 元件後，還要寫 `components` 選項才能使用
- (B) 全域註冊的元件如果沒有用到，一定不會被打包
- (C) 區域註冊可以從 `import` 看出元件來源，也有利於移除沒用到的程式碼
- (D) `app.component()` 只會讓 `App.vue` 能使用該元件

<details>
<summary>答案與詳解</summary>

**答案：(C)**

(A) `<script setup>` 匯入後就能直接在模板使用。(B) 全域註冊的元件即使沒用到，也可能被打包進去。(D) 全域註冊後，整個應用程式的元件都能使用。

</details>

#### Q3. 父、子元件都宣告了 `const count = ref(0)`。在子元件執行 `count.value++` 後，結果為何？

- (A) 父、子元件的 `count` 都變成 `1`
- (B) 只有子元件的 `count` 變成 `1`
- (C) 只有父元件的 `count` 變成 `1`
- (D) 變數名稱重複，程式會報錯

<details>
<summary>答案與詳解</summary>

**答案：(B)**

每個元件都有獨立的作用域，名稱相同也是兩份不同的資料，互不影響。

</details>

#### Q4. 父元件寫 `<UserCard :user="member" />`，子元件應該如何接收？

- (A) `defineProps({ member: Object })`
- (B) `defineProps({ user: Object })`
- (C) `defineEmits(['user'])`
- (D) `defineExpose({ user })`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

「前內後外」：等號前面的 `user` 是子元件宣告的 Props 名稱，後面的 `member` 是父元件的資料。

</details>

#### Q5. 子元件有以下程式，哪一行在 `<script setup>` 中能正確取得 `price`？

```js
const props = defineProps({ price: Number });
```

- (A) `console.log(price);`
- (B) `console.log(props.price);`
- (C) `console.log(props.value.price);`
- (D) `console.log(props.price.value);`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

Script 中要透過 `defineProps()` 的回傳值讀取，且 `props` 不是 `ref`，不需要 `.value`。只有在**模板**中才能直接寫 `price`。

</details>

#### Q6. 父元件傳入 `:product="item"`，子元件執行 `props.product.price = 0`，會發生什麼事？

- (A) Vue 會擋下修改，價格不變
- (B) 程式拋出錯誤並停止
- (C) 只有子元件的價格變成 `0`，父元件不受影響
- (D) 修改成功，父元件的資料也跟著改變，但違反單向資料流

<details>
<summary>答案與詳解</summary>

**答案：(D)**

Props 是**淺層唯讀**，只擋得住 `props.product = ...` 這種替換。父子元件拿到的是同一個物件參考，所以修改內部屬性會影響父元件。技術上可行，但資料變化會難以追蹤，應該改用 Emit。

</details>

#### Q7. 要監聽 Props 中的 `userId`（數字），哪一種寫法**正確**？

- (A) `watch(props.userId, callback)`
- (B) `watch('userId', callback)`
- (C) `watch(() => props.userId, callback)`
- (D) `watch(props.userId.value, callback)`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`props.userId` 取出來只是當下的數字，Vue 無法追蹤它的變化。包成 getter 函式後，Vue 才能在值改變時重新執行 callback。

</details>

#### Q8. 子元件收到 `price` 與 `discount` 兩個 Props，要顯示折扣後的價格，最適合使用？

- (A) `watch()`，監聽兩個 Props 後更新另一個 `ref`
- (B) `computed()`
- (C) `onUpdated()`
- (D) `emit()`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

「根據現有資料算出新資料」適合 `computed()`。`watch()` 適合在資料改變時**執行額外操作**，例如呼叫 API。

</details>

#### Q9. 子元件執行 `emit('remove', 5)`，父元件寫 `<TodoItem @remove="handleRemove" />`，`handleRemove` 會收到什麼？

- (A) 沒有參數
- (B) 瀏覽器的事件物件
- (C) `5`
- (D) `'remove'`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`emit()` 第一個參數是事件名稱，之後的參數會傳給父元件的函式，所以 `handleRemove` 收到 `5`。

</details>

#### Q10. 點擊子元件的刪除按鈕後，Console 沒有錯誤，但商品沒有消失。下列何者**最可能**是原因？

- (A) 子元件沒有直接修改 Props
- (B) 父元件沒有監聽子元件發出的事件
- (C) 子元件沒有使用 `watch()`
- (D) 父元件使用 `filter()`，而不是 `splice()`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

Emit 只是**通知**，父元件沒有用 `@事件` 監聽並處理，資料就不會改變。(D) 用 `filter()` 產生新陣列再重新賦值給 `products.value`，可以正常更新畫面。

</details>

#### Q11. 要在元件出現後，取得畫面上的 DOM 元素並初始化圖表，應該寫在哪裡？

- (A) `<script setup>` 最上層
- (B) `onBeforeMount()`
- (C) `onMounted()`
- (D) `onUnmounted()`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`onMounted()` 執行時 DOM 已經建立。(A)(B) 執行時 DOM 都還不存在；(D) 執行時元件已經被移除。

</details>

#### Q12. `Timer.vue` 在 `onMounted()` 啟動 `setInterval()`，但沒有在 `onUnmounted()` 清除。用 `v-if` 隱藏元件後會怎樣？

- (A) 計時器自動停止，因為元件已被移除
- (B) 計時器仍在背景執行，可能造成記憶體洩漏
- (C) Vue 會拋出錯誤
- (D) 元件無法被移除

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`setInterval()` 是瀏覽器的計時器，不會因為元件卸載就停止，必須自己用 `clearInterval()` 清除。

</details>

#### Q13. 用按鈕切換 `<Timer v-show="isVisible" />`（Timer 有正確清除計時器），從顯示變成隱藏，再變回顯示，何者**正確**？

- (A) 隱藏時執行 `onUnmounted()`，再顯示時從 0 開始
- (B) 隱藏期間仍繼續計時，再顯示時秒數已經增加
- (C) 隱藏期間暫停計時，再顯示時從原本的秒數繼續
- (D) 再顯示時會再執行一次 `onMounted()`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`v-show` 只切換 CSS 的 `display`，元件沒有被卸載，計時器也持續執行，所以不會重跑 `onMounted()` / `onUnmounted()`。(A)(D) 是 `v-if` 的行為。

</details>

#### Q14. 元件包在 `<KeepAlive>` 裡並用 `v-if` 切換，從顯示變成隱藏時，會執行哪一個函式？

- (A) `onUnmounted()`
- (B) `onBeforeUnmount()`
- (C) `onDeactivated()`
- (D) `onActivated()`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`<KeepAlive>` 會把元件放進快取而不是卸載，所以執行的是 `onDeactivated()`；再次顯示時執行 `onActivated()`，原本的狀態也會保留。

</details>

#### Q15. 父元件用 `useTemplateRef()` 取得子元件，呼叫 `modalRef.value.open()` 時出現 `open is not a function`。子元件使用 `<script setup>` 且確實有 `open` 函式，最可能缺少什麼？

- (A) `defineProps({ open: Function })`
- (B) `defineEmits(['open'])`
- (C) `defineExpose({ open })`
- (D) `onMounted(open)`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`<script setup>` 的元件預設是封閉的，必須用 `defineExpose()` 明確公開，父元件才能使用裡面的方法。

</details>

---

### 二、實作題（共 3 題）

> 三題都使用 Vite 建立的 Vue 專案，元件放在 `src/components/`。

#### 實作 1：購物清單（Props、Emit、computed）

1. `App.vue` 用 `ref()` 管理 `items`，每筆包含 `id`、`name`、`price`、`qty`，至少三筆。
2. 建立 `CartItem.vue`，用 Props 接收一筆 `item`，顯示名稱、單價、數量，並用 `computed()` 計算**小計**。
3. `CartItem.vue` 有「＋」「－」「刪除」按鈕，透過 Emit 通知父元件，**不可直接修改 Props**。
4. 數量為 1 時，「－」按鈕不能點擊。
5. `App.vue` 用 `computed()` 顯示總金額；清單為空時顯示「購物車是空的」。

<details>
<summary>答案與詳解</summary>

```vue
<!-- components/CartItem.vue -->
<script setup>
import { computed } from "vue";

const props = defineProps({
  item: { type: Object, required: true },
});

const emit = defineEmits(["update-qty", "remove"]);

const subtotal = computed(() => props.item.price * props.item.qty);

const changeQty = (amount) => {
  emit("update-qty", props.item.id, props.item.qty + amount);
};
</script>

<template>
  <li>
    {{ item.name }}（NT$ {{ item.price }}）
    <button type="button" :disabled="item.qty <= 1" @click="changeQty(-1)">
      －
    </button>
    {{ item.qty }}
    <button type="button" @click="changeQty(1)">＋</button>
    小計：NT$ {{ subtotal }}
    <button type="button" @click="emit('remove', item.id)">刪除</button>
  </li>
</template>
```

```vue
<!-- App.vue -->
<script setup>
import { computed, ref } from "vue";
import CartItem from "./components/CartItem.vue";

const items = ref([
  { id: 1, name: "馬克杯", price: 320, qty: 1 },
  { id: 2, name: "筆記本", price: 150, qty: 2 },
  { id: 3, name: "帆布袋", price: 480, qty: 1 },
]);

const total = computed(() =>
  items.value.reduce((sum, item) => sum + item.price * item.qty, 0),
);

const updateQty = (id, qty) => {
  const target = items.value.find((item) => item.id === id);
  if (target) target.qty = qty;
};

const removeItem = (id) => {
  items.value = items.value.filter((item) => item.id !== id);
};
</script>

<template>
  <ul v-if="items.length">
    <CartItem
      v-for="item in items"
      :key="item.id"
      :item="item"
      @update-qty="updateQty"
      @remove="removeItem"
    />
  </ul>
  <p v-else>購物車是空的</p>

  <p>總金額：NT$ {{ total }}</p>
</template>
```

**詳解：**

1. 子元件只**讀取** `props.item`，把「想變成多少」送出去，由擁有資料的父元件修改，符合單向資料流。
2. `emit()` 可以附帶多個參數，`updateQty(id, qty)` 會依序收到。
3. 小計與總金額都是由現有資料算出來的，所以用 `computed()`，不需要 `watch()`。
4. 修改 `target.qty` 時，小計、總金額與畫面都會自動更新。

</details>

#### 實作 2：觀察生命週期（v-if、v-show、KeepAlive）

1. 建立 `LifeBox.vue`，接收 `label`（String），內部有一個 `count` 與「+1」按鈕。
2. 在 `onMounted`、`onUnmounted`、`onActivated`、`onDeactivated` 分別用 `console.log()` 印出 `label` 與函式名稱。
3. `App.vue` 用同一個按鈕切換 `isVisible`，同時控制三個 `LifeBox`：`v-if`、`v-show`、`<KeepAlive>` + `v-if`。
4. 先把三個計數都加到 3，再隱藏、顯示，觀察 `count` 與 Console 的差異。

<details>
<summary>答案與詳解</summary>

```vue
<!-- components/LifeBox.vue -->
<script setup>
import {
  onActivated,
  onDeactivated,
  onMounted,
  onUnmounted,
  ref,
} from "vue";

const props = defineProps({
  label: { type: String, required: true },
});

const count = ref(0);

onMounted(() => console.log(`[${props.label}] onMounted`));
onUnmounted(() => console.log(`[${props.label}] onUnmounted`));
onActivated(() => console.log(`[${props.label}] onActivated`));
onDeactivated(() => console.log(`[${props.label}] onDeactivated`));
</script>

<template>
  <div>
    {{ label }}：{{ count }}
    <button type="button" @click="count++">+1</button>
  </div>
</template>
```

```vue
<!-- App.vue -->
<script setup>
import { ref } from "vue";
import LifeBox from "./components/LifeBox.vue";

const isVisible = ref(true);
</script>

<template>
  <button type="button" @click="isVisible = !isVisible">
    {{ isVisible ? "隱藏" : "顯示" }}
  </button>

  <LifeBox v-if="isVisible" label="v-if" />
  <LifeBox v-show="isVisible" label="v-show" />
  <KeepAlive>
    <LifeBox v-if="isVisible" label="KeepAlive" />
  </KeepAlive>
</template>
```

**觀察結果：**

| 方式        | 第一次載入                    | 隱藏            | 再次顯示      | `count` |
| ----------- | ----------------------------- | --------------- | ------------- | ------- |
| `v-if`      | `onMounted`                   | `onUnmounted`   | `onMounted`   | 變回 0  |
| `v-show`    | `onMounted`                   | 無              | 無            | 保留 3  |
| `KeepAlive` | `onMounted` 與 `onActivated` | `onDeactivated` | `onActivated` | 保留 3  |

**詳解：**

1. `v-if` 會卸載元件，再次顯示時建立新的元件，所以 `count` 重置。
2. `v-show` 只切換 CSS，元件一直都在，不會觸發任何生命週期函式。
3. `<KeepAlive>` 把元件放進快取，狀態保留；沒有包在 `<KeepAlive>` 裡的元件，不會執行 `onActivated` 與 `onDeactivated`。

</details>

#### 實作 3：商品管理（分頁、Modal、編輯副本）

練習本堂主線任務的三個重點，這裡使用本地資料，不串接 API：

1. `App.vue` 管理 5 筆商品（`id`、`title`、`price`），每頁顯示 2 筆。
2. `PaginationBar.vue`：用 Props 接收 `currentPage`、`totalPages`，點擊頁碼時 Emit `change-page`；目前頁碼的按鈕不可點擊。
3. `EditModal.vue`：用原生 `<dialog>`，並以 `defineExpose()` 公開 `open(product)` 與 `close()`。
4. 打開 Modal 時**複製一份資料**再編輯。按「取消」時列表不變；按「確認」時 Emit `save`，由父元件更新資料並關閉 Modal。

<details>
<summary>答案與詳解</summary>

```vue
<!-- components/PaginationBar.vue -->
<script setup>
defineProps({
  currentPage: { type: Number, required: true },
  totalPages: { type: Number, required: true },
});

const emit = defineEmits(["change-page"]);
</script>

<template>
  <nav aria-label="商品分頁">
    <button
      v-for="page in totalPages"
      :key="page"
      type="button"
      :disabled="page === currentPage"
      @click="emit('change-page', page)"
    >
      {{ page }}
    </button>
  </nav>
</template>
```

```vue
<!-- components/EditModal.vue -->
<script setup>
import { ref, useTemplateRef } from "vue";

const emit = defineEmits(["save"]);

const dialogRef = useTemplateRef("dialog");
const draft = ref({ id: null, title: "", price: 0 });

const open = (product) => {
  draft.value = { ...product }; // 複製一份，避免直接改到列表資料
  dialogRef.value.showModal();
};

const close = () => dialogRef.value.close();

defineExpose({ open, close });
</script>

<template>
  <dialog ref="dialog">
    <form @submit.prevent="emit('save', { ...draft })">
      <label>
        名稱
        <input v-model.trim="draft.title" type="text" required />
      </label>
      <label>
        價格
        <input v-model.number="draft.price" type="number" min="0" required />
      </label>
      <button type="button" @click="close">取消</button>
      <button type="submit">確認</button>
    </form>
  </dialog>
</template>
```

```vue
<!-- App.vue -->
<script setup>
import { computed, ref, useTemplateRef } from "vue";
import EditModal from "./components/EditModal.vue";
import PaginationBar from "./components/PaginationBar.vue";

const PAGE_SIZE = 2;

const products = ref([
  { id: 1, title: "馬克杯", price: 320 },
  { id: 2, title: "筆記本", price: 150 },
  { id: 3, title: "帆布袋", price: 480 },
  { id: 4, title: "鋼筆", price: 890 },
  { id: 5, title: "桌曆", price: 260 },
]);

const currentPage = ref(1);
const editModalRef = useTemplateRef("editModal");

const totalPages = computed(() =>
  Math.ceil(products.value.length / PAGE_SIZE),
);

const pagedProducts = computed(() => {
  const start = (currentPage.value - 1) * PAGE_SIZE;
  return products.value.slice(start, start + PAGE_SIZE);
});

const changePage = (page) => {
  currentPage.value = page;
};

const saveProduct = (updated) => {
  // 串接 API 時，會在這裡送出請求，成功後再更新列表
  products.value = products.value.map((item) =>
    item.id === updated.id ? updated : item,
  );
  editModalRef.value.close();
};
</script>

<template>
  <ul>
    <li v-for="product in pagedProducts" :key="product.id">
      {{ product.title }}：NT$ {{ product.price }}
      <button type="button" @click="editModalRef.open(product)">編輯</button>
    </li>
  </ul>

  <PaginationBar
    :current-page="currentPage"
    :total-pages="totalPages"
    @change-page="changePage"
  />

  <EditModal ref="editModal" @save="saveProduct" />
</template>
```

**詳解：**

1. 目前頁碼由 `App.vue` 擁有，`PaginationBar` 只負責**顯示與通知**，所以可以在其他列表重複使用。
2. `open(product)` 用 `{ ...product }` 建立副本，`v-model` 修改的是 `draft`，因此按取消時列表不會改變。這裡的商品只有一層，淺拷貝就足夠；有巢狀資料時要改用深拷貝。
3. `@submit.prevent` 等同在函式中呼叫 `event.preventDefault()`，避免送出表單後重新整理頁面。
4. 儲存資料與關閉 Modal 都由父元件決定。實際串接 API 時，就能做到**請求成功才關閉**，失敗則保留使用者輸入的內容。
5. `v-for="page in totalPages"` 遍歷數字時，會從 **1** 開始。

</details>
