# Assessment — Northstar Wallet: IDOR + Broken Authorization Chain

---

## Question 1 — MCQ

**Which vulnerability allows a normal user to access another user's support ticket?**

- A) SQL Injection on the ticket search endpoint
- B) Cross-Site Scripting in the ticket body
- C) **Insecure Direct Object Reference (IDOR) — the `id` parameter is not validated against the authenticated user's ownership** ✅
- D) CSRF on ticket creation

> **Answer:** C — The `/ticket_view.php?id=` endpoint returns any ticket by ID without checking whether it belongs to the logged-in user.

---

## Question 2 — MCQ

**What was the internal reference `NS-8841` used for?**

- A) A database row identifier
- B) An encryption key
- C) **An internal review system identifier used as the `ref` parameter in a restricted finance endpoint** ✅
- D) A session token embedded in ticket metadata

> **Answer:** C — The leaked ticket note "Finance review pending. Internal ref: NS-8841" gives the attacker the reference needed to access the internal review endpoint.

---

## Question 3 — MCQ

**Why was `/internal/review.php?ref=NS-8841` accessible to a normal user?**

- A) The page had no login requirement
- B) The `ref` parameter bypassed authentication middleware
- C) **The endpoint had no role-based authorization — it checked authentication but not the required finance role** ✅
- D) A server misconfiguration disabled access controls

> **Answer:** C — Authentication (is the user logged in?) and authorization (does this user have the finance role?) are separate controls. The endpoint only checks the former.

---

## Question 4 — Fill in the Blank

**What internal reference value must be supplied in the `ref` parameter to access the confidential financial review page?**

**Answer:** `NS-8841`

> This reference is discovered by performing IDOR on the ticket viewer — incrementing the `id` parameter reveals a ticket belonging to another user that contains "Finance review pending. Internal ref: NS-8841". Supplying this as `?ref=NS-8841` on `/internal/review.php` loads the restricted financial data.

---

## Question 5 — Fill in the Blank

**What is the login username for the normal user account used to begin the IDOR exploitation in this challenge?**

**Answer:** `aarav.m`

> Logging in as `aarav.m` (password `Wallet@123`) provides an authenticated session. From there, the `id` parameter on `/ticket_view.php` is incremented to access other users' tickets and discover the internal reference `NS-8841`.

---

*Lab target:* `http://localhost:8094`
