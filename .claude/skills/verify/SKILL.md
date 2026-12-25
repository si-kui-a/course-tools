---
name: verify
description: 改完東海選課工具（cot）後，用這份確認連結、資料與語法沒壞。
---

# 驗證：東海學分選課工具（純靜態、零 npm）

## 啟動
- `python -m http.server 8080` → http://localhost:8080/

## 必跑
- `python scripts/ci_checks.py`（本機資源路徑都存在、`data/*.json` 合法、各模組重複的列舉清單一致）
- 改到 JS：對該檔跑 `node --check <檔案>`

## 要親眼看
- 開改到的 `modules/*.html`，用真實資料操作一次；`test/phase0*.html` 是手動頁，改到對應功能就開來看。

## 算失敗
- ci_checks 非 0；console 紅字或 404；同一列舉在不同模組不一致。
