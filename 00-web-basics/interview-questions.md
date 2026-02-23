
# Web Basics – Interview Questions

---

## 1. What happens when you type a URL in the browser?

Answer Structure:

* DNS resolution
* TCP handshake
* HTTP request
* Server response
* Browser parsing
* DOM & CSSOM creation
* Render tree
* Layout & paint

Keep answer structured and sequential.

---

## 2. What is DNS?

DNS converts human-readable domain names into IP addresses so computers can communicate.

---

## 3. What is the difference between HTTP and HTTPS?

HTTPS:

* Encrypted using SSL/TLS
* Secure communication
* Protects data in transit

HTTP:

* Not encrypted

---

## 4. What does stateless mean in HTTP?

HTTP does not store previous request data automatically.

Each request is independent.

---

## 5. What is the difference between 301 and 302?

301 → Permanent redirect
302 → Temporary redirect

301 affects SEO permanently.

---

Now copy this into:

```
00-Web-Basics/twisted-interview-questions.md
```

---

# Web Basics – Twisted Interview Questions

---

## 1. If HTTP is stateless, how do websites remember login?

Answer:

Using:

* Cookies
* Sessions
* JWT tokens
* Local storage

---

## 2. Does the browser execute HTML?

No.

HTML is parsed, not executed.

JavaScript is executed.

---

## 3. Is the Web the same as the Internet?

No.

The Web is a service that runs on the Internet.

---
