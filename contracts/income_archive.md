# Income archive REST contract

## List income by archive status

`GET /api/incomes` accepts the optional boolean query parameter `archived`.

| Value | Records returned |
| --- | --- |
| Omitted or `false` | Active income |
| `true` | Archived income |

Both views accept the existing search, category, date, sort, and pagination parameters. The list, pagination counts, and total amount all use the same archive status and filters. An invalid archive query value returns HTTP 400.

## Archive or restore an income record

`PATCH /api/incomes/{id}/archive` accepts an `application/json` body with a required boolean `archived` field.

- Set `{"archived":true}` to archive a record.
- Set `{"archived":false}` to restore it.
- A successful request returns HTTP 200 and the complete income record, including its `archived` flag. Repeating the same request preserves the record and its `updated_at` timestamp.
- A valid UUID with no matching record returns HTTP 404. A missing or non-boolean `archived` field returns HTTP 422.

Income responses include the boolean `archived` field. Newly created and previously stored income records start active. Records remain available by ID in either state.
