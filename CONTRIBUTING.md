# 參與貢獻

謝謝你願意讓這張地圖更完整。任何創業者、讀者、創業講師與顧問都可以參與，不需要會寫程式。

1. **推薦一項創業資源**：[開推薦表單](https://github.com/iamvista/awesome-startup-map-tw/issues/new?template=recommend-resource.yml)，附上網址與一句話說明它解決什麼生意上的問題。
2. **創業講師、顧問與創業者加入收錄**：看[加入收錄作者](JOIN.md)。
3. **回報失效連結或錯字**：[開 issue](https://github.com/iamvista/awesome-startup-map-tw/issues/new)，或直接開 PR。
4. **不使用 GitHub**：到 https://www.vista.tw/contact 寫信寄來同樣的資料。

## 收錄標準

- 主旨是教人怎麼想清楚、怎麼驗證、怎麼賺錢、怎麼經營一門生意，說得出能解決什麼創業問題。
- 以繁體中文為主，或對臺灣創業者特別有用。
- 免費資源要不用付費、不用登入就看得到實質內容。
- 書、付費課程與付費社群可以列，但只放在各站末尾的「付費延伸」與 [PRODUCTS.md](PRODUCTS.md)，所有作者（包括維護者）規則相同。
- 不收以「保證獲利」「躺著賺」「被動收入月入百萬」為賣點的資源，也不收投資標的推薦、加盟招商與傳直銷。

我們不依交情決定收誰：符合標準就收。

## 資料格式

想直接開 PR 的話，資料都在 `data/`，改完跑一次建置：

```bash
npm ci
node scripts/build.mjs
node scripts/lint-zh.mjs
```

`data/resources.json`：一項資源一筆。

```json
{
  "id": "kebab-case-id",
  "kind": "article",
  "title": "標題",
  "url": "https://完整網址",
  "date": "2026-12-01",
  "creator": "作者 slug，對應 data/creators.json",
  "stations": ["model"],
  "roles": ["freelancer", "expert"],
  "takeaway": "一句話說明它能幫讀者解決什麼創業問題，40 字內",
  "featured": false,
  "paid": false
}
```

- `kind`：`article`（文章與電子報）、`video`（影片與 Podcast，另加 `videoKind`：`interview`／`talk`／`podcast`／`own`，以及 `channel`）、`slides`（簡報）、`tool`（工具）、`handbook`（免費手冊）、`course`（課程）、`community`（社群與會員方案）、`book`（書，另加 `publisher`，一律 `paid: true`）。
- `stations`：`mindset`、`idea`、`validate`、`model`、`brand`、`sales`、`knowledge`、`ai`、`ops`、`growth`，第一個是主站。
- `roles`：`employee`、`freelancer`、`expert`、`owner`、`founder`。

`stations/`、`roles/`、`creators/`、`ARTICLES.md`、`VIDEOS.md`、`PRODUCTS.md`、`BOOKS.md`、`CREATORS.md`、`zh-CN/` 都是產生檔，不要手改；`en/`、`ja/` 除了 CONTRIBUTING、JOIN、MAINTAINER 三份手寫譯文，其餘也是產生檔。

## 多語版本

- **简体中文**：由繁中以 OpenCC 自動轉換，不必另外翻譯。
- **English、日本語**：譯文在 `i18n/curated.<lang>.json`（站、身分、作者、書）與 `i18n/resources.<lang>.json`（以資源 id 對應，含 title 與 takeaway），README 範本在 `i18n/README.<lang>.md`。新增資源後補上英日譯文；缺譯文時 build 只警告，先以中文代替。vista.tw 文章的英日標題沿用官網譯文，連結自動改成 `/en/blog/`、`/ja/blog/`。

## 維護者：定期補新文章

`npm run candidates` 會掃 vista.tw 原始碼（預設路徑 `../vista-official-site`），列出帶創業相關標籤、地圖還沒收的新文章。逐篇判斷後：要收的加進 `data/resources.json`，不收的把 slug 與理由寫進 `data/candidates-ignore.json`，下次就不會再列出。加 `--all` 可列出所有未收文章。

每週一 GitHub Actions 會掃一次全部連結，發現失效連結時自動開一張標籤為 `link-check` 的 issue。

## 用字

CI 會檢查：用「臺」不用「台」、用「批次」不用「批量」、中文段落用全形標點、不用單線破折號、不用「神器」「秒殺」「躺著賺」這類誇大用語。
