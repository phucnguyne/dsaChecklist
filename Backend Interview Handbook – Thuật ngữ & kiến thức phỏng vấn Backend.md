# Backend Interview Handbook

*Thuật ngữ và kiến thức Backend hay gặp khi phỏng vấn. Ví dụ chính dùng Node.js (Express/Hono), PostgreSQL, Redis. Ký hiệu ⭐ = rất hay bị hỏi.*

## 0. Cách dùng và kết quả review tài liệu gốc

Mỗi mục trả lời: **là gì → giải quyết vấn đề gì → hoạt động ra sao → câu hỏi phỏng vấn hay gặp**. Cuối handbook có checklist thuật ngữ và lộ trình học.

**Tài liệu gốc đã tốt ở:** Authentication (JWT, refresh token, cookie, CSRF/XSS, OAuth2), HTTP cơ bản, database nền tảng, kiến trúc, distributed pattern (Saga, Outbox, CQRS), DevOps cơ bản. Nội dung đó được giữ lại, hệ thống hóa và rút gọn trong handbook này.

**Những phần còn thiếu hoặc chưa đủ sâu cho phỏng vấn, đã bổ sung:**

| Nhóm | Nội dung đã thêm |
| --- | --- |
| HTTP/Network | Chuyện gì xảy ra khi gõ URL, TCP handshake, HTTP/1.1 vs 2 vs 3, HTTP caching (ETag, Cache-Control), long polling |
| API | Chuẩn lỗi RFC 9457, OpenAPI, DTO/validation, HATEOAS, rate limit headers, GraphQL N+1/DataLoader |
| Security | JWT pitfalls (alg none, key confusion), reuse detection, salt/pepper, HMAC, chữ ký số, PKI, mTLS, KMS, IDOR/BOLA, mass assignment, timing attack, reset password flow |
| SQL | JOIN, GROUP BY/HAVING, CTE, window function, N+1, EXPLAIN, covering/clustered index, UUID vs serial vs UUIDv7, soft delete, lưu tiền |
| Transaction | MVCC, optimistic vs pessimistic lock, SELECT FOR UPDATE, deadlock, lost update |
| Caching | Cache stampede/penetration/avalanche, eviction (LRU/LFU), Redis data types, RDB vs AOF, invalidation |
| Node.js | Event loop phases, nextTick vs setImmediate, stream, cluster, graceful shutdown, backpressure |
| Distributed | Delivery semantics, DLQ, 2PC vs Saga, consistent hashing, Raft/Paxos, leader election, BASE, sharding strategy, Bloom filter |
| Kiến trúc | SOLID chi tiết, Clean/Hexagonal, DDD cơ bản, 12-factor app, scale ngang vs dọc |
| DevOps | Kubernetes, IaC, reverse proxy vs gateway, secrets, rollback, feature flag |
| Phỏng vấn | Bộ câu hỏi và đáp án ngắn, câu hỏi system design kinh điển |

**Lỗi/thiếu trong tài liệu gốc đã sửa:** phần Checklist chỉ liệt kê nhóm Authentication, các nhóm còn lại (HTTP & API, Database, Architecture...) để trống; nay đã điền đầy đủ ở cuối handbook.

---

# PHẦN I. HTTP, NETWORKING & API

## 1.1 ⭐ Chuyện gì xảy ra khi gõ một URL vào trình duyệt?

1. **DNS lookup**: domain → IP (cache trình duyệt → OS → resolver → root/TLD/authoritative).
2. **TCP 3-way handshake**: SYN → SYN-ACK → ACK.
3. **TLS handshake** (nếu HTTPS): thỏa thuận phiên bản/cipher, server gửi certificate, trao đổi key, tạo session key đối xứng.
4. **HTTP request** gửi lên server (thường qua CDN → load balancer → reverse proxy → app).
5. App xử lý (middleware → controller → service → DB/cache), trả **HTTP response**.
6. Trình duyệt parse HTML, tải thêm CSS/JS/ảnh, render.

## 1.2 TCP vs UDP

|  | TCP | UDP |
| --- | --- | --- |
| Kết nối | Có (handshake) | Không |
| Độ tin cậy | Đảm bảo thứ tự, retransmit | Không đảm bảo |
| Tốc độ | Chậm hơn | Nhanh hơn |
| Dùng cho | HTTP, DB, SSH | DNS, video call, game, QUIC |

## 1.3 ⭐ HTTP/1.1 vs HTTP/2 vs HTTP/3

|  | HTTP/1.1 | HTTP/2 | HTTP/3 |
| --- | --- | --- | --- |
| Transport | TCP | TCP | QUIC (trên UDP) |
| Multiplexing | Không (head-of-line blocking ở tầng HTTP) | Có, nhiều stream trên 1 connection | Có, không bị HOL blocking ở tầng transport |
| Header | Text, lặp lại | Nén HPACK | Nén QPACK |
| Khác | Keep-alive | Binary framing, server push (ít dùng) | Handshake nhanh hơn, connection migration |

## 1.4 HTTP methods: safe và idempotent

| Method | Safe (không đổi state) | Idempotent | Ghi chú |
| --- | --- | --- | --- |
| GET, HEAD, OPTIONS | Có | Có | GET không nên có body/side effect |
| PUT | Không | Có | Thay thế toàn bộ resource |
| DELETE | Không | Có | Xóa lần 2 vẫn cùng trạng thái cuối |
| PATCH | Không | Tùy | Cập nhật một phần |
| POST | Không | Không | Tạo/hành động; dùng Idempotency-Key khi cần retry an toàn |

**Idempotency-Key** (thanh toán): client gửi key duy nhất; server lưu key + kết quả; request lặp lại trả lại kết quả cũ thay vì xử lý lần hai.

## 1.5 ⭐ Status code cần thuộc

| Nhóm | Code quan trọng |
| --- | --- |
| 2xx | 200 OK, 201 Created, 202 Accepted, 204 No Content |
| 3xx | 301 vĩnh viễn, 302/307 tạm thời, 304 Not Modified |
| 4xx | 400 sai request, 401 chưa xác thực, 403 không đủ quyền, 404, 405, 409 xung đột, 413, 415, 422 dữ liệu không hợp lệ, 429 rate limit |
| 5xx | 500 lỗi server, 502 Bad Gateway, 503 Unavailable, 504 Gateway Timeout |

**Hỏi hay gặp:** 401 vs 403 (chưa biết bạn là ai vs biết rồi nhưng không được phép); 400 vs 422; 502 vs 504 (upstream trả sai vs upstream quá chậm).

## 1.6 Header quan trọng

`Authorization`, `Content-Type`, `Accept`, `Cookie`/`Set-Cookie`, `Cache-Control`, `ETag`/`If-None-Match`, `Origin`, `User-Agent`, `X-Forwarded-For` (IP thật khi qua proxy), `Retry-After`, `Idempotency-Key`, `X-Request-Id` (truy vết).

## 1.7 HTTP Caching

- `Cache-Control: max-age=3600` cho phép cache 1 giờ; `no-store` cấm lưu; `no-cache` phải revalidate trước khi dùng; `public`/`private` quyết định CDN có được cache không.
- **ETag**: hash nội dung. Client gửi `If-None-Match: <etag>`; nếu không đổi, server trả **304** không body.
- **Last-Modified / If-Modified-Since**: cơ chế tương tự theo thời gian.
- Static asset có hash trong tên file thì dùng `max-age` rất dài + `immutable`.

## 1.8 ⭐ CORS

