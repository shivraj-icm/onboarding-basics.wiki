# Bullion Partner Endpoints - POST Requests to MMTC or Cashfree

## Overview
This document lists all bullion **Partner** endpoints that make POST requests to MMTC or Cashfree.

---

## 1. Purchase Quote (MMTC)
**Endpoint:** `POST /:version/bullion/partners/orders/purchase-quote`

**Controller:** `apps/bullion/apps/partners/resources/orders/orders.controller.ts:27-34`

**Service:** `apps/bullion/apps/partners/resources/orders/orders.service.ts`

**Calls MMTC:** ✅ Yes (via `BullionOrdersService.getPurchaseQuote` → `MmtcOrdersPackage.getPurchaseQuote`)

**MMTC API Endpoint:** `POST {mmtc_api_url}/trade/getQuoteBuy`

**Description:** Gets a purchase quote from MMTC for buying bullion.

**Request Body:**
```json
{
  "product_id": "string",
  "quantity": "number",
  "unit_type": "WEIGHT" | "AMOUNT",
  "mode": "QUOTE" | "EXECUTE"
}
```

---

## 2. Validate Quote (MMTC)
**Endpoint:** `POST /:version/bullion/partners/orders/:order_id/validate-quote`

**Controller:** `apps/bullion/apps/partners/resources/orders/orders.controller.ts:37-44`

**Service:** `apps/bullion/apps/partners/resources/orders/orders.service.ts`

**Calls MMTC:** ✅ Yes (via `BullionOrdersService.validateQuote` → `MmtcOrdersPackage.validateQuote`)

**MMTC API Endpoint:** `POST {mmtc_api_url}/trade/validateQuotePartnerPg`

**Description:** Validates the order quote with MMTC before payment processing.

**Request Body:**
```json
{
  "order_id": "string"
}
```

---

## 3. Execute Order (MMTC)
**Endpoint:** `POST /:version/bullion/partners/orders/:order_id/execute-order`

**Controller:** `apps/bullion/apps/partners/resources/orders/orders.controller.ts:47-53`

**Service:** `apps/bullion/apps/partners/resources/orders/orders.service.ts`

**Calls MMTC:** ✅ Yes (via `BullionOrdersService.executeOrder` → `MmtcOrdersPackage.executeOrder`)

**MMTC API Endpoint:** `POST {mmtc_api_url}/trade/executeOrderPartnerPg`

**Description:** Executes the order with MMTC after successful payment.

**Request Body:**
```json
{
  "order_id": "string",
  "subscription_id": "string" // optional
}
```

---

## 4. Sell Quote (MMTC)
**Endpoint:** `POST /:version/bullion/partners/orders/sell-quote`

**Controller:** `apps/bullion/apps/partners/resources/orders/orders.controller.ts:56-63`

**Service:** `apps/bullion/apps/partners/resources/orders/orders.service.ts`

**Calls MMTC:** ✅ Yes (via `BullionOrdersService.sellQuote` → `MmtcOrdersPackage.getSellQuote`)

**MMTC API Endpoint:** `POST {mmtc_api_url}/trade/getQuoteSell`

**Description:** Gets a sell quote from MMTC for selling bullion.

**Request Body:**
```json
{
  "product_id": "string",
  "quantity": "number",
  "unit_type": "WEIGHT" | "AMOUNT"
}
```

---

## 5. Execute Sell Flow (MMTC)
**Endpoint:** `POST /:version/bullion/partners/orders/execute-sell-flow`

**Controller:** `apps/bullion/apps/partners/resources/orders/orders.controller.ts:80-86`

**Service:** `apps/bullion/apps/partners/resources/orders/orders.service.ts`

**Calls MMTC:** ✅ Yes (via `BullionOrdersService.executeSellFlow` → `MmtcOrdersPackage.executeOrder`)

**MMTC API Endpoint:** `POST {mmtc_api_url}/trade/executeOrderPartnerPg`

**Description:** Executes the complete sell flow including sell quote and order execution with MMTC.

**Request Body:**
```json
{
  "product_id": "string",
  "quantity": "number",
  "unit_type": "WEIGHT" | "AMOUNT"
}
```

---

