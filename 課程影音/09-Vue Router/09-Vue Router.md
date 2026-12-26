[🏠 回到首頁](../../README.md)

# 09-Vue Router

## 重點整理

Vue Router 主要用來設定「**網址對應哪一個 Component**」。

### 1. 基礎路由設定

```js
import { createApp } from 'vue'
import { createRouter, createWebHistory } from 'vue-router'
import App from './App.vue'
import HomeView from './views/HomeView.vue'
import AboutView from './views/AboutView.vue'

const routes = [
  { path: '/', component: HomeView },
  { path: '/about', component: AboutView },
]

const router = createRouter({
  history: createWebHistory(),
  routes,
})

createApp(App).use(router).mount('#app')
```

| history 模式 | 網址樣子 | 部署注意事項 |
| --- | --- | --- |
| `createWebHistory()` | `/about` | Web Server 需設定「找不到實體檔案時回傳 `index.html`」 |
| `createWebHashHistory()` | `/#/about` | `#` 後面的內容不會送到 Server，通常不需額外設定 |

| 元件 | 用途 |
| --- | --- |
| `<RouterLink to="/about">` | 切換路由，和 `<a>` 不同，**不會重新載入整個頁面** |
| `<RouterView />` | 顯示目前路由對應的 Component |

### 2. 巢狀路由

頁面裡還有自己的子頁面時使用。父層顯示共用版型（例如側邊選單），子路由的內容顯示在父層的 `<RouterView>` 中。

```js
const routes = [
  {
    path: '/users',
    component: UserView, // 內部需放 <RouterView />
    children: [
      { path: 'profile', component: ProfileView },  // /users/profile
      { path: 'settings', component: SettingsView }, // /users/settings
    ],
  },
]
```

### 3. 具名視圖

同一個路由要**同時顯示多個 `RouterView`** 時使用。注意屬性是 `components`（複數）。

```js
const routes = [
  {
    path: '/home',
    components: {
      default: HomeView,
      sidebar: ProfileView,
    },
  },
]
```

```vue
<template>
  <main><RouterView /></main>
  <aside><RouterView name="sidebar" /></aside>
</template>
```

### 4. 動態路由與 Props 傳遞

路徑中用 `:參數名` 定義動態片段，可用 `useRoute()` 取得：

```vue
<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()
console.log(route.params.id) // 網址 /users/123 → '123'
</script>
```

在路由加上 `props: true`，`params` 會直接以 Props 傳入 Component，元件不必再依賴 `useRoute()`：

```js
{ path: '/users/:id', component: UserView, props: true }
```

```vue
<script setup>
defineProps({ id: String })
</script>
```

`props` 也可以是 Function，自行決定要傳哪些資料：

```js
{
  path: '/users/:id',
  component: UserView,
  props: route => ({
    id: route.params.id,
    page: route.query.page,
  }),
}
```

### 5. 路由導航方法

在 `<script setup>` 中先用 `useRouter()` 取得 Router。常用於登入後跳轉、送出表單後前往結果頁等情境。

> `useRoute()`：取得**目前路由資訊**；`useRouter()`：取得 Router 實體來**操作導航**。

```js
router.push('/dashboard')                 // 字串
router.push({ path: '/dashboard' })       // 物件
router.push({ name: 'dashboard' })        // 使用路由名稱

router.push({ name: 'user', params: { id: 123 } })
// → /users/123

router.push({ path: '/products', query: { page: 2, keyword: 'vue' } })
// → /products?page=2&keyword=vue
```

- `params`：表示特定資源，常搭配動態路由，例如 `/users/:id`
- `query`：表示查詢條件，例如搜尋、篩選、排序、分頁

| 方法 | 作用 |
| --- | --- |
| `router.push()` | 前往新路由，**新增**一筆 History |
| `router.replace()` | 前往新路由，**取代**目前這筆 History（適合登入、付款完成後） |
| `router.back()` | 回到上一頁 |
| `router.forward()` | 前往下一頁 |
| `router.addRoute()` | 執行期間動態新增路由 |
| `router.removeRoute(name)` | 依名稱移除路由 |

動態新增路由常用於依使用者權限開放頁面：

```js
if (user.role === 'admin') {
  router.addRoute({ path: '/admin', name: 'admin', component: AdminView })
  router.push('/admin') // addRoute 只負責註冊，不會自動切換頁面
}
```

### 6. 404 頁面與重新導向

用 Catch-all Route 接住所有沒有匹配到的網址，通常放在路由設定**最後面**。

```js
// 方式一：顯示 404 頁面
{ path: '/:pathMatch(.*)*', component: NotFoundView }

// 方式二：直接重新導向
{ path: '/:pathMatch(.*)*', redirect: '/' }
```

---

## 單選題（10 題）

**1. 使用 `createWebHistory()` 部署到正式環境時，需要注意什麼？**

- (A) 網址會自動加上 `#`
- (B) Web Server 要設定找不到實體檔案時回傳 `index.html`
- (C) 不能使用動態路由
- (D) 不能使用 `RouterLink`

**2. 關於 `RouterLink` 的敘述，何者正確？**

