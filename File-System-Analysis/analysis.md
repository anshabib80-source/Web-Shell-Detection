# Network Traffic Analysis

## Overview

This phase works through packet captures in Wireshark: the HTTP requests and responses, three individual TCP streams, and the response codes.

The folder holds seven screenshots, and they come from two different captures:

* `traffic.pcap`, six screenshots, recorded `2025-08-20` between `192.168.1.10` and `192.168.1.9` on port 80. This is the same exercise whose access log is analysed in `Log-Based-Detection/`.
* `packets-2020-06-03T22_47_41.080415Z.pcap`, one screenshot (`tcpstreameq0.png`), recorded `2020-06-03`. It is unrelated to the traffic above and is described separately in section 7.

A note on naming: despite the folder name, the repository contains no file-system artifacts for this exercise. There is no directory listing, no file hash and no `find` or `ls` output anywhere in the repo. What this folder holds is network evidence. The repository README also links this phase as `./Network-Traffic-Analysis/`, which is not the folder name.

---

## 1. HTTP traffic

Filter used:

```text
http
```

The filter reduces `traffic.pcap` from 446 packets to 76 displayed (`17.0%`). The requests from `192.168.1.10` to `192.168.1.9` at `07:37:38` are:

`/login.php`, `/products`, `/social`, `/images`, `/manage`, `/home`, `/corporate`, `/files`, `/catalog`, `/company`, `/features`, `/jobs`, `/adminpanel`

These are the same paths, in the same order, as the `FFUF v2.1.0` lines in the access log of the other exercise. The capture and the log are two views of one event.

The responses show the split between what exists and what does not. Wireshark prints the packet length first, then the status line, so `500 404 Not Found` is a 500 byte packet carrying a 404. The paths that exist answer `200 OK` (671, 531 and 535 byte packets in this view); the rest answer `404 Not Found` in a uniform 500 byte packet.

### Evidence

![HTTP traffic](./http.png)

---

## 2. Repeated login requests

Filter used:

```text
http
```

Narrowed to the second of activity, the pattern is eleven `GET /login.php HTTP/1.0` requests of 145 bytes each, inside `07:38:09.629` to `.639`, every one answered by an 828 byte `200 OK`. Three `POST /login.php` requests follow at `.736` to `.740`, of 296, 294 and 293 bytes, with `Content-Type: application/x-www-form-urlencoded`, also answered by 828 byte `200 OK`.

Eleven form fetches in ten milliseconds, then POSTs. No person does that. This is the Hydra brute force whose log lines sit at `07:38:09` in `Log-Based-Detection/`.

### Evidence

![Repeated login requests](./http1.png)

---

## 3. A failed login attempt, stream 34

Filter used:

```text
tcp.stream eq 34
```

Frame 343, 299 bytes, `192.168.1.10` to `192.168.1.9`:

```text
POST /login.php HTTP/1.0
Host: 192.168.1.9
User-Agent: Mozilla/5.0 (Hydra)
Content-Length: 38
Content-Type: application/x-www-form-urlencoded
Cookie: PHPSESSID=...
```

The server answers `HTTP/1.1 200 OK`, `Content-Length: 457`, with the body:

```html
<p style='color:red;'>Invalid username or password</p>
```

The form body carries a username and a password in clear text over HTTP. I am not reproducing them here.

Two things are worth taking from this stream. The 457 byte length is the same value the access log records for the failed POSTs, which is how the log and the capture were tied together. And the credentials travel unencrypted, which means anyone on the path has them.

### Evidence

![TCP stream 34](./tcpstreameq32.png)

---

## 4. Response code 302

Filter used:

```text
http.response.code==302
```

Exactly one packet in the whole capture matches, `1` of `446` (`0.2%`):

| Frame | Time | Source | Destination | Info |
| --- | --- | --- | --- | --- |
| 327 | `2025-08-20 07:38:09.816612` | `192.168.1.9` | `192.168.1.10` | `365 HTTP/1.1 302 Found` |

The packet carries `Location: /account/`, and the request it answers is `http://192.168.1.9/login.php`. One attempt out of the run succeeded, and the server redirected it to the account page.

### Evidence

![HTTP 302 response](./httpresponsecode.png)

