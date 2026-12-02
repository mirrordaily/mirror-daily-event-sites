# 鏡報論壇（通用模版）

- 此專案為「論壇」類專題通用模版，設計上可透過環境變數改變樣式與資料來源，來 build 出不同主題的論壇專題。
- 此專案使用 Next15 搭配 styled-component。
- 此專案 pnpm v11 作為 package manager。

## 使用教學

### 開發與測試

1. 複製 forum-template 資料夾，自行將資料夾名稱命名為此次**專案名稱（此文件後續將專案名稱用 app name 表示）**，記得也要調整新專案內 packages.json 的 `name` 為 app name。
2. 建立 `.env`、`.env.local`、`.env.dev`、`.env.devBuild`、`.env.prod` 檔案，參考下方 [環境變數](#Environment Variables (環境變數)) 資訊進行設定。
3. 從根目錄開啟 IDE，使用 `pnpm install` 安裝環境依賴。
4. 接著，使用 `pnpm --filter [app name] run dev` 啟動服務，進行開發測試。
5. 開發完畢後，若要進行測試，使用 `pnpm --filter [app name] run build:dev` 來建構 dev 環境測試檔案（已設定 `output: 'export'`，build 會直接生成 `out` 靜態專題資料夾），並將資料夾內的檔案們放上 dev GCS。
6. **測試完畢** 後，**若要部署正式站**，使用 `pnpm --filter [app name] run build:prod` 來建構正式環境程式，並將資料夾內的檔案們放上 GCS。

註：安裝依賴時，`@readr-media/react-image` 與 `@readr-media/share-button` 會因 peer dependency 尚未支援 React 19 而出現 warning，實際運作不受影響，詳見[根目錄 README](../../README.md)。

## Project Directory Explanation (專案目錄結構說明)

```
/src
  /app                  - 頁面檔
  /components           - React 元件
    /layout             - 頁面布局元件（header/footer）
    /shared             - 跨區塊共用的元件
    /*                  - 其他元件
  /config               - 環境變數相關的參數設定
  /styles               - Global-Style、Shared-Style 與 Theme 檔案
  /types                - TypeScript 使用的型別定義
  /utils                - 工具類 function
/public               - 公開資源
  /icon               - icon
  /images             - 圖片(含講師頭貼、og.jpg)
```

---

## Environment Variables (環境變數)

目前環境變數的配置分為 5 個檔案（.env, .env.local, .env.dev, .env.devBuild, .env.prod）。另有 3 種環境。

1. 本機 localhost 開發環境
2. dev build 測試環境
3. 正式環境

論壇 project 沒有 staging 環境，開發好要交付 PM 測試時，會以 dev 的參數來 build 出靜態檔，也就是上方第 2 點所稱的 dev build 測試環境。這 3 個環境中，大部分的環境變數都是共用的，只有少數環境變數不是。

next.js 會吃 .env 與 .env.local 這 2 個環境變數檔案。目前的設計是將所有環境都共用的變數放進 .env，然後 .env.local 留空。接著把因為不同環境而有不一樣的變數分別放進 .env.dev、.env.devBuild、.env.prod 裡，再透過 npm script 在 **run dev / run build:dev / run build:prod** 時，把不同的變數檔 copy 到 .env.local。

### 放在 .env 的變數有

| 變數名稱                           | 資料型態 | 初始值    | 變數說明                              |
| ---------------------------------- | -------- | --------- | ------------------------------------- |
| NEXT_PUBLIC_PROJECT_NAME           | 字串     | ''        | app name                              |
| NEXT_PUBLIC_OG_TITLE               | 字串     | ''        | OG 標題                               |
| NEXT_PUBLIC_OG_DESC                | 字串     | ''        | OG 描述                               |
| NEXT_PUBLIC_PRIMARY_COLOR          | 字串     | '#ECF7FF' | 專題主色                              |
| NEXT_PUBLIC_SECONDARY_COLOR        | 字串     | '#D6E3FF' | 專題次要色                            |
| NEXT_PUBLIC_TITLE_COLOR            | 字串     | '#282DAD' | 專題大標題顏色                        |
| NEXT_PUBLIC_BG_COLOR               | 字串     | '#F2F5F7' | 專題背景底色                          |
| NEXT_PUBLIC_TEXT_COLOR             | 字串     | '#5A5A61' | 專題內文文字顏色                      |
| NEXT_PUBLIC_BORDER_COLOR           | 字串     | '#5A5A61' | 論壇議程長條區塊外框顏色              |
| NEXT_PUBLIC_SIDEBAR_TEXT_COLOR     | 字串     | '#96AAB8' | 手機版展開式側欄小標文字顏色          |
| NEXT_PUBLIC_SIDEBAR_BG_COLOR       | 字串     | '#282DAD' | 手機版展開式側欄底圖顏色              |
| NEXT_PUBLIC_BG_IMAGE_URL           | 字串     | ''        | 專題背景底圖（單張呈現不重複）        |
| NEXT_PUBLIC_SIDEBAR_HOVER_COLOR    | 字串     | '#fff'    | 手機版展開式側欄小標文字 hover 效果色 |
| NEXT_PUBLIC_HEADER_BG_COLOR        | 字串     | '#282DAD' | 專題 header 背景色                    |
| NEXT_PUBLIC_NAV_LIST_ITEM_BG_COLOR | 字串     | '#CEEBFC' | 專題導覽列項目按鈕背景色              |

### 依不同環境而有差異的變數有 2 個（.env.dev, .env.devBuild, .env.prod 放的）

| 變數名稱              | 資料型態 | 初始值      | 變數說明           |
| --------------------- | -------- | ----------- | ------------------ |
| NEXT_PUBLIC_ENV       | 字串     | 'localhost' | 環境設定           |
| NEXT_PUBLIC_DATA_JSON | 字串     | ''          | 專題 JSON 資料來源 |

註：OG 圖片設定方式：目前設計上不透過環境變數指定，要請需求方提供： (1) 尺寸：1200x630 (2) 檔案格式：jpg / jpeg 的圖片，並上傳到 GCS 上該次論壇專題的資料夾內的 images 資料夾內。（ code 寫法設定統一吃 /images/og.jpg 檔案當作 OG Image）

下圖為顏色控制的區塊，此專案由週刊論壇沿用而來，故下圖沿用週刊論壇示意。

<img width="816" alt="截圖 2023-09-26 下午8 05 14" src="https://github.com/ChangRongXuan/Sandalphon/assets/104489150/e23339cf-dffa-4bc8-8d6a-f18387d0fce1">
<img width="535" alt="截圖 2023-09-26 下午8 10 08" src="https://github.com/ChangRongXuan/Sandalphon/assets/104489150/a85fae7b-c229-450a-838b-cfb166cd1b17">

### 環境變數 Example

#### .env

```
NEXT_PUBLIC_PROJECT_NAME={app name}
NEXT_PUBLIC_OG_TITLE={OG 標題}
NEXT_PUBLIC_OG_DESC={OG 描著}
NEXT_PUBLIC_PRIMARY_COLOR={HEX 色碼}
NEXT_PUBLIC_SECONDARY_COLOR={HEX 色碼}
NEXT_PUBLIC_TITLE_COLOR={HEX 色碼}
NEXT_PUBLIC_BG_COLOR={HEX 色碼}
NEXT_PUBLIC_TEXT_COLOR={HEX 色碼}
NEXT_PUBLIC_BORDER_COLOR={HEX 色碼}
NEXT_PUBLIC_SIDEBAR_TEXT_COLOR={HEX 色碼}
NEXT_PUBLIC_SIDEBAR_BG_COLOR={HEX 色碼}
NEXT_PUBLIC_BG_IMAGE_URL={圖片 URL}
NEXT_PUBLIC_SIDEBAR_HOVER_COLOR={HEX 色碼}
NEXT_PUBLIC_HEADER_BG_COLOR={HEX 色碼}
NEXT_PUBLIC_NAV_LIST_ITEM_BG_COLOR={HEX 色碼}
```

#### .env.dev

```
NEXT_PUBLIC_ENV=localhost
NEXT_PUBLIC_DATA_JSON={dev json 路徑}
```

#### .env.devBuild

```
NEXT_PUBLIC_ENV=dev
NEXT_PUBLIC_DATA_JSON={dev json 路徑}
```

#### .env.prod

```
NEXT_PUBLIC_ENV=prod
NEXT_PUBLIC_DATA_JSON={prod json 路徑}
```

---

## 部屬

論壇專題需透過執行 `pnpm --filter [app name] run build:[env]` 指令後，生成 `out` 資料夾（next.config.ts 已設定 `output: 'export'`）。
在指定的 Google Cloud Storage(GCS) 上創立該次論壇 slug 名稱（基於 app name）的資料夾後，將 `out` 內的所有檔案放入 GCS 資料夾內。

可參照下方部署環境資訊，上傳檔案到指定 GCS。

---

## 部屬環境資訊

### Dev

- [Google Cloud Storage (GCS) | projects](https://console.cloud.google.com/storage/browser/mirrordaily-nonprod-statics-dev;tab=objects?forceOnBucketsSortingFiltering=true&project=mirrordaily-nonprod&prefix=&forceOnObjectsSortingFiltering=false)

### Prod

- [Google Cloud Storage (GCS) | projects](<https://console.cloud.google.com/storage/browser/statics-prod.mirrordaily.news/projects?forceOnBucketsSortingFiltering=true&project=mirrordaily&pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))>)

---
