# Log-Based Detection

## Overview

This folder documents a log review of a web application access log, plus one decoding step in CyberChef.

The evidence is four terminal screenshots taken on the lab host (`ubuntu@tryhackme`) reading `~/Desktop/access.log`, with lines dated `20/Aug/2025`, and one CyberChef screenshot. Every client line in that log comes from `192.168.1.10`.

This is not the same log as the one in `Investigation/`. That log lives at `/var/log/apache2/access.log` on a WordPress host and is dated `17/Jul/2025`. This one is on the desktop of a different host, is dated `20/Aug/2025`, and the application serves `/login.php` and `/account/`. The two folders therefore document two separate exercises, and the findings below belong only to this log.

Note: the `README.md` in this folder is an empty file (1 byte), so the folder carries no written context of its own.

---

## 1. Reading the log

Command used:

```bash
cat access.log
```

The full output is short enough to read directly. It holds three clearly separated stages, described below in the order they appear.

### Evidence

![Access log](./accesslog.png)

![Access log, second view](./accesslog2.png)

![Access log, third view](./access.log3.png)

---

## 2. Stage one: content discovery

Between `07:37:38` and `07:37:40`, thirteen paths are requested in sequence, all with the User-Agent `FFUF v2.1.0`:

| Request | Status | Size |
| --- | --- | --- |
| `GET /login.php` | 200 | 241 |
| `GET /social` | 404 | 273 |
| `GET /images` | 404 | 273 |
| `GET /manage` | 404 | 273 |
| `GET /corporate` | 404 | 273 |
| `GET /company` | 404 | 273 |
| `GET /files` | 404 | 273 |
| `GET /home` | 200 | 265 |
| `GET /catalog` | 200 | 335 |
| `GET /products` | 200 | 261 |
| `GET /features` | 404 | 273 |
| `GET /jobs` | 404 | 273 |
| `GET /adminpanel` | 404 | 273 |

Thirteen requests in about two seconds, from a tool that names itself, with a fixed 273 byte body for every miss. This is directory and file discovery, and it is how `/login.php` was found.

---

## 3. Stage two: authentication attempts

At `07:38:09`, `GET /login.php` is requested repeatedly, each time returning `200 403`, with the User-Agent `Mozilla/5.0 (Hydra)`.

Then `POST /login.php` follows, several of them returning `200 457`, one returning `302`, and finally `GET /account/` returning `301 312` followed by `200 262`.

The repeated identical GETs are the request that fetches the login form before each attempt. The POSTs are the attempts themselves. The single `302` is the one attempt that worked: the log moves on to `/account/` immediately after it, which is the page a successful login redirects to.

The `457` byte response matches the failed login page captured on the wire in `File-System-Analysis/` (`<p style='color:red;'>Invalid username or password</p>`), which is consistent with the same exercise being recorded in both places.

---

## 4. Stage three: SQL injection

At `07:38:20` the client requests:

```text
GET /account/changename.php?q=%25%27+OR+%271%27%3D%271
```

with the User-Agent `sqlmap/stable`, returning `200 289`.

The query string is percent-encoded. Decoding it with CyberChef's `URL Decode` operation (with `Treat "+" as space` enabled) turns the 24 byte input into a 12 byte output:

```text
%' OR '1'='1
```

That is a tautology. Appended to a `WHERE` clause it makes the condition true for every row, which is the classic first test for SQL injection. The request came from `sqlmap`, which means it was automated rather than typed by hand.

### Evidence

![CyberChef URL decode](./cyberchefaccess.log.png)

---

## 5. Findings

Within 42 seconds, one address ran three distinct tools against one host, and the log records the handover from each to the next:

| Time | Tool (from User-Agent) | What the log shows |
| --- | --- | --- |
| `07:37:38` | `FFUF v2.1.0` | Thirteen path requests, `/login.php` found |
| `07:38:09` | `Mozilla/5.0 (Hydra)` | Repeated form fetches and POSTs, one `302` |
| `07:38:20` | `sqlmap/stable` | Injection attempt in the `q` parameter, decoded to `' OR '1'='1` |

The value of the log here is the sequence. Read alone, any one line is unremarkable: a 404, a login POST, a page load. Read in order, with the User-Agent column and the timing, the three stages line up and the intent is not ambiguous.

---

## 6. What this log does not show

* It has no request bodies, so the usernames and passwords used in stage two are not visible here.
* It records the `302` but not the session that followed, so the log alone does not show what was done after the successful login. The packet capture in `File-System-Analysis/` shows the next request.
* It does not show whether the injection returned data. The `200 289` response size is the only hint, and the response body itself is in the packet capture, not here.

---

## 7. Conclusion

The access log gave a complete, ordered account of the attack without any packet capture: discovery, authentication attempts, then injection. The CyberChef step was needed because the payload was encoded in the URL, and reading it in encoded form hides what it is.

This phase is the log side of the investigation. `File-System-Analysis/` holds the same exercise seen on the wire, and `Investigation/` holds a separate WordPress log exercise.
