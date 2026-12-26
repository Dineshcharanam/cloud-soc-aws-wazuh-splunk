# Packet Forwarding & Web Traffic Analysis Notes
**Tools:** Wireshark · Burp Suite Community · OWASP Juice Shop (Controlled Docker/Lab Target)

> **Authorized Testing Only:** All web and packet inspection exercises were performed strictly inside an isolated lab environment against **OWASP Juice Shop** (an intentionally vulnerable training app).

---

## 1. Burp Suite — Intercepting & Forwarding HTTP Requests

Workflow used to inspect how client requests travel to the server and how responses come back:

1. **Configure Proxy Listener:** `127.0.0.1:8080` in Burp Suite (*Proxy → Proxy Settings*).
2. **Route Browser Traffic:** Send browser traffic through the local proxy (Burp Chromium or FoxyProxy).
3. **Intercept → Inspect → Forward:**
   - Pause outgoing requests in **Proxy → Intercept**.
   - Inspect HTTP method (`GET`/`POST`), target path (e.g., `/rest/user/login`), headers (`Host`, `Cookie`, `Authorization`), and body payload.
   - Click **Forward** to release the packet to the server, or **Drop** to block it.
4. **Repeat & Validate (Repeater):** Send interesting requests to **Repeater** to test input validation behavior safely (e.g., SQLi login check, reflected/stored XSS handling, access control ID tampering) and compare HTTP status codes (`200`, `401`, `403`, `500`) and response lengths.

---

## 2. Wireshark — Observing Packet Forwarding & Attack Signatures

Practical display filters used while reproducing lab traffic:

| What to Observe | Wireshark Display Filter | Key Clue |
|---|---|---|
| Traffic to/from Juice Shop lab port | `tcp.port == 3000` | Request/response flow, HTTP payloads |
| HTTP login & form submissions | `http.request.method == "POST"` | Cleartext credentials/payloads when TLS isn't used |
| TCP SYN bursts (scan / repeated retries) | `tcp.flags.syn == 1 && tcp.flags.ack == 0` | High volume of connection attempts from one source IP |
| Failed / refused connections (RST) | `tcp.flags.reset == 1` | Closed ports or abrupt server disconnects |
| SSH brute-force connection volume | `tcp.port == 22` | Repeated handshakes from `<SRC_IP>` to Ubuntu EC2 |
| DNS lookups from endpoint | `dns` | Unusual or unexpected domain queries |
| Follow full TCP stream | Right-click packet → **Follow → TCP Stream** | Reconstructs the complete request/response exchange |

---

## 3. OWASP Top 10 Findings Investigated (Juice Shop Lab)

- **SQL Injection (`A03`):** Observed how unsanitized login input alters server-side query behavior when intercepted & forwarded via Burp Suite.
- **Cross-Site Scripting / XSS (`A03`):** Verified reflected/DOM input handling and the importance of output encoding + Content Security Policy (CSP).
- **Broken Access Control (`A01`):** Reviewed how modifying identifiers or accessing restricted routes without server-side authorization checks exposes unauthorized data.
- **Identification & Authentication Failures (`A07`):** Connected missing rate-limiting / lockout controls directly to the **brute-force alerts** detected in Wazuh and Splunk.

---

## Why This Matters for an L1 SOC Analyst

When a SIEM triggers a web or authentication alert, knowing **what normal TCP/HTTP forwarding looks like in Wireshark and Burp Suite** helps distinguish benign scanner/health-check noise from genuine exploitation attempts—and lets you attach concrete packet/request evidence when escalating to L2.
