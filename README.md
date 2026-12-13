# no-ai-slop-skills

用 Markdown 指令校訂繁體中文、英文及中英混合稿件。適用學術與一般文章。每筆診斷指出原句、讀者遇到的問題及可採取的改法。修訂稿與修改理由分開交付。

[歷史寫作風格範例庫](examples/historical/README.md)可按文體查找小說、論文、訪談、書信等作品。每筆註明讀了哪裡、作者如何安排文字，以及可借用的寫法。每次喚醒會依文體、語言和修改目的判斷是否需要查範例。實際借用的寫法會記在修改紀錄。

中英文共 200 條規則可按需查閱。使用網頁版時，可把相關小節另貼到同一則對話。 [繁體中文規則](references/usage-zh.md) · [英文規則](references/usage-en.md)

## 中文使用說明

支援 Skill 的環境可將本專案以 `no-ai-slop-skills` 資料夾放入該工具的 skills 目錄，讓工具載入根目錄的 SKILL.md。一般聊天介面可開啟 [SKILL.md](SKILL.md)，貼入全文，再附上 .md 檔案或貼上 Markdown 原稿。斜線指令是模型閱讀的文字，無須註冊指令或安裝校稿工具。

```text
請使用 no-ai-slop-skills。/revise interviews.md
讀者是研究團隊。保留各段語言，用繁體中文逐項解釋。
```

| 指令 | 用途 |
|---|---|
| /diagnose | 定位問題並解釋閱讀困難 |
| /suggest | 逐處給建議改句與理由 |
| /revise | 修訂並附簡短紀錄，可要求完整追蹤 |
| /tighten | 精簡冗詞與重複論點 |
| /structure | 調整段落順序、銜接及證據位置 |
| /evidence | 核對主張範圍、證據與引註 |
| /proofread | 校對各段語言的文法、拼字及標點 |

專項指令會自動串用必要檢查。例如 /tighten 刪字前先確認否定和不確定性。另附 Markdown 寫作樣本可供比對作者口吻。你也可以指定只提建議或指定報告語言。

檔案模式保留原稿，修訂輸出同目錄的 `原名.revised.md` 與 `原名.review.md`。診斷與建議只產生 review。遇到同名輸出時使用下一個可用編號。貼文或無法寫檔的環境在對話中輸出。可依序比較[示例原稿](examples/interviews.md)、[修訂稿](examples/interviews.revised.md)與[逐項修改紀錄](examples/interviews.review.md)。

## English guide

Browse the [historical style library](examples/historical/README.md) for passage-level notes and original examples of editing for different genres.

Consult the relevant topic as needed. In a paste-only chat, add that topic to the conversation. [Traditional Chinese catalogue](references/usage-zh.md) · [English catalogue](references/usage-en.md)

Edit academic or general Markdown in English, Traditional Chinese or both. A finding identifies the passage, explains the reader’s difficulty and gives a next action. The author retains control over unresolved contradictions, missing evidence and changes of position.

Load the repository folder in a skill-enabled host, or paste the complete [skill instructions](SKILL.md) into a chat. Attach a .md file, identify a local .md path available to the host, or paste Markdown. An optional Markdown voice sample helps preserve register. These commands work as plain text.

```text
Use no-ai-slop-skills. /suggest
My readers are new lab members. Explain your suggestions in English.
Draft in Markdown:

# Results
Only two participants completed the follow-up. This proves everyone can complete it.
```

Use /diagnose for findings, /suggest for proposed replacements, or /revise for a clean draft and review. Use /tighten, /structure, /evidence or /proofread for focused edits. Each invokes the checks needed for its scope. The review locates each substantive change in the original. File mode writes sibling .revised.md and .review.md outputs and preserves existing files. Chat mode delivers the same content inline.

## 隱私、相容性與來源 · Privacy, compatibility and sources

本套件僅含 Markdown。校稿工具為可選的本機輔助，無須提供 API key。若將稿件交給雲端聊天服務，仍適用該服務的資料處理條款。請選擇適合稿件的執行環境。

The package contains Markdown instructions and examples. The workflow uses no remote proofreading service. The host model's own data handling still applies. The review describes textual problems and cannot guarantee an authorship detector's score.

| 試用環境 / Tested interface | 輸入與輸出 / I/O | 範圍 / Coverage |
|---|---|---|
| Codex agent | Pasted Markdown, local files | Diagnosis, suggestions, focused editing and revision. Local proofreading engines were optional and were not run. |

Other hosts can use the prompt without file tools. Their behavior remains unverified. The [source register](SOURCES.md) preserves the supplied references, original tool recommendations, lookup results, replacement pages and editorial applications.
