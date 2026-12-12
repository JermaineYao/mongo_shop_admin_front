# 陶釉坊 | Coloured Glaze Workshop — Storefront

陶藝品牌形象官網與購物商城前台，為個人獨立開發作品。以小型品牌及獨立商家為情境，探索客製化品牌視覺與商城功能的整合。

**設計理念：系統功能標準化，品牌設計客製化。**

## Live Demo

- [陶釉坊｜網站展示](https://mongo-shop-admin-front.vercel.app/)
- 商品可直接瀏覽；會員相關功能需登入。此網站為作品展示，非實際交易服務。

## Features

- 品牌形象首頁：書法視覺、陶藝影像、品牌介紹與工藝展示。
- 商品列表：名稱查詢、分類、價格區間、排序與分頁。
- 商品詳細頁：多角度圖片、商品資訊與延伸影像背景。
- 會員功能：註冊、登入／登出、個人資料編輯、密碼更新與重設。
- 收藏、購物車及訂單操作。
- 響應式版面及非同步操作狀態（Loading / Success / Error）。

## Tech Stack

| Category         | Technology                          |
| ---------------- | ----------------------------------- |
| Framework        | Nuxt 4, Vue 3                       |
| State Management | Pinia                               |
| UI & Styling     | Naive UI, SCSS                      |
| Animation        | GSAP                                |
| API              | REST API, Nuxt `$fetch` integration |
| Deployment       | Vercel                              |

## Design & Architecture

透過前後端分離，將品牌視覺及消費者操作介面獨立於資料管理系統。前台使用共用元件、composables、Pinia 與 API 封裝組織功能；以 Nuxt
Middleware 處理登入狀態，並由 API 執行真正的身分驗證。

在視覺設計上，透過書法、深色配色、商品影像與半透明介面延續品牌識別，使商品展示、會員頁面及購物操作維持一致的視覺語言。

```text
app/
├── assets/        # SCSS 與視覺資源
├── components/    # 共用元件與品牌首頁區塊
├── composables/   # API 呼叫與共用邏輯
├── layouts/       # 商城版面
├── middleware/    # 路由與登入狀態檢查
├── pages/         # 形象首頁、商城與會員頁面
├── plugins/       # API 封裝與 Loading 功能
└── utils/         # 格式驗證與共用工具
```

## Getting Started

建議使用 Node.js 22 LTS 相容版本及 npm；尚未進行乾淨環境的完整重建測試。

```bash
git clone https://github.com/JermaineYao/mongo_shop_admin_front.git
cd mongo_shop_admin_front
npm install
npm start
```

開啟 `http://localhost:3000`（實際連接埠以終端機輸出為準）。本專案的開發指令為 `npm start`，而非
`npm run dev`。

### API Configuration

`nuxt.config.ts` 以 Nitro Proxy 將 `/api/v1/**` 轉送至後端。預設目標為
`http://127.0.0.1:1000/api/v1/**`。

若後端使用其他位址，可於本機 `.env` 設定並重新啟動：

```dotenv
NUXT_API_PROXY=http://127.0.0.1:1000/api/v1/**
```

後端需事先完成資料庫與環境變數設定。未設定後端或測試資料時，無法完整操作所有功能。

### Build

```bash
npm run build
npm run preview
```

## Security & Validation

- 使用 Vue 文字插值呈現會員地址，避免該位置將使用者輸入直接解析成 HTML。
- 手機號碼等表單欄位具備前端格式驗證，後端另有 Zod Schema 驗證。
- 會員頁面具有登入狀態檢查；後端受保護的 API 另行驗證 JWT Cookie。

### Selected Verification Results

| Test                                              | Result                               |
| ------------------------------------------------- | ------------------------------------ |
| 會員地址 XSS 測試字串儲存、重新整理、重新進入頁面 | 指定顯示位置以純文字呈現，未觸發腳本 |
| 六組不合法手機號碼                                | 介面顯示格式驗證錯誤                 |
| 未登入直接存取會員頁面                            | 拒絕進入                             |
| 未登入直接呼叫會員資料 API                        | HTTP 401，未回傳會員私人資料         |

以上為指定情境的手動驗證，不代表完整資安稽核。

## Related Repositories

- [Storefront — Nuxt / Vue](https://github.com/JermaineYao/mongo_shop_admin_front)
- [Admin Panel — React](https://github.com/JermaineYao/mongo_shop_admin_panel)
- [Backend API — Node.js / Express / MongoDB](https://github.com/JermaineYao/mongo_shop)

## Project Status

個人作品與產品原型。實際商用前仍需依客戶需求確認付款、物流、資安、備份、無障礙與營運維護等事項。
