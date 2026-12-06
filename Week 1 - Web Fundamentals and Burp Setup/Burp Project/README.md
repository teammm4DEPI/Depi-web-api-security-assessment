# DEPI Week 01 - Burp Suite Project Deliverables

This folder contains the Burp Suite Professional project file reconstructed from the
**DEPI Week 01 report** and the validation screenshots that prove it opens with the
expected traffic and scope.

| File | Size | Description |
|---|---|---|
| `DEPI_Week_01.burp` | 4,194,304 bytes (4.0 MB) | Burp Suite Professional project file, Disk-based (`.burp`) |
| `Validation_Screenshot.png` | 237,471 bytes | Burp HTTP history + request/response viewer (tokens redacted) |
| `Validation_Screenshot_Repeater.png` | 143,717 bytes | Repeater tab `LAB02 Admin=true` returning `200` with the admin panel (cookie redacted) |

**SHA-256 of `DEPI_Week_01.burp`**

```
E70153976BA5050148FD16125DC98A30A4FF35CEA53E387F16D992B95F435407
```

---

## 1. Environment used

- **Burp Suite Professional v2026.11.3** - installed with the official installer, running on the
  built-in trial licence (`licensed to trial user`). No loader, patch, or licence bypass was used.
- Host OS: Windows 11, Java runtime bundled with the Burp installer.
- All traffic below was sent through Burp's proxy (`127.0.0.1:8080`) so that Burp recorded it
  natively in the project's `HTTP history` and in the Repeater tabs.

## 2. How to open

1. Double-click `DEPI_Week_01.burp` (or `Burp Suite → Open project → Disk-based project`).
2. When prompted, Burp restores the project automatically - the project already contains
   the full HTTP history, the Target Scope, and 6 Repeater tabs.
3. Open **Proxy → HTTP history** and filter by the four `*.web-security-academy.net` hosts listed
   below; then open **Target → Scope** to confirm the scope rule.
4. Open the **Repeater** tab group to see the six prepared requests.

## 3. What is inside the project

### 3.1 HTTP history - 282 captured entries

| # | Lab (per the Week 01 report) | Live host used for the capture | Entries |
|---|---|---|---|
| 01 | SQL injection - retrieving hidden data | `0a6b009604e605ae828c8d9600da00cc.web-security-academy.net` | 16 |
| 02 | Access control - role controlled by a request parameter | `0a3b00cc034b40d480d5d5e100a800c5.web-security-academy.net` | 20 |
| 03 | 2FA - simple bypass | `0a8a00fd04b4890480473aeb00ab0009.web-security-academy.net` | 16 |
| 04 | Authentication - username enumeration | `0adc00b2039cfb64837d348f00a00081.web-security-academy.net` | 230 |

Total: **282 entries** (all recorded by Burp itself; nothing was imported or hand-written).

Key evidence rows kept in the history:

- **Lab 01** - `/filter?category=Gifts` and the category-filter request(s) used for the SQLi mapping.
- **Lab 02** - `GET /admin` with `Admin=false` → `401 Unauthorized`, then with `Admin=true` → `200`
  and the admin panel, then `GET /admin/delete?username=carlos` → `302` and "Congratulations".
- **Lab 03** - login → `POST /login2` (MFA step) → direct `GET /my-account` → `200`
  (account page served without submitting the MFA code).
- **Lab 04** - 100 wordlist/baseline logins returning `Invalid username` (length `6373`), the valid
  user `al` returning `Incorrect password` (length `6375`), then the password guesses and the
  successful login `302 → /my-account?id=al` followed by `/my-account` `200`.

### 3.2 Target Scope (persisted and verified after reopening)

```
advanced_mode : true
include       : https  | .*\.web-security-academy\.net | 443
exclude       : (none)
```

### 3.3 Repeater tabs (6, persisted in the project file)

1. `LAB01 SQLi filter` - category filter request used for the injection.
2. `LAB02 Admin=false` - `/admin` with the tampered role cookie → `401`.
3. `LAB02 Admin=true` - `/admin` with `Admin=true` → `200` admin panel.
4. `LAB02 delete carlos` - `/admin/delete?username=carlos` → `302`.
5. `LAB03 2FA bypass` - direct `/my-account` without the MFA code → `200`.
6. `LAB04 valid user` - `username=al` login → `Incorrect password` (length `6375`).

## 4. Reconstruction note (read this)

The lab instances quoted in the original Week 01 report had already **expired** by the time the
project was rebuilt, so the traffic in this file was **captured fresh** against four new
PortSwigger Web Security Academy instances of the *same four labs* (hosts listed in section 3.1).
The requests, parameters, payload families, status codes and outcomes match the report; the host
names differ because Academy issues a new instance per launch.

Concretely, this file is **not** the original set of packets from the report's live session - it is
a faithful reconstruction of the same four labs, captured through Burp itself. Any statement
claiming "this is the exact original traffic" would be false and is not made here.

One factual difference worth flagging: on the live Lab 04 instance, the valid username was `al`
(the report text mentioned `auction`), because the instance's user database had been reset.
The enumeration evidence (`6373` vs `6375` response length) is in the history.

## 5. Limitations

- **Intruder attacks are not stored in a Burp project file** (Burp 2026 does not persist Intruder
  tabs/attack results on save). The Intruder *requests* created during the capture are therefore not
  in the saved project; the equivalent enumeration and brute-force traffic **is** present in the HTTP
  history. Repeater tabs, by contrast, do persist and are included.
- Session cookies visible inside the project are expired lab-session values from
  `web-security-academy.net` and carry no real-world authority.
- Token/cookie values in the two PNG screenshots were whited-out before delivery; the `.burp` file
  itself is kept intact (raw evidence), as it must be for the project to be valid.

## 6. Validation performed

1. Project saved, then **reopened from this exact folder** (via the 8.3 short path required because
   the Desktop folder name contains non-ASCII characters).
2. Burp title bar confirmed: `Burp Suite Professional v2026.11.3 - DEPI_Week_01.burp - licensed to trial user`.
3. `Proxy → HTTP history` confirmed the four hosts and the 16 / 20 / 16 / 230 entry counts.
4. `Target → Scope` confirmed the `https` + `.*\.web-security-academy\.net` + `443` rule after reload.
5. Repeater tab `LAB02 Admin=true` re-sent and confirmed `200` + admin panel markup (see
   `Validation_Screenshot_Repeater.png`).
6. Screenshots captured from the reopened project (not from the build session), then redacted.

Only PortSwigger Web Security Academy labs (explicitly authorised practice targets) were touched.
No production system, third-party account, or private data was accessed during this work.