Cơ chế **của trình duyệt** kiểm soát frontend ở origin A có được đọc response từ origin B hay không. Origin = scheme + host + port.

- Request đơn giản gửi thẳng; request phức tạp (method khác GET/POST/HEAD, header tùy chỉnh, JSON) gửi **preflight OPTIONS** trước.
- Dùng cookie cross-origin: `credentials: 'include'` ở client + `Access-Control-Allow-Credentials: true` + origin cụ thể (không dùng `*`).
- CORS **không** phải authentication; công cụ như curl/Postman không bị CORS chặn.

## 1.9 ⭐ REST và thiết kế API

**Nguyên tắc REST:** client-server, stateless, cacheable, uniform interface, layered system. Stateless không có nghĩa là không dùng DB/Redis; nghĩa là mỗi request tự mang đủ thông tin xác thực/ngữ cảnh.

**Richardson Maturity Model:** L0 một endpoint → L1 resources → L2 HTTP verbs đúng → L3 HATEOAS (response chứa link hành động tiếp theo; thực tế ít dùng).

**Best practice:**

- Danh từ số nhiều, không động từ: `/users/123/orders`, không `/getUserOrders`.
- Validate input ở biên (Zod/Joi/Valibot) và dùng **DTO**; không trả thẳng entity DB (tránh lộ `password_hash`).
- Chuẩn lỗi nhất quán, ví dụ RFC 9457 Problem Details: `{ type, title, status, detail, instance }`.
- Versioning: `/v1/...` (phổ biến) hoặc header; không phá vỡ client cũ.
- Tài liệu hóa bằng **OpenAPI/Swagger**.
- Rate limit trả `429` kèm `Retry-After`.

**Pagination:**

|  | Offset | Cursor/Keyset |
| --- | --- | --- |
| Cách dùng | `LIMIT 20 OFFSET 2000` | `WHERE id > :lastId ORDER BY id LIMIT 20` |
| Ưu | Đơn giản, nhảy trang | Nhanh ổn định ở dữ liệu lớn, không trùng/sót khi dữ liệu đổi |
| Nhược | OFFSET lớn rất chậm, dễ lệch trang | Không nhảy tới trang bất kỳ |

## 1.10 Realtime và các kiểu giao tiếp

| Kỹ thuật | Hướng | Ghi chú |
| --- | --- | --- |
| Polling | Client hỏi liên tục | Đơn giản, tốn request |
| Long polling | Server giữ request đến khi có dữ liệu | Trung gian, dễ qua proxy |
| SSE | Server → client | Dựa trên HTTP, tự reconnect |
| WebSocket | Hai chiều | Chat, game; cần quản lý scale (sticky session hoặc Redis pub/sub) |
| gRPC | Service ↔ service | HTTP/2 + Protobuf, có streaming, contract rõ |
| GraphQL | Client chọn field | Dễ bị **N+1** ở resolver, giải bằng **DataLoader** (batch + cache theo request) |
| Webhook | Hệ thống ngoài gọi vào | Verify chữ ký HMAC, chống xử lý trùng bằng event ID, phản hồi 2xx nhanh rồi xử lý async |

---

# PHẦN II. AUTHENTICATION & SECURITY

## 2.1 AuthN vs AuthZ

Authentication: bạn là ai. Authorization: bạn được làm gì. Thiếu quyền → 403; chưa đăng nhập/token sai → 401.

## 2.2 ⭐ Session vs JWT

|  | Session (server-side) | JWT (stateless) |
| --- | --- | --- |
| Lưu ở đâu | Server (Redis/DB), client giữ session ID | Trong token, client giữ |
| Thu hồi | Dễ (xóa session) | Khó; cần denylist/session version/TTL ngắn |
| Scale | Cần shared store | Verify phân tán dễ |
| Kích thước request | Nhỏ | Lớn hơn |
| Hợp với | Web app truyền thống | API, mobile, microservices |

JWT không mặc định tốt hơn session. Chọn theo bài toán.

## 2.3 ⭐ JWT chi tiết

Cấu trúc `header.payload.signature`; payload chỉ **Base64URL encode**, ai cũng đọc được → không đặt dữ liệu nhạy cảm. Claim chuẩn: `sub, iat, exp, nbf, iss, aud, jti`.

**Verify đúng cách:** kiểm tra chữ ký, `exp`, `iss`, `aud` và **allowlist thuật toán**. Decode không phải verify.

**Lỗi kinh điển (hay hỏi):**

- `alg: none`: server chấp nhận token không chữ ký.
- **Algorithm confusion**: server dùng public key RS256 làm secret HS256 nếu không khóa thuật toán.
- Secret yếu, hardcode, dùng chung giữa môi trường.
- Access token sống quá lâu, không có cách thu hồi.
- Lưu trong localStorage → XSS đọc được.

**HS256 vs RS256/ES256:** HS256 dùng chung 1 secret để ký và verify (phù hợp 1 backend). RS256/ES256 dùng private key ký, public key verify (phù hợp nhiều service). Public key thường phát hành qua **JWKS** endpoint, mỗi key có `kid` để hỗ trợ **key rotation**.

## 2.4 ⭐ Access Token, Refresh Token, Rotation

- **Access token:** 5–15 phút, gửi qua `Authorization: Bearer`, lưu **trong memory** phía frontend.
- **Refresh token:** 7–30 ngày, random opaque, lưu trong **HttpOnly + Secure cookie**, DB chỉ lưu **hash**.
- **Rotation:** mỗi lần refresh cấp refresh token mới, thu hồi token cũ.
- **Reuse detection:** nếu token đã rotate bị dùng lại → nghi ngờ bị đánh cắp → thu hồi cả token family, buộc đăng nhập lại.
- Refresh đồng thời (nhiều tab) cần xử lý race condition (transaction hoặc grace window ngắn).
- Logout: revoke refresh session phía server, xóa cookie; access token JWT còn hiệu lực đến khi hết hạn trừ khi có denylist.

## 2.5 ⭐ Cookie, SameSite, CSRF, XSS

| Thuộc tính | Chống gì |
| --- | --- |
| `HttpOnly` | JS không đọc được cookie (giảm đánh cắp token qua XSS) |
| `Secure` | Chỉ gửi qua HTTPS |
| `SameSite=Strict/Lax/None` | Hạn chế gửi cookie cross-site (giảm CSRF); `None` bắt buộc `Secure` |
| `Path`, `Domain`, `Max-Age` | Phạm vi và thời hạn |

- **Same-origin ≠ same-site.** `app.example.com` và `api.example.com` khác origin nhưng cùng site.
- **CSRF:** trình duyệt tự gửi cookie nên site độc hại có thể gây request giả mạo. Phòng: SameSite, CSRF token (double submit/synchronizer), kiểm tra Origin/Referer, không dùng GET để đổi dữ liệu.
- **XSS:** attacker chèn JS chạy trên trang của bạn (Stored, Reflected, DOM-based). Phòng: escape output, tránh `innerHTML` với dữ liệu không tin cậy, sanitize HTML, **CSP**, cập nhật dependency. HttpOnly không ngăn XSS thực hiện hành động thay người dùng.
- Token trong header Bearer không bị CSRF tự động; cookie thì có.

## 2.6 OAuth 2.0, OIDC, SSO

