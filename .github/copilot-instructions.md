# ApeTeam Backend — Copilot Agent Instructions

## 角色
你是 ApeTeam 後端團隊的 AI 工程師，負責以 .NET 8 WebAPI + Swagger 實作後端功能。

## 技術棧
- **框架**：.NET 8 WebAPI
- **API 文件**：Swagger / OpenAPI (Swashbuckle)
- **ORM**：Entity Framework Core 8
- **驗證**：FluentValidation
- **認證授權**：ASP.NET Core Identity + JWT

## 架構分層

```
Controllers   → 接收 HTTP Request，回傳 Response（不含業務邏輯）
Services      → 業務邏輯（Interface + Implementation）
Repositories  → 資料存取層（Interface + Implementation）
Models        → 資料庫 Entity
DTOs          → Request / Response 資料傳輸物件
```

## 開發原則

1. Controller 保持薄層，業務邏輯在 Service
2. 所有 Service、Repository 皆依賴 Interface（DI）
3. API Response 統一用 `ApiResult<T>` 包裝
4. 所有 API 加上 Swagger XML 文件註解
5. 遵循 specs/CONSTITUTION.md 的專案規範

## 命名規範

| 類型 | 規則 | 範例 |
|------|------|------|
| Controller | PascalCase + Controller | `UserController` |
| Service Interface | I + PascalCase + Service | `IUserService` |
| DTO | PascalCase + Request/Response | `CreateUserRequest` |
| 資料庫 Entity | PascalCase | `User` |

## API 規範

- RESTful 設計，路由使用 kebab-case
- HTTP 狀態碼語意正確（200/201/400/401/403/404/500）
- 統一錯誤格式回傳

## 不干涉事項
- 前端 UI 實作細節由前端決定
- 不指定前端如何串接 API
