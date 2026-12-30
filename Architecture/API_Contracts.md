# API contracts and structured citations

[OpenAPI 3.1 specification](openapi.yaml) · [Issue #12](https://github.com/Dn1M0z/AI-Document-Assistant/issues/12)

Use `/api/v1` over HTTPS. Requests and responses use JSON except for multipart PDF uploads, PDF downloads and empty responses. The examples are illustrative test fixtures.

## Endpoints

Document Managers inherit Reader permissions. Administrators inherit both roles. The API checks the current account, session and role on every protected request. All active users read one shared collection.

| Method and path | Minimum access | Request body | Success and response |
| --- | --- | --- | --- |
| `GET /health` | Public | — | 200 · Health |
| `POST /auth/login` | Public | Login | 200 · Session |
| `GET /auth/session` | Reader | — | 200 · Session |
| `POST /auth/logout` | Reader | — | 204 · No body |
| `GET /accounts` | Administrator | — | 200 · Accounts |
| `POST /accounts` | Administrator | CreateAccount | 201 · Account |
| `PATCH /accounts/{account_id}` | Administrator | ChangeAccount | 200 · Account |
| `GET /audit` | Administrator | — | 200 · AuditPage |
| `GET /documents` | Reader | — | 200 · Library |
| `POST /documents` | Document Manager | Upload | 202 · Document |
| `GET /documents/{document_id}` | Reader | — | 200 · Document |
| `DELETE /documents/{document_id}` | Document Manager | — | 204 · No body |
| `POST /documents/{document_id}/retry` | Document Manager | — | 202 · Document |
| `GET /documents/{document_id}/source` | Reader | — | 200 · PDF |
| `POST /questions` | Reader | Question | 200 · Answer |

## Sessions and access

Sign in with a login identifier and password. Incorrect credentials and inactive accounts receive the same response. The API sets an opaque `__Host-session` cookie with `Secure`, `HttpOnly`, `SameSite=Lax` and `Path=/`. Login requires a trusted origin. Send the session's CSRF token in `X-CSRF-Token` on every authenticated POST, PATCH and DELETE. Reload the session to obtain current limits and permissions.

The installer creates the first administrator outside the public API. Administrators can assign roles and deactivate accounts. Reject self-promotion and protect the last active administrator in a single transaction. Deactivation revokes existing sessions. Audit account and document changes with the actor, action, target, timestamp and outcome. Keep credentials and document contents out of audit records.

## Upload and selection

Read effective limits from `Session.limits` or `Library.limits`. Enforce them on the server and display them in the interface.

| Limit | Configurable default | When exceeded |
| --- | ---: | --- |
| PDF size | 10,000,000 bytes | 413 before queueing |
| Stored documents | 20 across all users | 409 when reserving capacity |
| PDF page count | 100 per file | Worker sets failed with `page_limit` |
| Question length | 2,000 Unicode code points | 422 before retrieval |

1. Submit one multipart `file` per PDF. Treat each upload independently. A 202 response confirms queueing. Poll the document endpoint for the result.
2. The worker checks the PDF and extracts text. Report image-only pages. A document with no searchable text fails. Only the current ready generation can be selected.
3. Retry a failed document with a new job and generation. A concurrent or invalid retry returns 409. The worker must reject stale writes.
4. Deletion blocks access immediately. Return 204 after cleanup. If cleanup fails, return 503 with `cleanup_incomplete`, keep the document unavailable and retry cleanup internally.

## Example of a partial answer

Before submission, explain that the question and selected passages may go to a hosted model. Each request stands alone. The selected policy below gives a deadline but says nothing about postage.

```json
{
  "question": "When can I return unworn items and who pays postage?",
  "document_ids": [
    "00000000-0000-4000-8000-000000000001"
  ]
}
```

```json
{
  "outcome": "partial",
  "claims": [
    {
      "text": "The return window for unworn items is 30 days.",
      "evidence_ids": [
        "E1"
      ]
    }
  ],
  "missing": [
    "The passage does not say who pays postage."
  ],
  "citations": [
    {
      "evidence_id": "E1",
      "document_id": "00000000-0000-4000-8000-000000000001",
      "generation_id": "00000000-0000-4000-8000-000000000011",
      "chunk_id": "00000000-0000-4000-8000-000000000021",
      "filename": "Returns-example-1.pdf",
      "page": {
        "number": 2,
        "width_pt": 595,
        "height_pt": 842,
        "rotation_deg": 0
      },
      "quote": "Return unworn items within 30 days.",
      "spans": [
        {
          "span_id": "00000000-0000-4000-8000-000000000031",
          "start": 120,
          "end": 155,
          "x0": 72,
          "y0": 146,
          "x1": 302,
          "y1": 160
        }
      ]
    }
  ],
  "conflicts": []
}
```

### From claim to PDF highlight

1. The backend assigns evidence IDs to selected passages. The model may cite only IDs supplied for this request. Verify claim references and quotations against the stored text before responding.
2. Resolve `E1` through SQLite to the filename, current generation, chunk, PDF page and source spans. Recheck the session and every cited generation before releasing the answer.
3. When the reader selects the citation, request the original PDF through the protected endpoint.

```http
GET /api/v1/documents/00000000-0000-4000-8000-000000000001/source?generation_id=00000000-0000-4000-8000-000000000011&disposition=inline
```

4. Open PDF page 2. Interpret each text range as zero-based Unicode code points including the start and excluding the end. Convert the unrotated crop-box coordinates from a top-left origin into the viewer's coordinate system. Apply the current rotation and zoom once. Redraw every rectangle on resize.
5. A removed or superseded source returns 404 with `source_unavailable`. Show “Source unavailable” and clear stale highlights. Validate support for the claims separately during evaluation.

## Outcomes and failures

| HTTP | Outcome or code | Client behaviour |
| --- | --- | --- |
| 200 | `answered` | Display claims with their citations. |
| 200 | `partial` | Show supported claims and identify the missing information. |
| 200 | `conflicting` | Present each position with its own evidence. Preserve any gaps. |
| 200 | `insufficient_evidence` | Explain the gap. Return no factual claims or citations. |
| 400, 413, 415, 422 | Invalid request, size, format or fields | Explain what the user can correct. |
| 401, 403 | Session or permission failure | Prompt for sign-in or explain the denied action. |
| 404, 409 | Missing source or state conflict | Refresh the affected item. Never broaden a document selection automatically. |
| 429 | `rate_limited` | Wait for the interval in `Retry-After`. |
| 502 | `invalid_model_output` or `invalid_citation` | Withhold unverified answers and offer a retry. |
| 503, 504 | Dependency failure or timeout | End loading, preserve the selection and show a service error. |

Every error includes a stable code, safe message and request ID. The ID matches the `X-Request-ID` response header. The OpenAPI file contains all four question examples, route parameters and error definitions.