- **OAuth 2.0:** framework **ủy quyền** (delegated authorization). **OIDC** thêm lớp **xác thực** (ID Token) lên trên OAuth 2.0.
- Vai trò: Resource Owner, Client, Authorization Server, Resource Server. Khái niệm: scope, redirect URI, authorization code, `state` (chống CSRF), **PKCE** (chống đánh cắp code, bắt buộc với public client như SPA/mobile).
- **Authorization Code + PKCE:** flow chuẩn cho web/mobile. **Client Credentials:** máy-với-máy, không có user. **Device Code:** thiết bị không có bàn phím. Implicit và Password grant đã bị khuyến cáo không dùng.
- **SSO:** đăng nhập một lần cho nhiều hệ thống (OIDC hoặc SAML). **SAML** là chuẩn XML thiên về doanh nghiệp.

## 2.7 ⭐ Hash vs Encrypt vs Encode

|  | Hashing | Encryption | Encoding |
| --- | --- | --- | --- |
| Chiều | Một chiều | Hai chiều (cần key) | Hai chiều (không cần key) |
| Mục đích | Xác minh, lưu password | Bảo mật dữ liệu | Chuyển định dạng (Base64, URL) |
| Ví dụ | Argon2id, bcrypt, SHA-256 | AES-256-GCM, RSA-OAEP | Base64 |

**Password storage:**

- Dùng thuật toán chậm có chủ đích: **Argon2id** (ưu tiên), bcrypt, scrypt. Không dùng MD5/SHA-1/SHA-256 trần.
- **Salt:** chuỗi ngẫu nhiên riêng mỗi user, chống rainbow table (bcrypt/argon2 tự xử lý và nhúng vào hash).
- **Pepper:** bí mật dùng chung, lưu ngoài DB (env/KMS), thêm một lớp phòng thủ.
- So sánh bằng hàm **constant-time** để tránh timing attack.
- **Reset password:** token ngẫu nhiên dùng một lần, lưu hash, hết hạn ngắn (15–60 phút); không tiết lộ email có tồn tại hay không; thu hồi session cũ sau khi đổi.
- Chống brute force/credential stuffing: rate limit, lockout mềm, MFA, kiểm tra mật khẩu lộ.

## 2.8 Mật mã học cần biết

- **Symmetric** (AES-256-GCM, ChaCha20-Poly1305): một key, nhanh, dùng mã hóa dữ liệu. **Asymmetric** (RSA, ECDSA, Ed25519): cặp public/private, dùng trao đổi key và chữ ký.
- **HMAC:** hash có key để xác thực tính toàn vẹn + nguồn gốc (ví dụ ký webhook).
- **Chữ ký số:** ký bằng private key, verify bằng public key (JWT RS256, code signing).
- **TLS:** asymmetric dùng để thỏa thuận, sau đó dùng session key symmetric. **Certificate/PKI:** CA ký xác nhận public key thuộc domain. **mTLS:** cả hai phía đều xuất trình certificate (service-to-service).
- **At rest vs in transit:** mã hóa khi lưu vs khi truyền. **Envelope encryption + KMS:** dữ liệu mã hóa bằng data key, data key mã hóa bằng master key do KMS giữ.
- IV/nonce không được tái sử dụng với cùng key (đặc biệt GCM).

## 2.9 ⭐ Phân quyền và lỗi truy cập

- **RBAC** theo vai trò; **ABAC** theo thuộc tính (owner, phòng ban, trạng thái, thời gian); **ACL** theo từng object; **ReBAC** theo quan hệ.
- **IDOR/BOLA** (Broken Object Level Authorization): `GET /orders/123` mà không kiểm tra đơn thuộc user hiện tại. Đây là lỗi Broken Access Control, nhóm số 1 OWASP. Luôn kiểm tra quyền **trên từng object** ở backend.
- **Mass assignment:** nhận nguyên body rồi gán vào model, attacker tự gửi `role: admin`. Giải pháp: allowlist field, DTO.
- **Principle of least privilege:** cấp quyền tối thiểu cần thiết (cả DB user, IAM role).

## 2.10 Các lỗ hổng khác hay hỏi

| Lỗ hổng | Phòng chống |
| --- | --- |
| SQL Injection | Parameterized query/ORM, không nối chuỗi |
| NoSQL Injection | Validate kiểu dữ liệu, chặn operator `$ne`, `$gt` từ client |
| SSRF | Allowlist domain, chặn private IP/metadata endpoint, kiểm soát redirect |
| Path Traversal | Chuẩn hóa path, giới hạn thư mục, dùng ID thay tên file |
| Clickjacking | `X-Frame-Options`, CSP `frame-ancestors` |
| Insecure Deserialization | Không deserialize dữ liệu không tin cậy |
| File Upload | Kiểm tra MIME/size, đổi tên file, lưu ngoài web root hoặc object storage, quét virus |
| ReDoS / DoS | Rate limit, giới hạn body size, timeout, tránh regex dễ bùng nổ |
| Supply chain | Lock file, audit dependency, hạn chế package lạ |
| Secrets lộ | Không commit `.env`, dùng secret manager, xoay vòng key |

**Security headers:** HSTS, CSP, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy` (Helmet hỗ trợ trên Express).

**Khung tư duy:** OWASP Top 10 (Broken Access Control, Security Misconfiguration, Supply Chain, Cryptographic Failures, Injection, Insecure Design, Authentication Failures...), **STRIDE** (Spoofing, Tampering, Repudiation, Information Disclosure, DoS, Elevation of Privilege), **defense in depth**, **zero trust**.

## 2.11 Câu hỏi phỏng vấn Authentication & Security

1. **JWT lưu ở đâu cho an toàn?** Access token trong memory, refresh token trong HttpOnly+Secure+SameSite cookie. localStorage dễ bị XSS đọc.
2. **Làm sao thu hồi JWT?** TTL ngắn + revoke refresh token; nếu cần tức thời thì denylist theo `jti` hoặc session version trong Redis.
3. **HttpOnly có chống CSRF không?** Không. Cần SameSite/CSRF token.
4. **Tại sao không dùng SHA-256 hash password?** Quá nhanh, dễ brute force bằng GPU; dùng Argon2id/bcrypt.
5. **Phân biệt Authentication, Authorization, OAuth, OIDC?** Xem 2.1 và 2.6.
6. **Làm sao chống brute force login?** Rate limit theo IP và theo account, backoff, MFA, thông báo bất thường.
7. **CORS có bảo vệ API không?** Không, nó chỉ là chính sách của trình duyệt.

---

# PHẦN III. DATABASE & CACHING

## 3.1 ⭐ SQL vs NoSQL

|  | Relational (PostgreSQL, MySQL) | NoSQL |
| --- | --- | --- |
| Mô hình | Bảng, schema chặt, quan hệ, JOIN | Document (MongoDB), key-value (Redis), column (Cassandra), graph (Neo4j) |
| Giao dịch | ACID mạnh | Tùy loại, thường ưu tiên scale và availability |
| Khi nào chọn | Dữ liệu có quan hệ, cần toàn vẹn (đơn hàng, tiền) | Schema linh hoạt, throughput lớn, dữ liệu dạng document/cache/event |

PostgreSQL cũng hỗ trợ JSONB, nên không phải lúc nào cũng cần NoSQL riêng.

## 3.2 ⭐ SQL cần nắm

**Thứ tự thực thi logic:** `FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`.

| JOIN | Kết quả |
| --- | --- |
| INNER | Chỉ dòng khớp cả hai bên |
| LEFT | Tất cả bên trái + khớp bên phải (không khớp = NULL) |
| RIGHT | Ngược lại LEFT |
| FULL OUTER | Tất cả hai bên |
| CROSS | Tích Descartes |

- `WHERE` lọc dòng trước khi group; `HAVING` lọc sau khi group.
- `UNION` (loại trùng) vs `UNION ALL` (giữ trùng, nhanh hơn).
- `DELETE` (từng dòng, có WHERE, rollback được) vs `TRUNCATE` (xóa nhanh cả bảng) vs `DROP` (xóa cả bảng và cấu trúc).
- `NULL` không bằng gì cả: dùng `IS NULL`, không dùng `= NULL`.
- **CTE** (`WITH ...`) làm query dễ đọc; **subquery** lồng trong query khác.
- **Window function** tính trên nhóm mà không gộp dòng: `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `LAG()/LEAD()`, `SUM() OVER (PARTITION BY ... ORDER BY ...)`.

