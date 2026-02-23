# Web Basics – Foundations

---

## 1. What is the Internet?

The Internet is a global network of interconnected computers that communicate using standardized protocols.

It allows devices worldwide to exchange data.

---

## 2. What is the World Wide Web (WWW)?

The Web is a service that runs on top of the Internet.

It allows users to access documents (web pages) using:

* HTTP / HTTPS
* Browsers
* URLs

Other Internet services:

* Email (SMTP)
* File Transfer (FTP)
* SSH
* Streaming

**Important:**
The Web is a subset of the Internet.

---

## 3. What Happens When You Type a URL in the Browser?

Example: `https://example.com`

### Step-by-step process:

1. DNS lookup → Converts domain name into IP address.
2. TCP handshake → Connection established between client and server.
3. HTTP request → Browser sends request.
4. Server processing → Server prepares response.
5. HTTP response → HTML/CSS/JS sent back.
6. Browser parsing → Builds DOM & CSSOM.
7. Rendering → Page displayed.

---

## 4. What is DNS?

DNS (Domain Name System) translates domain names into IP addresses.

Example:

```
google.com → 142.250.183.14
```

Without DNS, we would have to remember IP addresses instead of domain names.

---

## 5. What is a Browser?

A browser is a client application that:

* Sends HTTP requests
* Parses HTML
* Builds DOM
* Applies CSS
* Executes JavaScript
* Renders UI

Examples:

* Chrome
* Firefox
* Safari
* Edge

---

## 6. Client vs Server

Client:

* Requests resources
* Example: Browser

Server:

* Responds to requests
* Hosts website files

---

## 7. What is HTTP?

HTTP (HyperText Transfer Protocol) is a communication protocol used for transferring web resources.

It is:

* Stateless
* Request-Response based

---

## 8. What Does "Stateless" Mean?

Each request is independent.

The server does NOT remember previous requests automatically.

State management is handled using:

* Cookies
* Sessions
* JWT
* LocalStorage

---

## 9. Common HTTP Methods

| Method | Purpose       |
| ------ | ------------- |
| GET    | Retrieve data |
| POST   | Send data     |
| PUT    | Update data   |
| DELETE | Remove data   |

---

## 10. Common Status Codes

| Code | Meaning               |
| ---- | --------------------- |
| 200  | OK                    |
| 301  | Permanent Redirect    |
| 302  | Temporary Redirect    |
| 404  | Not Found             |
| 500  | Internal Server Error |

---

## 11. Rendering Process (High-Level)

1. HTML → DOM
2. CSS → CSSOM
3. DOM + CSSOM → Render Tree
4. Layout calculation
5. Paint to screen

---

