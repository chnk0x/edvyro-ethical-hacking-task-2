# Service Inventory

## Target
- Application: Vidyanta Notice Board
- URL: http://127.0.0.1:4871/
- Scope: Local practice target
- Listening address: 127.0.0.1:4871

## Service
| Port | Service | Technology | Version |
|---|---|---|---|
| 4871/TCP | HTTP | Node.js / Express | Exact version unknown |

Evidence: 06-service-scan.txt

## Routes
| Route | Purpose |
|---|---|
| / | Homepage |
| /login | Login |
| /search | Search notices |
| /notices/1 | Notice 1 |
| /notices/2 | Notice 2 |
| /notices/3 | Notice 3 |
| /files?name=... | Retrieve notice files |
| /robots.txt | Returned 404 |

## Inputs
- Search: q
- Login: email, password
- File endpoint: name

## HTTP observations
- X-Powered-By: Express
- Access-Control-Allow-Origin: *
- Access-Control-Allow-Credentials: true
- Several common security headers were not observed.

## Limitations
Exact software versions were not identified. No vulnerability was confirmed.