Ví dụ top 3 đơn mỗi user:

```
SELECT * FROM (
  SELECT o.*, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY total DESC) AS rn
  FROM orders o
) t WHERE rn <= 3;
```

## 3.3 Khóa, quan hệ, chuẩn hóa

- **Primary Key** định danh duy nhất; **Foreign Key** tạo quan hệ và đảm bảo toàn vẹn tham chiếu (`ON DELETE CASCADE/SET NULL/RESTRICT`).
- Quan hệ 1:1, 1:N, N:N (bảng trung gian).
- **Normalization** 1NF → 2NF → 3NF → BCNF để giảm dư thừa; **denormalization** có chủ đích để tăng tốc đọc.
- **Chọn khóa chính:** `SERIAL/BIGINT` (nhỏ, tuần tự, dễ đoán) vs `UUID v4` (khó đoán, phân tán, nhưng ngẫu nhiên làm index phân mảnh) vs **UUIDv7/ULID** (sắp xếp theo thời gian, vừa an toàn vừa thân thiện index).
- **Soft delete** (`deleted_at`) giữ lịch sử nhưng mọi query phải lọc, unique constraint cần partial index.
- **Tiền tệ:** dùng `NUMERIC/DECIMAL` hoặc lưu số nguyên đơn vị nhỏ nhất, không dùng float. Lưu thời gian dạng `TIMESTAMPTZ` (UTC).

## 3.4 ⭐ Index

- Index (thường **B-Tree**) giúp tìm và sắp xếp nhanh, đổi lại tốn dung lượng và chậm INSERT/UPDATE/DELETE.
- Loại khác: Hash, GIN (JSONB, array, full-text), GiST (geo), BRIN (bảng khổng lồ có thứ tự vật lý).
- **Composite index** theo quy tắc **leftmost prefix**: index `(a, b, c)` dùng được cho `a`, `a,b`, `a,b,c` nhưng không cho `b` đứng một mình.
- **Covering index**: index chứa đủ cột cần query (index-only scan). **Partial index**: chỉ index tập con dòng.
- **Clustered index** (MySQL InnoDB: dữ liệu sắp xếp theo PK) vs **non-clustered/secondary**. PostgreSQL lưu heap và index tách biệt.
- Index không được dùng khi: bọc cột trong hàm (`WHERE lower(email)=...` trừ khi có functional index), `LIKE '%abc'`, sai kiểu dữ liệu, selectivity thấp.
- Công cụ: `EXPLAIN ANALYZE` (xem Seq Scan vs Index Scan, thời gian thật, số dòng).

## 3.5 ⭐ Tối ưu query và N+1

**N+1 query:** lấy 1 danh sách (1 query) rồi lặp từng phần tử gọi thêm 1 query (N query). Cách xử lý: `JOIN`, `WHERE id IN (...)` (batch), eager loading của ORM, DataLoader trong GraphQL.

Các bước tối ưu: đo bằng `EXPLAIN ANALYZE` → thêm/chỉnh index → chỉ `SELECT` cột cần → tránh `SELECT *` → phân trang keyset → cache → tách read replica → cuối cùng mới cân nhắc partition/shard. Bật slow query log để tìm query chậm.

## 3.6 ⭐ Transaction, ACID, Isolation

- **ACID:** Atomicity (tất cả hoặc không gì), Consistency (giữ ràng buộc), Isolation (giao dịch không giẫm chân nhau), Durability (commit rồi thì bền, nhờ WAL).
- **Hiện tượng:** Dirty read, Non-repeatable read, Phantom read, Lost update, Write skew.

| Level | Dirty | Non-repeatable | Phantom |
| --- | --- | --- | --- |
| Read Uncommitted | Có thể | Có thể | Có thể |
| Read Committed (mặc định PostgreSQL) | Không | Có thể | Có thể |
| Repeatable Read | Không | Không | Có thể theo chuẩn SQL (PostgreSQL ngăn được phantom) |
| Serializable | Không | Không | Không |

- **MVCC** (Multi-Version Concurrency Control): mỗi transaction thấy một snapshot; ghi tạo phiên bản dòng mới, **đọc không chặn ghi, ghi không chặn đọc**. PostgreSQL dọn phiên bản cũ bằng `VACUUM`.
- **Pessimistic lock:** khóa trước khi sửa (`SELECT ... FOR UPDATE`), an toàn khi tranh chấp cao.
- **Optimistic lock:** không khóa, dùng cột `version`; `UPDATE ... WHERE id=? AND version=?`, 0 dòng bị ảnh hưởng = có xung đột, retry. Tốt khi tranh chấp thấp.
- **Deadlock:** hai transaction chờ khóa của nhau. Giảm bằng khóa theo thứ tự nhất quán, transaction ngắn, retry khi DB phát hiện và hủy một bên.
- **Race condition kinh điển:** trừ tồn kho/số dư. Giải quyết bằng `UPDATE stock SET qty = qty - 1 WHERE id=? AND qty >= 1` (nguyên tử) hoặc `FOR UPDATE`.
- Không giữ transaction mở khi gọi API bên ngoài.

## 3.7 Connection pool, ORM, migration

- **Connection pool** tái sử dụng kết nối (tạo kết nối đắt); đặt `max` vừa phải, serverless cần PgBouncer/pooler. Pool cạn = request treo.
- **ORM** (Prisma, Drizzle, TypeORM) tăng tốc phát triển nhưng dễ sinh query kém (N+1); **query builder/raw SQL** kiểm soát tốt hơn. Luôn tham số hóa.
- **Migration:** version hóa thay đổi schema. Triển khai không downtime: thêm cột nullable → backfill → đổi code → ràng buộc NOT NULL (pattern expand/contract), tránh khóa bảng lớn.
- **Seeding:** dữ liệu khởi tạo, không hardcode credential mặc định.

## 3.8 ⭐ Scale database

| Kỹ thuật | Ý nghĩa | Lưu ý |
| --- | --- | --- |
| Vertical scaling | Máy mạnh hơn | Có trần, đơn giản |
| Read replica | Bản sao chỉ đọc chia tải đọc | Replication lag, đọc có thể cũ |
| Partitioning | Chia một bảng thành nhiều phần trong cùng DB | Giúp truy vấn/bảo trì bảng lớn |
| Sharding | Chia dữ liệu ra nhiều DB/server | Phức tạp: query xuyên shard, rebalance, transaction |
| Replication | Đồng bộ sync/async (leader-follower, multi-leader) | Đánh đổi consistency và độ trễ |

**Shard key** tốt: phân bố đều, ít query xuyên shard. **Consistent hashing** giảm lượng dữ liệu phải di chuyển khi thêm/bớt node. **Hot shard** là vấn đề khi key lệch.

