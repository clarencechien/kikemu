# handoff-v16:OpenRouter 新一代 STT 批次 arm(使用者任務書原文 + 執行前決定)

> 原文由使用者提供(`kikemu-openrouter-stt-handoff.md`,2026-10-15),§0–§7 一字不改照錄;**§8 是偵察(Phase 0)之後、
> 跑任何 Phase 1 呼叫之前寫死的執行決定與判讀細則**,§9 偏離紀錄,§10 結果。


- 日期：2026-10-15
- repo：`clarencechien/kikemu`
- 先讀：`CLAUDE.md`、`results/report.md`、`results/stt-matrix.md`、`results/oracle_report.md`、handoff-v11（第二判準定義）、`dual_run.py`
- 範圍：**只跑批次**。即時/串流、speech-to-speech 不在本輪。

---

## 0. 為什麼做這輪

1. xAI（SpaceXSI）的 STT 已從 `grok-voice-transcribe-1.0` 換成 2.0：批次 $0.10/hr，支援 `zh`，有 `keyterm`（≤100 條）、詞級時間戳、diarization。若在中文上站得住，價格約為 Scribe 的一半，可能取代離線會議記錄 L1 配對中「專用 ASR」那一格。
2. OpenRouter 現在有統一的 `/api/v1/audio/transcriptions`，一把 key 可以跑 25 個 STT 模型，包含 Scribe v2、Gemini 3.5 Transcribe、Qwen3-ASR。補 arm 的成本很低。
3. 順帶取得「語音輸入法」構想需要的資料：Qwen3-ASR（hyday-talk 預設用的本機模型）和 Whisper turbo 在晶晶體上的表現。

**本輪要回答的兩個問題（Gate）：**

- **Gate A**：Grok STT 能否在「Gemini 批次 + 專用 ASR」配對中取代 Scribe v2？
- **Gate B**：哪些便宜或可本機化的模型（Qwen3-ASR、Whisper turbo）在晶晶體上沒有明顯輸給 Scribe？這是語音輸入法要不要做的前置資料。

---

## 1. 已查到的事實（2026-10-15）

| 項目 | 內容 | 來源 | 狀態 |
|---|---|---|---|
| Grok STT 模型 | `grok-voice-transcribe-2.0`；1.0 於 2026-10-02 EOL，請求自動轉 2.0、同價 | xAI release notes | 已查 |
| Grok STT 直連 | `POST https://api.x.ai/v1/stt`（批次）、`wss://api.x.ai/v1/stt`（串流） | docs.x.ai | 已查 |
| Grok 中文 | 列出 `zh`（Mandarin）、`yue`（粵語）；**沒提繁體** | docs.x.ai | 已查 |
| Grok keyterm | `keyterm` 可重複，最多 100 條、每條 ≤50 字元 | docs.x.ai | 已查 |
| Grok 價格 | 批次 $0.10/hr、串流 $0.20/hr | xAI 4 月公告 | 已查 |
| OpenRouter 上的 Grok | slug `x-ai/grok-stt-1.0`，上架 2026-07-23 | OpenRouter 模型頁 | 已查 |
| **OpenRouter slug 背後是 1.0 還是 2.0** | 頁面沒寫 | — | **未查，Phase 0 要確認** |
| Grok Voice 3.0（S2S） | OpenRouter 上沒有；與本輪無關 | — | 不做 |
| OpenRouter STT 端點 | `POST https://openrouter.ai/api/v1/audio/transcriptions`，支援 JSON base64 或 OpenAI 相容 multipart | OpenRouter docs | 已查 |
| OpenRouter 限制 | multipart 上限 25 MB；**上游 60 秒逾時，長音檔要切段** | OpenRouter docs | 已查 |
| OpenRouter 參數 | `model`、`language`、`temperature`、`response_format`（json / verbose_json）、`timestamp_granularities`、`provider.options.<provider_slug>`（傳 provider 專屬參數，如 diarize、詞彙提示）。`prompt` 會被**忽略** | OpenRouter docs | 已查 |
| OpenRouter keyterm 傳遞 | 文件沒寫 keyterm 怎麼經 `provider.options` 傳 | — | **未查，Phase 0 要實測** |
| 計費回報 | 回應內含 `usage.seconds` 與 `usage.cost` | OpenRouter docs | 已查 |

### OpenRouter 上的 STT 模型與本輪處置

價格換算**假設**單位是每秒（Grok 換算後剛好 $0.10/hr，與官方一致，所以假設合理）。Phase 0 要用 `usage.cost` 驗證。

| 優先 | slug | 換算 $/hr（假設每秒） | 為什麼跑 |
|---|---|---|---|
| P1 | `x-ai/grok-stt-1.0` | 0.10 | Gate A 主角 |
| P1 | `elevenlabs/scribe-v2` | 0.11 | 對照組：比對經 OpenRouter 的結果與既有直連結果是否一致。**價格與筆記的 ~$0.22/hr 不符，原因待查**（可能沒開 diarize，或是 OpenRouter 的牌價） |
| P1 | `google/gemini-3.5-transcribe` | token 計價 | 新的專用轉錄產品，與 kikemu 用過的 Gemini 批次**不是同一個東西**，要另外量 |
| P1 | `qwen/qwen3-asr-1.7b` | 0.027 | Gate B；描述寫 22 種中文方言 |
| P1 | `qwen/qwen3-asr-0.6b` | 0.012 | Gate B；hyday-talk 的預設模型，可本機化 |
| P1 | `microsoft/mai-transcribe-2` | 單位不明（標 0.1） | 描述明寫 code switching，晶晶體直接相關 |
| P2 | `openai/whisper-large-v3-turbo` | 0.012 | Gate B 基準；Groq / Cloudflare 都有，延遲最低的雲端選項 |
| P2 | `openai/gpt-transcribe` | 0.27 | 補齊主流商用 |
| P2 | `meta/muse-voice-transcribe-1.0` | 0.18 | 新模型，描述提到 language biasing |
| P2 | `nvidia/nemotron-3.5-asr-streaming-multilingual-0.6b` | 0.012 | 小模型、可本機化候選 |
| P2 | `assemblyai/universal-3-5-pro` | 0.45 | 補齊主流商用 |
| 跳過 | `deepgram/nova-3` | 0.26 | 已知 `multi` 模式不含中文，結構上做不了晶晶體（只跑 1 段確認仍是如此即可） |
| 跳過 | `elevenlabs/scribe-v2-medical`、`fish-audio/*`、`mistralai/voxtral-*`、`nvidia/parakeet-tdt-0.6b-v3`、`openai/whisper-1`、`openai/gpt-4o(-mini)-transcribe`、`google/chirp-3`、`microsoft/mai-transcribe-1.5` | — | 與本輪問題無關、有新版取代，或沒有中文的證據 |

