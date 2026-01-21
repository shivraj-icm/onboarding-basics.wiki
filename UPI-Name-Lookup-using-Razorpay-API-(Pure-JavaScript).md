
# Razorpay UPI Name Lookup

## Purpose

 **JavaScript implementation** to fetch the account holder's name for a given UPI ID using Razorpay’s VPA validation API.

---

## Problem Statement

Given a UPI ID (e.g., `someone@okhdfcbank`), we want to:

> Call Razorpay’s API → Validate the UPI → Retrieve the account holder’s name

---

## Required Credentials

From Razorpay Dashboard:

1. **Key ID** (client_id)
2. **Key Secret** (client_secret)

Example:

```
rzp_test_xxxxxxxxxx
xxxxxxxxxxxxxxxxxx
```

⚠️ These credentials must **never** be exposed in frontend or browser code.

---

## Razorpay API Used

### Endpoint

```
POST https://api.razorpay.com/v1/payments/validate/vpa
```

### Request Body

```json
{
  "vpa": "someupi@bank"
}
```

### Authentication

Razorpay uses **Basic Auth**:

```
Authorization: Basic base64(key_id:key_secret)
```

---

## High-Level Approach

1. Accept a UPI ID as input.
2. Base64 encode Razorpay credentials.
3. Call Razorpay’s VPA validation endpoint.
4. Parse the response.
5. Extract and return the `customer_name`.

---

## Implementation

### File: `upi_lookup.js`

```js
const axios = require("axios");

const RAZORPAY_KEY_ID = "rzp_test_xxxxx";
const RAZORPAY_KEY_SECRET = "xxxxxxxxx";

const upiId = "someone@okhdfcbank";

async function getNameFromUpi(upi) {
  try {
    const auth = Buffer.from(
      `${RAZORPAY_KEY_ID}:${RAZORPAY_KEY_SECRET}`
    ).toString("base64");

    const response = await axios.post(
      "https://api.razorpay.com/v1/payments/validate/vpa",
      { vpa: upi },
      {
        headers: {
          "Content-Type": "application/json",
          "Authorization": `Basic ${auth}`
        }
      }
    );

    if (response.data && response.data.customer_name) {
      return response.data.customer_name;
    } else {
      return null;
    }

  } catch (err) {
    console.error("Error:", err.response?.data || err.message);
  }
}

getNameFromUpi(upiId).then(name => {
  console.log("Name:", name);
});
```

---

## Installation & Run

```bash
npm init -y
npm install axios
node upi_lookup.js
```

---

## Expected Response

```json
{
  "success": true,
  "vpa": "abc@okhdfcbank",
  "customer_name": "Ramesh Kumar"
}
```