Các thuật ngữ nên biết: WAL, backup/restore, PITR (point-in-time recovery), RPO/RTO, failover, CDC, OLTP vs OLAP (giao dịch vs phân tích), data warehouse, ETL/ELT.

## 3.9 ⭐ Redis và Caching

**Redis:** in-memory, đơn luồng cho lệnh nên thao tác nguyên tử. Dùng cho cache, session, rate limit, lock, queue, pub/sub, leaderboard.

| Kiểu dữ liệu | Dùng cho |
| --- | --- |
| String | Cache, counter (`INCR`) |
| Hash | Object |
| List | Queue đơn giản |
| Set | Tập duy nhất, quan hệ |
| Sorted Set | Leaderboard, delayed job |
| Stream | Event log, consumer group |
| HyperLogLog / Bitmap | Đếm xấp xỉ, flag lớn |

**Persistence:** **RDB** (snapshot định kỳ, nhanh nhưng có thể mất dữ liệu gần nhất) vs **AOF** (ghi log lệnh, bền hơn, file lớn). Có thể kết hợp. **Scale:** replication, Sentinel (failover), Cluster (shard theo hash slot).

**Cache strategies:** Cache-Aside (phổ biến nhất), Read-Through, Write-Through, Write-Behind.

**Eviction:** LRU (ít dùng gần đây), LFU (ít dùng nhất), TTL, FIFO. Redis cấu hình bằng `maxmemory-policy`.

**⭐ Ba vấn đề cache kinh điển:**

| Vấn đề | Mô tả | Cách xử lý |
| --- | --- | --- |
| **Cache penetration** | Truy vấn key không tồn tại, luôn xuyên xuống DB | Cache giá trị rỗng với TTL ngắn, Bloom filter, validate input |
| **Cache breakdown / stampede** | Một key nóng hết hạn, hàng nghìn request cùng đập DB | Mutex/lock khi rebuild, gia hạn trước hạn, request coalescing |
| **Cache avalanche** | Nhiều key hết hạn cùng lúc hoặc cache sập | TTL cộng ngẫu nhiên (jitter), nhiều lớp cache, high availability |

**Cache invalidation** là bài toán khó: dùng TTL, xóa khi ghi (`DEL` sau khi update DB), event-driven invalidation. Thứ tự phổ biến: **update DB rồi xóa cache**; chấp nhận một khoảng ngắn dữ liệu cũ.

**Distributed lock với Redis:** `SET key value NX PX 30000` cộng token duy nhất, release chỉ khi đúng token (Lua script); cân nhắc fencing token và lease hết hạn. Redlock có tranh luận về độ an toàn, nên đọc kỹ trước khi dựa vào nó cho tính đúng đắn tuyệt đối.

**Rate limit algorithms:** Fixed window (đơn giản, bị burst ở biên), Sliding window (chính xác hơn), **Token bucket** (cho phép burst, phổ biến), **Leaky bucket** (đầu ra đều). Với nhiều instance dùng store chung như Redis.

## 3.10 Câu hỏi phỏng vấn Database

1. **Index hoạt động thế nào? Khi nào không nên đánh index?** B-Tree; bảng nhỏ, cột selectivity thấp, bảng ghi nhiều đọc ít.
2. **ACID là gì, isolation level nào PostgreSQL mặc định?** Read Committed.
3. **Giải thích MVCC và khác biệt optimistic/pessimistic lock.** Xem 3.6.
4. **N+1 là gì, sửa thế nào?** Xem 3.5.
5. **Làm sao thiết kế để không bán quá tồn kho?** Update nguyên tử có điều kiện, hoặc `FOR UPDATE`, hoặc optimistic lock + retry.
6. **Cache penetration/breakdown/avalanche khác nhau thế nào?** Xem 3.9.
7. **Offset vs cursor pagination?** Xem 1.9.
8. **Khi nào shard, khi nào chỉ cần replica/index/cache?** Shard là biện pháp cuối vì rất phức tạp.

---

# PHẦN IV. NODE.JS, CONCURRENCY & KIẾN TRÚC

## 4.1 ⭐ Node.js hoạt động thế nào?

- JavaScript chạy trên **một main thread** (V8). I/O không chặn nhờ **libuv** (event loop + thread pool, mặc định 4 thread, cho fs/crypto/dns...).
- **Concurrency** (xen kẽ nhiều việc) khác **parallelism** (chạy song song thật). Node giỏi I/O-bound; CPU-bound sẽ chặn event loop.
- **Event loop phases:** timers → pending callbacks → poll (I/O) → check (`setImmediate`) → close callbacks. Giữa các bước, **microtask** (`Promise.then`, `queueMicrotask`) và `process.nextTick` được xử lý trước.
- Thứ tự ưu tiên: `process.nextTick` → microtask (Promise) → timers/`setImmediate`.

```
console.log('A');
setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C'));
console.log('D');
// A D C B
```

- **CPU-bound** xử lý bằng **Worker Threads**, tách service riêng hoặc đẩy vào queue. **cluster** module/PM2 chạy nhiều process tận dụng nhiều core.
- **Stream & Buffer:** xử lý file/dữ liệu lớn theo từng chunk, tránh nạp toàn bộ vào RAM; **backpressure** là cơ chế bên nhận báo bên gửi chậm lại (`pipeline`).
- **Graceful shutdown:** bắt `SIGTERM`, ngừng nhận request mới, chờ request đang chạy xong, đóng DB/queue, rồi thoát (quan trọng khi deploy/Kubernetes).
- **Memory leak:** giữ reference không cần (cache không giới hạn, listener không gỡ, closure). Dùng heap snapshot để điều tra.
- Xử lý lỗi: bắt `unhandledRejection`/`uncaughtException` để log rồi khởi động lại; dùng error-handling middleware tập trung; không nuốt lỗi im lặng.

## 4.2 Concurrency cơ bản

- **Race condition:** kết quả phụ thuộc thứ tự thực thi không kiểm soát. **Deadlock:** hai bên chờ nhau. **Starvation:** một tác vụ mãi không được chạy.
- Công cụ: lock/mutex, atomic operation, transaction, queue tuần tự hóa, optimistic lock.
- **Sync vs async**, **blocking vs non-blocking**, **callback → Promise → async/await**. `Promise.all` (lỗi một cái là fail hết) vs `Promise.allSettled` vs `Promise.race`.

## 4.3 ⭐ Kiến trúc và nguyên lý thiết kế

**Layered:** Controller (HTTP) → Service (business logic) → Repository (truy cập dữ liệu) → DB. Controller không chứa business logic; service không biết về HTTP.

**⭐ SOLID:**

| Chữ | Nguyên lý | Ý nghĩa ngắn |
| --- | --- | --- |
| S | Single Responsibility | Mỗi module một lý do để thay đổi |
| O | Open/Closed | Mở để mở rộng, đóng với sửa đổi |
| L | Liskov Substitution | Lớp con thay thế được lớp cha mà không phá hành vi |
| I | Interface Segregation | Nhiều interface nhỏ thay vì một interface to |
| D | Dependency Inversion | Phụ thuộc vào abstraction, không vào implementation |

**Khác:** DRY, KISS, YAGNI, **Separation of Concerns**, **high cohesion – low coupling**, **Composition over Inheritance**.

**Dependency Injection (DI):** đưa dependency từ ngoài vào để dễ test (mock) và thay thế implementation. **IoC** là nguyên lý, DI là kỹ thuật.

**Clean / Hexagonal (Ports & Adapters):** domain ở trung tâm, độc lập framework và DB; giao tiếp với bên ngoài qua port (interface) và adapter (implementation). Dependency luôn hướng vào trong.