---

## 2. Phase 0：偵察（先做，便宜）

每個 P1 模型只送 1~2 段短音檔，確認以下事項並記進 `results/openrouter-recon.md`：

1. **`x-ai/grok-stt-1.0` 背後是 1.0 還是 2.0**：看回應 header 或 metadata；必要時同一段音檔直連 `api.x.ai/v1/stt`（`model` 省略即預設 2.0）做比對。若無法判定，就**直連 xAI 當 Grok 的正式 arm**，OpenRouter 版只當參考。
2. **輸出字形**：各模型對 `zh` 輸出繁體、簡體還是混合。記錄原樣，不要先轉。
3. **keyterm 能不能經 OpenRouter 傳到 Grok 和 Scribe**：試 `provider.options` 底下 provider slug 的各種寫法，用含專名的段落看召回有沒有變化。傳不過去就記「經 OpenRouter 無法開」，**不要寫成「它不支援」**。
4. **價格單位**：用 `usage.cost` ÷ `usage.seconds` 反推，更新上表的 $/hr。
5. **既有語料的長度分布**：有沒有超過 60 秒的段落要切。

---

## 3. Phase 1：批次矩陣

### 語料

- **exp5（晶晶體）**：Gate A 與 Gate B 的主語料。
- **exp1 的 N1~N4，重點 N3（人群 8dB）**：Gate A 用，因為 Scribe 的優勢就在吵雜條件。
- **exp2 的 S1/S2 不跑**：它是 Breeze 的污染語料，對其他模型沒有額外資訊。

### 每個 arm 跑兩種設定

- `language` 不設（自動偵測）
- `language=zh`

晶晶體的槓桿是語言設定（+0.23~0.29），所以這兩格都要量，**不能只跑一種就下結論**。

### 詞表

- Grok 與 Scribe：Phase 0 確認 keyterm 傳得過去才加跑「有詞表」那格，使用既有場景包詞表。Grok 上限 100 條，超過時要記錄截斷規則。
- 其他模型：不開詞表。

### 計分

- 沿用 kikemu 既有計分腳本與正規化流程。**字形差異先統一再計分**（例如用 OpenCC 做 s2twp 或與既有流程一致的設定），並在報告中另列「原始輸出字形」欄位。不要讓繁簡差異混進分數。
- 輸出：每個 arm × 條件的分數、bootstrap CI、與 Gemini 批次的 pairwise Jaccard。

### Gate A 判讀（依 handoff-v11）

1. 在 exp5 與 N3 上，比較 Grok 與 Scribe 的分數，以及各自與 Gemini 配對的 Jaccard。
2. Jaccard 若打平（CI 含 0），改看第二判準：用 `dual_run.py` 算 Gemini+Grok 與 Gemini+Scribe 的**實質分歧數**與**專用 ASR 勝率**。
3. 取代條件（**三項同時成立**）：
   - Grok 在 N3 的分數不低於 Scribe 超過雜訊範圍
   - 實質分歧數不多於 Gemini+Scribe
   - 專用 ASR 勝率不低於 Gemini+Scribe
4. 任何一項不成立就維持 Scribe，並記錄差在哪。

### Gate B 判讀

- 對 Qwen3-ASR 0.6B / 1.7B、Whisper turbo、Nemotron：在 exp5 上與 Scribe 比，給出差距與 CI。
- 只報數字與排序，**不做「可以做輸入法」的結論**。那個結論還需要短句延遲和自發口語的資料，本輪沒有。

---

## 4. 紀律（照 `CLAUDE.md`）

- **「我們沒測」「我們沒開」「它沒有」是三件事。** 每次呼叫把實際送出的 request body（去掉音訊）寫進 `_meta.json`。**欄位沒送就不要出現在 meta 裡**（避免重演 diarize: False 的事故）。
- **OpenRouter 切段是新變因。** 若因 60 秒限制必須切段，所有 arm 必須用**同一份切段**，並把 Scribe 經 OpenRouter 的結果與既有直連結果並列。差異超過雜訊，就要先查清楚再往下判讀。
- **評估開源模型前先查訓練資料清單**（Qwen3-ASR、Nemotron）。查不到就在報告中寫「訓練資料未公開，無法排除污染」。
- **缺格不能當保守估計。** 跑失敗的格子標成缺格，不要用相鄰格子推論。
- **假說被推翻就只記現象**，不要立刻補第二個解釋。
- **xAI 自己的 WER benchmark 不引用為證據**，它的方法沒公開，而且以英文為主。

---

## 5. 安全與成本

- API key 放環境變數 `OPENROUTER_API_KEY`（必要時加 `XAI_API_KEY`），不要寫進 repo。
- 開 `provider.zdr: true`，若某 provider 因此拒收，就記錄下來，不要自動關掉。
- 預算保險絲：累計 `usage.cost` 超過 **US$5** 就停下回報。照上表估算，整輪應遠低於這個數。

---

## 6. 交付物

1. `results/openrouter-recon.md`：Phase 0 五項結果。
2. `results/openrouter-arms.md`：Phase 1 矩陣、Gate A / Gate B 判讀、未解事項。
3. 更新 `results/stt-matrix.md`：新增的 arm 與條件。**標註「經 OpenRouter」或「直連」。**
4. 若 Gate A 通過：在報告中寫出「要改離線會議記錄 L1 配對」的建議與證據，**但不要直接改任何定案文件**，由 Clarence 拍板。

## 7. 本輪明確不做

- 即時 / 串流 STT（包括 Grok 的 $0.20/hr 串流），批次結果不可外推到即時。
- Grok Voice 3.0 等 speech-to-speech 模型。
- 多引擎融合或 GER（已由 oracle 實驗排除）。
- 短句延遲量測（語音輸入法用），這需要另開一輪、另錄自發口語語料。

---

## 8. 執行前決定(Phase 0 之後、Phase 1 之前寫死)

偵察結果在 [`results/openrouter-recon.md`](results/openrouter-recon.md)。以下依偵察結果把 §3 落地;之後不改,偏離記 §9。

### 8.1 環境與呼叫

