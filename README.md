# SWYNEX — Specify Endpoints (Inventory API Contract)

**Program:** SWYNEX Backend Development Internship (Curriculum V2 / Task 01)  
**Project:** Simulated Inventory API  
**Deliverable:** OpenAPI 3.0.3 API Contract (`openapi.yaml`), Validation Results (`validation-results.csv`), and Design Documentation (`README.md`)

> **Note:** All inputs, examples, and identifiers in this repository are **synthetic / fictional practice data** supplied by SWYNEX for educational purposes. No real credentials, personal records, or production systems are used.

---

## 1. Repository Structure

| File | Description |
| --- | --- |
| `openapi.yaml` | Complete OpenAPI 3.0.3 contract defining `GET`, `POST`, and `PATCH` routes, schemas, constraints, headers, and HTTP response codes. |
| `validation-results.csv` | Five contract walkthrough test cases (`T01`–`T05`) formatted to match the supplied `validation-template.csv`. |
| `inputs/practice-data.csv` | Original 24-row synthetic input dataset supplied for Task 01 (preserved unchanged). |
| `README.md` | Original-to-output workflow, assumptions, decisions, limitations, and reproducibility guide. |

---

## 2. Original-to-Output Workflow

1. **Input review:** Inspected `practice-data.csv` (24 records, 5 fields), `data-dictionary.csv`, `mock-input.json`, `validation-template.csv`, `task-brief.pdf`, `learning-guide.pdf`, and `submission-checklist.pdf`.
2. **Field mapping:** Preserved the exact supplied field names and types:
   - `sku` (`string`, regex `^SKU-[0-9]{3,}$`, preserved as text)
   - `name` (`string`, 1–100 chars)
   - `quantity` (`integer`, minimum `0`, units)
   - `reorder_level` (`integer`, minimum `0`, units)
   - `role` (`string` enum: `owner`, `agent`, `requester`)
3. **Contract design (`openapi.yaml`):** Defined RESTful endpoints, derived read-only `low_stock` flag (`quantity < reorder_level`), query filters/pagination, standardized `ErrorResponse`, and explicit role-based access rules.
4. **Validation (`validation-results.csv`):** Executed schema/contract walkthrough verification across normal, missing/empty, constraint-violation, duplicate-SKU, and unauthorized-role cases.

---

## 3. Endpoint Summary

Base URL (local sandbox): `http://localhost:3000/api/v1`

| Method | Route | Purpose | Allowed Roles | Success Code | Error Codes |
| --- | --- | --- | --- | --- | --- |
| `GET` | `/items` | List items with optional `sku`, `role`, `low_stock`, `limit`, `offset` query params | `owner`, `agent`, `requester` | `200 OK` | `400`, `401` |
| `POST` | `/items` | Create a new inventory item (all 5 fields required) | `owner`, `agent` | `201 Created` (`Location` header) | `400`, `401`, `403`, `409`, `422` |
| `GET` | `/items/{sku}` | Retrieve a single item by SKU | `owner`, `agent`, `requester` | `200 OK` | `400`, `401`, `404` |
| `PATCH` | `/items/{sku}` | Partially update mutable fields (`name`, `quantity`, `reorder_level`, `role`) | `owner` (all fields), `agent` (`quantity`, `reorder_level`) | `200 OK` | `400`, `401`, `403`, `404`, `422` |

---

## 4. Assumptions & Design Decisions

1. **SKU uniqueness vs. repeated practice rows:** The supplied `practice-data.csv` contains 24 rows across `SKU-001` through `SKU-008` (each SKU appears 3 times with different sample values). For a clean REST API contract, `sku` is modeled as the unique resource identifier for `GET /items/{sku}` and `PATCH /items/{sku}`, and duplicate creation returns `409 Conflict`. When seeding Task 2, either deduplicate by SKU or introduce a composite key / warehouse ID.
2. **No silent defaults:** Missing required fields on `POST /items` are explicitly rejected (`400` / `422`) rather than silently filled with placeholder values.
3. **Derived `low_stock` field:** Added as a read-only boolean (`quantity < reorder_level`) in responses to support inventory monitoring without duplicating client-side threshold logic.
4. **Simulated authorization header:** `X-Role` header models role permissions (`owner`, `agent`, `requester`) cleanly for Task 1. In Task 3 (*Add authorization and validation*), this header will be replaced by verified authentication tokens (e.g., JWT).
5. **No `DELETE` route yet:** Task 1 specifically asks to define `GET`, `POST`, and `PATCH` routes. Deletion/archival policy can be scoped in Task 2 (*Implement stock CRUD*).

---

## 5. Validation Summary

See [`validation-results.csv`](./validation-results.csv) for full details and evidence.

| Test ID | Case | Expected | Result |
| --- | --- | --- | --- |
| `T01` | Normal `POST /items` (`SKU-009`, valid payload, `X-Role: owner`) | `201 Created`, `Location` header, `low_stock: false` | PASS (spec walkthrough) |
| `T02` | Empty body / missing required field on `POST /items` | `400 Bad Request` or `422 Unprocessable Entity` | PASS (spec walkthrough) |
| `T03` | Negative `quantity: -3` or invalid `role: admin` on `PATCH /items/SKU-001` | `422 Unprocessable Entity` with field error details | PASS (spec walkthrough) |
| `T04` | Duplicate `SKU-001` on `POST /items` | `409 Conflict` | PASS (spec walkthrough) |
| `T05` | `PATCH /items/SKU-001` with `X-Role: requester` | `403 Forbidden` | PASS (spec walkthrough) |

---

## 6. Limitations

- **Contract-only scope:** Task 1 delivers the OpenAPI specification (`openapi.yaml`). No live HTTP server or database is implemented yet — automated runtime HTTP tests will be executed in **Task 2 (Implement stock CRUD)** and **Task 4 (Test and document API)**.
- **Spec-walkthrough validation:** Test cases `T01`–`T05` are validated against the OpenAPI 3.0.3 schema constraints and documented contract rules. Reviewers can additionally lint `openapi.yaml` locally using any OpenAPI validator (see below).

---

## 7. How to Reproduce / Inspect Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/HARIRAJAN44/SWYNEX-Specify-endpoints.git
   cd SWYNEX-Specify-endpoints
   ```
2. Open `openapi.yaml` in [Swagger Editor](https://editor.swagger.io/) or validate via CLI:
   ```bash
   npx @redocly/cli lint openapi.yaml
   ```
3. Review `validation-results.csv` alongside `inputs/practice-data.csv`.