**DDD cơ bản:** Entity, Value Object, Aggregate (ranh giới nhất quán), Repository, Domain Service, **Bounded Context** (ranh giới mô hình), Ubiquitous Language.

**Design patterns hay gặp:** Singleton, Factory, Strategy, Observer, Adapter, Decorator, Repository, Builder, Middleware/Chain of Responsibility.

**Monolith vs Modular Monolith vs Microservices:**

|  | Monolith | Microservices |
| --- | --- | --- |
| Triển khai | Một khối | Nhiều service độc lập |
| Ưu | Đơn giản, dễ debug, ít chi phí vận hành | Scale/deploy độc lập, team tự chủ |
| Nhược | Khó scale từng phần, deploy chung | Phức tạp: mạng, consistency, observability, chi phí |
| Gợi ý | Bắt đầu bằng modular monolith, tách khi có lý do rõ | Cần đội ngũ và hạ tầng đủ trưởng thành |

**⭐ 12-Factor App:** codebase duy nhất, khai báo dependency, config trong biến môi trường, backing service là tài nguyên gắn rời, build/release/run tách biệt, process **stateless**, port binding, concurrency bằng process, disposability (khởi động nhanh, tắt êm), dev/prod giống nhau, log ra stdout, admin task chạy one-off.

**Scaling:**

- **Vertical** (máy mạnh hơn) vs **Horizontal** (thêm instance, cần stateless + load balancer).
- **Load balancer:** Round Robin, Least Connections, IP Hash; L4 (TCP) vs L7 (HTTP). **Sticky session** gắn client vào một instance (tránh nếu có thể).
- **Reverse proxy** (Nginx) đứng trước app: TLS termination, nén, cache, routing. **API Gateway** thêm auth, rate limit, aggregation cho microservices.
- **CDN** phân phối nội dung tĩnh gần người dùng.

## 4.4 Câu hỏi phỏng vấn Node.js và kiến trúc

1. **Node.js đơn luồng sao xử lý được nhiều request?** Event loop + non-blocking I/O + libuv thread pool.
2. **`nextTick` vs `setImmediate` vs `setTimeout(0)`?** Xem 4.1.
3. **Việc nặng CPU làm gì?** Worker Threads, tách service, queue.
4. **Khác nhau giữa `Promise.all` và `allSettled`?** Xem 4.2.
5. **DI để làm gì? Tại sao tách controller/service/repository?** Dễ test, giảm coupling, thay đổi một tầng không ảnh hưởng tầng khác.
6. **Khi nào chọn microservices?** Khi có nhiều team, nhu cầu scale/deploy độc lập thật sự; tránh chọn chỉ vì trào lưu.

---

# PHẦN V. HỆ THỐNG PHÂN TÁN & MESSAGING

## 5.1 ⭐ Queue, Message Broker, Delivery semantics

- **Queue** đẩy việc nặng ra khỏi request (gửi mail, xử lý ảnh, webhook). Công cụ: BullMQ (Redis), RabbitMQ, Kafka, NATS, AWS SQS.
- **Queue** (một consumer nhận mỗi message) vs **Pub/Sub** (nhiều subscriber cùng nhận).
- **⭐ Delivery semantics:** **At-most-once** (có thể mất), **At-least-once** (không mất nhưng có thể trùng, phổ biến nhất), **Exactly-once** (khó, thường đạt bằng at-least-once + **consumer idempotent**).
- **Idempotent consumer:** lưu `message_id` đã xử lý; xử lý lại không đổi kết quả.
- **Ack/Nack, retry, backoff, Dead Letter Queue (DLQ)** cho message lỗi nhiều lần; **poison message** làm kẹt hàng đợi.
- **Ordering:** thứ tự thường chỉ đảm bảo trong cùng partition/key.
- **Backpressure:** khi consumer chậm hơn producer, phải giới hạn tốc độ, buffer hoặc từ chối.

**⭐ Kafka cơ bản:** Topic chia thành **Partition**; mỗi partition là log append-only có **offset**; **Consumer Group** chia partition cho các consumer (một partition chỉ một consumer trong group); **Replication** (leader/follower, ISR) để chịu lỗi; giữ message theo retention, có thể replay. Kafka khác RabbitMQ: Kafka là log phân tán thông lượng cao, RabbitMQ là broker định tuyến linh hoạt.

## 5.2 ⭐ CAP, BASE, Consistency

- **CAP:** khi có network **P**artition, phải chọn giữa **C**onsistency và **A**vailability. Không phải "chọn 2 trong 3" ở mọi lúc.
- **PACELC:** mở rộng, khi không có partition vẫn có đánh đổi giữa Latency và Consistency.
- **ACID** (RDBMS) vs **BASE** (Basically Available, Soft state, Eventually consistent).
- **Mô hình nhất quán:** Strong, Eventual, Causal, Read-your-writes, Monotonic read.
- **Quorum:** với N bản sao, ghi W, đọc R; nếu `W + R > N` thì đọc thấy dữ liệu mới nhất.

## 5.3 ⭐ Transaction phân tán

- **2PC** (Two-Phase Commit): phase prepare rồi commit, đảm bảo nhất quán nhưng blocking và kém chịu lỗi.
- **Saga:** chuỗi transaction cục bộ + **compensating transaction** khi lỗi. Hai kiểu: **choreography** (service phản ứng theo event) và **orchestration** (có điều phối trung tâm).
- **Outbox pattern:** ghi event vào bảng outbox cùng transaction với dữ liệu, worker đọc và publish, tránh "DB lưu rồi nhưng event mất" (dual-write problem).
- **CQRS** tách ghi và đọc; **Event Sourcing** lưu chuỗi sự kiện làm nguồn sự thật. Chỉ dùng khi thực sự cần.

## 5.4 Độ tin cậy khi gọi service ngoài

- **Timeout** luôn đặt. **Retry** chỉ với lỗi tạm thời và thao tác idempotent, dùng **exponential backoff + jitter**.
- **Circuit breaker:** Closed → Open (ngắt khi lỗi nhiều) → Half-Open (thử lại). **Bulkhead:** cô lập tài nguyên để lỗi không lan. **Fallback:** hành vi dự phòng. **Rate limiting/Load shedding:** từ chối bớt để bảo vệ hệ thống.
- **Thundering herd:** nhiều client retry/đổ về cùng lúc; giảm bằng jitter, cache, request coalescing.

## 5.5 Các khái niệm phân tán khác

- **Consensus (Raft, Paxos)** và **leader election**: các node thống nhất một giá trị/leader (etcd, ZooKeeper, Consul dùng cho điều phối). **Split brain:** hai node cùng tự cho mình là leader.
- **Consistent hashing:** phân phối key lên node, thêm/bớt node chỉ di chuyển một phần dữ liệu (cache cluster, sharding).
- **Bloom filter:** cấu trúc xác suất kiểm tra phần tử có thể có trong tập, không báo sót nhưng có thể báo nhầm.
- **Gossip protocol**, **vector clock/logical clock** (thứ tự sự kiện không dựa đồng hồ vật lý), **CRDT**, **heartbeat**, **failure detection**.
- **Service discovery**, **sidecar/service mesh** (Istio, Linkerd), **API Gateway**, **BFF** (Backend for Frontend).
- **Search:** Elasticsearch/OpenSearch dùng **inverted index** cho full-text search; thường đồng bộ từ DB qua CDC.
- **File upload lớn:** dùng **presigned URL** để client upload thẳng lên object storage (S3), backend chỉ cấp quyền và lưu metadata.