## 6. Validate Redeem Order (MMTC)
**Endpoint:** `POST /:version/bullion/partners/orders/validate-redeem-order`

**Controller:** `apps/bullion/apps/partners/resources/orders/orders.controller.ts:95-101`

**Service:** `apps/bullion/apps/partners/resources/orders/orders.service.ts`

**Calls MMTC:** ✅ Yes (via `BullionOrdersService.validateRedeemOrder` → `MmtcOrdersPackage.validateRedeemOrder`)

**MMTC API Endpoint:** `POST {mmtc_api_url}/redeem/validateRedeemOrderForPartnerPg`

**Description:** Validates a redemption order with MMTC before execution.

**Request Body:**
```json
{
  "product_id": "string",
  "quantity": "number"
}
```

---

## 7. Execute Redeem Order (MMTC)
**Endpoint:** `POST /:version/bullion/partners/orders/:order_id/execute-redeem-order`

**Controller:** `apps/bullion/apps/partners/resources/orders/orders.controller.ts:104-110`

**Service:** `apps/bullion/apps/partners/resources/orders/orders.service.ts`

**Calls MMTC:** ✅ Yes (via `BullionOrdersService.executeRedeemOrder` → `MmtcOrdersPackage.executeRedeemOrder`)

**MMTC API Endpoint:** `POST {mmtc_api_url}/redeem/executeRedeemOrderForPartnerPg`

**Description:** Executes a redemption order with MMTC.

**Request Body:** None (uses order_id from URL)

---

## 8. Initiate Instant Payment (Cashfree/Razorpay)
**Endpoint:** `POST /v1/bullion/partners/payments/initiate/instant-payment`

**Controller:** `apps/bullion/apps/partners/resources/payments/payments.controller.ts:36-45`

**Service:** `apps/bullion/apps/partners/resources/payments/payments.service.ts`

**Calls Cashfree:** ✅ Yes (via `BullionPaymentsService.initiateInstantPayment` → `CashfreePackage.createOrder`)

**Cashfree API Endpoint:** `POST {cashfree_base_url}/pg/orders`

**Description:** Creates a payment session with Cashfree or Razorpay for the bullion order.

**Request Body:**
```json
{
  "order_id": "string",
  "pg_partner": "CASHFREE" | "RAZORPAY"
}
```

---

## 9. Initiate Payout (Cashfree)
**Endpoint:** `POST /v1/bullion/partners/payments/initiate/payout`

**Controller:** `apps/bullion/apps/partners/resources/payments/payments.controller.ts:147-153`

**Service:** `apps/bullion/apps/partners/resources/payments/payments.service.ts`

**Calls Cashfree:** ✅ Yes (via `BullionPaymentsService.initiatePayout` → `CashfreePackage.transferFunds`)

**Cashfree API Endpoint:** `POST {cashfree_base_url}/payout/transfers`

**Description:** Initiates a payout to the customer's UPI ID using Cashfree.

**Request Body:**
```json
{
  "upi_refrence_id": "string",
  "order_id": "string"
}
```

---

## 10. Initiate Recurring Payment (Cashfree)
**Endpoint:** `POST /v1/bullion/partners/payments/initiate/recurring-payment`

**Controller:** `apps/bullion/apps/partners/resources/payments/payments.controller.ts:48-53`

**Service:** `apps/bullion/apps/partners/resources/payments/payments.service.ts`

**Calls Cashfree:** ✅ Yes (via `BullionPaymentsService.initiateRecurringPayment` → Cashfree subscription APIs)

**Cashfree API Endpoint:** `POST {cashfree_base_url}/pg/subscriptions/pay`

**Description:** Initiates a recurring payment subscription with Cashfree.

**Request Body:**
```json
{
  "subscription_id": "string"
}
```

---

## 11. Signup Customer (MMTC)
**Endpoint:** `POST /v1/bullion/partners/customers/:customer_id/signup`

**Controller:** `apps/bullion/apps/partners/resources/customers/customers.controller.ts:27-37`

**Service:** `apps/bullion/apps/partners/resources/customers/customers.service.ts:63-88`

**Calls MMTC:** ✅ Yes (via `BullionCustomersService.signupCustomer` → `MmtcCustomersPackage.createProfile`)

