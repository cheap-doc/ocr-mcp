---
title: Changelog
description: Every change to the recognition API and to this documentation, dated, newest first, with an Atom feed and a page per month.
type: reference
keyword: doc.cheap changelog
nav: Changelog
section: Changelog
robots: noindex,follow
---
# Changelog

Dated, public record of changes to the API and its documentation. The most
recent change is first.

## 2026-11-04 – 1.85.3, the two sandbox keys described apart

Several pages said that nothing is stored under a sandbox key, without telling
the two keys apart. The public sandbox key, `sk_sandbox_public`, keeps a record
of every scan for one year, with a reduced thumbnail and the address it came
from, and that key cannot read, list or delete it. An account's own sandbox
key stores nothing. The integration guides, the first-recognition tutorial and
the tool descriptions now say so, and ask for test images only, never a
real document. [Data retention and
privacy](/concepts/data-retention-and-privacy#the-public-sandbox-key-keeps-every-scan-for-a-year)
has the details.

## 2026-10-13 – 1.73.0, the API's bare address opens the documentation

`https://api.doc.cheap/` now answers `301 Moved Permanently` to
`https://doc.cheap/docs`, so a person who types the API's address into a
browser lands on the documentation instead of a `not_found` error. Only the
bare origin moved: `/v1/...`, `/healthz` and every other path answer exactly as
before.

## 2026-10-11 – 1.72.0, country codes as the document writes them

A passport's machine-readable zone writes country codes by ICAO Doc 9303, which
is almost, but not quite, ISO 3166-1 alpha-3. Germany writes `D`, British
passports carry five nationality codes of their own such as `GBD`, and stateless
persons, refugees, the United Nations and a few organisations have codes ISO
does not have.

`document.issuing_state_detail` and `holder.nationality_detail` are new. Each
gives the code as written, its ISO 3166-1 `alpha3` and `alpha2` (`null` when
ISO has none) and a `category` such as `iso`, `icao_variant`,
`british_nationality`, `stateless` or `refugee`.
[Country codes](/reference/response#country-codes) has the full list.

A fix comes with it: a German document used to give `null` in
`document.issuing_state` and `holder.nationality`, because `D` is not three
letters. Both now say `DEU`. Every other code is returned exactly as before,
ICAO-only codes such as `GBD` and `XXA` included, so code that reads those
fields keeps working.

## 2026-10-09 – 1.69.1, the public sandbox key keeps its scans for a year

The documentation now says what the public sandbox key, `sk_sandbox_public`,
does with a scan. Every scan made on it is kept for one year, with no account,
the address it came from, the reading and a micro thumbnail, and
`retain_hours` is not applied on that key. The key cannot read, list or delete
those scans, and the retention sweep deletes them when the year is up. An
earlier page said they were never stored, which was wrong.
[Data retention and
privacy](/concepts/data-retention-and-privacy#the-public-sandbox-key-keeps-every-scan-for-a-year)
has the details. An account's own sandbox key still stores nothing.

## 2026-10-04 – 1.63.0, client tokens: scan from an app without the key

[`POST /v1/client-tokens`](/reference/endpoints/create-a-client-token) issues
a short-lived token with an API key. A browser or a mobile app sends
`POST /v1/scans` with that token, so the key stays on your server. A token
lives 300 seconds and allows one scan request by default, up to 900 seconds and
10 requests. It can call nothing but `POST /v1/scans`, its scans are billed and
stored exactly as the issuing key's, a sandbox key issues sandbox tokens, and
revoking or deleting the key ends its tokens.

Three error codes come with it: 401
[`client_token_expired`](/errors/client_token_expired), 401
[`client_token_used_up`](/errors/client_token_used_up) and 403
[`client_token_not_allowed`](/errors/client_token_not_allowed).
[Read a passport in an Ionic app](/guides/read-a-passport-in-an-ionic-app)
gains a second option built on it.

A `POST` sent with no body at all is now refused with 400
[`invalid_request`](/errors/invalid_request) instead of 500 `internal_error`.

## 2026-09-29 – 1.47.0, the history pages and a scan can be deleted

`GET /v1/scans` now answers a page at a time. `limit` sets the page size, from
1 to 100, and `cursor` continues from the `next_cursor` of the previous page,
which is `null` on the last one. With neither, the first page is the same 100
rows the list returned before.

[`DELETE /v1/scans/{id}`](/reference/endpoints/delete-a-scan) deletes one
stored scan before its retention window ends: the result, its history row and
its thumbnail. It cannot be undone, and the credit the scan drew is not
returned.

The MCP server gains three tools on top of these: `list_scans`, `get_scan` and
`delete_scan`.

## 2026-09-24 – 1.29.2, a damaged image is refused, not a failure

An image that starts like a JPEG or PNG and cannot be decoded, such as a file
cut off after its header, is refused with 415
[`unsupported_media_type`](/errors/unsupported_media_type) instead of 500
`internal_error`. Nothing is charged, and the sandbox key's free attempt is
handed back.

## 2026-09-24 – 1.29.0, the list endpoint documented, links that resolve

`GET /v1/scans` now has its own reference page, like the other three
endpoints, and is listed in `llms.txt`. The markdown copies of the pages and
`llms-full.txt` carry their links as full addresses, so a link followed from
one of them lands on its page. When the public sandbox key runs out of
requests for the hour, the refusal now says so: `Sandbox limit of 10 requests
per hour per IP reached.`

## 2026-09-24 – 1.28.0, an image that is not one is refused

`POST /v1/scans` reads JPEG and PNG. An `image` whose bytes are neither – a
PDF, a HEIC photo, a text file, a file cut off after its first bytes – is now
refused with 415 [`unsupported_media_type`](/errors/unsupported_media_type)
before recognition runs. It used to reach recognition and come back as 500
`internal_error`. Nothing is charged, and no free attempt of the sandbox key is
spent.

## 2026-09-17 – 1.0.0, the first production release

The document-recognition API, at version 1.

**Recognition.** `POST /v1/scans` takes one image as base64 and returns the
extracted data in the same response. The call is synchronous: no job to poll,
no callback to register. Passports, identity cards, travel documents and
driving licences are read off the printed page, the machine-readable zone and a
barcode where one is printed.

**One response shape.** Eight groups – `meta`, `document`, `holder`, `fields`,
`mrz`, `images`, `quality` and `authenticity` – described key by key on
[the response](/reference/response). `document` carries the document's kind,
issuing state, number, series, date of issue and date of expiry, and whether it
has expired. Every key is present; an absent value is `null` and an absent
collection is empty. `meta.schema_version` is `"1.0"`.

**Fields in every script.** Every field the engine reads is re-keyed to a
stable vocabulary and published once per language, resolved from 418 assigned
language identifiers. A document printed in two scripts carries both spellings,
neither chosen for you.

**The machine-readable zone, verbatim.** `mrz` is a verdict with the zone
beside it: the lines exactly as read, and one unbroken `text` a check-digit
routine takes unchanged.

**Result images.** Seven crops, each capped by height – 250 px for the document
crop, 100 px for the rest – returned by the call that produced them and never
stored.

**Billing.** One credit is one US cent, charged only for a recognition that
produced data. A credit is reserved before the engine runs and settled after.
`GET /v1/usage` reports the balance and the period's counters.

**Retention is the caller's choice.** `retain_hours` decides how long a result
stays readable through `GET /v1/scans/{id}`; `0` writes nothing down at all.

**Safe retries.** An `Idempotency-Key` on a scan request returns the first
result instead of running and charging again.

**Errors.** One error shape everywhere, 21 stable codes, each with a page of
its own at `/errors/<code>` that every error body links to.

**Three ways in.** The public sandbox key `sk_sandbox_public` recognizes real
documents without an account; a registered account's own sandbox key answers
from a fixed specimen; a live key bills.
