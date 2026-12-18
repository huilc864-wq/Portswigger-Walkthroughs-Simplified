# 🏁 Race Conditions Labs — Simplified Walkthrough

> **Quick Reference Guide for Burp Suite Race Condition Labs**
> 

---

## **📦 Lab 1: Limit Overrun Race Conditions**

**Difficulty:** 🟢 APPRENTICE

### **🎯 Objective**

Purchase a **Lightweight L33t Leather Jacket** at an unintended price using race conditions.

### **📝 Walkthrough**

- **Understand the Mechanism**
    - Log in with `wiener:peter`
    - Buy cheapest item + apply discount code
    - Study cart endpoints: `POST /cart` and `POST /cart/coupon`
    - Note: Applying coupon twice → "Coupon already applied"
- **Find the Race Window**
    - Cart state stored server-side in session
    - Race window exists between coupon application and database update
- **Benchmark Behavior**
    - Send 20 duplicate `POST /cart/coupon` requests **sequentially**
    - Result: First succeeds, rest fail with "Coupon already applied"
- **Probe for Clues**
    - Send same 20 requests **in parallel**
    - Result: Multiple requests show "successfully applied"
- **Exploit**
    - Remove codes, add leather jacket to cart
    - Send parallel coupon requests
    - Refresh cart → Check if total < store credit
    - Purchase jacket → ✅ **Lab Solved**

### **✅ Success Criteria**

text

```
Order total < Store credit → Purchase → Lab Complete!
```

---

## **🔐 Lab 2: Bypassing Rate Limits via Race Conditions**

**Difficulty:** 🟡 PRACTITIONER

### **🎯 Objective**

Brute-force Carlos's password by bypassing rate limiting, then delete user Carlos.

### **📝 Walkthrough**

- **Understand the Mechanism**
    - Login rate limit: 3 failed attempts → temporary lockout
    - Rate limit is **per-username** (stored server-side)
- **Find the Race Window**
    - Gap between login submission and counter increment
    - Exploit this to submit >3 attempts before lockout
- **Benchmark Behavior**
    - Send 20 login attempts **sequentially** → Locked out after 3
    - Send 20 login attempts **in parallel** → More than 3 processed!
- **Exploit with Turbo Intruder**
    - Send `POST /login` to Turbo Intruder
    - Change username to `carlos`
    - Use `race-single-packet-attack.py` template
    - Load password list from clipboard
- **Attack Script Essentials**
    
    python
    
    ```
    engine = RequestEngine(..., engine=Engine.BURP2)
    for password in passwords:
        engine.queue(target.req, password, gate='1')
    engine.openGate('1')
    ```
    
- **Analyze Results**
    - Look for `302` response → Successful login!
    - Note the working password
- **Complete the Lab**
    - Log in as Carlos
    - Access admin panel → Delete Carlos → ✅ **Lab Solved**

### **⚠️ Time Limit: 15 minutes (reset if needed)**

---

## **🔗 Lab 3: Multi-Endpoint Race Conditions**

**Difficulty:** 🟡 PRACTITIONER

### **🎯 Objective**

Purchase **Lightweight L33t Leather Jacket** by exploiting race condition between cart and checkout.

### **📝 Walkthrough**

- **Understand the Mechanism**
    - Endpoints: `POST /cart` (add item) and `POST /cart/checkout` (submit order)
    - Race window between order validation and confirmation
- **Benchmark Behavior**
    - Add GET homepage request to "warm" connection
    - Send `POST /cart` + `POST /cart/checkout` sequentially
    - Observe timing differences
- **Test the Concept**
    - Cart: 1 gift card
    - Modify `POST /cart` → `productId=1` (leather jacket)
    - Send sequentially → "Insufficient funds" (expected)
- **Exploit**
    - Remove jacket, add gift card
    - Send `POST /cart` + `POST /cart/checkout` **in parallel**
    - Check response:
        - `200` → Check if jacket purchased! ✅
        - "Insufficient funds" → Retry

### **💡 Pro Tip**

> Use gift cards to redeem store credit and avoid running out of funds!
> 

---

## **📧 Lab 4: Single-Endpoint Race Conditions**

**Difficulty:** 🟡 PRACTITIONER

### **🎯 Objective**

Claim `carlos@ginandjuice.shop` email to inherit admin privileges.

### **📝 Walkthrough**

- **Understand the Mechanism**
    - Email change sends confirmation link with unique token
    - Only **one pending email** stored at a time
    - Race window: email task start vs. database retrieval
- **Benchmark Behavior**
    - Send 20 `POST /my-account/change-email` requests
    - Each with unique email (test1@, test2@, etc.)
    - Send **sequentially** → 1 email per request
- **Probe for Clues**
    - Send same requests **in parallel**
    - Result: Confirmation emails sent to **wrong addresses**!