**MMTC API Endpoint:** `POST {mmtc_api_url}/customer/createProfile`

**Description:** Registers a customer with MMTC by creating their profile.

**Request Body:**
```json
{
  "billing_address": {
    "address_line1": "string",
    "address_line2": "string",
    "city": "string",
    "state": "string",
    "pincode": "string",
    "zip": "string",
    "statecode": "string"
  },
  "delivery_address": {
    "address_line1": "string",
    "address_line2": "string",
    "city": "string",
    "state": "string",
    "pincode": "string",
    "zip": "string",
    "statecode": "string"
  },
  "address_proof_document_type": "string",
  "address_proof_document_number": "string"
}
```

---

## 12. Add/Update Customer Address (MMTC)
**Endpoint:** `POST /v1/bullion/partners/customers/:customer_id/address`

**Controller:** `apps/bullion/apps/partners/resources/customers/customers.controller.ts:55-61`

**Service:** `apps/bullion/apps/partners/resources/customers/customers.service.ts`

**Calls MMTC:** ✅ Yes (via `BullionCustomersService.addAddress` → `MmtcCustomersPackage.addUpdateAddress`)

**MMTC API Endpoint:** `POST {mmtc_api_url}/pvt/addUpdateAddress`

**Description:** Adds or updates a customer's address with MMTC.

---

## 13. Create Subscription (Cashfree)
**Endpoint:** `POST /v1/bullion/partners/subscriptions/create-subscription`

**Controller:** `apps/bullion/apps/partners/resources/subscriptions/subscriptions.controller.ts:23-29`

**Service:** `apps/bullion/apps/partners/resources/subscriptions/subscriptions.service.ts:52-77`

**Calls Cashfree:** ✅ Yes (via `BullionSubscriptionsService.createSubscription` → `RecurringPaymentsService.createSubscription` → `CashfreePackage.createSubscription`)

**Cashfree API Endpoint:** `POST {cashfree_base_url}/pg/subscriptions`

**Description:** Creates a subscription with Cashfree for recurring payments (SIP).

**Request Body:**
```json
{
  "product_id": "string",
  "plan_id": "string",
  "amount": "string",
  "pg_partner": "CASHFREE",
  "first_charge_date": "dd-mm-yyyy" // optional
}
```

**Note:** This endpoint also calls Cashfree's `/pg/plans` endpoint internally to create a subscription plan first.

---

## 14. Create Subscription Plan (Cashfree)
**Endpoint:** `POST /v1/bullion/partners/subscriptions/create-subscription-plan`

**Controller:** `apps/bullion/apps/partners/resources/subscriptions/subscriptions.controller.ts:78-84`

**Service:** `apps/bullion/apps/partners/resources/subscriptions/subscriptions.service.ts:79-101`

**Calls Cashfree:** ✅ Yes (via `BullionSubscriptionsService.createSubscriptionPlan` → `RecurringPaymentsService.createSubscriptionPlan` → `CashfreePackage.createSubscriptionPlan`)

**Cashfree API Endpoint:** `POST {cashfree_base_url}/pg/plans`

**Description:** Creates a subscription plan with Cashfree for recurring payments.

**Request Body:**
```json
{
  "interval_type": "month" | "year",
  "intervals": "number",
  "plan_name": "string",
  "pg_partner": "CASHFREE",
  "product_id": "string",
  "category": "string",
  "allow_pause_action": "boolean",
  "allow_cancel_action": "boolean",
  "allow_modify_action": "boolean",
  "minimum_sip_amount_kyced": "number",
  "maximum_sip_amount_kyced": "number",
  "minimum_sip_amount_non_kyced": "number",
  "maximum_sip_amount_non_kyced": "number"
}
```

---

## 15. Pause Subscription (Cashfree)
**Endpoint:** `POST /v1/bullion/partners/subscriptions/:subscription_id/pause`

**Controller:** `apps/bullion/apps/partners/resources/subscriptions/subscriptions.controller.ts:31-42`

**Service:** `apps/bullion/apps/partners/resources/subscriptions/subscriptions.service.ts:114-129`

