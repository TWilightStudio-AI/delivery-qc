[English](README.md) | 繁體中文

# delivery-qc

## 推廣重點 ／ Why & Highlights

> **在客戶發現之前，先抓出壞掉的輸出檔。**<br>
> **Catch the broken export before your client does.**

中途解不開、響度不對、畫面凍住、空字幕軌，漏掉一次就很貴。<br>
Half-decodable files, wrong loudness, frozen frames and empty subtitle tracks are expensive to miss.

- **整支解碼，不只看檔頭**<br>Full decode pass, not just a header read
- **響度、黑畫面／凍格、編碼與規格比對**<br>Loudness, black/freeze, codec and spec checks
- **唯讀、JSON＋Markdown 報告、CI 結束碼**<br>Read-only, JSON + Markdown reports, CI exit codes

## 快速上手

```bash
git clone https://github.com/TWilightStudio-AI/delivery-qc.git
cd delivery-qc
python delivery_qc.py --scan-root /path/to/exports --out-dir ./reports
```

需要 Python 3.10+ 標準函式庫，`PATH` 上有 `ffmpeg` 與 `ffprobe`。

---

## 完整說明

對完成的 MP4 與 MOV 做交件前唯讀品檢，輸出 JSON 與 Markdown 報告，結束碼適合接 CI。

## 做什麼／為什麼

影片送出去之前有一小串檢查：便宜好查、漏掉很貴——檔案解不開、響度偏離目標、混進黑畫面或凍格、編碼不是交件規格要的、字幕軌存在但是空的。`delivery_qc.py` 一趟檢查一個或多個檔案，寫出可附在交件上或拿來卡流程的報告。

工具對媒體完全唯讀，絕不寫入輸入路徑裡或旁邊；只會在 `--out-dir` 建立兩份報告。

每個檔案的檢查項目：

- **中繼資料**——長度、解析度、影音編碼、串流是否存在。
- **解碼檢查**——用 `ffmpeg` 把對應的影音串流解碼到 null muxer，中段結構損壞也抓得到，而不是只信檔頭。
- **響度**——以 `ebur128` 濾鏡取整體 LUFS 與響度範圍。取不到整體值時退回 `volumedetect` 的平均／最大 dBFS，並在報告記錄原因。
- **畫面異常**——`blackdetect` 與 `freezedetect`，各段長度和規格上限比較。
- **字幕**——字幕串流是否存在；有字幕且有 `ffprobe` 時檢查基本封包時間。
- **容器／編碼合規**——`.mp4` 與 `.mov` 各有允許清單，可由規格檔覆寫。
- **規格比對**——選填的預期長度（含容差）、預期解析度與 LUFS 範圍。

## 環境需求

- Python 3.10 以上。只用標準函式庫，沒有第三方套件。
- `PATH` 上的 `ffmpeg`（解碼、響度、畫面檢查）。
- `PATH` 上的 `ffprobe`（結構化中繼資料與字幕封包時間）。缺 `ffprobe` 時會盡量在 `ffmpeg` 旁找，再不行就解析 `ffmpeg -i` 的 stderr 取得長度、串流、編碼與解析度；需要封包資料的檢查降級為警告，不讓整次失敗。

## 安裝

不需要安裝步驟，clone 後直接跑腳本：

```
git clone https://github.com/TWilightStudio-AI/delivery-qc.git
cd delivery-qc
python delivery_qc.py --help
```

## 用法

檢查指定檔案：

```
python delivery_qc.py finished.mp4 finished.mov --out-dir ./reports
```

遞迴掃描資料夾內的 `.mp4` 與 `.mov`：

```
python delivery_qc.py --scan-root /path/to/project --out-dir ./reports
```

套用交件規格：

```
python delivery_qc.py finished.mp4 --out-dir ./reports --spec examples/delivery_spec.json
```

完整參數：

