# Comment Export Schema (CSV, Native XLSX & JSON)

When exporting public TikTok comments with the [TikExporter Comment Exporter](https://tikexporter.com/tiktok-comment-exporter), every record preserves thread hierarchy and 64-bit identifier integrity.

## Why Native `.xlsx` Matters for 19-Digit IDs

TikTok assigns 19-digit Snowflake IDs to `comment_id`, `parent_id`, and `user_id`. Standard Microsoft Excel floating-point cells hold only 15 significant digits. Opening a plain CSV directly in Excel silently truncates the last four digits, making parent-child reply joins impossible.

TikExporter writes native OOXML `.xlsx` workbooks with explicit text format (`@`) on all identifier columns so double-clicking the file in Excel preserves all 19 digits verbatim.

## Column Reference

| Field | Type | Excel Cell Format | Description |
|---|---|---|---|
| `comment_id` | 19-digit string | `@` (Text) | Unique identifier of the public comment or reply |
| `parent_id` | 19-digit string | `@` (Text) | `"0"` for top-level comments; parent `comment_id` for replies |
| `user_id` | 19-digit string | `@` (Text) | Public numeric author identifier |
| `username` | string | General | Public TikTok handle (`@handle`) |
| `text` | UTF-8 string | General | Raw comment body with emoji & multilingual preservation |
| `likes` | integer | Number | Public like count at capture time |
| `reply_count` | integer | Number | Number of nested replies |
| `created_at` | ISO-8601 UTC | Text / Date | Timestamp of publication |

## Verifiable Output Files

Download the live 50-comment `@nasa` verification files directly:

- [sample-comments.xlsx](https://tikexporter.com/sample-comments.xlsx)
- [sample-comments.csv](https://tikexporter.com/sample-comments.csv)
- [sample-comments.json](https://tikexporter.com/sample-comments.json)

See [How It Works](https://tikexporter.com/how-it-works) for extraction verification notes, or inspect threads interactively in the [TikTok Comment Viewer](https://tikexporter.com/tiktok-comment-viewer).
