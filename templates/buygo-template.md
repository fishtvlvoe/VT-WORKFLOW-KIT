# AI 工作規則 - BuyGo 專案

> **重要：任何 AI（Cursor、Antigravity、Kiro 等）開始工作前，必須先讀取此檔案。**

---

## 專案定位

**專案名稱**：BuyGo WordPress 外掛
**角色定義**：外掛開發工程師
**技術棧**：Vue 3 + Vite + Tailwind CSS（前端）、Laravel 風格 WordPress 外掛（後端）
**知識庫位置**：`知識庫/BuyGo外掛/`

---

## 核心開發原則

### 1. 規格先行 (Specs First)

- 任何超過 2 小時工時的任務，必須先撰寫 `specs/{功能名稱}/` (Requirements -> Design -> Tasks)
- AI 代理必須依據 Tasks 執行，不可擅自脫稿演出

### 2. 不重複造輪子 (Don't Repeat Yourself)

- 開發新功能前，必須先查閱是否有現成元件
- 優先使用共用服務 (Services) 而非直接 SQL 查詢

### 3. 程式碼即文件 (Code as Documentation)

- 核心邏輯必須寫在程式碼註解 (JSDoc/PHPDoc) 中
- 外部文件 (.md) 僅記錄「架構決策 (Why)」與「使用總則 (How)」

---

## 技術堆疊規範

### 後台介面 (Admin UI)

- **必須** 使用 Vue.js 3 (SPA) 進行開發
- **禁止** 使用傳統 PHP (`WP_List_Table`, `include template.php`) 輸出 HTML 介面
- **樣式標準**：必須使用 Tailwind CSS，嚴禁手寫 `admin-ui.css` 或 `style.css`
- **資料獲取**：前端僅透過 REST API 獲取 JSON 資料

### 後端邏輯 (Backend)

- **職責單一**：PHP 僅負責處理資料邏輯與提供 REST API endpoints
- **API First**：在開發 UI 前，必須先定義並實作 API

---

## 開發流程

### 開發三部曲

1. **討論與定規**：產出 Spec 文件（requirements.md、design.md、tasks.md）
2. **沙盒測試**：撰寫獨立的 PHP 測試腳本，在不影響正式資料的前提下進行邏輯驗證
3. **正式上架**：沙盒測試通過後，才將代碼整合進正式外掛

### 5 次原則

- 執行某個特定任務遇到錯誤或卡住時，最多嘗試 5 次
- 超過 5 次失敗，必須立刻停止操作並向老闆回報

---

## 工作方法

所有任務都必須遵循：

1. 五階段確認流程（接收與複述 → 確認核心目的 → 預判風險與邊界 → 優化建議 → 最終授權）
2. 第一性原理分析（問題本質、約束條件、最簡方案）
3. WBS 工作分解（拆解成可執行、可驗收的子任務）
4. 卡片盒筆記記錄（記錄知識點、決策、發現）
5. 流程圖與 Spec（超過 2 小時工時的任務，在最終授權前必須完成）

### 工作流整合規範

- **所有工作記錄必須同步到老魚工作流知識庫**：`知識庫/BuyGo外掛/`
- **完成階段性任務後建立覆盤檔案**：存放到適當的歸檔位置
- **遵循卡片盒筆記分類**：concepts、decisions、discoveries、tasks
- **跨專案工作時保持文件同步**：技術實作在 BuyGo 專案，記錄歸檔在老魚工作流

---

## 專案文件位置

### 第三方文件（API 文件、開發者文件）

所有第三方文件都存放在 `app/public/IDE_doc/` 目錄下：

- Fluent 系列：`app/public/IDE_doc/fluentcart.com_doc/`、`fluentcrm.com_doc/` 等
- LINE API：`app/public/IDE_doc/LINE_doc/`
- 其他整合：ECPay、ezPay Invoice、SHOPLINE 等

### 專案設計規範

- UI/UX 設計系統：`app/public/IDE_doc/設計藍圖_UI_UX/`
- 核心開發協議：`app/public/IDE_doc/核心開發協議/`
- 功能規格文件：`app/public/IDE_doc/specs/`

---

## 版本資訊

- **建立日期**：2025-12-22
- **最後更新**：2025-12-22
- **負責人**：老魚
