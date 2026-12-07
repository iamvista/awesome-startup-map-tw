# Contributing

Thank you for helping make this map more complete. Any founder, reader, startup teacher or consultant can take part, and no coding is required.

1. **Recommend a startup resource**: [open the recommendation form](https://github.com/iamvista/awesome-startup-map-tw/issues/new?template=recommend-resource.yml) and give the URL plus a sentence on which business problem it solves. (The form itself is in Chinese; English submissions are fine.)
2. **Startup teachers, consultants and founders, join the map**: see [Join as a Listed Author](JOIN.md).
3. **Report a broken link or typo**: [open an issue](https://github.com/iamvista/awesome-startup-map-tw/issues/new), or send a pull request directly.
4. **Not on GitHub?** Send the same information via https://www.vista.tw/contact .

The map is maintained in Traditional Chinese, and the English pages are translated from it.

## Inclusion criteria

- The resource teaches how to think a business through, validate it, earn money from it or run it, and you can say which startup problem it solves.
- Mainly in Traditional Chinese, or especially useful to founders in Taiwan.
- Free resources must show substantial content without payment or login.
- Books, paid courses and paid communities may be listed, but only in the "Paid extras" at the end of each station and in [PRODUCTS.md](PRODUCTS.md), with the same rules for every author, the maintainer included.
- We don't include resources whose selling point is "guaranteed profit", "earning while you lie down" or "passive income of a million a month". We also don't include investment picks, franchise recruitment or multi-level marketing.

We don't decide whom to include based on personal connections: if a resource meets the criteria, it goes in.

## Data format

If you want to send a pull request directly, all data lives in `data/`. After editing, run the build once:

```bash
npm ci
node scripts/build.mjs
node scripts/lint-zh.mjs
```

`data/resources.json`: one entry per resource.

```json
{
  "id": "kebab-case-id",
  "kind": "article",
  "title": "Title",
  "url": "https://full-url",
  "date": "2026-12-01",
  "creator": "author slug, matching data/creators.json",
  "stations": ["model"],
  "roles": ["freelancer", "expert"],
  "takeaway": "One sentence on which startup problem it helps the reader solve, within 40 Chinese characters",
  "featured": false,
  "paid": false
}
```

- `kind`: `article` (articles and newsletters), `video` (videos and podcasts; also add `videoKind`: `interview`, `talk`, `podcast` or `own`, plus `channel`), `slides`, `tool`, `handbook` (free handbook), `course`, `community` (communities and membership plans), `book` (also add `publisher`; always `paid: true`).
- `stations`: `mindset`, `idea`, `validate`, `model`, `brand`, `sales`, `knowledge`, `ai`, `ops`, `growth`; the first one is the main station.
- `roles`: `employee`, `freelancer`, `expert`, `owner`, `founder`.

`stations/`, `roles/`, `creators/`, `ARTICLES.md`, `VIDEOS.md`, `PRODUCTS.md`, `BOOKS.md`, `CREATORS.md` and `zh-CN/` are generated files; don't edit them by hand. The same goes for everything under `en/` and `ja/`, except the hand-translated `CONTRIBUTING.md`, `JOIN.md` and `MAINTAINER.md`.

## Translations

- **Simplified Chinese** is converted automatically from Traditional Chinese with OpenCC.
- **English and Japanese** translations live in `i18n/curated.<lang>.json` (stations, roles, authors, books) and `i18n/resources.<lang>.json` (keyed by resource id, with `title` and `takeaway`). The README templates are `i18n/README.<lang>.md`. After adding a resource, add its English and Japanese translations. When a translation is missing, the build only warns and shows the Chinese text for now. Titles of vista.tw articles reuse the site's own English and Japanese translations, and links switch to `/en/blog/` and `/ja/blog/` automatically.

## Maintainers: adding new articles regularly

`npm run candidates` scans the vista.tw source (default path `../vista-official-site`) and lists new articles that carry startup-related tags but are not on the map yet. Review them one by one: add the ones to include to `data/resources.json`, and write the slug and reason of the ones to skip into `data/candidates-ignore.json`, so they are not listed again. Add `--all` to list every article that is not yet included.

Every Monday, GitHub Actions checks all the links, and when it finds a broken one it opens an issue labeled `link-check`.

## Wording

CI checks the Chinese data: it requires 臺 rather than 台, 批次 rather than 批量, full-width punctuation in Chinese paragraphs, no single-line dashes, and no exaggerated terms such as 神器, 秒殺 or 躺著賺.
