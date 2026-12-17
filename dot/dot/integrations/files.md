---
description: Drop a CSV or Excel file into Dot and query it like a table.
---

# CSV & Excel Files

Not everything worth analyzing lives in a database. Board exports, vendor reports, one-off extracts, the spreadsheet finance mails around — drop them into Dot and ask your questions, without waiting for anyone to load them into the warehouse first.

There are two ways to use files, depending on how long they should live.

## Attach a file to a chat

Click the paperclip to attach a file to your question in the web app. Dot reads it, profiles the columns, and analyzes it in place. This suits one-off questions where the file *is* the dataset.

CSV, Excel and OpenDocument files work, and so do PDFs, text, images and ZIP archives. Each file can be up to 100 MB, with up to 500 MB per chat.

## Upload as a lasting table

For files the whole team should query repeatedly, an admin can upload them in **Settings → Connections**: click **Upload file** under **Databases**, then drop the files or click to choose them. The file becomes a table in your Model like any other source: Dot detects column names and types automatically, you can add descriptions and relationships, and everyone who can see new tables can ask questions against it.

Each sheet with data becomes its own table. Uploading a file with the same name again replaces its tables.

Supported formats: `.csv`, `.xlsx`, `.xls` and `.ods`. Each file can be up to 100 MB.

{% hint style="info" %}
Files are a great on-ramp, not a governance strategy. When a spreadsheet becomes a system of record, move it to a governed source — or connect it as a [Google Sheet](databases/google-sheets.md) so at least everyone reads the same live version.
{% endhint %}
