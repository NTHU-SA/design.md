# 清大學生會設計系統

[DESIGN.md](DESIGN.md) 提供清大學生會網站與工具共用的視覺規格。依 [DESIGN.md 格式](https://github.com/google-labs-code/design.md)，前段 YAML 定義 token 與元件預設值，正文說明如何選用。

## 在專案中使用

把 `DESIGN.md` 複製到專案根目錄，在專案的 `AGENTS.md`、`CLAUDE.md` 或編輯器規則加入「做 UI 之前先讀 DESIGN.md」。一般頁首、頁尾、按鈕、表單欄位與回饋只需要這份文件。

### 選用 skill

需要特定版型或流程時，可直接閱讀下表，或將整個 [nthusa-design-patterns](skills/nthusa-design-patterns/SKILL.md) 資料夾複製到目標專案的 `.agents/skills/nthusa-design-patterns/`。保留 `SKILL.md` 和 `references/` 的相對位置。更新時一併同步專案的 `DESIGN.md`。

例如在 Codex 輸入「用 `$nthusa-design-patterns` 設計借用申請的多步驟表單」。Skill 依任務選讀相關文件，無須把四份文件都加入專案的常駐指令。

| 設計問題 | 參考文件 |
|---|---|
| 首頁直接操作或先介紹？工具頁如何排列？ | [頁面布局](skills/nthusa-design-patterns/references/layouts.md) |
| 何時分步？如何處理附件、草稿與送出結果？ | [表單流程](skills/nthusa-design-patterns/references/forms.md) |
| 系統代表圖形的 SVG 和堆疊效果怎麼用？ | [品牌圖形](skills/nthusa-design-patterns/references/brand.md) |
| 圖表、課表、熱力圖與場地圖怎麼配色？ | [資料視覺化](skills/nthusa-design-patterns/references/data-visualization.md) |

## 示範與研究

[申訴測試站](https://test.appeal.nthusa.tw/) 展示單一任務直接進表單、官方橫式標誌與完整深色頁尾。其他產品依功能數量與說明需求選擇入口，服務內容與草稿期限依各專案實作決定。

[docs/](docs/) 保留舊版多任務首頁、申訴表單、案件頁與後台。其頁首、表單頁尾、品牌裝飾與部分元件配色尚未同步新版，實作以 `DESIGN.md` 為準。可在 `docs/` 執行 `npx serve` 預覽，或從 GitHub Pages 發布 `main` 的 `/docs`。

- [色票來源與對比測試](notes/palette.md) 與 [Berkeleytime 研究](notes/berkeleytime-study.md)
- [亮暗配色測試](lab/palette-lab.html)、[字體與主視覺測試](lab/hero-type-lab.html)、[品牌色票測試](lab/brand-color-lab.html) 可直接用瀏覽器開啟。

## 檢查 DESIGN.md

```bash
npx -p @google/design.md designmd lint DESIGN.md
```

預期沒有錯誤或對比警告。部分 token 由正文或參考文件指定用法，未被 YAML 元件直接引用，會出現 `orphaned-tokens` 警告。改色後另依[配色紀錄](notes/palette.md)檢查實際文字與背景組合。