**Calls Cashfree:** ✅ Yes (via `BullionSubscriptionsService.manageSubscription` → `RecurringPaymentsService.manageSubscription` → `CashfreePackage.manageSubscription`)

**Cashfree API Endpoint:** `POST {cashfree_base_url}/pg/subscriptions/:subscription_id/manage`

**Description:** Pauses a subscription with Cashfree.

**Request Body:**
```json
{
  "resume_date": "dd-mm-yyyy" // optional
}
```

---

## 16. Cancel Subscription (Cashfree)
**Endpoint:** `POST /v1/bullion/partners/subscriptions/:subscription_id/cancel`

**Controller:** `apps/bullion/apps/partners/resources/subscriptions/subscriptions.controller.ts:44-50`

**Service:** `apps/bullion/apps/partners/resources/subscriptions/subscriptions.service.ts:130-140`

**Calls Cashfree:** ✅ Yes (via `BullionSubscriptionsService.manageSubscription` → `RecurringPaymentsService.manageSubscription` → `CashfreePackage.manageSubscription`)

**Cashfree API Endpoint:** `POST {cashfree_base_url}/pg/subscriptions/:subscription_id/manage`

**Description:** Cancels a subscription with Cashfree.

**Request Body:** None

---

## 17. Archive Subscription (Cashfree)
**Endpoint:** `POST /v1/bullion/partners/subscriptions/:subscription_id/archive`

**Controller:** `apps/bullion/apps/partners/resources/subscriptions/subscriptions.controller.ts:52-63`

**Service:** `apps/bullion/apps/partners/resources/subscriptions/subscriptions.service.ts:142-156`