- (A) 切換時會重新載入整個頁面
- (B) 用來顯示目前路由對應的元件
- (C) 切換時交給 Vue Router 處理，不會重新載入整個頁面
- (D) 只能連到外部網站

**3. 路由 `/users` 的 `children` 中有 `{ path: 'profile' }`，對應的網址是？**

- (A) `/profile`
- (B) `/users-profile`
- (C) `/users/profile`
- (D) `/users/:profile`

**4. 具名視圖的路由設定要使用哪個屬性？**

- (A) `component`
- (B) `components`
- (C) `views`
- (D) `children`

**5. 路由設定 `props: true` 的效果是？**

- (A) 將 `query` 傳成元件的 Props
- (B) 將 `params` 傳成元件的 Props
- (C) 禁止元件使用 `useRoute()`
- (D) 將父元件所有 Props 傳給子元件

**6. 路由為 `/users/:id`，網址是 `/users/123`，`route.params.id` 的值是？**

- (A) 數字 `123`
- (B) 字串 `'123'`
- (C) `':id'`
- (D) `undefined`

**7. 執行 `router.push({ path: '/products', query: { page: 2 } })` 後的網址是？**

- (A) `/products/2`
- (B) `/products#2`
- (C) `/products?page=2`
- (D) `/products/page/2`

**8. 付款完成後，不希望使用者按上一頁回到付款頁，應該使用？**

- (A) `router.push()`
- (B) `router.back()`
- (C) `router.replace()`
- (D) `router.forward()`

**9. 關於 `router.addRoute()`，何者正確？**

- (A) 加入後會自動切換到新頁面
- (B) 只能在 `createRouter()` 之前呼叫
- (C) 只負責註冊路由，要切換頁面需另外導航
- (D) 會覆蓋原本所有路由

**10. 哪一個 `path` 可以接住所有沒有匹配到的網址？**

- (A) `'/404'`
- (B) `'/*'`
- (C) `'/:pathMatch(.*)*'`
- (D) `'/:id'`

<details>
<summary>查看單選題解答</summary>

| 題號 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 答案 | B | C | C | B | B | B | C | C | C | C |

</details>

---

## 實作題（3 題）

### 實作 1：基本網站導覽與 404 頁面

建立一個包含首頁與關於頁的網站。

- 設定 `/` 與 `/about` 兩條路由
- 在 `App.vue` 使用 `RouterLink` 與 `RouterView`
- 輸入不存在的網址時顯示 `NotFoundView`，頁面中提供「回首頁」連結

<details>
<summary>參考解法</summary>

```js
const routes = [
  { path: '/', component: HomeView },
  { path: '/about', component: AboutView },
  { path: '/:pathMatch(.*)*', component: NotFoundView },
]
```

```vue
<!-- NotFoundView.vue -->
<template>
  <h1>404 找不到頁面</h1>
  <RouterLink to="/">回首頁</RouterLink>
</template>
```

</details>

### 實作 2：商品列表與商品詳細頁

- `/products` 顯示至少 3 筆商品，點擊可前往 `/products/:id`
- 詳細頁透過 `props: true` 接收 `id`，顯示對應商品
- 詳細頁提供「上一頁」按鈕

<details>
<summary>參考解法</summary>

```js
const routes = [
  { path: '/products', component: ProductsView },
  { path: '/products/:id', component: ProductDetailView, props: true },
]
```

```vue
<!-- ProductsView.vue -->
<script setup>
import { products } from '../data/products'
</script>

<template>
  <ul>
    <li v-for="product in products" :key="product.id">
      <RouterLink :to="`/products/${product.id}`">{{ product.name }}</RouterLink>
    </li>
  </ul>
</template>
```

```vue
<!-- ProductDetailView.vue -->
<script setup>
import { computed } from 'vue'
import { useRouter } from 'vue-router'
import { products } from '../data/products'

const props = defineProps({ id: String })
const router = useRouter()
// id 是字串，比對前要轉型
const product = computed(() => products.find(p => p.id === Number(props.id)))
</script>

<template>
  <p v-if="product">{{ product.name }}：${{ product.price }}</p>
  <p v-else>查無商品</p>
  <button @click="router.back()">上一頁</button>
</template>
```

</details>

### 實作 3：登入導向與會員中心

- `/login` 有一個「登入」按鈕，點擊後用 `replace()` 前往 `/users/profile`
- `/users` 為會員中心版型，含 `profile` 與 `settings` 兩個子路由
- 驗證：登入後按瀏覽器上一頁，不會回到登入頁

<details>
<summary>參考解法</summary>

```js
const routes = [
  { path: '/login', component: LoginView },
  {
    path: '/users',
    component: UserView,
    children: [
      { path: 'profile', component: ProfileView },
      { path: 'settings', component: SettingsView },
    ],
  },
]
```

```vue
<!-- LoginView.vue -->
<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()
const handleLogin = () => router.replace('/users/profile')
</script>

<template>
  <button @click="handleLogin">登入</button>
</template>
```

```vue
<!-- UserView.vue -->
<template>
  <nav>
    <RouterLink to="/users/profile">個人資料</RouterLink>
    <RouterLink to="/users/settings">設定</RouterLink>
  </nav>
  <RouterView />
</template>
```

</details>
