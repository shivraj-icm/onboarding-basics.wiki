
# Razorpay UPI Verification Integration — Current Implementation

This document explains how Razorpay UPI verification is currently integrated in the services repository. It walks through the flow layer-by-layer, explaining responsibilities, data flow, and design decisions.

---

## 🧠 Big Picture Architecture

```
Frontend
   ↓
BullionPaymentsService.verifyUpiId()
   ↓ (RPC / gRPC)
InstantPaymentsService.verifyUpiId()
   ↓
RazorpayPackage.getCustomerDetailsByUpiId()
   ↓
requestRazorPayAPI()
   ↓
Razorpay REST API
```

---

## 1️⃣ Entry Point

```ts
this.instantPaymentsServiceClient.verifyUpiId(...)
```

This is an RPC call to another microservice.

### Key Points:
- The calling service does NOT talk to Razorpay directly.
- It delegates to `InstantPaymentsService`.
- This keeps payment logic isolated.

---

## 2️⃣ InstantPaymentsService.verifyUpiId()

This function performs orchestration, not actual Razorpay communication.

### Responsibilities:
1. Identify correct payment partner implementation
2. Fetch UPI holder names (via Razorpay if needed)
3. Perform fuzzy name matching
4. Return match score and status

---

### Partner Factory

```ts
const razorpayService = await this.paymentsFactory.getPaymentServiceByPartner(...)
```

This uses the Strategy Pattern to support multiple gateways:

- Razorpay
- Cashfree
- PhonePe
- etc.

---

### Name Fetching Logic

```ts
if name exists → use it
else → call Razorpay
```

```ts
await razorpayService.getCustomerDetailsByUpiId(upiId)
```

---

### Name Matching

```ts
fuzzyNameMatch(name1, name2)
```

Returns a percentage similarity score.

---

## 3️⃣ RazorpayPackage.getCustomerDetailsByUpiId()

This is the real Razorpay integration point.

---

### Step 1: Redis Cache

```ts
const cachedUpiId = await redis.get(`upi_id_${upiId}`);
```

Used to:
- Avoid unnecessary Razorpay calls
- Reduce cost
- Improve latency
- Prevent rate limit issues

---

### Step 2: Razorpay API Call

```ts
const url = '/v1/payments/validate/vpa';
const body = { vpa: upiId };
```

This Razorpay endpoint verifies a UPI ID and fetches the account holder name.

---

### Step 3: HTTP Call

```ts
this.requestRazorPayAPI(...)
```

---

### Step 4: Cache Result

```ts
redis.set(`upi_id_${upiId}`, { name, upi_id })
```

---

## 4️⃣ requestRazorPayAPI()

This is the lowest-level Razorpay connector.

---

### Request Construction

```ts
const options = {
  method,
  url: this.baseUrl + endpoint,
  headers: {
    Authorization: "Basic base64(key:secret)"
  },
  data
}
```

---

## Razorpay Authentication

Razorpay uses Basic Authentication.

```ts
Authorization: `Basic ${base64(client_id:client_secret)}`
```

This tells Razorpay:
- Which merchant account
- Which environment
- Which permissions

---

### Actual HTTP Request

```
POST https://api.razorpay.com/v1/payments/validate/vpa
Headers:
  Authorization: Basic <base64>
  Content-Type: application/json

Body:
  { "vpa": "abc@okhdfcbank" }
```

---

## 5️⃣ Razorpay Response

```json
{
  "success": true,
  "vpa": "abc@okhdfcbank",
  "customer_name": "Ramesh Kumar"
}
```

---

## 6️⃣ Response Flow Back

### Razorpay → RazorpayPackage

```ts
return {
  name: response.customer_name,
  upi_id: response.vpa
}
```

---

### RazorpayPackage → InstantPaymentsService

Now both UPI names are available.

---

### InstantPaymentsService

```ts
fuzzyNameMatch()
```

Returns:

```json
{
  "is_name_match": true,
  "score": 87
}
```

---

### Back to BullionPaymentsService

Additional business rules are applied here.

---

## 7️⃣ Why This Design is Production-Grade

| Feature         | Reason                   |
|----------------|--------------------------|
| Microservices  | Scalable & decoupled     |
| Redis caching  | Fast & cost-efficient    |
| Factory pattern| Multi-gateway support    |
| Fuzzy matching | Real-world name handling |
| RPC            | Service isolation        |
| Retry-safe     | Resilient design         |

---

## 8️⃣ What This System Achieves

You now have:

- Razorpay isolated from business logic
- Vendor abstraction
- High performance via caching
- Fault tolerance
- Extensibility

---

## 9️⃣ Optional Enhancements

- Circuit breakers
- Retry with exponential backoff
- Structured logging
- Prometheus metrics
- Tracing

---

If needed, this document can be extended with:
- Sequence diagrams
- Postman examples
- cURL commands
- Mocking strategies
- Failure handling

---