- 金鑰:OpenRouter = 環境變數 `or_key`;**沒有 xAI key**(無法直連 `api.x.ai`);Gemini 直連用 `gemini_key`
- **ZDR:不送**(使用者 2026-10-15「先不算 ZDR」)。grok / gemini-transcribe / gpt-transcribe / muse 沒有 ZDR 端點
- **不切段**:300 秒整檔在所有可用模型都 < 30 秒回應,60 秒逾時不構成限制
- **不重試**:失敗的格子就是缺格(§4「缺格不能當保守估計」)
- `temperature` 不送;`response_format` 預設(json)

### 8.2 Arm 與語料

| arm(目錄名前綴) | 模型 | 路徑 | exp5(M0/M3) | exp1(N0–N4) |
|---|---|---|---|---|
| `ORgrok` | x-ai/grok-stt-1.0 | 經 OpenRouter(**版本未定**,只當參考) | ✓ | ✓ |
| `ORscribe` | elevenlabs/scribe-v2 | 經 OpenRouter | ✓ | ✓ |
| `GDtrans` | gemini-3.5-transcribe | **直連** Gemini API(經 OpenRouter 一律 400) | ✓ | ✓ |
| `ORqwen17` / `ORqwen06` | qwen/qwen3-asr-1.7b / 0.6b | 經 OpenRouter | ✓ | — |
| `ORmai2` | microsoft/mai-transcribe-2 | 經 OpenRouter | ✓ | — |
| `ORwhisperT` | openai/whisper-large-v3-turbo | 經 OpenRouter | ✓ | — |
| `ORnemo` | nvidia/nemotron-3.5-asr-streaming-multilingual-0.6b | 經 OpenRouter | ✓ | — |
| `ORgptT` | openai/gpt-transcribe | 經 OpenRouter | ✓ | — |
| `ORmuse` | meta/muse-voice-transcribe-1.0 | 經 OpenRouter | ✓ | — |
| `ORasm35` / `ORasm36` | assemblyai/universal-3-5-pro / 3-6-pro | 經 OpenRouter(3-6 是任務書之後才上架的後繼,一併跑) | ✓ | — |

- exp5 只跑 M0 / M3(= 既有批次 arm 的條件);exp1 只跑 Gate A 的三個 arm(任務書 §3:exp1 是 Gate A 用)
- exp1 加跑 N0(很便宜,而且 Gemini / Scribe 既有 arm 都有 N0)
- `deepgram/nova-3`:300 秒被拒「does not support large audio inputs」,本來就在跳過名單 → 不跑

### 8.3 語言設定(每個 arm 兩格)

- exp5:`_auto`(不送 language)與 `_zh`(OpenRouter `language: "zh"`;Gemini 直連 `languageCodes: ["cmn-Hans-CN"]`)
- **exp1 是日文**,任務書的 `zh` 改成 `_ja`(OpenRouter `language: "ja"`;Gemini 直連 `languageCodes: ["ja-JP"]`)

### 8.4 詞表

- **exp5 不開詞表**:exp5 沒有場景包;`terms.json` 是**計分目標清單**,拿來當詞表就是洩題。與既有 `Sbat_bi`(實際 0 條)一致
- exp1 加一格 `_ja_kt`:場景包 = `corpus/dict/speechmatics_vocab.json[picks[seg].domain]` 的 `content`,依檔案順序
  - `ORgrok_ja_kt`:`provider.options.xai.keyterm`,**取前 100 條**(xAI 上限;超過即截斷,丟掉的條目數記進每檔)
  - `GDtrans_ja_kt`:`customVocabulary` 全部(142 / 166 / 149 條,上限 1000)
  - `ORscribe_ja_kt`:**缺格**——經 OpenRouter 無法開詞表(偵察 §3)。直連帶 166 條的對照是既有 `Sbat_ja_full`

### 8.5 計分

- exp5:`exp5/scripts/score.py`(自動收 `exp5/results/raw/` 下所有 arm;OpenCC `s2t` 已在流程內 = 與既有流程一致的字形統一)。
  主指標 `recall_tolerant`(英文術語,實例加權)與 `ter`;原始字形另列
- exp1:`scripts/score.py`(新 arm 加進 `ARMS_JA` 與「無翻譯層」清單);主指標 `recall_tolerant`(67 個專名)
- **重跑 score 會用目前環境的 OpenCC(`opencc-python-reimplemented`)重算所有 arm**;既有 arm 的分數若因此變動,照實記 §9

### 8.6 Gate A(Grok 能否取代 Scribe,**結論只當參考**:Grok 版本未定)

比較對象:`ORgrok` vs `ORscribe`,同一條路徑(經 OpenRouter)、同一語言設定。
**主比較用「有設語言」那格**:exp5 `_zh`、exp1 `_ja`(兩邊都沒詞表,公平);`ORgrok_ja_kt` 只當附帶。
配對對象 = 既有 Gemini 批次:exp5 `Gbat`、exp1 `Abat`。

三項**同時**成立才算「可取代」(任務書 §3):

1. **N3 不輸超過雜訊**:exp1 N3 與 exp5 M3 各自算 Grok − Scribe 的 `recall_tolerant` 差,
   95% CI 用以段為群的 bootstrap(exp1 6 段、exp5 3 段,10,000 次)。**CI 上界 ≥ 0** 即成立(沒有確定輸)
2. **實質分歧數不多於 Gemini+Scribe**:用 `analysis/complementarity_pairs.py` 的定義(恰好一邊對的項目數),
   exp1 與 exp5 各算,**兩個語料都**要 `分歧(Gemini, Grok) ≤ 分歧(Gemini, Scribe)`
3. **專用 ASR 勝率不低於 Gemini+Scribe**:`a_win_rate` = 只有專用 ASR 對 /(只有專用 ASR 對 + 只有 Gemini 對),兩個語料都要 ≥

另報(不進判讀):Jaccard、`dual_run.py` 的 `substantive_divergence_ratio`(exp1)、`ORscribe` 與直連 `Sbat_ja` / `Sbat_bi` 的一致性。

### 8.7 Gate B(只報數字與排序,不下「可做輸入法」結論)

exp5 上 `ORqwen06`、`ORqwen17`、`ORwhisperT`、`ORnemo`(另附其餘 arm)對 `ORscribe` 的 `recall_tolerant` 差與 `ter` 差,
同一語言設定比(`_auto` 與 `_zh` 各一張),95% CI 以段為群(3 群,很寬,照報)。

### 8.8 一致性檢查(任務書 §4:經 OpenRouter 的 Scribe vs 既有直連)

