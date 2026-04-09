# 合約管理專案

管理 tw119.com.tw（正安公共安全檢查機構）相關合約文件。

## 目錄結構

```
contracts/
├── active/       進行中的合約
├── archived/     已結案/到期的合約
├── templates/    合約範本
└── tracking.md   合約追蹤總表
```

## 使用方式

1. 新增合約：從 `templates/` 複製範本到 `active/`，填入合約資訊
2. 追蹤狀態：更新 `tracking.md` 中的合約狀態
3. 歸檔合約：合約結案後，將檔案從 `active/` 移至 `archived/`

## 合約命名規則

格式：`YYYY-MM_客戶名稱_合約類型.md`

範例：`2026-04_正安_網站代管合約.md`
