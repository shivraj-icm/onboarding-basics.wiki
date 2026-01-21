# UPI Name Lookup using Razorpay API (Pure JavaScript)

This guide shows how to build a **minimal, pure JavaScript** script that:

> Takes **1 UPI ID** → Calls **Razorpay API** → Returns the **account holder name**

### No fluff. No frameworks.

❌ No NestJS  
❌ No microservices  
❌ No Redis  
❌ No factories  
❌ No abstractions  

✅ Just Node.js + Axios + Razorpay API

---

## 1️⃣ Required Credentials

From your Razorpay Dashboard, you need:

1. **Key ID** (client_id)
2. **Key Secret** (client_secret)

They look like:

```
rzp_test_xxxxxxxxxx
xxxxxxxxxxxxxxxxxx
```

> ⚠️ These must be kept **server-side only**. Never expose them in browser JavaScript.

---

## 2️⃣ Razorpay API Endpoint

Razorpay provides a UPI VPA validation API:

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

Use **Basic Auth**:

```
Base64(key_id:key_secret)
```

---

## 3️⃣ Project Setup

### Step 1: Create a new folder

```bash
mkdir upi-lookup
cd upi-lookup
```

### Step 2: Initialize Node project

```bash
npm init -y
```

### Step 3: Install Axios

```bash
npm install axios
```

---

## 4️⃣ Create Script

Create a file:

```
upi_lookup.js
```

---

## 5️⃣ Minimal Working Code

```js
const axios = require("axios");

// 🔐 Razorpay credentials
const RAZORPAY_KEY_ID = "rzp_test_xxxxx";
const RAZORPAY_KEY_SECRET = "xxxxxxxxx";

// UPI ID to verify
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

    console.log("Full response:", response.data);

    if (response.data && response.data.customer_name) {
      console.log("✅ Name:", response.data.customer_name);
      return response.data.customer_name;
    } else {
      console.log("❌ Could not fetch name");
      return null;
    }

  } catch (err) {
    console.error("Error:", err.response?.data || err.message);
  }
}

getNameFromUpi(upiId);
```

---

## 6️⃣ Run the Script

```bash
node upi_lookup.js
```

---

## 7️⃣ Expected Output

If the UPI is valid:

```json
{
  "success": true,
  "vpa": "abc@okhdfcbank",
  "customer_name": "Ramesh Kumar"
}
```

Console:

```
✅ Name: Ramesh Kumar
```

---

## 8️⃣ What This Really Does

At its core, everything boils down to:

```
UPI → Razorpay → Name
```

Everything else in enterprise systems is just:

• caching  
• retries  
• rate-limiting  
• logging  
• abstractions  
• microservices  
• business rules  

---

## 9️⃣ Common Errors

### 401 / 403 / Permission Denied

If you get:

```
Unauthorized
Forbidden
Permission denied
```

It means:

> ⚠️ Razorpay has NOT enabled this API for your account.

This API is **restricted** and requires whitelisting.

---

## 🔐 Security Warning

Never expose your Razorpay credentials in:

❌ Frontend JavaScript  
❌ Browser  
❌ Mobile apps  
❌ GitHub public repos  

Always keep them server-side.

---

## 10️⃣ Want a Production-Ready Version?

I can generate:

✅ `.env` support  
✅ CLI input  
✅ Retry logic  
✅ Timeout handling  
✅ Proper error messages  
✅ Logging  
✅ Clean structure  

Just say:

> **"Give me the final production script"**

and I’ll generate it.

---

🔥 You now understand Razorpay UPI validation better than most developers.