- **Exploit**
    - Create group with 2 requests:
        - Request 1: `anything@exploit-server.net`
        - Request 2: `carlos@ginandjuice.shop`
    - Send **in parallel**
    - Check inbox for email with `carlos@ginandjuice.shop` in body
    - Click confirmation link
- **Complete the Lab**
    - Access admin panel → Delete Carlos → ✅ **Lab Solved**

### **🔑 Key Insight**

> The race condition causes email template to use wrong address from database!
> 

---

## **⏰ Lab 5: Exploiting Time-Sensitive Vulnerabilities**

**Difficulty:** 🟡 PRACTITIONER

### **🎯 Objective**

Exploit predictable password reset tokens based on timestamps.

### **📝 Walkthrough**

- **Understand the Mechanism**
    - Password reset generates token (hash with timestamp input)
    - Token changes each request → Contains internal state
    - Username NOT included in hash
- **Bypass Session Locking**
    - PHP back-end processes 1 request per session at a time
    - Solution: Use **two different sessions**
    - Get new session cookie + CSRF token from `GET /forgot-password`
- **Confirm Vulnerability**
    - Send two `POST /forgot-password` requests **in parallel**
    - When response times match → Tokens are identical!
    - Proof: Timestamp is hash input
- **Exploit**
    - Request 1: username = `wiener`
    - Request 2: username = `carlos`
    - Send **in parallel** with matching timestamps
    - Both users get **same token**
    - Check inbox → Get token from your email
    - Change username in URL to `carlos`
- **Complete the Lab**
    - Set new password for Carlos
    - Log in as Carlos
    - Access admin panel → Delete Carlos → ✅ **Lab Solved**

### **💡 Retry Tip**

> If login fails, resend parallel requests and try again!
> 

---

## **🎫 Lab 6: Exploiting Time-Sensitive Vulnerabilities (Registration)**

**Difficulty:** 🟡 PRACTITIONER

### **🎯 Objective**

Exploit race condition during registration to confirm account with null token.

### **📝 Walkthrough**

- **Understand the Mechanism**
    - Registration requires `@ginandjuice.shop` email
    - Confirmation via `POST /confirm?token=X`
    - Race window: user creation vs. token storage
    - Null token may be valid temporarily
- **Probe for Clues**
    - Test token values:
        - Arbitrary token → "Incorrect token"
        - No token → "Missing parameter"
        - Empty token → "Forbidden"
        - `token[]=` (empty array) → "Invalid token: Array"
- **Benchmark Behavior**
    - Confirmation response arrives **faster** than registration
    - Need to delay confirmation to hit race window
- **Exploit with Turbo Intruder**
    
    python
    
    ```
    confirmationReq = '''POST /confirm?token[]= HTTP/2
    Host: YOUR-LAB-ID.web-security-academy.net
    Cookie: phpsessionid=YOUR-SESSION
    Content-Length: 0
    '''
    
    for attempt in range(20):
        username = 'User' + str(attempt)
        engine.queue(target.req, username, gate=str(attempt))
        for i in range(50):
            engine.queue(confirmationReq, gate=str(attempt))
        engine.openGate(str(attempt))
    ```
    
- **Analyze Results**
    - Sort by Length column
    - Look for `200` response: "Account registration for user X successful"
    - Note the username
- **Complete the Lab**
    - Log in with discovered username + static password
    - Access admin panel → Delete Carlos → ✅ **Lab Solved**

### **🔑 Key Insight**

> Empty array `token[]=` matches uninitialized token during race window!
> 

---

## **📊 Quick Comparison Table**

| **Lab** | **Type** | **Key Technique** | **Tool** |
| --- | --- | --- | --- |
| 1 | Coupon Race | Parallel coupon requests | Repeater |
| 2 | Rate Limit Bypass | Single-packet attack | Turbo Intruder |
| 3 | Multi-Endpoint | Cart + Checkout race | Repeater |
| 4 | Single-Endpoint | Email collision | Repeater |
| 5 | Time-Sensitive | Timestamp hash collision | Repeater |
| 6 | Registration Race | Null token exploit | Turbo Intruder |

---

## **🛠️ Essential Tools**

- **Burp Suite 2023.9+** (required)
- **Turbo Intruder** (BApp Store)
- **Repeater** (for manual testing)
- **Parallel requests** (single-packet attack)

---

## **📌 Key Concepts Summary**

- **Race Window** = Time between operation start and state update
- **Single-Packet Attack** = Send multiple requests in one TCP packet
- **Gate Mechanism** = Hold requests until `openGate()` called
- **Session Locking** = PHP processes 1 request per session
- **Solution:** Use multiple sessions for true parallelism

---

> **🎓 Pro Tip:** Always benchmark sequential vs. parallel behavior first to confirm race condition exists!
>