| 參數 | 預設 | 意思 |
| --- | --- | --- |
| `inputs`（位置參數） | — | 一個或多個 MP4/MOV 檔，或要遞迴掃描的目錄。 |
| `--scan-root PATH` | — | 遞迴掃描此根目錄的 `.mp4` 與 `.mov`，可和位置參數併用。 |
| `--out-dir PATH` | `delivery_qc_reports` | 兩份報告的輸出目錄，不存在會建立。 |
| `--spec PATH` | — | JSON 交件規格；鍵值覆蓋內建預設。 |
| `--timeout SECONDS` | `900` | 每次呼叫 `ffmpeg`／`ffprobe` 的逾時。 |
| `--fail-on {fail,warn,never}` | `fail` | 控制程序結束碼（見下）。 |

### 規格檔

每個鍵都是選填，省略的沿用內建預設。見 `examples/delivery_spec.json`：

```json
{
  "expected_duration_sec": 42.0,
  "duration_tolerance_sec": 0.5,
  "width": 1920,
  "height": 1080,
  "require_audio": true,
  "lufs_min": -24.0,
  "lufs_max": -14.0,
  "max_black_segment_sec": 3.0,
  "max_freeze_segment_sec": 3.0,
  "mp4_video_codecs": ["h264", "hevc"],
  "mp4_audio_codecs": ["aac", "alac", "mp3"],
  "mov_video_codecs": ["h264", "hevc", "prores"],
  "mov_audio_codecs": ["aac", "alac", "pcm_s16le", "pcm_s24le", "pcm_s32le"]
}
```

內建預設另含 `allowed_extensions`（`.mp4`、`.mov`）、`black_detect_min_duration_sec`（`0.5`）與 `freeze_detect_min_duration_sec`（`2.0`）。

## 輸出

每次執行在 `--out-dir` 寫兩個帶時間戳的檔案：

- `delivery_qc_YYYYMMDD_HHMMSS.json`——完整機器可讀報告：執行資訊、找到哪些工具、實際使用的規格、每個檔案各項檢查的原始結果與問題清單，以及 `pass`／`warn`／`fail` 統計。
- `delivery_qc_YYYYMMDD_HHMMSS.md`——同一次執行的可讀摘要。

兩個路徑會連同摘要行印到 stdout，例如 `Summary: pass=3 warn=1 fail=0`。

結束碼由 `--fail-on` 控制：

- `--fail-on fail`（預設）：沒有檔案失敗回 `0`，至少一個失敗回 `2`。警告不影響結束碼。
- `--fail-on warn`：至少一個檔案有警告或失敗回 `1`，否則 `0`。
- `--fail-on never`：一律 `0`，批次腳本不會中斷、報告照樣產生。

未處理的錯誤（找不到輸入、規格讀不了）會在 stderr 印 `delivery_qc error: ...` 並回 `2`。

## 已知限制

- 實質檢查全靠 `ffmpeg`。`ffmpeg` 與 `ffprobe` 都沒有時仍會寫報告並帶執行層級的 `tool_warning`，但每個檔案的 `probe` 檢查都標 `fail`——所以沒裝 ffmpeg 的 CI 在預設 `--fail-on fail` 下會回 `2`，不會默默通過。
- 沒有 `ffprobe` 時中繼資料來自解析 `ffmpeg -i` 的 stderr，屬盡力而為：能取得長度、解析度與編碼名，字幕封包時間等封包層級檢查無法進行並列為警告。
- 只認 `.mp4` 與 `.mov`。其他容器 `--scan-root` 找不到，編碼清單也不涵蓋。
- `freezedetect` 與 `blackdetect` 是固定門檻的啟發式（黑畫面 `pic_th=0.98`、凍格 `n=-60dB`）。刻意的黑畫面或本來就靜止的鏡頭也會被回報；用最短長度參數調低敏感度。
- 響度是整支節目量測，沒有 true-peak 限幅檢查，也沒有分段或對白閘控量測。
- 長檔案執行時間倍增：解碼、響度、異常三趟各讀一次。`--timeout` 是每個指令的上限，不是整次執行。

## 授權

MIT，見 [LICENSE](LICENSE)。
