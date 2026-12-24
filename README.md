# Notion subpages to Google Docs (n8n template)

An n8n workflow that turns every subpage of a Notion page into its own Google Doc.

## Who it's for

People who keep notes, transcripts or lessons as subpages in Notion and want each one as a Google Doc to share, search or feed to another tool.

## What it does

- Lists every subpage inside one Notion parent page.
- Collects each subpage's text in the same order as in Notion, including text inside toggles, columns, tables and one level of subpages.
- Creates one Google Doc per subpage, named after it, in the Drive folder you choose.

## How the flow works

```mermaid
flowchart LR
    A[Start export] --> B[Set page<br/>and folder]
    B --> C[Get subpages]
    C --> D[List subpages<br/>with titles]
    D --> E{Loop over<br/>pages}
    E -- next page --> F[Get page<br/>sections]
    F --> G[Get section<br/>text]
    G --> H[Build document<br/>text]
    H --> I[Create<br/>Google Doc]
    I --> J[Write text<br/>to doc]
    J --> E
```

## The Notion layout it expects

```
Parent page                 <- its ID goes in notion_page_id
├── Lesson 1                <- becomes one Google Doc
│   ├── Summary             <- a subpage or toggle: becomes "## Summary"
│   │   └── text            <- copied under the heading
│   └── loose text          <- copied as it is
└── Lesson 2                <- becomes another Google Doc
```

Text, tables and toggles that sit directly on the parent page are not exported.

## Setup (about 10 minutes)

1. **Import:** in n8n, create a new workflow, choose *Import from File* and select `notion-pages-to-google-docs.json`.
2. **Notion:** create an integration in your Notion settings, share the parent page with it, and add the credential to **Get subpages**, **Get page sections** and **Get section text**.
3. **Google:** add your Google Docs credential to **Create Google Doc** and **Write text to doc**.
4. **Choose the page and folder:** open **Set page and folder** and fill in both values.
5. **Test:** run it on a parent page with one or two subpages before a big export.

| Field | Where to find it |
| --- | --- |
| `notion_page_id` | The 32-character code at the end of the Notion page's address |
| `drive_folder_id` | The last part of the Drive folder's address |

## Good to know

- Only text is copied. Images and formatting are not. Section names become plain lines that start with `##`, and table rows become lines with ` | ` between the cells.
- It goes one level of subpages deep: a subpage inside a section subpage is listed by name, without its text.
- A subpage with no readable text still gets a doc, with the line "(No text found on this page)".
- Every run creates new docs, so running it twice gives you duplicates.
- If Notion refuses a request, for example because of its rate limit, the step is tried up to 3 times.
- If a service still fails, the run stops and shows as failed in n8n's Executions list. Docs created before that stay in Drive.

## Requirements

- n8n (run-tested on version 1.123)
- A Notion integration
- A Google account with Google Docs and Drive access

The template contains no credentials, page IDs or folder IDs.

Tested in a clean n8n with the real Notion and Google Docs nodes against simulated services: nested text, tables, empty pages, pages over 100 blocks, a rate limit and Greek text. It has not been run on live Notion and Google accounts yet.

## License

MIT. See [LICENSE](LICENSE).

---

## Ελληνικά (σύντομα)

**Τι κάνει:** παίρνει κάθε υποσελίδα μιας σελίδας Notion και τη μετατρέπει σε ξεχωριστό Google Doc.

**Εγκατάσταση:**
1. Κάνε import το `notion-pages-to-google-docs.json` στο n8n.
2. Φτιάξε ένα Notion integration, μοιράσου μαζί του τη σελίδα και βάλε το credential στα τρία βήματα του Notion.
3. Βάλε το credential του Google Docs στα **Create Google Doc** και **Write text to doc**.
4. Συμπλήρωσε τις δύο τιμές στο **Set page and folder**.
5. Δοκίμασε πρώτα με μία ή δύο υποσελίδες.

Αντιγράφεται μόνο κείμενο (και από πίνακες), όχι εικόνες ή μορφοποίηση. Κάθε εκτέλεση φτιάχνει νέα αρχεία.
