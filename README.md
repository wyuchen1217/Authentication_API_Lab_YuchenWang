# OAuth 2.0 and the Google Drive API

Yuchen Wang · University of Chicago · Security & Privacy Lab 2 · Summer 2026

[Read the report](report.md) · [Open the PDF](report.pdf)

I used Google OAuth 2.0 Playground to grant read-only access to Drive metadata, then tested a Python client. A correctly formatted request returned HTTP 200. Removing the Bearer prefix produced HTTP 403, which differed from my prediction of 401. The PDF includes six redacted screenshots.