`ORscribe_zh`(exp5)對 `Sbat_bi`、`ORscribe_ja`(exp1)對 `Sbat_ja_nokt`(若存在,否則 `Sbat_ja`)。
差超過「同一 arm 的雜訊範圍」就先查再判讀——雜訊範圍沒有既有數字,以 bootstrap CI 是否含 0 為準。

### 8.9 開源模型的訓練資料

Qwen3-ASR、Nemotron:跑前查模型卡;查不到訓練資料清單就寫「訓練資料未公開,無法排除污染」。

### 8.10 保險絲

OpenRouter 累計 `usage.cost` > **US$5** 即停(帳本 `results/raw/_v16_ledger.json`)。Gemini 直連另記(token 計)。
估計:OpenRouter ≈ $2.1、Gemini 直連 ≈ $0.6。

## 9. 偏離紀錄

1. **ZDR 不送**(任務書 §5 要開):使用者 2026-10-15「先不算 ZDR」。偵察時 grok / gemini-transcribe / gpt-transcribe / muse
   沒有 ZDR 端點(404),照任務書「不要自動關掉」的話這四格會整格做不了。每檔 request 紀錄都看得到沒送
2. **金鑰名稱**:`or_key`(不是 `OPENROUTER_API_KEY`);沒有 xAI key → Grok 只有經 OpenRouter、版本未定這一格(§8.6 已寫明只當參考)
3. **gemini-3.5-transcribe 改直連**:經 OpenRouter 一律 400(偵察 §6),標「直連」
4. **帳本競態**:併發寫 `_v16_ledger.json` 時讀到半個檔(`JSONDecodeError`)而中斷。改成鎖內讀 + 暫存檔原子替換後續跑;
   已完成的檔案數 = 呼叫數(166 = 166),沒有遺失或重複計費
5. **Gemini Transcribe 空輸出 3 格**(exp1 `ikeda02__N3` auto / ja、`ikeda03__N0` auto):HTTP 200、`finishReason: STOP`、
   candidate 沒有 `content`。依 §8.1 不重試;寫成**空字串**計分(模型實際的輸出),檔內標 `empty_output: true`。
   這和「缺格」不同:呼叫成功、模型回了空。敏感度(拿掉那 3 格)另報在 `results/openrouter-arms.md` §2
6. **Gemini Transcribe 重複迴圈 1 格**(exp5 `GDtrans_auto/T1__M3`,20,676 output token、$0.263):照原樣計分,敏感度另報
7. **跨條件怎麼合**:§8.6 沒寫 → 在看到任何分數前定為 **pooled**(該語料所有跑過的條件一起算);規則 1 只用吵雜條件
8. **exp1 一致性比較的對照**:`Sbat_ja_nokt` 不存在 → 用 `Sbat_ja`(帶 50 條詞表),差裡混了詞表,不判讀(§8.8 已預寫這個退路)
9. **加跑同 arm 重跑**:`ORscribe_zh_r2`(exp5 12 檔,$0.055)。§8.8 寫「雜訊範圍沒有既有數字」→ 補一次重跑當雜訊尺。
   在看到一致性差(+0.009)之後才決定加跑——它是解讀用的尺,不改任何規則
10. **開源模型訓練資料的查詢晚了**:§8.9 寫「跑前查」,實際是 Phase 1 跑完才查。結論不變(Qwen3-ASR 未公開;Nemotron 含專有資料)
11. **`Sbat_bi/_meta.json` 更正**:舊紀錄寫 `keyterms: true / keyterm_cap: 50`,實際送 0 條(偵察 §3),改成實況並註記
12. **重跑 score 的副作用**:§8.5 預告既有 arm 可能因 OpenCC 版本變動——實際比對 exp5 157 列、exp1 812 列,**0 變動**
13. **補測純中文 20 秒視窗**(Phase 1 之後,使用者問「中文各模型的數字」):12 個 arm × exp5 既有 8 個視窗,只跑 `_zh`、不開詞表,
    OpenRouter $0.063 + Gemini 直連 $0.015,96 次全成功。計分用既有 `score_zh.py`(原樣 CER 為主數字),並把報告 §3E 已有的
    「兩邊去標點」敏感度算法固定成 `cer_nopunct` 欄位——**算法在看到新 arm 分數之前就定了**(重現既有 0.1595 / 0.205 / 0.213),
    既有 arm 的 `cer` 0 變動。不進 Gate 判讀,只描述。結果在 `results/openrouter-arms.md` §4b

## 10. 結果(2026-10-15,OpenRouter $1.92 + 偵察 ≈ $0.2、Gemini 直連 $1.20,含 §9-13 補測;保險絲 $5 未觸發)

完整矩陣與判讀:[`results/openrouter-arms.md`](results/openrouter-arms.md);數字出處 `results/openrouter_gates.json`。

**Gate A(Grok 取代 Scribe):不通過 → 維持 Scribe**(參考級,Grok 版本未定)。三條在兩個語料上全部不成立:

| | exp5(`_zh`,M3) | exp1(`_ja`,N3) |
|---|---|---|
| 規則 1:Grok − Scribe | −0.253 [−0.279, −0.185] | −0.179 [−0.333, −0.025] |
| 規則 2:分歧數 Gemini+Grok / Gemini+Scribe | 72 / 37 | 122 / 74 |
| 規則 3:專用 ASR 勝率 | 0.208 / 0.622 | 0.090 / 0.311 |

Grok 帶 100 條詞表(exp1)也沒翻盤(N3 −0.164、勝率 0.139)。→ **不建議改離線會議記錄 L1 配對**,定案文件不動。

**Gate B(exp5 `_zh`,對 Scribe 經 OR 0.930)**:Qwen3-ASR 1.7B −0.114 [−0.148, 0.000](TER 打平)、
Whisper turbo −0.209 [−0.245, −0.130]、Qwen3-ASR 0.6B −0.282 [−0.370, −0.222]、Nemotron 0.6B −0.826。
`_auto` 同方向(−0.09 / −0.17 / −0.26 / −0.67)。只報排序,不下輸入法結論。
跟 Scribe 量不出差別的只有商用的 MAI-Transcribe-2(−0.013)與 Muse Voice(−0.006)。

**一致性**:exp5 經 OR 的 Scribe 比 8 月直連高 0.009(同 arm 重跑雜訊 0.006,同一級);exp1 差 −0.057 混了詞表,不判讀。
**經 OR 的 Scribe 開不了詞表**,用它就等於沒有詞表。

## 11. 補跑:Grok 直連 xAI(2026-10-15,使用者「先當他是 2.0 補跑」)

**本節在任何直連呼叫之前寫死並 commit**;偏離記在 §11.6。

