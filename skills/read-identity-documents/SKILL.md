---
name: read-identity-documents
description: Read a passport, national ID card or driver's licence from an image with the doc.cheap MCP server. Use it when someone shares a photo or scan of an identity document and wants it read, transcribed or checked against what they claim (a name, a document number, a date of birth, an expiry date), or asks about MRZ lines, check digits or doc.cheap field names and error codes.
---

# Read identity documents with doc.cheap

This plugin connects the doc.cheap MCP server at `https://mcp.doc.cheap/mcp`.
It reads what is printed on a passport, a national ID card or a driver's licence
and returns it as structured JSON. It reads a document; it does not decide who
a person is.

## Which tool, when

- **`scan_document`** – the user hands over a document image and wants it read,
  transcribed or checked. Send the image as `image_base64` (a data: URL is also
  accepted) or as `image_url` (an https address the server can fetch, 25 MB at
  most). Optional: `expect_country` (ISO 3166-1 alpha-3), `return_portrait`,
  `retain_hours`, `reference` and `idempotency_key`. When you may need to retry
  a call, send an `idempotency_key`: a repeat with the same key returns the
  first result instead of scanning, and charging, a second time.
- **`check_balance`** – before working through a batch of documents, or when a
  scan is refused for lack of credit. It takes no arguments.
- **`search_docs`** – before you guess at a field name, an error code, a scan
  option or an MRZ rule. It searches the published API documentation and
  answers with the matching sections and their links. Quote what it returns
  rather than a recollection.
- **`list_scans`**, **`get_scan`**, **`delete_scan`** – find, read back and
  delete results a live key has already stored. Use `get_scan` instead of
  scanning the same image again. `delete_scan` is final: confirm the id with
  `list_scans` or `get_scan` first.

## Reading the result

- `meta.status` is one of `recognized`, `unreadable`, `no_document_found`,
  `unsupported_document` or `rejected`. Only `recognized` carries document
  data.
- `unsupported_document` means a document was found, but its type is not one
  the service reads. It is a finished answer, not an error, and it is not
  billed. A retry of the same image reads the same; ask for a photo of a
  passport's photo page, an ID card or a driver's licence instead.
- `meta.billed` says whether the scan drew a credit. An unreadable image, an
  empty frame or an unsupported type costs nothing.
- `mrz` says whether the machine-readable zone checks out and, when it does
  not, why. Report that reason rather than inventing one.
- Every field carries its own confidence. Say so when a value you rely on has
  a low one.

## Keys: the sandbox and a live key

The plugin sends no key, so the server uses the public sandbox key. It gives
10 free recognised documents per address in all, and at most 10 requests per
address an hour. Use test images only with it, never a real person's document.
Under that key `check_balance` reports no balance, and the stored-scan tools
find nothing.

For real documents, the user registers at <https://doc.cheap/register>,
confirms the email address and creates a live key (`sk_live_…`) in the
dashboard. A registered account gets 100 free recognitions every month. To use
the key, add the server with it, for example:

```sh
claude mcp add --transport http doc-cheap https://mcp.doc.cheap/mcp --header "Authorization: Bearer sk_live_your_key"
```

Never ask the user to paste a key into the chat, and never write one into a
file that is committed.

More: <https://doc.cheap/docs/guides/use-the-mcp-server>.
