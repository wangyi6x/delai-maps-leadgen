# Architecture

Thirteen nodes, two entry points, one merge + dedup logic, one XLSX builder.

## Node graph

```
[Webhook] ─→ [Normalize: Webhook] ─┐
                                   ├→ [Apify: Yandex Maps] ─→ [Tag: yandex] ─┐
                                   └→ [Apify: 2GIS]        ─→ [Tag: 2gis]   ─┤
                                                                              ├→ [Merge sources] ─→ [Dedup + Build XLSX] ─→ [Route by trigger] ─→ [Respond Webhook (binary)]
[When Called by Bot] ─→ [Normalize: Sub-workflow] ─────────────────────────────┘                                                                └→ [Return to Caller]
```

## Entry points

| Trigger | When fired | Returns |
|---|---|---|
| `Webhook` | Direct POST to `/webhook/<path>` with JSON body `{query, limit}` | XLSX binary in HTTP response |
| `When Called by Bot` | Internal `executeWorkflow` call from a wrapper bot workflow | XLSX in items[0].binary |

Both paths feed into the same Apify branch — the workflow is source-agnostic about who called it.

## Apify HTTP nodes

Two parallel HTTP Request nodes hit `https://api.apify.com/v2/acts/<actor>/run-sync-get-dataset-items`. This endpoint runs the actor synchronously and returns the dataset rows directly — no polling required. Auth is `Authorization: Bearer <APIFY_TOKEN>` via HTTP Header Auth credential.

Both actors accept the same payload shape (`{search, maxItems}`), so the same input is sent to both.

## Tagging + merging

`Tag: yandex` and `Tag: 2gis` are Set-nodes that add a `_source` field to every row. The downstream Code node relies on this field to know which sheet each row goes into.

`Merge sources` is mode `merge by position` — concatenates the two arrays.

## Dedup + XLSX (Code node)

Pseudocode:

```js
const all = items.map(i => i.json);
const yandex = all.filter(r => r._source === 'yandex');
const dgis   = all.filter(r => r._source === '2gis');

const merged = [];
const seen = new Set();
for (const r of [...yandex, ...dgis]) {
  const phone = normalizePhone(r.phone);
  const geoKey = `${(r.lat || 0).toFixed(4)}:${(r.lon || 0).toFixed(4)}`;
  const key = `${phone}|${geoKey}`;
  if (phone && !seen.has(key)) {
    seen.add(key);
    merged.push(r);
  }
}
```

`normalizePhone` accepts `8XXXXXXXXXX`, `7XXXXXXXXXX`, `+7XXX…`, raw 10 digits — converts all to `+7XXXXXXXXXX`. Rows without a phone are dropped.

Then `XLSX.utils.book_new()` + three `aoa_to_sheet` calls produce a three-tab workbook. Cells longer than 32 700 chars are truncated (XLSX cell limit is 32 767).

Output is a binary item with mime `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`.

## Routing

`Route by trigger` is a Switch node that reads the `_trigger` field set by the normalize nodes:
- `webhook` → respond directly to caller with the XLSX binary
- `sub-workflow` → return XLSX in the standard `items` shape for the parent workflow

This is what makes the same workflow usable as both an HTTP endpoint and a callable sub-workflow.