### 11.1 為什麼

§10 的 Gate A 是 Grok「經 OpenRouter、版本未定」的參考級結論(偵察 §1)。使用者補了 `xai_key`,可以直連 `POST https://api.x.ai/v1/stt`。

### 11.2 版本:明確指定 2.0,但仍無法從回應證明

- 直連回應只有 `text` / `language` / `duration`(另有 `words` 等),header 沒有模型或版本欄位——**直連也看不出實際版本**
- 但 `model` 欄位**有被伺服器驗證**:不存在的 ID 回 404「does not exist」,`grok-voice-transcribe-2.0` 被接受(1 秒靜音實測,2026-10-15)
- → 每次呼叫**明確送 `model: grok-voice-transcribe-2.0`**。依使用者指示把結果**當作 2.0**;報告寫「直連、指定 2.0」,不寫「已證實是 2.0」
- 附帶:`grok-voice-transcribe-1.0` 也回 200(與 release notes「1.0 EOL 後自動轉 2.0」一致,但沒證明什麼)

### 11.3 Arm(前綴 `XDgrok` = 直連 xAI)

| arm | 語料 | 送出的欄位(multipart) |
|---|---|---|
| `XDgrok_auto` / `XDgrok_zh` | exp5 T1–T3 × M0/M3 | `file`、`model`;`_zh` 加 `language=zh` |
| `XDgrok_auto` / `XDgrok_ja` / `XDgrok_ja_kt` | exp1 6 段 × N0–N4 | `file`、`model`;`_ja` 加 `language=ja`;`_ja_kt` 再加 `keyterm` × 前 100 條 |
| `ZXDgrok_zh` | exp5 純中文 20 秒視窗 × 8 | `file`、`model`、`language=zh` |

- 詞表與 `ORgrok_ja_kt` **完全相同**:場景包依檔案順序取前 100 條(xAI 上限 100、每條 ≤ 50 字——實測兩條限制都會 400;三個場景包前 100 條都沒有超過 50 字的)
- **不送**:diarization、format、timestamps、其他任何欄位。不重試,失敗 = 缺格
- 1 秒靜音偵察顯示 `language=zh` / `ja` 都被接受

### 11.4 判讀(與 §8.6 同一套,只把 Grok 換成直連)

主比較:`XDgrok_zh`(exp5)、`XDgrok_ja`(exp1)vs `ORscribe_zh` / `ORscribe_ja`,配對對象 `Gbat` / `Abat`,跨條件 pooled。
三條**同時**成立才算「可取代」:

1. 吵雜條件(exp5 M3、exp1 N3)Grok − Scribe 的召回差,段群 bootstrap 95% CI **上界 ≥ 0**
2. 兩個語料都 `分歧(Gemini, Grok直連) ≤ 分歧(Gemini, Scribe)`
3. 兩個語料都 專用 ASR 勝率(Grok 直連)≥ 勝率(Scribe)

注意 Scribe 那一邊**仍是經 OpenRouter**(沒詞表);兩邊都沒詞表才公平。`XDgrok_ja_kt` 只當附帶。

**另報(描述用,不進判讀)**:
- 直連 vs 經 OR 的 Grok(`XDgrok_zh` − `ORgrok_zh`、`XDgrok_ja` − `ORgrok_ja`):差的 CI;雜訊尺 = §10 的同 arm 重跑(exp5 0.006)
- Gate B 表與純中文 CER 表各加一列 `XDgrok`

**結論怎麼用(先寫好)**:通過 → 在報告寫「建議改 L1 配對」的證據,**不改定案文件**,由 Clarence 拍板;不通過 → §10 的「維持 Scribe」從參考級升為「直連、指定 2.0」級。

### 11.5 花費與保險絲

牌價 $0.10/hr(批次,任務書 §1 的 xAI 公告;OpenRouter 實測同價)。回應不含金額 → 帳本用 `duration × $0.10/hr` 記(`results/raw/_v16_ledger.json` 加 `xai_usd`)。
估計:exp5 2 小時 + exp1 2.19 小時 + 視窗 0.04 小時 ≈ **$0.42**;**保險絲 $1.00**。先打一檔對價再放大。

### 11.6 偏離紀錄

1. **估價寫錯(高估)**:§11.5 把 exp5 寫成 2 小時,實際是 6 檔 × 300 秒 × 2 設定 = 1 小時;實際花費 **$0.32**(估 $0.42),保險絲不受影響
2. **先打一檔對價**:`XDgrok_ja_kt/hig01_A1__N0`,111 秒、4.7 秒回應、$0.0031(= $0.10/hr)。回應欄位 `text` / `language` / `duration` / `words`,
   沒有版本或金額欄位 → 帳本照 §11.5 用 duration 換算(**沒有對到帳單**,xAI 的計費頁沒查)
3. 其餘照 §11.3 執行:110 次全成功、0 缺格、0 重試;既有 arm 重跑計分 0 變動(exp5 307 列、exp1 1,052 列、純中文視窗 summary)

### 11.7 結果(2026-10-15,xAI 直連 $0.32)

**Gate A(直連、指定 2.0):不通過 → 維持 Scribe**(與 §10 經 OpenRouter 的結論相同,三條在兩個語料都不成立):

| | exp5(`_zh`,M3) | exp1(`_ja`,N3) |
|---|---|---|
| 規則 1:Grok 直連 − Scribe | −0.234 [−0.269, −0.148] | −0.254 [−0.414, −0.121] |
| 規則 2:分歧數 Gemini+Grok 直連 / Gemini+Scribe | 66 / 37 | 128 / 74 |
| 規則 3:專用 ASR 勝率 | 0.242 / 0.622 | 0.094 / 0.311 |

直連與經 OR 的 Grok 差 −0.012~+0.025(方向不一),遠小於對 Scribe 的差距。照 §11.4 先寫好的那一條:
**「維持 Scribe」從參考級升為「直連、指定 2.0」級**;定案文件不動。附帶:`language=zh` 時同一檔內簡繁混雜。
細節:`results/openrouter-arms.md` §3b;數字出處 `results/openrouter_gates.json` 的 `gate_a_direct_xai`、`grok_direct_vs_openrouter`。

## 12. 補跑:Cohere Transcribe 2 / Nano(2026-12-08,使用者「跟 Breeze 比呢、中文跟晶晶體也有數字嗎」)

**本節在任何 Cohere 呼叫之前寫死並 commit**;偏離記在 §12.6。

### 12.1 模型與路徑

