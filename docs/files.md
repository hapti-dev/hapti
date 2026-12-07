# Files

> Source: [https://hapti.dev/docs/files](https://hapti.dev/docs/files). This copy is updated at each release.

> Give Hapti tasks documents to read or upload, such as screenshots, scans and PDFs, and download the documents a site gave during a task.

## Files the agent reads or uploads

Give `files` with the task. The agent uses them in two ways:

- **It reads them**: a screenshot of an email, a photo of a letter, a scanned form, a PDF or a text file. It looks at them and types the values they hold on the site, so you do not have to turn them into `data` first. Name them clearly in the goal, for example "with the details of the insurer's email screenshot".
- **It uploads them** when the site asks for documents, such as an identity card, a proof of address or an invoice.

Each file has a `name` and either its content in `base64`, or an https `url` where Hapti fetches it.

```json
{
  "url": "https://portal.example.com/apply",
  "goal": "Submit the application with the documents.",
  "files": [
    { "name": "passport.pdf", "url": "https://files.example.com/signed/abc" },
    { "name": "proof-of-address.jpg", "base64": "/9j/4AAQSkZJRg..." }
  ]
}
```

Up to 20 files, 50 MB each and 100 MB in all. Two files cannot share a name. A file given in `base64` can be read back with `GET /v1/tasks/{id}/inputs/{name}`; the console shows them on the task page. In the console, files are added on the playground by dropping them, choosing them or pasting a screenshot.

## Files the task gives back

A task gives back every document it got for the person:

- **Documents the site let it download**: invoices, receipts, certificates, exports.
- **Documents it kept from a page**: a PDF or an image that opens in a tab instead of downloading is kept as it is, and a page the site only offers to print, such as a booking receipt, is printed to PDF.
- **Files it made when the goal asks for one**: a CSV or a text file of values it read on the site, never invented ones.

Once the task has ended, they are listed in `task.files`, in the `task.succeeded` and `task.failed` webhooks, and at `GET /v1/tasks/{id}/files`:

```json
{
  "object": "list",
  "data": [
    {
      "name": "ticket-de-caisse.pdf",
      "size": 48213,
      "content_type": "application/pdf",
      "url": "/v1/tasks/tsk_.../files/ticket-de-caisse.pdf",
      "download_url": "https://api.hapti.dev/v1/files/tsk_.../1765360800/kQ.../ticket-de-caisse.pdf",
      "download_expires_at": "2026-12-08T10:00:00.000Z"
    },
    {
      "name": "ticket-de-caisse-2.pdf",
      "size": 47990,
      "content_type": "application/pdf",
      "url": "/v1/tasks/tsk_.../files/ticket-de-caisse-2.pdf",
      "download_url": "https://api.hapti.dev/v1/files/tsk_.../1765360800/Zp.../ticket-de-caisse-2.pdf",
      "download_expires_at": "2026-12-08T10:00:00.000Z"
    }
  ]
}
```

Names are unique within a task. When a site gives five documents with the same name, you get `ticket-de-caisse.pdf`, `ticket-de-caisse-2.pdf` and so on, never one file in place of five. Names hold only letters, digits, `.`, `_` and `-`: `Facture n°12 été.pdf` becomes `Facture-n-12-ete.pdf`.

### Download with your key

One file, or all of them in one zip:

```bash
curl -OJ https://api.hapti.dev/v1/tasks/tsk_.../files/ticket-de-caisse.pdf \
  -H "Authorization: Bearer $HAPTI_API_KEY"

curl -OJ https://api.hapti.dev/v1/tasks/tsk_.../files.zip \
  -H "Authorization: Bearer $HAPTI_API_KEY"
```

Add `?inline=1` to show a file in the browser instead of downloading it.

With the SDKs, `saveFiles` writes every file to a folder in one call:

```js
const task = await hapti.tasks.run({ url: 'https://shop.example.com', goal: 'Download my receipts of November' });
const paths = await hapti.tasks.saveFiles(task.id, './receipts');
const zip = await hapti.tasks.filesZip(task.id);
```

```python
task = hapti.tasks.run({"url": "https://shop.example.com", "goal": "Download my receipts of November"})
paths = hapti.tasks.save_files(task["id"], "./receipts")
zip_bytes = hapti.tasks.files_zip(task["id"])
```

### Give a link to a person

`download_url` works without a key, so never put your key in a web page or a mobile app: give the person this link, put it in an `<a href>` or an `<img src>`, or `fetch` it from any website. It is valid for 24 hours. When it has expired the server answers `410`; read the task again for a fresh one.

```html
<a href="https://api.hapti.dev/v1/files/tsk_.../1765360800/kQ.../ticket-de-caisse.pdf">Download your receipt</a>
```

Over [MCP](agents.md), the `get_task_files` tool gives an agent the content of each file, so it can read the receipt, and the `download_url` to give the person.

### How long files are kept

Files are kept with the proof of the task, 90 days, and only your organisation can read them with its key. Deleting the proof deletes the files, and their links stop working.
