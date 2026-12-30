# Resume-Builder1
A single-file, privacy-first browser app that lets you maintain one **Master Profile** and tailor your resume, cover letter, and founder intro note to any job posting—without inventing experience or requiring an API key.

## Features

- **Master Career Vault:** Store your contact details, summary, roles, skills, education, and iteratively add certifications as you earn them.
- **Resume Upload & Parser:** Drag and drop a **PDF**, **DOCX**, **TXT**, or **MD** resume (or paste plain text) to extract details locally in your browser.
- **Job Match & Gap Report:** Paste a job description to see verified keyword matches (mapped to Skills, Certifications, or Experience) and honest gaps—nothing missing gets fabricated into your resume.
- **Tailored Pack (Output & Diff):**
  - **Resume:** Ranked, editable preview with print/PDF and Markdown exports.
  - **Command-Line Resume Editor:** Update the tailored resume directly with chained instructions like:
    `Add 'Built internal AI workflow tools' under Experience and remove 'old bullet text'`
    (supports `Add`, `Remove`, and `Replace`, with multi-step **Undo**).
  - **Tailored Note for Founders:** Short intro note with 3 tone presets (**Concise & Direct**, **Product / Builder**, **Warm & Curious**) and a live word counter.
  - **Cover Letter:** Drafted strictly from your Master Profile and the job description.
  - **Diff View:** Shows which bullets and certifications were kept, trimmed, or manually added.
  - **Strict LLM Polish Prompt:** One-click copyable prompt pre-loaded with your Master Profile JSON, job description, and gap list for a final phrasing pass in any LLM.
- **Saved Applications Tracker:** Log tailored roles, job links, match scores, and statuses (`Draft`, `Applied`, `Interview`, `Closed`).

## Privacy

Everything runs locally in your browser. Your Master Profile and saved applications are stored only in your browser's `localStorage` and are never sent to a server. You can export/import your profile anytime as JSON.

## Usage

Open `index.html` directly in any modern browser—or visit the live hosted link (Netlify Drop, GitHub Pages, or Vercel).

1. Click **Load Demo** to explore with sample data, or upload/paste your own resume in **1. Master Profile**.
2. Paste a target job description in **2. Tailor to Job** and click **Generate Tailored Pack**.
3. Review, tweak via the edit box, and export from **3. Output & Diff**.

## Limitations

- Login-walled job boards (LinkedIn, Workday, etc.) cannot be scraped automatically—save the URL for tracking and paste the job description text.
- Scanned/image-only PDFs contain no selectable text and need to be pasted manually.
- Printing/PDF saving and direct file downloads work best when opened in a regular browser tab.