---

## 5. The successful login, stream 32

The same filter, followed into the stream, shows the request behind that 302. Frame 303 is a `POST /login.php HTTP/1.0` from `192.168.1.10` with `User-Agent: Mozilla/5.0 (Hydra)`, `Content-Length: 42`, and a form body. The response is frame 327, the `302 Found` with `Location: /account/`.

The credentials in this request are the working pair. They are visible in the screenshot and are not reproduced here.

### Evidence

![HTTP 302 response, stream view](./httpresponsecode1.png)

---

## 6. SQL injection, stream 44

Filter used:

```text
tcp.stream eq 44
```

Frame 442, 717 bytes, carries a request whose `Referer` is:

```text
http://192.168.1.9/account/changename.php?q=%25%27+OR+%271%27%3D%271...
```

The response is `HTTP/1.1 200 OK`, `Content-Length: 289`, and the page returns a `Change Username` form together with its own debug line:

```text
DEBUG: SQL Query: SELECT id, username, email FROM users WHERE username LIKE '%' OR '1'='1'
```

followed by result rows for `alice`, `bob` and `admin` (the third row is cut off at the window edge).

This is the decisive evidence in the capture. The application printed the query it built, so the injection does not have to be inferred from a payload: the `q` value was concatenated into a `LIKE` clause, the tautology `' OR '1'='1` made the condition true for every row, and the page returned every user in the table. The same request appears in the access log at `07:38:20` with the User-Agent `sqlmap/stable`, returning `200 289`, which matches this response length exactly.

### Evidence

![TCP stream 44](./tcpstreameq44.png)

---

## 7. A separate capture: executable download (stream 0)

`tcpstreameq0.png` does not belong to `traffic.pcap`. The window title shows `packets-2020-06-03T22_47_41.080415Z.pcap`, the host addresses are different, and the date is `2020-06-03`. It is kept here as a second exercise, not as corroboration of anything above.

Filter used:

```text
tcp.stream eq 0
```

Frame 4, `10.6.3.102:49517` to `185.118.164.8`:

```text
GET /czwih/fxla.php?l=gapi.cab HTTP/1.1
Accept: */*
Accept-Encoding: gzip, deflate
User-Agent: Mozilla/4.0 (compatible; MSIE 7.0; Windows NT 10.0; WOW64; Trident/8.0; .NET4.0C; .NET4.0E)
Host: aw98dnkyinsulirg.be.com
Connection: Keep-Alive
```

The response:

```text
HTTP/1.1 200 OK
Server: Apache/2.2.15 (CentOS)
X-Powered-By: PHP/7.2.31
Content-Disposition: attachment; filename="gapi.cab"
Content-Length: 311808
Content-Type: application/octet-stream
```

The stream body starts with `MZ`, followed by the string `This program cannot be run in DOS mode.` The file is named `.cab` and served as an octet stream, but its first bytes are the header of a Windows executable.

Several details point the same way: a PHP script with a random-looking path (`/czwih/fxla.php`) delivering a file, a host name that looks generated (`aw98dnkyinsulirg.be.com`), a download that names itself an attachment to force a save rather than a render, and an old MSIE User-Agent. The Brim window open beside Wireshark lists the alert `ET POLICY PE EXE or DLL Windows file download` for this traffic.

### Evidence

![TCP stream 0](./tcpstreameq0.png)

---

## 8. Findings

* `traffic.pcap` contains one brute force against `/login.php` (eleven form fetches in ten milliseconds, then POSTs) and exactly one successful login, visible as the only `302` in the capture.
* The capture contains the request bodies the access log cannot show, including the credentials used. Over HTTP they are readable to anyone on the path.
* The injection in stream 44 is proven by the server's own debug output, which prints the query and returns every row.
* The `.cab` download in section 7 is a separate capture, kept as its own exercise.

---

## 9. Conclusion

Packet capture adds what logs leave out. The access log could show that a login succeeded and that an injection request returned `289` bytes; only the capture shows the password sent in clear text, the failed-login page of 457 bytes that identifies the attempt, and the query the application built from the injected value.

The two phases together cover the same exercise from both ends: what the server recorded, and what crossed the wire.