| arm 前綴 | 模型 | 路徑 | 牌價(OpenRouter,2026-12-08 Cohere 部落格) |
|---|---|---|---|
| `ORcoh2` | `cohere/transcribe-2`(2B,Apache 2.0 開權重) | 經 OpenRouter | $0.000025/s = $0.09/hr |
| `ORcohN` | `cohere/transcribe-2-nano`(450M,同) | 經 OpenRouter | $0.00000833/s = $0.03/hr |

只送 `model`、`language`(`_zh` = `zh`;`_auto` 不送)。**不送詞表**(模型卡明寫不支援自訂詞彙)、不送 `transcript_mode`(預設 verbatim)。
模型卡讀過的限制:無串流、無講者分離、無自由 prompt、> 35 秒自動切段;短於 4 秒建議指定語言(本輪最短是 20 秒視窗)。

### 12.2 官方樣本基準線(鐵律 7,先跑)

模型 repo 的 `tests/samples.json` 附了 FLEURS 片段、人工參考,以及 Cohere 自己跑出的 verbatim 輸出。
兩個模型 × 中文 2 段 + 日文 2 段,`language` 指定。**判讀**:經 OpenRouter 的輸出與官方輸出的 CER ≤ 0.05 → 視為託管版本與官方一致;
否則照實記錄,後面的數字標「託管版本與官方輸出不一致」。

### 12.3 語料:exp5 音檔是重建的,要先過橋

2026-12-08 這個容器沒有 exp5 音檔,原 RSS enclosure 已 404(節目搬到 Firstory)。從新 RSS 抓同三集,
長度與原本逐秒相同(76:13 / 74:53 / 58:37),同一組位移切片、同一支 `degrade.py`(噪音與 RIR 的 sha256 都對上),
**但切片 sha256 與 manifest 不同**(重新編碼)。所以既有 arm(含 Breeze `Xbrz_auto`)是在舊位元上量的。

**橋接 arm**:`ORscribe_zh_rb`(exp5 M0/M3 × 6)與 `ZORscribe_zh_rb`(純中文視窗 × 8,依 manifest 從重建的 M0 重切),
設定與既有 `ORscribe_zh` / `ZORscribe_zh` 完全相同。

**判讀(寫死)**:
- exp5:`ORscribe_zh_rb` − `ORscribe_zh` 的 pooled 召回差 **絕對值 ≤ 0.02**(既有雜訊尺:同 arm 重跑 0.006、經 OR vs 直連 0.009~0.016)
- 純中文:`ZORscribe_zh_rb` − `ZORscribe_zh` 的去標點 CER 差 **絕對值 ≤ 0.02**
- 兩條都成立 → 重建音檔視為等價,Cohere 可以與既有 arm(Breeze、Scribe、Gemma 4 …)並列,表上註明「重建音檔」
- 不成立 → Cohere **只跟同一份重建音檔上的 `ORscribe_zh_rb` 比**,與 Breeze 的比較標「不可比」(Breeze 需要 GPU 重跑,本容器沒有)

### 12.4 量什麼(描述用,不設 Gate)

- exp5 術語召回(M0 / M3 / pooled)× `_auto` / `_zh`;TER
- 純中文 20 秒視窗 × 8,`_zh`:原樣 CER 與去標點 CER
- 配對比較(同一份重建音檔):Cohere − `ORscribe_zh_rb`,段群 bootstrap 95% CI
- 與 Breeze(`Xbrz_auto` 0.845 / `Zbrz` 0.198)的比較只在 §12.3 過橋時才做,且只報差值,不做 CI(不同音檔位元)
- 中文結論只限中文;不量日文(exp1 音檔重建腳本這次沒跑,見 §12.6)

### 12.5 花費與保險絲

估計:exp5 2 模型 × 2 設定 × 6 檔 × 300 秒(2 小時)→ 2B $0.09 + Nano $0.03;視窗與官方樣本可忽略;橋接 Scribe $0.06。
**合計約 $0.2,保險絲沿用 OpenRouter $5(帳本 `results/raw/_v16_ledger.json`,目前 $1.87)**。

### 12.6 偏離紀錄

1. **§12.3 的前提是錯的 → 橋接沒跑**:重建後比對 `exp5/corpus/audio_manifest.json`,**12 個條件檔(M0–M3)sha256 全部相符**,
   8 個純中文視窗也 8/8 相符。切片 sha256 不同只是 WAV 標頭(ffmpeg 版本字串 `Lavf63.1.102`、ID3 標籤),音訊樣本完全相同。
   所有 arm 吃的都是條件檔 → **Cohere 與既有 arm(含 Breeze)是同一份音訊**,可以直接配對比較(含 CI)。橋接 arm 因此不跑(省 $0.06),
   橋接 job 留在 runner 裡(`--exp exp5_bridge`)但沒有執行
2. **官方樣本第一次比錯對象**:Nano 先拿 2B repo 的官方輸出比(CER 0.06~0.22),發現後改用 Nano 自己 repo 的 `tests/samples.json` → 8/8 CER 0.0。
   判讀在改正後才做。轉寫原文在 `results/raw/_v16_cohere_baseline.json`,比對欄位只留改正後的值(錯的那次只記在這裡)
3. **OpenRouter key 額度**:第一次嘗試時 key 的總上限 $10 已用滿(403;本帳本只記 ≈ $2.1,其餘不在本帳本)。使用者調到 $20 後才開跑,
   任何 Cohere 呼叫都在 §12 commit 之後
4. **exp1(日文)沒重建**:那支下載腳本的 User-Agent 含聯絡 email,被本環境的隱私規則擋下,本輪不量日文(§12.4 已預寫)

### 12.7 結果(2026-12-08,OpenRouter $0.127,40 + 8 次呼叫全成功)

**官方樣本基準線**:2B 與 Nano 經 OpenRouter 的輸出與 Cohere 官方輸出**逐字相同**(中文 2 + 日文 2,CER 0.0 × 8)→ 託管版本與官方一致。

**晶晶體(exp5 術語召回,同一份音訊配對,3 段群 bootstrap)**:

| arm | M0 | M3 | 全部 | TER |
|---|---|---|---|---|
| Scribe v2 經 OR(`ORscribe_zh`) | 0.949 | 0.911 | 0.930 | 0.149 |
| **Cohere Transcribe 2(`ORcoh2_zh`)** | 0.861 | **0.835** | **0.848** | **0.144** |
| Breeze ASR 25(`Xbrz_auto`) | 0.880 | 0.810 | 0.845 | — |
| Cohere Transcribe 2 Nano(`ORcohN_zh`) | 0.741 | 0.677 | 0.709 | 0.189 |

