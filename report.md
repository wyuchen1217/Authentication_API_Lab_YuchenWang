# Authentication / API Lab — Yuchen Wang

## 1. Access-Control Scheme

I used Google OAuth 2.0 Playground as the OAuth client and the Google Drive API as the protected resource service. The purpose of the experiment was to delegate a narrow permission from my Google account to a third-party client without giving that client my Google password.

The actors in my setup were:

- **Resource owner:** me, the owner of the Google Drive files.
- **OAuth client:** Google OAuth 2.0 Playground during authorization, followed by my Python script when making the API request.
- **Authorization server:** Google's OAuth authorization and token services.
- **Resource server:** the Google Drive API at `www.googleapis.com`.
- **Protected resource:** metadata about files in my Google Drive.

Google decides whether a request is allowed by evaluating the OAuth access token attached to the request. The token represents delegated authority from my account to the client. The token is associated with a scope, an expiration time, and the user who authorized it. When the Drive API receives the request, it checks that the token is valid, has not expired or been revoked, and includes a scope that authorizes the requested operation.

I requested only:

```text
https://www.googleapis.com/auth/drive.metadata.readonly
```

This scope allows read-only access to Drive file metadata. It is sufficient for listing fields such as file IDs, names, MIME types, and modification times, but it does not grant full Drive read/write control.

The authorization flow I observed was:

```text
Resource owner (me)
        |
        | 1. Select scope and approve consent
        v
Google Authorization Server
        |
        | 2. Redirect client with authorization code
        v
Google OAuth 2.0 Playground
        |
        | 3. POST authorization code to token endpoint
        v
Google Token Endpoint
        |
        | 4. Return access token + refresh token
        v
OAuth Playground / Python client
        |
        | 5. GET /drive/v3/files
        |    Authorization: Bearer <access token>
        v
Google Drive Resource Server
        |
        | 6. Validate token, expiry, and scope
        v
HTTP 200 + JSON file metadata
```

Supporting evidence:

[Selected Drive metadata scope (PDF, p. 2)](report.pdf#page=2)

[Authorization code returned before token exchange (PDF, p. 3)](report.pdf#page=3)

## 2. The App

I built a small Python command-line application called **Google Drive Metadata Viewer**. It makes one authenticated call to the Google Drive `files.list` endpoint and prints a limited set of metadata for up to five non-trashed files.

The endpoint is:

```http
GET https://www.googleapis.com/drive/v3/files
```

The request parameters are:

```text
pageSize=5
fields=files(id,name,mimeType,modifiedTime)
q=trashed=false
```

These parameters reduce the amount of returned data:

- `pageSize=5` limits the result to five files.
- `fields=files(id,name,mimeType,modifiedTime)` requests only the fields used in the demonstration.
- `q=trashed=false` excludes files in the trash.

The script reads the access token from the `GOOGLE_ACCESS_TOKEN` environment variable instead of hard-coding it. It constructs the OAuth header, sends the request with the Python `requests` library, prints a redacted token preview, and treats any non-`200` response as an application error.

The important security behavior is:

```text
Full token sent to Google over HTTPS:
Authorization: Bearer <complete access token>

Only a redacted preview printed locally:
Authorization: Bearer ya29.a...<REDACTED>
```

## 3. Auth-Flow Trace

### Grant type

I used the **authorization-code grant**.

I can identify the grant type because the sequence included all of the following:

1. I selected a scope and authorized the client through a Google consent flow.
2. Google returned an authorization code.
3. OAuth Playground sent that code to the token endpoint using a `POST /token` request.
4. The token endpoint returned an access token and a refresh token.

The authorization code was an intermediate, one-time credential. It was not the credential used to call the Drive API.

### Scope requested and why

The granted scope was:

```text
https://www.googleapis.com/auth/drive.metadata.readonly
```

It maps directly to my app's call:

```http
GET /drive/v3/files
```

My app only lists metadata. It does not need to download file contents, upload files, create files, edit files, delete files, or change sharing permissions. Requesting a broader scope such as full Drive access would therefore violate the principle of least privilege.

### Access token and refresh token

The **access token** is the short-lived credential sent with every protected Drive API request. My token response reported:

```text
expires_in: 3599
token_type: Bearer
```

This means the access token was initially valid for approximately one hour and was intended to be used as a Bearer token.

The **refresh token** is not sent to the Drive resource server. It is sent to Google's token endpoint to obtain a new access token. Because it can extend access beyond the lifetime of one access token, it must be protected more carefully than the short-lived access token.

The Playground response also included:

```text
refresh_token_expires_in: 604799
```

### Redacted token-response JSON

The following text is copied from my actual token response with all usable token values removed:

```json
{
  "access_token": "ya29.a...<REDACTED>",
  "refresh_token_expires_in": 604799,
  "expires_in": 3599,
  "token_type": "Bearer",
  "scope": "https://www.googleapis.com/auth/drive.metadata.readonly",
  "refresh_token": "1//04...<REDACTED>"
}
```

Supporting screenshot:

[Redacted OAuth token response (PDF, p. 5)](report.pdf#page=5)

### Where the token travels

The access token traveled in the HTTP `Authorization` request header. It was not placed in the URL and was not sent as a cookie.

The following request text is copied from my actual Playground request with the token redacted:

```http
GET /drive/v3/files?pageSize=5&fields=files(id,name,mimeType,modifiedTime)&q=trashed%3Dfalse HTTP/1.1
Host: www.googleapis.com
Content-length: 0
Authorization: Bearer ya29.a...<REDACTED>
```

The `Bearer` scheme is part of the header format. The access token value alone is not a complete OAuth Authorization header.

Supporting screenshot:

[Redacted authorized request (PDF, p. 6)](report.pdf#page=6)

## 4. Token-Leak Threat Model

### Protected assets

The assets in this experiment include:

- the access token;
- the refresh token;
- file names and file IDs;
- MIME types and modification times;
- private information that can be inferred from Drive metadata.

Even though my scope does not grant full file-content access, metadata can still be sensitive. A file name may reveal a course, employer, legal matter, financial activity, medical topic, or personal project.

### Plausible leak paths

A token could leak if it were:

- committed to a public or private repository;
- printed in a terminal screenshot;
- written to an application log;
- placed in a URL and recorded by browser or proxy history;
- copied into an insecure message;
- obtained through phishing or malware.

My script reduces one leak path by reading the token from an environment variable and printing only a short redacted preview.

### What an attacker could do

If an attacker obtained a still-valid access token from this experiment, the attacker could send authenticated requests allowed by:

```text
drive.metadata.readonly
```

In this setup, the attacker could potentially enumerate Drive metadata, including file IDs, names, MIME types, and modification times. The attacker could use the metadata to learn what documents or projects exist and when they were modified. The blast radius would cover the Drive metadata visible to this delegated scope during the token's valid lifetime.

Because it is a Bearer token, possession of the token may be sufficient to use it. The attacker would not necessarily need my Google password.

### What an attacker could not do with this scope

This token did not deliberately request permission to:

- create files;
- edit or overwrite files;
- delete files;
- change file-sharing permissions;
- upload new content;
- access Gmail, Calendar, or unrelated Google services.

It also did not grant full Google account authentication credentials. These limits are consequences of the narrow scope, not of the attacker's intentions.

### Mitigations

**Minimal scopes:** I requested `drive.metadata.readonly` instead of full Drive access. This limits the attacker's possible actions if the token leaks. The attacker may still learn sensitive metadata, but the token does not authorize destructive Drive operations.

**Short expiry, rotation, refresh, and revocation:** The token response reported `expires_in: 3599`, so the access token's abuse window is limited. After expiration, the old access token should no longer authorize requests. A legitimate client can obtain a replacement using the refresh token. If a token is exposed, the authorization should be revoked and new credentials issued. The refresh token requires stronger protection because it can be exchanged for future access tokens.

**Rate limiting:** Rate limits can restrict how quickly an attacker enumerates metadata and can reduce the volume of automated abuse before detection. Rate limiting does not undo data already disclosed and does not make a leaked token safe, but it can reduce the speed and scale of exploitation.

**Secret-handling hygiene:** Tokens should not be hard-coded, committed to Git, included in screenshots, or printed in full. Redaction, environment variables, private repositories, and reviewing Git history all reduce accidental disclosure.

## 5. Proof It Works

The Python application successfully sent the authenticated request and received:

```text
HTTP status: 200
Request completed successfully.
```

The terminal displayed only a redacted token preview:

```text
Authorization: Bearer ya29.a...<REDACTED>
```

The following JSON is copied from my actual response. File IDs and names are redacted for privacy, but the response structure, MIME types, and modification times are from the real API run:

```json
{
  "files": [
    {
      "mimeType": "application/x-zip",
      "id": "<REDACTED-FILE-ID-1>",
      "modifiedTime": "2026-07-17T12:37:32.712Z",
      "name": "<REDACTED-FILENAME-1>"
    },
    {
      "mimeType": "application/x-zip",
      "id": "<REDACTED-FILE-ID-2>",
      "modifiedTime": "2026-07-17T12:37:32.478Z",
      "name": "<REDACTED-FILENAME-2>"
    },
    {
      "mimeType": "application/x-zip",
      "id": "<REDACTED-FILE-ID-3>",
      "modifiedTime": "2026-07-17T12:37:30.889Z",
      "name": "<REDACTED-FILENAME-3>"
    },
    {
      "mimeType": "application/x-zip",
      "id": "<REDACTED-FILE-ID-4>",
      "modifiedTime": "2026-07-17T12:37:29.922Z",
      "name": "<REDACTED-FILENAME-4>"
    },
    {
      "mimeType": "application/x-zip",
      "id": "<REDACTED-FILE-ID-5>",
      "modifiedTime": "2026-07-17T12:37:29.630Z",
      "name": "<REDACTED-FILENAME-5>"
    }
  ]
}
```

Supporting screenshot:

[Python application returned HTTP 200 (PDF, p. 8)](report.pdf#page=8)

## 6. Reflection & Tinkering

I first confirmed that the correctly formatted request returned HTTP `200`. I then performed a controlled error experiment by temporarily changing the header from:

```http
Authorization: Bearer <access token>
```

to:

```http
Authorization: <access token>
```

The access token value was still present, but the OAuth `Bearer` scheme was missing. Google rejected the request with HTTP `403` and returned:

```json
{
  "error": {
    "code": 403,
    "message": "Method doesn't allow unregistered callers (callers without established identity). Please use API Key or other form of API consumer identity to call this API.",
    "errors": [
      {
        "message": "Method doesn't allow unregistered callers (callers without established identity). Please use API Key or other form of API consumer identity to call this API.",
        "domain": "global",
        "reason": "forbidden"
      }
    ],
    "status": "PERMISSION_DENIED"
  }
}
```

This showed that possessing the token string is not enough if the request does not present it using the authentication scheme expected by the API. After I restored the header to `Authorization: Bearer <access token>`, the same endpoint again returned HTTP `200`.

One result that surprised me was the exact error status. Before testing, I expected a malformed Authorization header to produce HTTP `401`. The actual Google Drive response was HTTP `403` with `PERMISSION_DENIED` and described the request as an unregistered caller. This is an important distinction between predicting a general failure and verifying the exact behavior of the real service.

The token lifetime also made the security tradeoff concrete. The `expires_in` value was `3599`, so the access token was short-lived rather than permanent. The refresh token exists so a legitimate client can continue access without making the access token itself long-lived.

Supporting screenshot:

[Malformed Authorization header produced a real 403 response (PDF, p. 9)](report.pdf#page=9)

### AI claim checked against my evidence

I used an LLM while learning the OAuth flow and implementing the starter code. One model claim was that the OAuth token should travel in:

```http
Authorization: Bearer <token>
```

My actual Playground request confirmed this claim.

The model also suggested that removing `Bearer` would likely result in HTTP `401`. My experiment contradicted that specific prediction: Google returned HTTP `403`. Therefore, the general claim that the malformed header would fail was correct, but the predicted status code was not.

## 7. (Extra credit) Scope/Refresh Demonstration

I am **not claiming extra credit** in this submission.

The HTTP `403` experiment in Section 6 tested a malformed Authorization header. It was not an insufficient-scope experiment because I did not attempt a broader Drive action and then add a new scope. I also did not present the required sequence of an expired or revoked access token, a refresh-token exchange, and a successful request using the new access token.

I am leaving this distinction explicit so that the required reflection evidence is not misrepresented as the extra-credit scope or refresh demonstration.

## Appendix: AI usage (if any)

### Prompts and assistance used

I used ChatGPT to:

- explain authentication, authorization, OAuth, scopes, access tokens, refresh tokens, Bearer headers, and token-leak risks in beginner-friendly terms;
- create a starter project structure with TODOs rather than a completed solution;
- explain how to complete the seven TODOs in the Python script;
- identify which OAuth Playground stages should be saved as evidence;
- explain how to conduct a controlled malformed-header experiment;
- help organize the report according to the required heading order.

Representative prompts included:

```text
Explain all of the core concepts involved in this lab to a backend beginner.

Create a lab starter framework, but do not complete all of the assignment steps for me.

Guide me through the seven TODOs and explain each piece of code so I can type it myself.

Tell me which OAuth Playground results need to be captured as evidence.

How can I test what happens when the Bearer prefix is missing?
```

### Model output used

The model recommended:

- Google OAuth 2.0 Playground;
- the `drive.metadata.readonly` scope;
- an authorization-code flow;
- the `files.list` endpoint;
- sending the token in the `Authorization: Bearer ...` header;
- storing the token in an environment variable;
- redacting tokens in terminal output and the report;
- treating non-`200` responses as errors.

### Verification against my own run

I checked these claims against the actual evidence:

- The token response showed `token_type: Bearer`.
- The token response showed `expires_in: 3599`.
- The granted scope was `https://www.googleapis.com/auth/drive.metadata.readonly`.
- The real authorized request placed the token in the `Authorization` header.
- The correctly formatted request returned HTTP `200`.
- Removing the `Bearer` prefix caused a real failure.
- The model's likely-`401` prediction was not exact; the actual response was HTTP `403`.

All tokens, refresh tokens, and authorization codes in this report and its screenshots have been redacted.
