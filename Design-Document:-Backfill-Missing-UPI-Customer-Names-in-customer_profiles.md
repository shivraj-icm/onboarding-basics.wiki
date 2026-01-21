# Design Document: Backfill Missing UPI Customer Names in `customer_profiles`

## 1. Overview

This script is designed to **backfill missing customer names** for UPI IDs stored in the `customer_profiles` MongoDB collection.

Some documents have a non-empty `upi_ids` array, but the **0th element** does not contain a `name` field. This script fetches the correct name from Razorpay’s VPA validation API and updates the database accordingly.

---

## 2. Problem Statement

In the `customer_profiles` collection, the `upi_ids` array has the following issues:

- Some documents do not contain `upi_ids`
- Some contain an empty `upi_ids` array
- Some contain UPI IDs but the `name` field is missing in the 0th object

We need to **enrich missing name values** using Razorpay’s `/v1/payments/validate/vpa` API.

---

## 3. Scope

This script will:

1. Identify documents where:
   - `upi_ids` exists
   - `upi_ids` is not empty
   - `upi_ids[0].name` does not exist

2. For each matching document:
   - Extract `upi_ids[0].upi_id`
   - Call Razorpay VPA validation API
   - Fetch the customer name
   - Update the MongoDB document

---

## 4. Non-Goals

This script will **not**:

- Modify any element of `upi_ids` except index `0`
- Change schema or structure of documents
- Add new UPI IDs
- Perform fuzzy matching or validation
- Handle multiple UPI IDs per document

---

## 5. Query Logic

### Target Documents

```js
{
  upi_ids: { $exists: true, $ne: [] },
  "upi_ids.0.name": { $exists: false }
}
```

### Reasoning

| Condition                 | Why                               |
|---------------------------|-----------------------------------|
| `upi_ids` exists          | Avoid null/missing fields          |
| `upi_ids` not empty       | Ensure index 0 exists              |
| `upi_ids.0.name` missing | Only process incomplete records    |

---

## 6. High-Level Flow

```
Connect to MongoDB
     ↓
Fetch target documents
     ↓
For each document:
     → Extract UPI ID
     → Call Razorpay API
     → Get customer name
     → Update MongoDB
     → Rate-limit
     ↓
Generate summary
```

---

## 7. Razorpay Integration

### API Used

```
POST /v1/payments/validate/vpa
```

### Request Body

```json
{
  "vpa": "example@upi"
}
```

### Expected Response

```json
{
  "success": true,
  "customer_name": "John Doe",
  "vpa": "example@upi"
}
```

---

## 8. Authentication

Razorpay API authentication is done using HTTP Basic Auth:

- Username: `RAZORPAY_KEY_ID`
- Password: `RAZORPAY_KEY_SECRET`

These values are read from environment variables.

---

## 9. Data Update Strategy

Only the following field is updated:

```js
"upi_ids.0.name"
```

MongoDB Update Query:

```js
await collection.updateOne(
  { _id: doc._id },
  {
    $set: {
      "upi_ids.0.name": customerDetails.name
    }
  }
);
```

---

## 10. Error Handling

| Scenario                  | Action            |
|---------------------------|-------------------|
| UPI ID missing            | Skip              |
| Razorpay API error        | Log and continue  |
| Name missing in response  | Skip              |
| MongoDB update fails      | Log and continue  |
| Fatal DB error            | Exit              |

---

## 11. Rate Limiting

To prevent Razorpay throttling, a delay of **300ms** is added between API calls:

```js
await new Promise(r => setTimeout(r, 300));
```

---

## 12. Logging & Metrics

The script maintains the following counters:

| Metric   | Description                  |
|----------|------------------------------|
| updated  | Successfully enriched docs   |
| skipped  | Missing UPI ID or name       |
| failed   | Razorpay/API failures        |

Example output:

```
Updated: 120
Skipped: 15
Failed: 3
```

---

## 13. Security Considerations

- Secrets are never hardcoded
- Razorpay keys are loaded from environment variables
- No customer PII is logged
- Script should be run only from a secure environment

---

## 14. Deployment & Execution

### Requirements

```bash
npm install mongodb axios
```

### Run

```bash
export RAZORPAY_KEY_ID=xxx
export RAZORPAY_KEY_SECRET=yyy
node backfill_upi_names.js
```

---

## 15. Future Enhancements

- Dry-run mode
- Redis caching (similar to NestJS logic)
- Retry logic
- Resume from last failure
- Batch processing
- CSV audit logs
- Parallel execution with controlled concurrency