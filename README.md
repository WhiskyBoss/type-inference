# Hindley-Milner 型別推論玩具（type-inference）

互動式教學網站：mini-ML 運算式編輯器，以 Algorithm W（unification + occurs check + let 泛化/實例化）推導 principal type，並逐步追蹤每一次統一。單一 `index.html`、無外部相依、全部在本機運算。

## 功能
- 語法：`let` / `let rec`（含參數糖衣）、`fun`、`if-then-else`、配對、串列字面值與 `::`、函數套用、int/bool/string/unit
- 內建多型函數 `fst snd head tail length` 與 `not`；整數運算、整數比較、布林運算子
- 10 個範例：恆等、compose、swap、let 多型、遞迴階乘、map、串列長度，以及 occurs check / 型別錯誤等應失敗案例
- 統一步驟追蹤（假設參數型別、統一、泛化、實例化），錯誤訊息解釋 occurs check 與型別不符

## 使用方式
直接用瀏覽器開啟 `index.html` 即可（或部署到 GitHub Pages）。

## 技術筆記
- 教學簡化：無型別註記、pattern matching、record/variant/模組；比較運算子只接受整數（另有與 `[]` 比較判空的特例，讓遞迴串列範例可寫，頁面已標示）；`/` 為整數除法
- `window.__app` 暴露 `infer(expr)`（回傳型別字串，錯誤時回傳「錯誤：…」）、`inferDetailed`、`parse`、`tokenize` 供測試

## 免責聲明
本網站僅供教育與學習用途，推論結果以 Hindley-Milner 理論為準，不保證與任何特定語言實作的完整型別系統一致。