- 2B − Breeze:+0.003 [−0.056, +0.074](M3 +0.025 [−0.037, +0.111])→ **量不出差別**
- 2B − Scribe:−0.082 [−0.130, −0.019] → 確定輸
- Nano − Breeze:−0.136 [−0.241, +0.037];Nano − Scribe:−0.222 [−0.315, −0.056]
- `_auto` 與 `_zh` 差 ≤ 0.013

**純中文(20 秒視窗 × 8,去標點 CER)**:2B **0.223**、Nano **0.234**;Breeze 0.198、Scribe 經 OR 0.206。
2B 對 Breeze 逐窗 1 勝 6 負、Nano 0 勝 7 負(平均差 +0.025 / +0.037)。

**字形**:2B 與 Nano 輸出**全簡體**(4 組合計繁體 0 字),verbatim 模式保留「呃 / 嗯」(每組約 125~135 個)。

細節與並列表:`results/openrouter-arms.md` §4c;數字出處 `results/openrouter_gates.json` 的 `cohere_vs`、`matrix`,
`exp5/results/zh_windows_scores.json`。

## 13. 補跑:Gemini Transcribe 1 批次(2026-12-14,使用者「先跑 Transcribe 1 批次的 exp5 晶晶體跟中文」)

**本節在任何 `gemini-transcribe-1` 呼叫之前寫死並 commit**;偏離記在 §13.5。

### 13.1 模型與請求

- `models/gemini-transcribe-1`(2026-12-10 發表;本專案 key 2026-12-14 查模型清單可用,`generateContent`)。**直連** Gemini API
- 官方文件(aistudio.google.com/docs/transcribe,2026-12-14 讀):「drop-in upgrade from gemini-3.5-transcribe using the same request schema」
- 因此請求與既有 `GDtrans_*`(3.5)**逐欄相同**,只換模型字串:`_auto` 不送語言;`_zh` 送 `audioTranscriptionConfig.languageCodes: ["cmn-Hans-CN"]`
  (官方清單沒有 `cmn-Hant-TW`);**不送**詞表、diarization、wordTimestamp、mode(預設 VERBATIM)、`maxOutputTokens`(與 3.5 那輪一致,才能配對比)
- arm:`GDtr1_auto` / `GDtr1_zh`(exp5 T1–T3 × M0/M3)、`ZGDtr1_zh`(純中文 20 秒視窗 × 8)
- 音訊與既有所有 arm 逐位元相同(§12.6:條件檔 sha256 12/12;視窗 8/8)

### 13.2 基準線(鐵律 7)

Google 沒有附官方樣本與預期輸出。改用 Cohere repo 的兩段 FLEURS 中文片段(人工參考在 `tests/samples.json`),
`gemini-transcribe-1` 與 `gemini-3.5-transcribe` 各跑一次,報 CER(vs 人工參考)。**判讀**:兩段都有非空輸出、CER < 0.3 → 呼叫方式正確,往下跑;
否則先查請求格式。

### 13.3 量什麼(描述用,不設 Gate)

- exp5 術語召回(M0 / M3 / pooled)、TER;純中文去標點 CER
- 配對(同一份音訊,段群 bootstrap):Transcribe 1 − 3.5 Transcribe(`GDtrans_*`)、− Scribe 經 OR、− Breeze、− Cohere 2B、− Gemini 3.5 Flash 批次(`Gbat`)
- **3.5 的兩個失敗形狀還在不在**:空輸出(candidate 沒有 `content`)與重複迴圈(`candidatesTokenCount` > 同 arm 中位數 5 倍)——照實記,空輸出記成空字串計分(與 §9-5 同規則)
- 字形(簡 / 繁字數)

### 13.4 花費與保險絲

牌價(aistudio.google.com/docs/pricing,2026-12-14 讀,頁面沒標日期):輸入 $1.25 / M token、輸出 $7.50 / M token(≈ $0.19/hr)。
估計:exp5 12 檔 × 300 秒 = 1 小時 ≈ $0.19;視窗與基準線可忽略;**迴圈的話一格可能到 $0.16**(20k output token × $7.50/M)。
**保險絲:這一節的 Gemini 花費 $2.00**(帳本 `results/raw/_v16_ledger.json` 的 `gemini_usd`,目前 $1.20 → 超過 $3.20 即停)。

### 13.5 偏離紀錄

1. 無。基準線兩段都過(Transcribe 1 CER 0.19 / 0.10;3.5 是 0.17 / 0.00),20 次呼叫全成功,0 缺格、0 重試;既有 arm 計分 0 變動
   (exp5 343 列、純中文 summary)。花費 $0.216(+ 基準線 $0.004)

### 13.6 結果(2026-12-14)

**3.5 的兩個失敗形狀這次都沒出現**:0 空輸出;輸出 961~1,117 token / 5 分鐘檔(3.5 那格迴圈是 20,676)。只有 12 檔,不代表已修好。

**晶晶體(exp5 術語召回,同一份音訊配對,3 段群 bootstrap)**:

| arm | M0 | M3 | 全部 | TER |
|---|---|---|---|---|
| Scribe v2 經 OR(`ORscribe_zh`) | 0.949 | 0.911 | 0.930 | 0.149 |
| **Gemini Transcribe 1(`GDtr1_auto`)** | 0.956 | 0.842 | **0.899** | **0.129** |
| **Gemini Transcribe 1(`GDtr1_zh`)** | 0.956 | 0.829 | **0.892** | 0.143 |
| Gemini 3.5 Flash 批次(`Gbat`) | 0.987 | 0.816 | 0.902 | 0.122 |
| Gemini 3.5 Transcribe(`GDtrans_zh`) | 0.930 | 0.797 | 0.864 | 0.155 |
| Cohere Transcribe 2(`ORcoh2_zh`) | 0.861 | 0.835 | 0.848 | 0.144 |
| Breeze ASR 25(`Xbrz_auto`) | 0.880 | 0.810 | 0.845 | — |

- Transcribe 1 − 3.5 Transcribe:`_zh` +0.029 [0.000, +0.111];`_auto` +0.196 [+0.019, +0.284](3.5 的 auto 有那格迴圈)
- − Scribe:`_zh` **−0.038 [−0.074, −0.024]**(M3 −0.082);`_auto` −0.013 [−0.037, +0.037](含 0)
- − Breeze:`_zh` +0.048 [0.000, +0.063];`_auto` +0.054 [+0.037, +0.058]
- − Gemini 3.5 Flash 批次:−0.010 [−0.148, +0.029](量不出差別)

