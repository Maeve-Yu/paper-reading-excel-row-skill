# Design Notes

## Why not upload Excel every time?

Long-term Excel files grow larger over time. Uploading the full workbook for every paper creates several issues:

- Slow upload and parsing
- Version confusion
- Higher probability of misreading large sheets
- Repeated download-save operations

## V1.1 Design Choice

This Skill uses a one-row append strategy:

- AI reads only the paper.
- AI outputs one structured TSV row.
- User pastes that row into the next empty Excel row.
- User manually fills personal workflow fields: `重要度`、`是否已读`、`来源`、`阅读方式`.

## Why use `【用户填写】` instead of blank cells?

Blank leading cells and adjacent delimiters can behave inconsistently across chat platforms and spreadsheet programs. A visible placeholder is more stable and reminds the user which fields need manual completion.

## Why provide a Pipe fallback?

Some platforms may convert tab characters into spaces when copying from the chat window, causing Excel to paste the whole TSV row into one cell. A pipe-delimited backup row is easier to split manually in Excel by using:

`数据 → 分列 → 分隔符号 → 其他：|`

## Future Versions

- V2.0: JSON output + local Python script to append to Excel automatically.
- V3.0: Google Sheets / Notion / SQLite integration.