**Calls Cashfree:** ❌ No (This is an internal operation, doesn't call Cashfree)

**Description:** Archives a subscription internally (doesn't affect Cashfree subscription).

**Request Body:**
```json
{
  "is_archived": "boolean"
}
```

---

## 18. Activate Subscription (Cashfree)
**Endpoint:** `POST /v1/bullion/partners/subscriptions/:subscription_id/activate`

**Controller:** `apps/bullion/apps/partners/resources/subscriptions/subscriptions.controller.ts:65-71`

**Service:** `apps/bullion/apps/partners/resources/subscriptions/subscriptions.service.ts:158-167`

**Calls Cashfree:** ✅ Yes (via `BullionSubscriptionsService.manageSubscription` → `RecurringPaymentsService.manageSubscription` → `CashfreePackage.manageSubscription`)

**Cashfree API Endpoint:** `POST {cashfree_base_url}/pg/subscriptions/:subscription_id/manage`

**Description:** Activates a subscription with Cashfree.

**Request Body:** None

---

## Summary Table

| # | Endpoint | Method | Calls MMTC | Calls Cashfree | MMTC API Endpoint | Cashfree API Endpoint | Purpose |
|---|----------|--------|------------|----------------|-------------------|----------------------|---------|
| 1 | `/:version/bullion/partners/orders/purchase-quote` | POST | ✅ | ❌ | `/trade/getQuoteBuy` | - | Get purchase quote |
| 2 | `/:version/bullion/partners/orders/:order_id/validate-quote` | POST | ✅ | ❌ | `/trade/validateQuotePartnerPg` | - | Validate quote |
| 3 | `/:version/bullion/partners/orders/:order_id/execute-order` | POST | ✅ | ❌ | `/trade/executeOrderPartnerPg` | - | Execute order |
| 4 | `/:version/bullion/partners/orders/sell-quote` | POST | ✅ | ❌ | `/trade/getQuoteSell` | - | Get sell quote |
| 5 | `/:version/bullion/partners/orders/execute-sell-flow` | POST | ✅ | ❌ | `/trade/executeOrderPartnerPg` | - | Execute sell flow |
| 6 | `/:version/bullion/partners/orders/validate-redeem-order` | POST | ✅ | ❌ | `/redeem/validateRedeemOrderForPartnerPg` | - | Validate redeem order |
| 7 | `/:version/bullion/partners/orders/:order_id/execute-redeem-order` | POST | ✅ | ❌ | `/redeem/executeRedeemOrderForPartnerPg` | - | Execute redeem order |
| 8 | `/v1/bullion/partners/payments/initiate/instant-payment` | POST | ❌ | ✅ | - | `/pg/orders` | Create payment session |
| 9 | `/v1/bullion/partners/payments/initiate/payout` | POST | ❌ | ✅ | - | `/payout/transfers` | Initiate payout |
| 10 | `/v1/bullion/partners/payments/initiate/recurring-payment` | POST | ❌ | ✅ | - | `/pg/subscriptions/pay` | Initiate recurring payment |
| 11 | `/v1/bullion/partners/customers/:customer_id/signup` | POST | ✅ | ❌ | `/customer/createProfile` | - | Register customer |
| 12 | `/v1/bullion/partners/customers/:customer_id/address` | POST | ✅ | ❌ | `/pvt/addUpdateAddress` | - | Add/update address |
| 13 | `/v1/bullion/partners/subscriptions/create-subscription` | POST | ❌ | ✅ | - | `/pg/subscriptions` | Create subscription |
| 14 | `/v1/bullion/partners/subscriptions/create-subscription-plan` | POST | ❌ | ✅ | - | `/pg/plans` | Create subscription plan |
| 15 | `/v1/bullion/partners/subscriptions/:subscription_id/pause` | POST | ❌ | ✅ | - | `/pg/subscriptions/:id/manage` | Pause subscription |
| 16 | `/v1/bullion/partners/subscriptions/:subscription_id/cancel` | POST | ❌ | ✅ | - | `/pg/subscriptions/:id/manage` | Cancel subscription |
| 17 | `/v1/bullion/partners/subscriptions/:subscription_id/archive` | POST | ❌ | ❌ | - | - | Archive subscription (internal) |
| 18 | `/v1/bullion/partners/subscriptions/:subscription_id/activate` | POST | ❌ | ✅ | - | `/pg/subscriptions/:id/manage` | Activate subscription |

---

## Flow Examples

### Buy Order Flow:
1. **Purchase Quote** → `POST /:version/bullion/partners/orders/purchase-quote` (MMTC)
2. **Validate Quote** → `POST /:version/bullion/partners/orders/:order_id/validate-quote` (MMTC)
3. **Initiate Payment** → `POST /v1/bullion/partners/payments/initiate/instant-payment` (Cashfree)
4. **Execute Order** → `POST /:version/bullion/partners/orders/:order_id/execute-order` (MMTC) *[triggered by webhook]*

### Sell Order Flow:
1. **Sell Quote** → `POST /:version/bullion/partners/orders/sell-quote` (MMTC)
2. **Execute Sell Flow** → `POST /:version/bullion/partners/orders/execute-sell-flow` (MMTC)
3. **Initiate Payout** → `POST /v1/bullion/partners/payments/initiate/payout` (Cashfree)

### Redeem Order Flow:
1. **Validate Redeem Order** → `POST /:version/bullion/partners/orders/validate-redeem-order` (MMTC)
2. **Execute Redeem Order** → `POST /:version/bullion/partners/orders/:order_id/execute-redeem-order` (MMTC)

### Subscription Flow:
1. **Create Subscription Plan** → `POST /v1/bullion/partners/subscriptions/create-subscription-plan` (Cashfree)
2. **Create Subscription** → `POST /v1/bullion/partners/subscriptions/create-subscription` (Cashfree)
3. **Pause/Activate/Cancel** → `POST /v1/bullion/partners/subscriptions/:subscription_id/{pause|activate|cancel}` (Cashfree)

---

## Notes

- All endpoints require authentication via `SingleSignOnCustomersGuard`
- Order endpoints are under `/:version/bullion/partners/orders` prefix
- Payment endpoints are under `/v1/bullion/partners/payments` prefix
- Customer endpoints are under `/v1/bullion/partners/customers` prefix
- Subscription endpoints are under `/v1/bullion/partners/subscriptions` prefix
- MMTC endpoints are for order management, quotes, and customer registration
- Cashfree endpoints are for payment processing (instant payments, payouts, recurring payments, and subscriptions)
- Webhook endpoints (`/webhook/instant-payment`, `/webhook/recurring-payment`) receive POST requests from Cashfree but don't make external calls
- Archive subscription is an internal operation and doesn't call Cashfree