**純中文(去標點 CER)**:Transcribe 1 **0.198**——與 Breeze 0.198 打平(逐窗 4 勝 4 負)、勝 Scribe 經 OR(6 勝 2 負)、勝 Cohere 2B(6 勝 1 負),
輸 Gemini 3.5 Flash 批次 0.160(0 勝 6 負)。

**字形**:`_zh`(`cmn-Hans-CN`)全簡體;`_auto` 簡繁各半(簡 1,323 / 繁 1,216 字)。verbatim 模式但**沒有「呃 / 嗯」**(Cohere 有約 130 個)。

## 14. 補跑:Gemini Transcribe 1 × exp1 日文導覽(2026-12-14,使用者「不留聯絡方式,改腳本後跑日文」)

**本節在任何 exp1 的 Transcribe 1 呼叫之前寫死並 commit**;偏離記在 §14.5。

### 14.1 音檔

`scripts/rebuild_exp1_audio.py` 與 `scripts/fetch.py` 的 User-Agent 拿掉聯絡 email(使用者決定;之前被本環境的隱私規則擋下)。
重建後:腳本自己的指紋(時長 + 各條件 RMS 4 位小數)30/30 相符,**而且 30 個條件檔的 sha256 與先前 arm 記錄的 `audio_sha256` 30/30 相同**
→ 與所有既有 exp1 arm 逐位元同一份音訊。

### 14.2 Arm(請求與 `GDtrans_*` 的 exp1 三格逐欄相同,只換模型)

| arm | 送出 |
|---|---|
| `GDtr1_auto` | 不送語言 |
| `GDtr1_ja` | `languageCodes: ["ja-JP"]` |
| `GDtr1_ja_kt` | 同上 + `customVocabulary` = 場景包 `corpus/dict/speechmatics_vocab.json[domain]` 全部(142 / 166 / 149 條,上限 1,000) |

6 段 × N0–N4。計分 `scripts/score.py`(67 個專名,`recall_tolerant`)。

### 14.3 比什麼(描述用;段群 bootstrap,6 群)

- **主比較**:`GDtr1_ja_kt` − `Cbplus`(SM **批次** + 完整詞表 + 假名,與產線同家同詞表;批次對批次)
- 另報:− `Cplus`(**產線**:SM 即時 + 詞表;批次 vs 即時,不同介面,只當參考)、− `GDtrans_ja_kt`(3.5,同請求配對)、
  − `Sbat_ja_full`(Scribe 直連 + 166 條)、− `Abat`(Gemini 3.5 Flash 批次,無詞表);以及詞表的槓桿 `GDtr1_ja_kt` − `GDtr1_ja`
- 吵雜條件 N3 單獨列
- 3.5 的失敗形狀(空輸出、迴圈)照 §13.3 同規則記

**對產品的意思(先寫好)**:產品要的是**即時**,本輪是批次,不換任何東西。
`GDtr1_ja_kt` − `Cbplus` 的 CI 下界 > 0 → 值得另開一輪量 `gemini-transcribe-live-1` 即時推流對 SM;
否則記錄現象,即時那輪的優先度不提高。

### 14.4 花費

exp1 30 檔 × 3 設定 = 2.19 小時 × ≈ $0.21/hr ≈ **$0.46**;保險絲沿用 §13.4(Gemini 累計 $3.20,目前 $1.42)。

### 14.5 偏離紀錄

1. 無。90 次全成功、0 缺格、0 重試;0 空輸出、0 迴圈(輸出 token / 音訊秒中位數 2.5,沒有超過 5 倍的檔);既有 exp1 arm 計分 0 變動(1,142 列)。花費 $0.40

### 14.6 結果(2026-12-14)

| arm | N0 | N1 | N2 | **N3** | N4 | **全部** |
|---|---|---|---|---|---|---|
| Gemini 3.5 Flash 批次,無詞表(`Abat`) | 0.940 | 0.896 | 0.836 | 0.567 | 0.896 | **0.827** |
| Scribe 直連 + 166 條(`Sbat_ja_full`) | 0.866 | 0.896 | 0.821 | **0.657** | 0.881 | **0.824** |
| Gemini 3.5 Transcribe + 詞表(`GDtrans_ja_kt`) | 0.896 | 0.910 | 0.776 | 0.567 | 0.881 | 0.806 |
| **Gemini Transcribe 1 + 詞表(`GDtr1_ja_kt`)** | 0.910 | 0.851 | 0.761 | 0.552 | 0.881 | **0.791** |
| SM 批次 + 詞表(`Cbplus`) | 0.866 | 0.836 | 0.821 | 0.597 | 0.836 | 0.791 |
| **產線** SM 即時 + 詞表(`Cplus`) | 0.836 | 0.836 | 0.806 | 0.627 | 0.851 | 0.791 |
| Gemini Transcribe 1(`GDtr1_auto`) | 0.836 | 0.866 | 0.687 | 0.493 | 0.791 | 0.734 |
| Gemini Transcribe 1(`GDtr1_ja`) | 0.851 | 0.806 | 0.687 | 0.403 | 0.821 | 0.713 |

配對差(6 段群 bootstrap):
- **主比較 `GDtr1_ja_kt` − `Cbplus`:0.000 [−0.059, +0.055]**(N3 −0.045 [−0.182, +0.110])→ 量不出差別
- − `Cplus`(產線,批次 vs 即時):0.000 [−0.056, +0.054](N3 −0.075)
- − `GDtrans_ja_kt`(3.5 同請求):−0.015 [−0.065, +0.035] → 帶詞表時**沒有比 3.5 好**
- 不帶詞表時比 3.5 好:`_ja` +0.030 [+0.003, +0.054];`_auto` +0.102 [+0.039, +0.161](3.5 的 auto 有兩格空輸出)
- 詞表槓桿 `GDtr1_ja_kt` − `GDtr1_ja`:**+0.078 [+0.031, +0.145]**(N3 +0.149)
- − `Sbat_ja_full`:−0.033 [−0.090, +0.032](N3 −0.105);− `Abat`:−0.036 [−0.077, +0.015]

**照 §14.3 先寫好的那一條**:主比較 CI 下界 ≤ 0 → **不提高** `gemini-transcribe-live-1` 即時那一輪的優先度;產品不動。
附帶現象:日文專名上,**沒有詞表的通用 LLM(`Abat` 0.827)仍高於帶詞表的專用轉寫模型**(Transcribe 1 0.791)。
