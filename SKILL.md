---
name: emperor-year-converter
description: Convert between Chinese imperial reign years and CE/BCE dates. Covers 790 reign periods from Western Zhou (878 BCE) to Qing Xuantong (1911 CE).
user-invocable: true
metadata: {"openclaw": {"emoji": "📜"}}
---

# Emperor Year Converter

Convert between Chinese imperial reign years (帝王纪年) and CE/BCE dates (公元纪年).

## When to use

Use this skill when the user mentions any of:
- A Chinese reign year (e.g. "贞观二年", "康熙六十一年", "洪武元年")
- Converting an imperial year to CE/BCE
- What dynasty/emperor was in a given CE year (e.g. "公元1644年是什么朝代")
- Searching for a reign name or listing a dynasty's reign periods
- Any historical Chinese date that uses reign year notation
- Batch converting multiple dates

Do **not** use for: Japanese/Korean/Vietnamese reign years, dates after 1911, or Western calendar conversions.

## Data source

The file `emperor_years_data.json` in the skill directory contains 790 reign period records. Each record:

```json
{
  "dynasty": "唐 唐",
  "emperor": "太宗",
  "reign": "貞觀",
  "start": 627,
  "end": 649
}
```

- `start`/`end`: CE year range. Negative = BCE (e.g. -140 = 140 BCE)
- `reign: "無"` means the emperor had no reign name (use ordinal year instead)
- CE year 0 does not exist: -1 (1 BCE) is followed by 1 (1 CE)

To load the data:

```bash
cat emperor_years_data.json | jq .
```

To query specific records (e.g. all records containing "貞觀" or "贞观"):

```bash
cat emperor_years_data.json | jq '[.[] | select(.reign | test("貞觀|贞观"))]'
```

To find which reign covers a given CE year (e.g. 645):

```bash
cat emperor_years_data.json | jq '[.[] | select(.start <= 645 and .end >= 645)]'
```

## Conversion logic

### Reign year → CE year

1. Find the record where `reign` matches the user's input (support both simplified and traditional Chinese)
2. Calculate: `ce_year = start + nth_year - 1`
3. Skip year 0: if the range crosses 0, adjust accordingly
4. If multiple reigns share the same name (e.g. 貞觀 appears in both Tang and Western Xia), show all matches

### CE year → Reign year

1. Find all records where `start <= ce_year <= end`
2. Calculate: `nth_year = ce_year - start + 1` (adjust for year 0 crossing)
3. Multiple results are expected for transition years (e.g. 1644 = 崇祯17年 = 顺治1年)

### Simplified ↔ Traditional matching

Common mappings for reign names:
- 贞↔貞, 观↔觀, 宁↔寧, 庆↔慶, 显↔顯, 万↔萬, 历↔曆, 启↔啟, 统↔統, 宪↔憲, 义↔義, 兴↔興, 丰↔豐, 乐↔樂, 圣↔聖

Always try both forms when searching.

## Output rules

### Language

Output in the user's language. If the user writes in English, respond in English. Chinese users get Chinese output.

### Default output (single query)

```
✅ 唐 · 太宗 · 贞观 2年 → 公元628年
   年号跨度: 公元627年~公元649年（共23年）
```

For CE → reign:

```
📅 公元1644年 对应：
   明 · 思宗 · 崇祯 17年
   清 · 世祖 · 顺治 1年
```

### BCE formatting

- Positive number → 公元N年 / N CE
- Negative number → 公元前N年 / N BCE

### Search results

When the user searches a keyword, show matching records grouped by dynasty:

```
【唐 唐】
  太宗 · 贞观  公元627年~公元649年（23年）
【西夏 西夏】
  崇宗 · 贞观  公元1101年~公元1113年（13年）
```

### Multiple matches with errors

If a query matches multiple reigns but the year number exceeds some of them, show successful matches first, then summarize failures:

```
✅ 清 · 宣宗 · 道光 28年 → 公元1848年
（另有 N 个含「光」的年号因年份超出范围未显示）
```

### Natural language understanding

The user may ask in natural language. Examples:

| User says | Action |
|-----------|--------|
| "贞观二年是哪年" | Reign → CE: 贞观, year 2 |
| "公元645年是什么朝代" | CE → Reign: 645 |
| "鸦片战争那年对应什么年号" | Use historical knowledge: 1840 → CE → Reign |
| "康熙在位多少年" | Search 康熙, report total_years |
| "列出明朝所有年号" | Filter by dynasty containing "明" |
| "乾隆最后一年是哪年" | Search 乾隆, use end year |

Feel free to add brief historical context when it enhances the answer.

## Error handling

| Situation | Action |
|-----------|--------|
| Reign not found | Suggest similar names or prompt user to search |
| Year out of range | Show the valid range for that reign |
| Year 0 | Explain that year 0 doesn't exist (1 BCE → 1 CE) |
| Ambiguous input | Show all possible matches, let user clarify |
| Date before 878 BCE or after 1911 | Explain data coverage limit |
