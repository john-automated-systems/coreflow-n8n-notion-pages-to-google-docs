# Notion subpages to Google Docs (n8n template)

An n8n workflow that turns every subpage of a Notion page into its own Google Doc.

## Who it's for

People who keep notes, transcripts or lessons as subpages in Notion and want each one as a Google Doc to share, search or feed to another tool.

## What it does

- Lists every subpage inside one Notion parent page.
- Collects each subpage's sections and the text inside them, in the same order as in Notion.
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

- Only text is copied. Images, tables and formatting are not, and headings are plain lines that start with `##`.
- It reads the sections of each subpage and the text directly inside them. Anything nested deeper is not exported.
- A subpage with no readable text still gets a doc, with the line "(No text found on this page)".
- Every run creates new docs, so running it twice gives you duplicates.
- If a service fails, the run stops and shows as failed in n8n's Executions list. Docs created before that stay in Drive.

## Requirements

- n8n (import-tested on version 2.22)
- A Notion integration
- A Google account with Google Docs and Drive access

The template contains no credentials, page IDs or folder IDs.

The export logic was tested on sample data, with the Notion and Google steps simulated.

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

Αντιγράφεται μόνο κείμενο, όχι εικόνες ή πίνακες. Κάθε εκτέλεση φτιάχνει νέα αρχεία.
