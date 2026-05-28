# Etsy Pipeline - Storage (P3)

DynamoDB storage and metadata management for Etsy products.

## Status

**Phase:** Planning (depends on P2)

## Features (P3)

- [ ] DynamoDB table schema (product_id, title, description, design_asset_id, status, created_date)
- [ ] Store approved designs from P2
- [ ] Query products by status (awaiting_publish, published, archived)
- [ ] Metadata tracking (design version, review history)

## Dependencies

- P2: `etsy-pipeline-design` (approved designs)
- AWS DynamoDB (serverless storage)

## Architecture

```
Approved Design (from P2)
    ↓
Extract Metadata (product details + design asset ID)
    ↓
Store in DynamoDB (queryable by status)
    ↓
Query: Get products ready to publish
```

## Schema

```json
{
  "product_id": "string (partition key)",
  "title": "string",
  "description": "string",
  "design_asset_id": "string (Canva asset)",
  "status": "awaiting_review | awaiting_publish | published | archived",
  "created_date": "timestamp",
  "review_history": [
    {
      "timestamp": "timestamp",
      "reviewer": "string",
      "action": "approved | rejected",
      "notes": "string"
    }
  ]
}
```

## Getting Started

Awaiting P2 completion. See [../etsy-pipeline-design](../etsy-pipeline-design) for current status.

---

**Roadmap:**
- P1: Read-only Etsy MCP ✅ (in progress)
- P2: Design system + Canva (next)
- P3: Product storage + metadata table (planning)
- P4: Live publishing
