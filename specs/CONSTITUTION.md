# ApeTeam Backend — 專案憲章

## 專案概述

ApeTeam 後端專案，提供 RESTful API 服務。

## 技術選型

| 項目 | 選型 | 理由 |
|------|------|------|
| 框架 | .NET 8 WebAPI | 高效能、跨平台、LTS |
| API 文件 | Swagger (Swashbuckle) | 自動產生、互動測試 |
| ORM | Entity Framework Core 8 | Code First、LINQ 支援 |
| 驗證 | FluentValidation | 宣告式、可測試 |
| 認證 | JWT Bearer Token | Stateless、前後端分離友好 |

## 目錄結構

```
src/
├── Controllers/    ← HTTP 入口，薄層
├── Services/       ← 業務邏輯（Interface + Impl）
├── Repositories/   ← 資料存取（Interface + Impl）
├── Models/         ← EF Entity
├── DTOs/           ← Request / Response DTO
├── Middlewares/    ← 全域 Middleware（錯誤處理等）
├── Extensions/     ← DI 註冊擴充方法
└── Common/         ← 共用型別（ApiResult、Enums 等）
```

## API Response 標準格式

```json
{
  "success": true,
  "data": {},
  "message": "",
  "errors": []
}
```

## 不可違反規則

1. **Controller 不含業務邏輯**，只做參數接收與回傳
2. **所有 Service、Repository 依賴 Interface 注入**，不直接 new
3. **禁止在 Repository 寫業務邏輯**，只做 CRUD
4. **所有 public API 必須有 Swagger 文件**（XML 註解）
5. **資料庫變更透過 EF Migration**，禁止手動改 DB schema
6. **敏感設定（連線字串、金鑰）放 `appsettings.json` 或環境變數**，禁止 hardcode

## 開發流程

遵循 Spec-Driven Development：
`spec.md → plan.md → tasks.md → 實作（TDD）`