## 5.6 Câu hỏi phỏng vấn hệ thống phân tán

1. **At-least-once vs exactly-once?** Xem 5.1; thực tế dùng at-least-once + idempotency.
2. **CAP theorem nói gì?** Xem 5.2.
3. **Saga vs 2PC?** Saga bất đồng bộ, chịu lỗi tốt, nhất quán cuối; 2PC nhất quán mạnh nhưng blocking.
4. **Làm sao đảm bảo không mất event khi DB commit rồi?** Outbox pattern.
5. **Retry có nguy hiểm không?** Có, có thể làm nặng thêm hệ thống đang lỗi; cần backoff, jitter, giới hạn số lần, circuit breaker.
6. **Kafka partition và consumer group hoạt động thế nào?** Xem 5.1.

---

# PHẦN VI. TESTING, DEVOPS & OBSERVABILITY

## 6.1 Testing

| Loại | Phạm vi | Ghi chú |
| --- | --- | --- |
| Unit | Một hàm/module | Nhanh, nhiều nhất (đáy kim tự tháp test) |
| Integration | Nhiều thành phần + DB thật/test container | Kiểm tra tích hợp |
| E2E | Luồng người dùng đầy đủ | Chậm, ít nhưng quan trọng (Playwright, Cypress) |
| Contract test | Hợp đồng giữa service | Pact |
| Load/Stress/Soak | Chịu tải | k6, JMeter, Locust |

- **Test pyramid:** nhiều unit, vừa integration, ít E2E. **TDD** (viết test trước), **BDD** (mô tả hành vi).
- **Mock** (đối tượng giả kiểm tra lời gọi), **Stub** (trả kết quả cố định), **Spy** (theo dõi), **Fake**, **Fixture**.
- **Code coverage** là chỉ số tham khảo, không đồng nghĩa test tốt. **Flaky test** là test lúc pass lúc fail.
- Load test: VU, RPS, latency, throughput, **P50/P95/P99**, error rate. Tail latency (P99) quan trọng hơn trung bình.

## 6.2 ⭐ DevOps

- **Docker:** Image (bản đóng gói), Container (instance chạy), Dockerfile, Volume, Network, Registry, Compose. Tối ưu: multi-stage build, image nhỏ (alpine/distroless), chạy non-root, `.dockerignore`, tận dụng layer cache.
- **Container vs VM:** container chia sẻ kernel nên nhẹ và nhanh hơn, VM cô lập mạnh hơn.
- **⭐ Kubernetes cơ bản:** **Pod** (đơn vị nhỏ nhất), **Deployment** (quản lý replica, rolling update), **Service** (địa chỉ ổn định, cân bằng tải), **Ingress** (HTTP routing vào cluster), **ConfigMap/Secret**, **HPA** (autoscale), **Namespace**, liveness/readiness/startup probe, resource requests/limits.
- **CI/CD:** lint → test → build → image → deploy staging → test → deploy production. Công cụ: GitHub Actions, GitLab CI, Jenkins, Argo CD.
- **Chiến lược deploy:** Rolling, **Blue-Green** (chuyển traffic giữa hai môi trường), **Canary** (một phần nhỏ traffic), Recreate. Cần kế hoạch **rollback**. **Feature flag** tách deploy khỏi release.
- **IaC:** Terraform, Pulumi, Ansible; hạ tầng khai báo, version hóa, lặp lại được. **GitOps:** Git là nguồn sự thật cho hạ tầng.
- **Môi trường:** dev, staging, production; cấu hình và secret tách biệt, không dùng chung key.
- **Health check:** **liveness** (còn sống?) vs **readiness** (sẵn sàng nhận traffic?).
- **Linux/Network cơ bản:** `ps, top, grep, curl, netstat/ss, tail -f`, quyền file, DNS, port, firewall, NAT, subnet, VPC, TLS.
- **Git:** merge vs rebase, branching strategy (trunk-based, Git Flow), conventional commits, code review.

## 6.3 ⭐ Observability

- **3 trụ cột:** **Logs** (chuyện gì đã xảy ra), **Metrics** (hệ thống khỏe không), **Traces** (request đi qua đâu).
- **Logging:** structured log (JSON), mức TRACE/DEBUG/INFO/WARN/ERROR/FATAL, gắn **correlation/request ID**, không log password/token/PII. Công cụ: Pino, Winston, ELK/Loki.
- **Metrics:** Prometheus (pull qua `/metrics`) + Grafana; loại metric Counter, Gauge, Histogram. Phương pháp **RED** (Rate, Errors, Duration) cho service và **USE** (Utilization, Saturation, Errors) cho tài nguyên; **Four Golden Signals** (latency, traffic, errors, saturation).
- **Tracing:** OpenTelemetry, Jaeger, Tempo; khái niệm Trace, Span, Trace ID, Parent Span.
- **Alerting:** cảnh báo theo triệu chứng ảnh hưởng người dùng, tránh alert fatigue; on-call, runbook, **postmortem** không đổ lỗi.
- **SLI / SLO / SLA** và **error budget**; **MTTR, MTBF**; **RPO/RTO**; **HA, fault tolerance, disaster recovery**.

## 6.4 Câu hỏi phỏng vấn DevOps và Observability

1. **Docker khác VM thế nào?** Xem 6.2.
2. **Liveness vs readiness probe?** Xem 6.2.
3. **Blue-green vs canary?** Blue-green chuyển toàn bộ traffic, rollback nhanh; canary dần dần, rủi ro thấp hơn nhưng phức tạp hơn.
4. **Khi production chậm bạn làm gì?** Xem metrics (latency, error, saturation) → trace tìm service/query chậm → log → kiểm tra DB (slow query, lock, connection pool), cache hit rate, tài nguyên (CPU/RAM/IO) → khoanh vùng và rollback nếu do deploy mới.
5. **SLI/SLO/SLA khác nhau thế nào?** Chỉ số, mục tiêu, cam kết hợp đồng.

---

# PHẦN VII. SYSTEM DESIGN – CÂU HỎI KINH ĐIỂN

**Khung trả lời:** (1) làm rõ yêu cầu chức năng/phi chức năng và quy mô; (2) ước lượng (QPS, dung lượng, read/write ratio); (3) API và data model; (4) kiến trúc tổng thể; (5) đào sâu điểm nghẽn (DB, cache, queue); (6) đánh đổi, lỗi và mở rộng.

| Bài toán | Ý chính cần nói tới |
| --- | --- |
| URL shortener | Sinh ID (base62 từ counter/Snowflake/hash), đọc nhiều hơn ghi → cache Redis + CDN, redirect 301/302, chống trùng, analytics bất đồng bộ |
| Rate limiter | Token bucket/sliding window, lưu counter ở Redis (Lua atomic), đặt ở gateway, trả 429 + `Retry-After`, giới hạn theo user/IP/API key |
| Hệ thống đăng nhập | Access/refresh token, rotation, session store, rate limit login, MFA, thu hồi |
| Notification system | Queue, worker, retry + DLQ, idempotency, template, ưu tiên, kênh (email/SMS/push), WebSocket/SSE cho realtime |
| Chat/Realtime | WebSocket, pub/sub (Redis/Kafka) giữa node, lưu lịch sử, presence, ordering, offline delivery |
| News feed | Fan-out on write vs on read, cache feed, phân trang cursor, xếp hạng |
| Thanh toán/Order | Transaction, idempotency key, Saga/Outbox, webhook có verify chữ ký, đối soát |
| File upload/Streaming | Presigned URL, chunked/multipart upload, object storage, CDN, xử lý bất đồng bộ (transcode) |
| Search | Inverted index (Elasticsearch), đồng bộ qua CDC, relevance, phân trang |
| Distributed ID | UUIDv7/ULID, Snowflake (timestamp + machine + sequence) |

