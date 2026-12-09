# Log-Based Detection

Evidence for a review of a web application access log dated `20/Aug/2025`, read on the lab host (`ubuntu@tryhackme`) from `~/Desktop/access.log`. Every client line in that log comes from `192.168.1.10`.

## Files

| File | What it shows |
| --- | --- |
| `accesslog.png` | The log read with `cat access.log` |
| `accesslog2.png` | A second view of the same log |
| `access.log3.png` | A third view of the same log |
| `cyberchefaccess.log.png` | CyberChef URL decode of the SQL injection payload |
| `analysis.md` | The writeup of the three stages below |

## What the analysis covers

[`analysis.md`](./analysis.md) walks the log in the order it was written:

1. Content discovery: thirteen path requests in about two seconds, all with the User-Agent `FFUF v2.1.0`, which is how `/login.php` was found.
2. Authentication attempts: repeated `GET /login.php` fetches and `POST` attempts with the User-Agent `Mozilla/5.0 (Hydra)`, one of which returns `302`.
3. SQL injection: a request to `/account/changename.php?q=...` with the User-Agent `sqlmap/stable`, whose query string decodes to a tautology.

## Scope

This folder covers one exercise. The WordPress log dated `17/Jul/2025` in [`../Investigation/`](../Investigation/) is a separate one, and [`../Network-Traffic-Analysis/`](../Network-Traffic-Analysis/) holds the packet capture for the traffic this log records.
