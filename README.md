<!-- SiteSentry AI · defensive security assistant -->

<div align="center">

<img src="docs/assets/sitesentry-hero.svg" alt="SiteSentry AI animated defensive security radar" width="100%"/>

<br/>

# SiteSentry AI

### A Gemma-powered website security & repair assistant

**Understand your website's visible security signals — with evidence, clear explanations and practical fixes.**

[⚡ Explore the code](https://github.com/rohitbandi0311-afk/SiteSentry-AI)

<br/>

![Python](https://img.shields.io/badge/Python-Flask-3776AB?style=for-the-badge&logo=python&logoColor=white)
![AI](https://img.shields.io/badge/AI-Gemma_4-8B5CF6?style=for-the-badge)
![Security](https://img.shields.io/badge/Mode-Passive_Defensive-16B89A?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-MVP-FF9B45?style=for-the-badge)

</div>

---

## 01 · What is SiteSentry AI?

SiteSentry AI is a Flask-based MVP that performs a small set of **passive, defensive website security checks** and presents the findings with practical remediation suggestions. When a Gemini API key is configured, Google's **Gemma 4** model can explain the scan results in plain language.

The goal is simple: help a site owner understand what the server response reveals, why a finding may matter, and what to review next.

## 02 · How it works

```mermaid
flowchart TD
    A["Website URL supplied by user"] --> B["URL validation & public-IP checks"]
    B --> C["One passive HTTP request"]
    C --> D["Inspect selected response headers"]
    D --> E["Build evidence-based findings"]
    E --> F{"Gemini API key configured?"}
    F -->|Yes| G["Gemma 4 explanation"]
    F -->|No| H["Return scan findings without AI explanation"]
    G --> I["Findings · evidence · recommendations"]
    H --> I
    style A fill:#102c35,stroke:#42e8c4,color:#fff
    style C fill:#102c35,stroke:#42e8c4,color:#fff
    style G fill:#292342,stroke:#a78bfa,color:#fff
    style I fill:#12372f,stroke:#42e8c4,color:#fff
```

## 03 · What it checks

| Check | What SiteSentry looks for |
|---|---|
| HTTP security headers | Presence of selected headers in the response |
| HTTPS usage | Whether the submitted URL uses plain HTTP |
| Server disclosure | Whether a `Server` response header is exposed |
| Evidence | The response details associated with each finding |
| Remediation | Practical configuration suggestions for the site owner |
| AI explanation | Gemma 4 explanation when `GEMINI_API_KEY` is configured |

The selected security headers are:

- `Strict-Transport-Security`
- `Content-Security-Policy`
- `X-Content-Type-Options`
- `X-Frame-Options`
- `Referrer-Policy`
- `Permissions-Policy`

## 04 · Built with

| Layer | Technology |
|---|---|
| Web application | Python · Flask |
| HTTP requests | Requests |
| AI explanations | Google Gemma 4 through Gemini API |
| Configuration | python-dotenv |
| Local server | Flask development server |
| Deployment server dependency | Gunicorn |

**Configured model ID:** `gemma-4-26b-a4b-it`

## 05 · Run locally on Windows

**Requirements:** Python 3.10 or newer.

1. Clone the repository:

   ```powershell
   git clone https://github.com/rohitbandi0311-afk/SiteSentry-AI.git
   cd SiteSentry-AI
   ```

2. Create and activate a virtual environment:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. Install dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

4. Copy `.env.example` to `.env` and add your API key:

   ```env
   GEMINI_API_KEY=your_google_ai_studio_api_key
   ```

   Get a key from [Google AI Studio](https://aistudio.google.com/apikey).

5. Start the application:

   ```powershell
   py app.py
   ```

6. Open [http://127.0.0.1:5000](http://127.0.0.1:5000).

If no API key is configured, the passive scan results remain available; the app displays a message that Gemma AI is not configured.

## 06 · API

### `POST /api/scan`

Request JSON:

```json
{
  "url": "https://example.com"
}
```

The route validates the submitted URL, performs the passive scan, and returns a JSON report containing the URL, response status, content type, findings, checks run and AI explanation (or an AI configuration/status message).

## 07 · Safety is part of the design

SiteSentry AI is deliberately limited to **passive, defensive checks**.

- Use it only on websites you own or are explicitly authorized to assess.
- The MVP makes a single HTTP request; it does not crawl, exploit, brute-force or submit attack payloads.
- Localhost, private and non-public IP targets are blocked by the URL validation logic.
- It is not a penetration test and cannot certify that a website is secure.
- Missing headers are signals for review; they do not, by themselves, prove that a site is exploitable.

**Before exposing this MVP as a public production service**, strengthen SSRF protections with DNS pinning and rebinding defenses, egress firewalling, rate limits, authentication and a strict domain allowlist. The current hostname validation is not a substitute for those production controls.

## 08 · Project structure

```text
SiteSentry-AI/
├── app.py                 # Flask routes, URL validation, passive scan, Gemma explanation
├── requirements.txt       # Python dependencies
├── .env.example           # Environment variable template
├── static/                # Frontend static assets
├── templates/             # Flask HTML templates
└── docs/
    └── assets/
        └── sitesentry-hero.svg
```

## 09 · Project vision

SiteSentry AI is an MVP foundation for making basic website security signals easier to understand. The next stage is to improve validation and hardening, expand carefully scoped checks, and make recommendations clearer while keeping the tool transparent about what it has—and has not—tested.

---

<div align="center">

### BUILT FOR DEFENSIVE SECURITY

**SiteSentry AI · Gemma-powered explanations · Thedevodyssey**

*See the signals. Understand the risks. Fix with confidence.*

</div>