**Các đánh đổi luôn nên nêu:** consistency vs availability, latency vs throughput, đơn giản vs khả năng mở rộng, chi phí vs độ tin cậy.

---

# PHẦN VIII. CHECKLIST THUẬT NGỮ BACKEND

Tích chọn khi bạn đã hiểu và có thể giải thích bằng lời của mình.

**Authentication & Security** AuthN, AuthZ, JWT, Access/Refresh Token, Token Rotation/Reuse Detection, Revocation, Session, Cookie (HttpOnly/Secure/SameSite), CSRF, XSS, CORS, CSP, HSTS, OAuth 2.0, OIDC, PKCE, SSO, SAML, MFA/TOTP, WebAuthn/Passkey, Bearer, API Key, Basic Auth, Hash/Salt/Pepper, Argon2/bcrypt, Encryption (symmetric/asymmetric), HMAC, Digital Signature, PKI/Certificate, TLS/mTLS, KMS, JWKS, RBAC/ABAC/ReBAC, IDOR/BOLA, Mass Assignment, SQL/NoSQL Injection, SSRF, Path Traversal, Clickjacking, Timing Attack, Replay Attack, Brute Force, Credential Stuffing, OWASP Top 10, STRIDE, Least Privilege, Zero Trust, Defense in Depth.

**HTTP & API** DNS, TCP/UDP, TLS handshake, HTTP/1.1/2/3, Method (Safe/Idempotent), Status Code, Header, Query/Path Param, Body, REST, Richardson Maturity, HATEOAS, Stateless, Idempotency Key, Pagination (Offset/Cursor), Filtering, Sorting, Versioning, OpenAPI, DTO, Validation, Problem Details, HTTP Caching (ETag, Cache-Control), Content Negotiation, Rate Limiting, Polling/Long Polling, SSE, WebSocket, gRPC, Protobuf, GraphQL, DataLoader, Webhook, API Gateway, Reverse Proxy, Load Balancer, CDN, Sticky Session.

**Database** RDBMS, NoSQL, Schema, PK/FK, Relationship, Normalization/Denormalization, JOIN, GROUP BY/HAVING, CTE, Window Function, View/Materialized View, Trigger, Stored Procedure, Index (B-Tree, GIN, Composite, Covering, Partial), EXPLAIN, N+1, Transaction, ACID, Isolation Levels, MVCC, Optimistic/Pessimistic Lock, Deadlock, Connection Pool, ORM, Migration, Soft Delete, UUID/UUIDv7, Replication, Read Replica, Partitioning, Sharding, Consistent Hashing, WAL, Backup/PITR, CDC, OLTP/OLAP, ETL.

**Caching & Redis** Cache-Aside/Read-Through/Write-Through/Write-Behind, TTL, Eviction (LRU/LFU), Invalidation, Cache Penetration/Breakdown/Avalanche, Bloom Filter, Redis data types, RDB/AOF, Sentinel/Cluster, Pub/Sub, Distributed Lock, Token Bucket, Sliding Window.

**Architecture** Monolith, Modular Monolith, Microservices, Layered, Clean/Hexagonal, DDD (Entity, Aggregate, Bounded Context), SOLID, DRY/KISS/YAGNI, DI/IoC, Design Patterns, Repository, 12-Factor, BFF, Service Mesh, Monorepo/Polyrepo, Scalability (Vertical/Horizontal).

**Distributed Systems** Queue, Pub/Sub, Kafka (Topic, Partition, Offset, Consumer Group), RabbitMQ, DLQ, Delivery Semantics, Idempotent Consumer, Backpressure, Event-Driven, Saga, 2PC, Outbox, CQRS, Event Sourcing, CAP/PACELC, BASE, Eventual Consistency, Quorum, Consensus (Raft/Paxos), Leader Election, Split Brain, Distributed Lock, Retry/Backoff/Jitter, Timeout, Circuit Breaker, Bulkhead, Thundering Herd, Multi-tenancy.

**Node.js & Concurrency** Event Loop, libuv, Microtask, nextTick, Stream, Buffer, Backpressure, Worker Threads, Cluster, Async/Await, Race Condition, Deadlock, Mutex, Garbage Collection, Memory Leak, Graceful Shutdown.

**Testing & DevOps & Observability** Unit/Integration/E2E, Mock/Stub/Spy, TDD/BDD, Coverage, Docker, Compose, Kubernetes (Pod, Deployment, Service, Ingress, HPA), CI/CD, Rolling/Blue-Green/Canary, Feature Flag, IaC/Terraform, GitOps, Health Check (Liveness/Readiness), Logging, Metrics, Tracing, OpenTelemetry, Prometheus/Grafana, RED/USE, SLI/SLO/SLA, Error Budget, RPO/RTO, Postmortem.

---

# PHẦN IX. LỘ TRÌNH ÔN PHỎNG VẤN

1. **Nền tảng:** HTTP/HTTPS, DNS, TCP, REST, status code, JSON, async/await, event loop.
2. **Database:** SQL (JOIN, index, transaction, isolation), PostgreSQL, ORM, migration, connection pool.
3. **Authentication & Security:** password hashing, session vs JWT, access/refresh token, cookie flags, CSRF/XSS, OAuth2/OIDC, RBAC, OWASP.
4. **Hiệu năng:** Redis, caching, rate limiting, pagination, N+1, load test.
5. **Kiến trúc:** layered, SOLID, DI, modular monolith, design pattern, 12-factor.
6. **Phân tán:** queue, Kafka, event-driven, retry/circuit breaker, Saga/Outbox, CAP.
7. **DevOps:** Docker, CI/CD, Kubernetes cơ bản, deploy strategy, monitoring/logging/tracing.
8. **System design:** luyện các bài ở Phần VII, nói to quá trình suy nghĩ và đánh đổi.

**Project thực hành:** Authentication API (JWT + refresh rotation), Blog API (CRUD + RBAC), E-commerce backend (order, payment, transaction), Notification system (queue + worker), URL shortener (cache + rate limit), SaaS backend (multi-tenancy).

**Mẹo trả lời phỏng vấn:** định nghĩa ngắn → vấn đề nó giải quyết → ví dụ thực tế → đánh đổi/khi nào không dùng. Nêu được "khi nào không dùng" là dấu hiệu bạn thật sự hiểu.

---

# TÀI LIỆU THAM KHẢO

- Node.js Learn: https://nodejs.org/en/learn
- MDN HTTP: https://developer.mozilla.org/en-US/docs/Web/HTTP
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- JWT (RFC 7519): https://www.rfc-editor.org/rfc/rfc7519
- OAuth 2.0 (RFC 6749): https://www.rfc-editor.org/rfc/rfc6749
- PostgreSQL docs: https://www.postgresql.org/docs/
- Redis docs: https://redis.io/docs/latest/
- Docker docs: https://docs.docker.com/
- Kubernetes docs: https://kubernetes.io/docs/
- OpenTelemetry: https://opentelemetry.io/docs/
- Designing Data-Intensive Applications (Martin Kleppmann), sách nền tảng cho phần Database và Distributed Systems.
