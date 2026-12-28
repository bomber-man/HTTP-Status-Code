from pathlib import Path
import pypandoc

content = r"""# HTTP Status Codes: 60 Questions and Answers
## Beginner to Intermediate to Advanced

**Audience:** Beginners, backend developers, frontend developers, QA engineers, API testers, and interview candidates  
**Scope:** HTTP status-code fundamentals, practical API behaviour, troubleshooting, caching, redirects, and advanced protocol semantics.

---

## How to use this guide

- Start with the Beginner section if HTTP status codes are new to you.
- Use the Intermediate section to understand how codes behave in real APIs.
- Use the Advanced section to explore edge cases, protocol semantics, and system-design decisions.
- Remember that a status code communicates the result of an HTTP request. The response body may provide additional details, but clients should not need to parse the body just to understand the broad outcome.

## Quick reference: the five status-code classes

| Class | Meaning | General interpretation |
|---|---|---|
| `1xx` | Informational | The request has been received and processing is continuing. |
| `2xx` | Successful | The request was successfully received, understood, and accepted. |
| `3xx` | Redirection | Further action is needed, often by following a redirect. |
| `4xx` | Client error | Something about the request prevents the server from fulfilling it. |
| `5xx` | Server error | The server or an upstream component failed to fulfil an apparently valid request. |

> **Important:** The exact meaning of a status code matters. For example, `401` is about missing or invalid authentication credentials, while `403` means the server understood the request but refuses to authorize it.

---

# Part 1: Beginner — 20 Questions and Answers

## 1. What is an HTTP status code?

**Answer:**

An HTTP status code is a three-digit number sent by a server in an HTTP response. It tells the client the general outcome of its request.

For example, when a browser requests a web page:

- `200 OK` means the request succeeded.
- `404 Not Found` means the requested resource could not be found.
- `500 Internal Server Error` means the server encountered an unexpected problem.

A response commonly contains a status line, headers, and sometimes a body. The status code is part of the response status and is one of the first things a client can use to decide what to do next.

**Example response:**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"message": "Hello"}
```

Here, `200` is the status code and `OK` is its reason phrase.

## 2. Why are HTTP status codes important?

**Answer:**

Status codes provide a standard way for clients and servers to communicate the result of an operation. They help:

1. **Browsers** decide whether to display content, follow a redirect, or show an error.
2. **Frontend applications** decide whether to show data, request login, or display a validation message.
3. **API clients** distinguish successful responses from client and server failures.
4. **Developers and monitoring systems** identify and troubleshoot failures.
5. **Caches and intermediaries** determine whether a response can be stored or reused, subject to HTTP caching rules.

Without meaningful status codes, every application would need a different way to interpret success and failure.

## 3. How many categories of HTTP status codes are there?

**Answer:**

There are five main classes. The first digit identifies the class:

| Range | Class | Meaning | Examples |
|---|---|---|---|
| `100–199` | Informational | The request is progressing. | `100`, `101`, `103` |
| `200–299` | Success | The request succeeded. | `200`, `201`, `204` |
| `300–399` | Redirection | The client may need another action. | `301`, `302`, `304` |
| `400–499` | Client error | The request has a problem or is refused. | `400`, `401`, `403`, `404` |
| `500–599` | Server error | The server failed to complete the request. | `500`, `502`, `503`, `504` |

The ranges describe broad classes; individual codes provide more specific meanings.

## 4. What does `200 OK` mean?

**Answer:**

`200 OK` means the request succeeded. It is one of the most frequently used HTTP status codes.

Its exact practical meaning depends on the HTTP method:

- For `GET`, the server successfully returns the requested representation.
- For `POST`, the server may return a result describing the outcome of the action.
- For `PUT` or `PATCH`, the server may return the updated representation.

**Example:**

```http
GET /api/users/42 HTTP/1.1
Host: example.com
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 42, "name": "Asha"}
```

The user resource was found and its representation was returned.

## 5. What does `201 Created` mean?

**Answer:**

`201 Created` means a request succeeded and resulted in the creation of one or more resources.

It is commonly returned after a successful `POST` request that creates a resource. The response should identify the newly created resource when possible, often through a `Location` header.

**Example:**

```http
POST /api/users HTTP/1.1
Content-Type: application/json

{"name": "Asha"}
```

Response:

```http
HTTP/1.1 201 Created
Location: /api/users/42
Content-Type: application/json

{"id": 42, "name": "Asha"}
```

The client can use `/api/users/42` to retrieve the created user.

## 6. What does `204 No Content` mean?

**Answer:**

`204 No Content` means the server successfully processed the request but has no response content to send.

It is useful when the client does not need a representation in the response.

**Example:**

```http
DELETE /api/users/42 HTTP/1.1
Host: example.com
```

Response:

```http
HTTP/1.1 204 No Content
```

The deletion succeeded. There is no response body.

**Important:** A `204` response must not include response content. Do not design a client that expects JSON from a `204` response.

## 7. What is the difference between `200 OK`, `201 Created`, and `204 No Content`?

**Answer:**

All three indicate success, but they communicate different outcomes:

| Code | Meaning | Typical use |
|---|---|---|
| `200 OK` | The request succeeded. | Fetching data or returning an operation result. |
| `201 Created` | The request created a resource. | Creating a user, order, or document. |
| `204 No Content` | The request succeeded and there is no response content. | Deleting a resource or updating it without returning a representation. |

Choose the code that accurately describes the result. A successful request does not automatically mean that `200` is always the best response.

## 8. What does `301 Moved Permanently` mean?

**Answer:**

`301 Moved Permanently` tells the client that the target resource has a new permanent URI. The response normally includes a `Location` header containing the new URI.

**Example:**

```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/new-page
```

A browser can navigate to the new address. Search engines may also treat a permanent redirect as a signal that the resource has moved.

**Important:** For historical reasons, clients may change a `POST` request to `GET` when following a `301`. If preserving the method and request body is important, consider `308 Permanent Redirect`.

## 9. What does `302 Found` mean?

**Answer:**

`302 Found` indicates that the resource is temporarily available at another URI, supplied in the `Location` header.

Example:

```http
HTTP/1.1 302 Found
Location: https://example.com/temporary-page
```

It is commonly used for temporary browser navigation, such as redirecting a user during a login flow.

Historically, clients may change `POST` to `GET` when following a `302`. For a temporary redirect that must preserve the method and body, use `307 Temporary Redirect`.

## 10. What does `304 Not Modified` mean?

**Answer:**

`304 Not Modified` is used with conditional `GET` or `HEAD` requests. It tells the client that its cached representation is still valid, so the server does not need to send the representation again.

For example, a client can send an `If-None-Match` header containing an entity tag (ETag). If the resource has not changed, the server can respond with `304`.

```http
GET /logo.png HTTP/1.1
If-None-Match: "logo-v3"
```

Response:

```http
HTTP/1.1 304 Not Modified
ETag: "logo-v3"
```

The client reuses its cached content. A `304` response does not contain a message body.

## 11. What does `400 Bad Request` mean?

**Answer:**

`400 Bad Request` means the server cannot or will not process the request because it considers the request to have a client-side problem.

Possible causes include:

- Malformed JSON.
- Invalid request syntax.
- Incorrectly formatted headers.
- A request that violates the server's parsing requirements.

Example: an API expects valid JSON but receives:

```json
{"name": "Asha"
```

The JSON is incomplete. The server may return:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{"error": "Malformed JSON"}
```

Use `400` for a generally malformed or otherwise invalid request. For well-formed content that fails application validation, an API may choose a more specific response such as `422`.

## 12. What does `401 Unauthorized` mean?

**Answer:**

Despite its name, `401 Unauthorized` is primarily an authentication response. It means the request lacks valid authentication credentials for the target resource.

Common causes:

- No access token was provided.
- A token is invalid.
- A token has expired.
- Authentication credentials are malformed.

Example:

```http
GET /api/profile HTTP/1.1
Host: example.com
```

Possible response:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer
Content-Type: application/json

{"error": "Authentication required"}
```

A `401` response must include a `WWW-Authenticate` challenge. The client may need to authenticate and try again.

## 13. What does `403 Forbidden` mean?

**Answer:**

`403 Forbidden` means the server understood the request but refuses to fulfil it. The user may be authenticated, but does not have permission to access the resource or perform the requested operation.

Example:

- A normal user is logged in.
- The user requests an administrator-only endpoint.
- The server recognizes the user but denies access.

Response:

```http
HTTP/1.1 403 Forbidden
Content-Type: application/json

{"error": "You do not have permission to perform this action"}
```

A `403` is different from `401`: authentication may already be successful, but authorization is denied.

## 14. What does `404 Not Found` mean?

**Answer:**

`404 Not Found` means the server did not find a current representation for the target resource, or is unwilling to disclose that one exists.

Example:

```http
GET /api/users/999999 HTTP/1.1
Host: example.com
```

Response:

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{"error": "User not found"}
```

Common causes include an incorrect URL, a deleted resource, or an identifier that does not exist.

A `404` does not necessarily mean the entire website is unavailable; it may apply only to the requested resource.

## 15. What does `405 Method Not Allowed` mean?

**Answer:**

`405 Method Not Allowed` means the server recognizes the request method, but that method is not supported for the target resource.

Example:

- `GET /api/users` is supported.
- `DELETE /api/users` is not supported.

The server can respond:

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET, POST
```

The `Allow` header lists the methods supported by the target resource. This code differs from `501 Not Implemented`, which concerns functionality the server does not support or recognize.

## 16. What does `408 Request Timeout` mean?

**Answer:**

`408 Request Timeout` means the server did not receive a complete request message within the time it was prepared to wait.

For example, a client begins sending a request but sends the data too slowly, or stops before completing it. The server may close the connection.

A `408` is about receiving the request in time. It is not the same as `504 Gateway Timeout`, which occurs when a gateway or proxy does not receive a timely response from an upstream server.

## 17. What does `409 Conflict` mean?

**Answer:**

`409 Conflict` means the request conflicts with the current state of the target resource.

Examples:

- Creating a username that already exists.
- Trying to update a record using an outdated version.
- Attempting an operation that violates a current business-state constraint.

Example response:

```http
HTTP/1.1 409 Conflict
Content-Type: application/json

{"error": "Username already exists"}
```

The client may need to change the request or resolve the conflict before retrying.

## 18. What does `500 Internal Server Error` mean?

**Answer:**

`500 Internal Server Error` is a general server-error response. It means the server encountered an unexpected condition that prevented it from fulfilling the request.

Possible causes:

- An unhandled application exception.
- A database operation failed unexpectedly.
- A programming bug.
- An unexpected dependency or configuration problem.

Example:

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{"error": "An unexpected error occurred"}
```

The response should not expose stack traces, database credentials, or other sensitive internal details. Developers should investigate server logs using a request or trace identifier.

## 19. What does `502 Bad Gateway` mean?

**Answer:**

`502 Bad Gateway` means a server acting as a gateway or proxy received an invalid response from an upstream server it contacted.

Example architecture:

```text
Client -> API Gateway -> Application Server
```

If the application server returns a response the gateway cannot treat as a valid upstream response, the gateway may return `502` to the client.

Common causes include a crashed upstream service, malformed upstream response, or a connection problem. The exact cause should be checked in gateway and upstream logs.

## 20. What does `503 Service Unavailable` mean?

**Answer:**

`503 Service Unavailable` means the server is temporarily unable to handle the request. It may be overloaded or undergoing maintenance.

Example:

```http
HTTP/1.1 503 Service Unavailable
Retry-After: 120
Content-Type: application/json

{"error": "Service temporarily unavailable"}
```

The `Retry-After` header can tell the client how long to wait before trying again. A client should use sensible retry limits and backoff rather than retrying continuously.

---

# Part 2: Intermediate — 20 Questions and Answers

## 21. What is the difference between `401 Unauthorized` and `403 Forbidden`?

**Answer:**

The key distinction is authentication versus authorization.

| Code | Main meaning | Typical situation |
|---|---|---|
| `401 Unauthorized` | Valid authentication credentials are missing or not accepted. | The client has no token or an expired token. |
| `403 Forbidden` | The server refuses the requested action. | The user is authenticated but lacks the required permission. |

**Example:**

1. A user calls `/api/orders` without a token: the API returns `401`.
2. The user signs in successfully but tries to access `/api/admin`: the API returns `403`.

A server may also use `404` instead of `403` when it does not want to reveal whether a protected resource exists. That is a security and application-design choice, not a universal rule.

## 22. What is the difference between `400 Bad Request` and `422 Unprocessable Content`?

**Answer:**

Both indicate a client-side request problem, but they are often used at different stages.

- `400 Bad Request` is suitable when the request is malformed or cannot be parsed correctly.
- `422 Unprocessable Content` is suitable when the server understands the content type and syntax, but cannot process the contained instructions.

**Example:**

Malformed JSON:

```json
{"age": 25
```

A server may return `400` because the JSON cannot be parsed.

Valid JSON with invalid business data:

```json
{"age": -5}
```

A server may return `422` because the JSON is valid but the age fails validation.

The exact API contract should document which validation failures use each code.

## 23. What is the difference between `404 Not Found` and `410 Gone`?

**Answer:**

Both indicate that the requested resource is unavailable, but they communicate different information.

- `404 Not Found`: The server has no current representation for the target resource, or is not disclosing one. It does not say whether the absence is temporary or permanent.
- `410 Gone`: The server indicates that access to the target resource is no longer available and that this condition is likely to be permanent.

**Example:**

A product URL that never existed may return `404`. A retired public document whose removal is known to be permanent may return `410`.

Use `410` only when the server can make that stronger statement confidently.

## 24. What is the difference between `301` and `302`?

**Answer:**

- `301 Moved Permanently` indicates a permanent move.
- `302 Found` indicates a temporary move.

Both normally include a `Location` header.

**Example:**

A website has permanently changed its canonical URL:

```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/new
```

A user is temporarily sent to a maintenance or campaign page:

```http
HTTP/1.1 302 Found
Location: https://example.com/temporary
```

There is an important method-handling detail: historical client behaviour may change `POST` to `GET` when following `301` or `302`. Use `307` or `308` when the request method and body must be preserved.

## 25. What is the difference between `302` and `307`?

**Answer:**

Both represent temporary redirects, but they differ in method handling.

- `302 Found` has historical behaviour under which a client may change `POST` to `GET` when following the redirect.
- `307 Temporary Redirect` explicitly requires the client not to change the request method when following the redirect.

**Example:**

A client sends:

```http
POST /submit HTTP/1.1
Content-Type: application/json

{"orderId": 123}
```

If the server returns `307` with a `Location` header, the client follows the redirect using `POST` and preserves the request content, subject to the client's ability and willingness to follow it.

Use `307` when a temporary redirect must preserve the method.

## 26. What is the difference between `301` and `308`?

**Answer:**

Both represent permanent redirects.

- `301 Moved Permanently` has historical client behaviour that may change `POST` to `GET`.
- `308 Permanent Redirect` requires the method and request content to be preserved when the redirect is followed.

Use `308` when a permanent move must preserve the original method. Use `301` for common permanent browser and website redirects where its established behaviour is appropriate.

## 27. What is the difference between `502 Bad Gateway`, `503 Service Unavailable`, and `504 Gateway Timeout`?

**Answer:**

These codes often appear in distributed systems, but describe different failures.

| Code | Meaning | Example |
|---|---|---|
| `502` | A gateway or proxy received an invalid response from an upstream server. | An upstream service returned a malformed response. |
| `503` | The server is temporarily unable to handle the request. | A service is overloaded or undergoing maintenance. |
| `504` | A gateway or proxy did not receive a timely response from an upstream server. | A backend took too long to respond. |

**Troubleshooting tip:** Check the component that generated the response. A load balancer, API gateway, reverse proxy, or application server may be responsible. Correlate logs across the request path.

## 28. What is the purpose of the `Retry-After` header?

**Answer:**

`Retry-After` tells a client how long it should wait before making a follow-up request. It can contain either an HTTP date or a delay in seconds.

Example:

```http
HTTP/1.1 503 Service Unavailable
Retry-After: 60
```

The client is being asked to wait 60 seconds before retrying.

It is also used with responses such as `429 Too Many Requests` and can be used with certain redirects.

Clients should still apply retry limits, backoff, and jitter. A server-provided retry time is guidance; it does not mean a client should retry forever.

## 29. What does `429 Too Many Requests` mean?

**Answer:**

`429 Too Many Requests` means the client has sent too many requests within a given period, according to a rate-limiting policy.

For example, an API may allow 100 requests per minute. If a client exceeds the limit, the server may return:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Content-Type: application/json

{"error": "Rate limit exceeded"}
```

The client should slow down and respect the retry guidance. API documentation should explain the rate-limit policy and, where useful, provide rate-limit-related headers.

## 30. What does `206 Partial Content` mean?

**Answer:**

`206 Partial Content` indicates that the server is returning only part of a representation in response to a range request.

A client can use the `Range` header to request a specific byte range, which is useful for large downloads, resumable downloads, and media streaming.

Example request:

```http
GET /video.mp4 HTTP/1.1
Range: bytes=0-999
```

A successful partial response may look like:

```http
HTTP/1.1 206 Partial Content
Content-Range: bytes 0-999/5000
Content-Type: video/mp4
```

The `Content-Range` header describes which part was returned and the complete representation's size.

## 31. What does `304 Not Modified` have to do with ETags?

**Answer:**

An ETag is a validator associated with a representation. A client can store the ETag and send it later in an `If-None-Match` request header.

Example:

First response:

```http
HTTP/1.1 200 OK
ETag: "user-list-v7"
Cache-Control: max-age=0
```

Later request:

```http
GET /api/users HTTP/1.1
If-None-Match: "user-list-v7"
```

If the representation has not changed, the server can return `304 Not Modified`. The client reuses its cached representation instead of downloading it again.

ETags can also help prevent lost updates when used with conditional update requests.

## 32. What is the difference between `If-None-Match` and `If-Match`?

**Answer:**

Both headers use entity tags, but they support different conditions.

- `If-None-Match` asks the server to perform the method only if the current representation does not match the supplied ETag. It is commonly used with `GET` to validate a cache.
- `If-Match` asks the server to perform the method only if the current representation matches one of the supplied ETags. It is useful for preventing updates based on stale data.

**Example of optimistic concurrency:**

A client reads a document with ETag `"v4"`. Before updating it, the client sends:

```http
PUT /documents/12 HTTP/1.1
If-Match: "v4"
Content-Type: application/json

{"title": "Updated title"}
```

If the document has changed to another version, the condition fails and the server can return `412 Precondition Failed`.

## 33. What does `412 Precondition Failed` mean?

**Answer:**

`412 Precondition Failed` means one or more request-header conditions evaluated to false.

It is commonly used with conditional requests such as `If-Match` and `If-Unmodified-Since`.

**Example:**

A user reads a record at version 4. Another user updates it to version 5. The first user then attempts to save changes with `If-Match: "v4"`.

Because the current version is no longer `"v4"`, the server rejects the update with `412`. This helps prevent one user's update from silently overwriting another user's changes.

## 34. What does `415 Unsupported Media Type` mean?

**Answer:**

`415 Unsupported Media Type` means the server refuses to process the request because the request content format is not supported for that method and resource.

For example, an API accepts JSON but the client sends XML:

```http
POST /api/users HTTP/1.1
Content-Type: application/xml

<user><name>Asha</name></user>
```

If XML is not supported, the server may return `415`.

Check the API documentation and the `Content-Type` header. Do not confuse `Content-Type` (the format being sent) with `Accept` (the response formats the client can receive).

## 35. What does `406 Not Acceptable` mean?

**Answer:**

`406 Not Acceptable` means the server cannot provide a response representation that matches the acceptable media types specified by the client, usually through the `Accept` header.

Example:

```http
GET /api/report HTTP/1.1
Accept: application/xml
```

If the API can return only JSON and has no acceptable representation for the request, it may return `406`.

This is a content-negotiation issue. It is different from `415`, which concerns the media type of the request content.

## 36. What does `413 Content Too Large` mean?

**Answer:**

`413 Content Too Large` means the server is unwilling to process the request because its content is larger than the server is willing or able to handle.

Examples:

- Uploading a file larger than the configured maximum.
- Sending an excessively large JSON payload.
- Exceeding a gateway's request-body limit.

The server may include guidance about the allowed size or use `Retry-After` if the limit is temporary. Clients should validate file sizes before upload when possible.

## 37. What does `501 Not Implemented` mean?

**Answer:**

`501 Not Implemented` means the server does not support the functionality required to fulfil the request. It is commonly associated with an unrecognized or unsupported method or capability at the server level.

It is different from `405 Method Not Allowed`:

- `405`: The method is known, but is not allowed for this particular resource.
- `501`: The server does not support the functionality or method needed.

For example, a server that does not implement a particular HTTP method may return `501`, while an API that supports `DELETE` generally but not for `/reports` may return `405`.

## 38. What does `202 Accepted` mean?

**Answer:**

`202 Accepted` means the server has accepted the request for processing, but the processing has not necessarily completed.

It is useful for asynchronous operations.

Example:

```http
POST /api/reports HTTP/1.1
Content-Type: application/json

{"month": "December"}
```

Response:

```http
HTTP/1.1 202 Accepted
Location: /api/jobs/789
Content-Type: application/json

{"jobId": "789", "status": "queued"}
```

The client can check the job resource to learn whether the report is still running, completed, or failed.

**Important:** `202` does not guarantee that the operation will eventually succeed. It means the request was accepted for processing.

## 39. What is the difference between `202 Accepted` and `201 Created`?

**Answer:**

`201 Created` indicates that the request resulted in a created resource. `202 Accepted` indicates that the request has been accepted for processing, but processing may not be complete.

Example:

- A request immediately creates a user record: `201 Created`.
- A request queues a large data export that will be generated later: `202 Accepted`.

A `202` response often provides a job identifier or status URL so the client can track the asynchronous work.

## 40. How should an API choose between `200`, `400`, `401`, `403`, `404`, and `500`?

**Answer:**

Choose a status code based on what actually happened, not merely on whether the application encountered an exception.

A useful decision process:

1. **Did the request succeed?** Return an appropriate `2xx`, such as `200`, `201`, or `204`.
2. **Is the request malformed or invalid?** Consider `400` or `422`, according to the API contract.
3. **Are valid authentication credentials missing or rejected?** Return `401`.
4. **Is the action refused despite the request being understood?** Return `403`.
5. **Is the target resource unavailable or undisclosed?** Consider `404`.
6. **Did the server encounter an unexpected failure?** Return `500` or a more specific applicable `5xx`.

Keep response bodies consistent. A useful error body can include a stable machine-readable error code, a human-readable message, field-level validation details, and a request or trace identifier. Never expose secrets or internal stack traces.

---

# Part 3: Advanced — 20 Questions and Answers

## 41. What is the difference between safe and idempotent HTTP methods, and why does it matter for status codes?

**Answer:**

A **safe** method is intended to be read-only: the client does not request a state change on the server. An **idempotent** method has the same intended effect on server state when the same request is applied multiple times as when it is applied once.

Examples:

| Method | Safe? | Idempotent? |
|---|---|---|
| `GET` | Yes | Yes |
| `HEAD` | Yes | Yes |
| `OPTIONS` | Yes | Yes |
| `PUT` | No | Yes |
| `DELETE` | No | Yes |
| `POST` | No | Not necessarily |
| `PATCH` | No | Not necessarily; depends on the operation |

This distinction matters when clients retry requests after network failures.

For example, a `PUT` that sets a user's display name to `"Asha"` can be repeated without changing the intended final state. A `POST` that charges a credit card may create a second charge if repeated without appropriate safeguards.

Idempotency describes intended effects, not necessarily identical response codes. A first `DELETE` might return `204`, while a repeated request might return `404` or another documented response even though the intended resource state remains unchanged.

## 42. What is an idempotency key, and how does it help prevent duplicate operations?

**Answer:**

An idempotency key is a client-generated identifier sent with a request so the server can recognize retries of the same logical operation.

It is commonly used for operations such as payments, order creation, and booking creation, where an accidental duplicate can have serious consequences.

Example:

```http
POST /api/payments HTTP/1.1
Idempotency-Key: 7f4b9d2a-unique-operation
Content-Type: application/json

{"amount": 5000, "currency": "INR"}
```

If the client times out and retries with the same key, the server can recognize the request and return the previously recorded result instead of performing the operation again.

A robust design should define:

- How keys are scoped to a user or account.
- How long keys are retained.
- Whether the server checks that a repeated key has the same request content.
- How concurrent requests using the same key are handled.
- Which outcomes are stored and replayed.

An idempotency key is an application-level mechanism; it is not automatically provided by HTTP.

## 43. What is the difference between `409 Conflict` and `412 Precondition Failed`?

**Answer:**

Both can indicate that an operation cannot be applied because of the resource's current state, but their semantics differ.

- `409 Conflict` indicates a conflict with the current state of the target resource.
- `412 Precondition Failed` indicates that a condition supplied in the request headers evaluated to false.

**Example of `409`:**

A user attempts to create a project with a name that must be unique, but another project already uses that name.

**Example of `412`:**

A client updates a document with `If-Match: "v4"`, but the current ETag is `"v5"`.

A useful rule: use `412` when a conditional request header fails; use `409` for other application or resource-state conflicts.

## 44. How do `If-Modified-Since` and `If-Unmodified-Since` work?

**Answer:**

These are date-based conditional request headers.

- `If-Modified-Since` is commonly used with `GET` or `HEAD`. If the resource has not been modified since the supplied date, the server can return `304 Not Modified`.
- `If-Unmodified-Since` requires that the resource has not been modified since the supplied date. If it has changed, the server can return `412 Precondition Failed`.

Example cache validation request:

```http
GET /manual.pdf HTTP/1.1
If-Modified-Since: Mon, 21 Dec 2026 10:00:00 GMT
```

If the representation has not changed since that date, the server can respond with `304`.

Date validators have limitations, including timestamp granularity and clock differences. ETags are often a stronger validator when precise representation identity matters.

## 45. What is the difference between a strong ETag and a weak ETag?

**Answer:**

An ETag is a validator for a representation.

- A **strong ETag** indicates that the representation data is byte-for-byte equivalent for the purposes of strong comparison.
- A **weak ETag** is prefixed with `W/` and indicates semantic equivalence rather than byte-for-byte identity.

Examples:

```http
ETag: "article-v8"
```

```http
ETag: W/"article-v8"
```

Strong validators are useful for range requests and operations that require exact representation matching. Weak validators can be useful for cache validation when small differences in representation data do not matter to the application.

`If-Match` uses strong comparison. `If-None-Match` uses weak comparison for its conditional request evaluation.

## 46. How do `Cache-Control`, `ETag`, and `304 Not Modified` work together?

**Answer:**

These mechanisms help reduce bandwidth and improve response performance.

1. The server returns a representation with an ETag and caching policy.
2. The client stores the representation and its validator.
3. When the response needs validation, the client sends the ETag in `If-None-Match`.
4. If the representation is unchanged, the server returns `304 Not Modified`.
5. The client reuses the stored representation.

Example initial response:

```http
HTTP/1.1 200 OK
Cache-Control: public, max-age=0, must-revalidate
ETag: "catalog-v12"
Content-Type: application/json

{"items": ["book", "pen"]}
```

Later request:

```http
GET /catalog HTTP/1.1
If-None-Match: "catalog-v12"
```

If unchanged:

```http
HTTP/1.1 304 Not Modified
ETag: "catalog-v12"
Cache-Control: public, max-age=0, must-revalidate
```

`Cache-Control` defines caching behaviour; the ETag validates a representation; `304` allows the client to reuse its cached copy.

## 47. What is the difference between `Cache-Control: no-cache` and `Cache-Control: no-store`?

**Answer:**

These directives are often confused.

- `no-cache` does **not** mean that a response cannot be stored. It means a stored response must be successfully validated with the origin server before it is reused.
- `no-store` tells caches not to store the request or response.

Example:

```http
Cache-Control: no-cache
```

A browser may store the response but must validate it before reuse.

```http
Cache-Control: no-store
```

Caches should not store the response.

This distinction is important for security and performance. Sensitive responses may need `no-store`, while frequently changing content may benefit from validation with `no-cache`.

## 48. What does `103 Early Hints` mean?

**Answer:**

`103 Early Hints` is an informational response that can be sent before the final response. It allows a server to provide hints, often through `Link` headers, so a browser can begin preparing resources early.

Example:

```http
HTTP/1.1 103 Early Hints
Link: </styles.css>; rel=preload; as=style
```

The server later sends the final response, such as `200 OK`.

The purpose is to improve perceived page-loading performance by allowing the client to start useful work before the final response is ready. It is an informational `1xx` response, not the final result of the request.

## 49. What is the purpose of `100 Continue`?

**Answer:**

`100 Continue` is an informational response used with the `Expect: 100-continue` request header.

It allows a client to ask whether it should proceed with sending a request body, often a large upload.

Example:

```http
POST /upload HTTP/1.1
Expect: 100-continue
Content-Length: 5000000
```

The server can respond:

```http
HTTP/1.1 100 Continue
```

The client can then send the body. Alternatively, the server can send a final response if it already knows it will not accept the request.

This can avoid sending a large body when the server is going to reject the request based on its headers.

## 50. What is the difference between `101 Switching Protocols` and `200 OK` during a WebSocket handshake?

**Answer:**

In the traditional WebSocket opening handshake over HTTP/1.1, the client asks to upgrade the connection using headers such as `Upgrade: websocket`.

A successful handshake is confirmed with:

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
```

`101` indicates that the server is switching protocols. It is not an ordinary successful response containing a normal HTTP representation.

A `200 OK` response generally means the server returned a normal HTTP response instead of completing the traditional HTTP/1.1 WebSocket upgrade. WebSocket behaviour over HTTP/2 and HTTP/3 uses different extended-connect mechanisms, so the traditional `101` description should not be generalized to every WebSocket transport.

## 51. How should a client handle `429`, `503`, and transient `5xx` responses?

**Answer:**

A resilient client should retry selectively rather than retrying every failure immediately.

A sensible strategy:

1. **Check whether the operation is safe to retry.** A non-idempotent operation may create duplicates unless the API provides an idempotency mechanism.
2. **Respect `Retry-After`** when present.
3. **Use exponential backoff.** Increase the delay after each failed attempt.
4. **Add jitter.** Randomize delays to prevent many clients from retrying simultaneously.
5. **Set a retry limit and an overall deadline.**
6. **Stop retrying permanent client errors** such as most `400`, `401`, `403`, and `404` responses until the request or credentials change.
7. **Record telemetry** so repeated failures can be diagnosed.

For example, a client might wait approximately 1 second, then 2 seconds, then 4 seconds, with jitter and a maximum delay. The exact policy should reflect the API's contract and the operation's risk.

## 52. What is the difference between `502` and `504` in a microservices architecture?

**Answer:**

Imagine this request path:

```text
Mobile App -> API Gateway -> Orders Service -> Inventory Service
```

- `502 Bad Gateway` means a gateway or proxy received an invalid response from an upstream server.
- `504 Gateway Timeout` means a gateway or proxy did not receive a timely response from an upstream server.

A `504` often points to a slow or unreachable dependency, but the actual cause may be deeper in the service chain. A `502` may indicate a connection reset, invalid upstream response, or another gateway-to-upstream failure.

To investigate:

- Inspect gateway access and error logs.
- Follow trace IDs across services.
- Check upstream health and latency.
- Review connection, read, and overall request timeouts.
- Identify which component generated the status code.

Do not assume the client-facing gateway is the original source of the underlying problem.

## 53. Why might a reverse proxy return a different status code from the application server?

**Answer:**

A reverse proxy or gateway sits between the client and the application. It can generate its own responses when it cannot complete the request, even if the application never receives it.

Examples:

- The proxy rejects an oversized request body with `413`.
- The proxy cannot connect to the application and returns `502`.
- The proxy waits too long for the application and returns `504`.
- The proxy is overloaded and returns `503`.
- The application itself returns `404`, which the proxy forwards to the client.

When diagnosing a response, identify which layer generated it. Compare proxy logs, application logs, upstream health checks, and distributed traces.

## 54. Can a `404 Not Found` response be cached?

**Answer:**

Yes. HTTP caching rules allow certain negative responses, including `404`, to be cached when the response is eligible for caching.

This can improve performance when clients repeatedly request a resource that does not exist. However, it can also cause a newly created resource to appear missing until the cached negative response expires or is revalidated.

API designers should consider:

- Whether negative caching is desirable.
- Appropriate freshness lifetimes.
- Whether a resource may be created shortly after a `404`.
- Whether intermediaries or CDNs have additional caching rules.

Do not assume every `404` is cached, or that no `404` can be cached. Inspect the response's caching headers and the applicable cache behaviour.

## 55. What does `421 Misdirected Request` mean?

**Answer:**

`421 Misdirected Request` means the request was directed to a server that is not able or willing to produce an authoritative response for the requested origin.

It can arise in connection-reuse scenarios, especially with HTTP/2, where a client may reuse a connection for more than one origin under certain conditions.

A client can retry the request over a different connection. The code helps distinguish a request sent to an unsuitable server from a general application failure.

## 56. What does `426 Upgrade Required` mean?

**Answer:**

`426 Upgrade Required` means the server refuses to perform the request using the current protocol and requires the client to switch to a different protocol.

The response must include an `Upgrade` header indicating the required protocol.

Example:

```http
HTTP/1.1 426 Upgrade Required
Upgrade: HTTP/2.0
Connection: Upgrade
```

The client can use the information to determine whether it supports the required protocol. In practice, protocol upgrades and negotiation depend on the transport and deployment environment; this code should not be treated as a universal way to initiate HTTP/2 or HTTP/3.

## 57. What is the difference between `451 Unavailable For Legal Reasons` and `403 Forbidden`?

**Answer:**

- `403 Forbidden` indicates that the server refuses to fulfil the request.
- `451 Unavailable For Legal Reasons` indicates that access is denied because of a legal demand or legal restriction.

A `451` response may include explanatory information, such as a link to details about the restriction. It can improve transparency when a resource is blocked for legal reasons.

A server should use `451` when the legal reason is the relevant explanation, rather than using it as a generic substitute for `403`.

## 58. How do `203 Non-Authoritative Information` and `200 OK` differ?

**Answer:**

`200 OK` indicates that the request succeeded and the response carries the requested successful result.

`203 Non-Authoritative Information` indicates that the request succeeded, but a transforming proxy has modified the representation from the origin server's `200 OK` response.

For example, an intermediary might transform content before returning it to the client. The `203` code communicates that the returned representation is not necessarily identical to the origin server's representation.

It is uncommon in many everyday APIs, but can matter when intermediaries transform content.

## 59. What is the difference between `205 Reset Content` and `204 No Content`?

**Answer:**

Both indicate successful processing without a response body, but they have different intended semantics.

- `204 No Content` tells the client that the request succeeded and there is no additional content to return.
- `205 Reset Content` tells the client that the request succeeded and that the client should reset the document view that caused the request.

A classic example for `205` is a form submission where the client should clear or reset the form after successful processing.

The response to `205` must not contain content. The client must implement the reset behaviour; the status code does not automatically clear a browser form in every application.

## 60. How would you design a consistent HTTP error-handling strategy for a production REST API?

**Answer:**

A production API should use status codes consistently and return structured error details that clients can safely interpret.

### 1. Select the most accurate status code

Use the status code to communicate the broad category and outcome:

| Situation | Suitable status |
|---|---|
| Successful read or operation with a response representation | `200 OK` |
| Resource created | `201 Created` |
| Request succeeded with no response content | `204 No Content` |
| Request accepted for asynchronous processing | `202 Accepted` |
| Malformed request | `400 Bad Request` |
| Missing or invalid authentication | `401 Unauthorized` |
| Authenticated request refused | `403 Forbidden` |
| Resource unavailable or not disclosed | `404 Not Found` |
| Resource-state conflict | `409 Conflict` |
| Failed request-header precondition | `412 Precondition Failed` |
| Valid content that cannot be processed | `422 Unprocessable Content` |
| Rate limit exceeded | `429 Too Many Requests` |
| Unexpected server failure | `500 Internal Server Error` |
| Temporary service overload or maintenance | `503 Service Unavailable` |
| Gateway received invalid upstream response | `502 Bad Gateway` |
| Gateway timed out waiting for upstream | `504 Gateway Timeout` |

### 2. Use a consistent error response format

For example:

```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/problem+json
```

```json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Validation failed",
  "status": 422,
  "detail": "One or more fields are invalid.",
  "instance": "/api/users",
  "errors": [
    {
      "field": "email",
      "code": "invalid_format",
      "message": "Enter a valid email address."
    }
  ],
  "traceId": "abc123"
}
```

This example follows the general Problem Details approach standardized by RFC 9457, with an additional application-specific `errors` array and trace identifier.

### 3. Keep messages safe

Do not return:

- Stack traces.
- Database connection strings.
- Passwords or access tokens.
- Internal hostnames or sensitive infrastructure details.
- Raw exception messages that reveal implementation details.

Return useful messages to clients and keep detailed diagnostics in protected logs.

### 4. Make retry behaviour explicit

- Use `Retry-After` where appropriate.
- Apply backoff and jitter.
- Avoid retrying non-idempotent operations without safeguards.
- Support idempotency keys for operations where duplicate execution is harmful.

### 5. Add observability

Log the status code, route, request ID or trace ID, duration, and relevant error category. Avoid logging sensitive request content.

Monitor rates of `4xx` and `5xx` responses separately. A sudden increase in `401` may indicate an authentication integration issue, while a rise in `5xx` may indicate a service or dependency failure.

### 6. Document the contract

For every endpoint, document:

- Success status codes.
- Possible client-error status codes.
- Possible server-error status codes.
- Error response structure.
- Authentication requirements.
- Rate limits and retry behaviour.
- Whether an operation is idempotent.
- Whether the operation is synchronous or asynchronous.

A consistent contract makes APIs easier to use, test, monitor, and maintain.

---

# Final Revision Sheet

## Common status codes to remember

| Code | Name | One-line meaning |
|---|---|---|
| `100` | Continue | Client may continue sending the request. |
| `101` | Switching Protocols | Server is switching protocols. |
| `103` | Early Hints | Preliminary hints are available before the final response. |
| `200` | OK | Request succeeded. |
| `201` | Created | Resource was created. |
| `202` | Accepted | Request accepted for processing; not necessarily complete. |
| `204` | No Content | Request succeeded; no response content. |
| `205` | Reset Content | Request succeeded; client should reset the view. |
| `206` | Partial Content | Server returned a requested portion of a representation. |
| `301` | Moved Permanently | Resource has a permanent new URI. |
| `302` | Found | Resource is temporarily available elsewhere. |
| `304` | Not Modified | Cached representation can be reused. |
| `307` | Temporary Redirect | Temporary redirect that preserves the method. |
| `308` | Permanent Redirect | Permanent redirect that preserves the method. |
| `400` | Bad Request | Request is malformed or invalid. |
| `401` | Unauthorized | Authentication credentials are missing or invalid. |
| `403` | Forbidden | Server refuses the requested action. |
| `404` | Not Found | Resource was not found or is not disclosed. |
| `405` | Method Not Allowed | Method is not allowed for this resource. |
| `408` | Request Timeout | Server did not receive the complete request in time. |
| `409` | Conflict | Request conflicts with current resource state. |
| `410` | Gone | Resource is no longer available and that is likely permanent. |
| `412` | Precondition Failed | A request-header condition evaluated to false. |
| `413` | Content Too Large | Request content is too large. |
| `415` | Unsupported Media Type | Request content format is unsupported. |
| `416` | Range Not Satisfiable | Requested range cannot be supplied. |
| `417` | Expectation Failed | Server cannot meet the request's `Expect` header requirements. |
| `421` | Misdirected Request | Request was directed to an unsuitable server. |
| `422` | Unprocessable Content | Content syntax is understood, but instructions cannot be processed. |
| `426` | Upgrade Required | Client must use a different protocol. |
| `429` | Too Many Requests | Client exceeded a rate limit. |
| `451` | Unavailable For Legal Reasons | Access is denied for legal reasons. |
| `500` | Internal Server Error | Unexpected server failure. |
| `501` | Not Implemented | Server does not support the required functionality. |
| `502` | Bad Gateway | Gateway received an invalid upstream response. |
| `503` | Service Unavailable | Server is temporarily unable to handle the request. |
| `504` | Gateway Timeout | Gateway did not receive a timely upstream response. |
| `505` | HTTP Version Not Supported | Server does not support the HTTP version used. |

## Important interview distinctions

| Compare | Remember |
|---|---|
| `200` vs `201` | Successful request vs resource created. |
| `201` vs `202` | Resource created vs request accepted for later processing. |
| `204` vs `205` | No response content vs reset the client's view. |
| `301` vs `302` | Permanent vs temporary redirect. |
| `302` vs `307` | Temporary redirect with historical method-changing behaviour vs method preservation. |
| `301` vs `308` | Permanent redirect with historical method-changing behaviour vs method preservation. |
| `401` vs `403` | Authentication problem vs refusal to authorize. |
| `403` vs `404` | Access refused vs resource unavailable or not disclosed. |
| `400` vs `422` | Malformed/invalid request vs understood content that cannot be processed. |
| `404` vs `410` | Not found vs known permanent removal. |
| `409` vs `412` | Resource-state conflict vs failed request-header precondition. |
| `502` vs `503` vs `504` | Invalid upstream response vs service unavailable vs upstream timeout. |
| `no-cache` vs `no-store` | Validate before reuse vs do not store. |

## Practical learning checklist

- [ ] I can explain all five HTTP status-code classes.
- [ ] I can choose between `200`, `201`, `202`, and `204`.
- [ ] I understand authentication (`401`) versus authorization (`403`).
- [ ] I can distinguish common client errors from server errors.
- [ ] I understand permanent and temporary redirects.
- [ ] I know how `304`, ETags, and cache validation work.
- [ ] I understand `409` and `412` in concurrent updates.
- [ ] I can explain `429` and safe retry strategies.
- [ ] I can troubleshoot `502`, `503`, and `504` in distributed systems.
- [ ] I can design a consistent error response for a REST API.

---

# Further Reading and Standards

For precise protocol definitions and current terminology, use the standards rather than relying only on interview summaries:

1. **RFC 9110 — HTTP Semantics:** https://www.rfc-editor.org/rfc/rfc9110
2. **RFC 9111 — HTTP Caching:** https://www.rfc-editor.org/rfc/rfc9111
3. **RFC 9457 — Problem Details for HTTP APIs:** https://www.rfc-editor.org/rfc/rfc9457
4. **IANA HTTP Status Code Registry:** https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml

**Final note:** An HTTP status code is a protocol-level signal, not a complete explanation of an application's business outcome. Always read the relevant headers, response body, API documentation, and logs when troubleshooting a real system.
"""

output_path = Path("/mnt/data/http_status_codes_60_questions_answers.md")
pypandoc.convert_text(content, "md", format="md", outputfile=str(output_path), extra_args=["--standalone"])
print(f"Created: {output_path.name}")
print(f"Size: {output_path.stat().st_size:,} bytes")
print("Contains 60 numbered questions across Beginner, Intermediate, and Advanced sections.")
