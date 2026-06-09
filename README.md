# 🎬 Naukri JD Video Generator — N8N Automation

Automatically generates cinematic job description videos with branded overlays, powered by Google Gemini, Veo3, and a local FFmpeg overlay service. Built for Naukri.com job listings.

## What It Does

Two workflows run in sequence:

**Workflow 1 — `Video_creation.json`**
Reads job listings from a Google Sheet, filters for top companies, generates a cinematic Veo3 video prompt + voiceover script using Gemini, and produces a video for each job card.

**Workflow 2 — `Jobcard_automation_V2.json`**
Takes the video from Workflow 1 + the job listing data, renders a mobile-style HTML job card image (with company logo, title, experience), and composites it as an overlay onto the video using a local FFmpeg service.

---

## Pipeline Overview
Google Sheet (job feed)
↓

[Filter: top companies + min 1yr exp]
↓

[Clean: company name, experience range, job title]
↓

[Gemini Flash Lite: generate script + Veo3 cinematic prompt]
↓

[Veo3: generate video]
↓

[Render job card HTML → hcti.io → PNG overlay]
↓

[Merge video + overlay]
↓

[POST to local overlay service]

---

## Prerequisites

### Tools & Services

| Service | Purpose | Notes |
|---|---|---|
| N8N | Workflow engine | v1.0+ recommended |
| Google Sheets | Job data source | Two sheets required (see below) |
| Google Drive | Video storage | Videos linked in Sheet 2 |
| Google Gemini API | Script + prompt generation | Uses `gemini-flash-lite-latest` |
| Veo3 | AI video generation | Requires access to Veo3 API |
| [hcti.io](https://htmlcsstoimage.com) | HTML → PNG rendering | Paid API; free tier available |
| Local overlay service | FFmpeg video compositing | Must run on `localhost:8081` (see setup below) |

---

## Google Sheets Setup

You need **two Google Sheets**:

### Sheet A — Job Feed (input for Workflow 1)
Used as the raw job source. Must have these columns:

| Column | Description |
|---|---|
| `id` | Unique job ID |
| `title` | Company name (full, e.g. "Swiggy India Private Limited") |
| `position` | Job title |
| `minimumExperience` | Min years (numeric) |
| `maximumExperience` | Max years (numeric) |
| `location` | City/location |
| `link` | Naukri job URL |

### Sheet B — Processed Feed (output of Workflow 1 / input for Workflow 2)
Workflow 1 writes cleaned data here. Workflow 2 reads from it. Must have these columns:

| Column | Description |
|---|---|
| `Id` | Job ID |
| `title` | Cleaned company name |
| `Position` | Job title |
| `minimumExperience` | Min years |
| `maximumExperience` | Max years |
| `location` | Location |
| `cleaned_experience` | e.g. "5 to 10 years" |
| `cleaned_jobtitle` | Abbreviated title |
| `link` | Naukri job URL |
| `logo` | Company logo URL |
| `logo_link` | Direct logo image URL |
| `video_link` | Google Drive link to generated video |

---

## Local Overlay Service Setup

Workflow 2 POSTs to `http://host.docker.internal:8081/overlay` — a local FFmpeg microservice that composites the PNG overlay onto the video.

You need to run this service locally before executing Workflow 2.

A minimal Express + FFmpeg server:

```javascript
// server.js
const express = require('express');
const multer = require('multer');
const { execSync } = require('child_process');
const fs = require('fs');

const app = express();
const upload = multer({ dest: 'uploads/' });

app.post('/overlay', upload.fields([{ name: 'video' }, { name: 'image' }]), (req, res) => {
  const videoPath = req.files['video'][0].path;
  const imagePath = req.files['image'][0].path;
  const outputPath = `outputs/output_${Date.now()}.mp4`;

  fs.mkdirSync('outputs', { recursive: true });

  execSync(
    `ffmpeg -i ${videoPath} -i ${imagePath} -filter_complex "overlay=W-w-10:H-h-10" -codec:a copy ${outputPath}`
  );

  res.download(outputPath, () => {
    fs.unlinkSync(videoPath);
    fs.unlinkSync(imagePath);
    fs.unlinkSync(outputPath);
  });
});

app.listen(8081, () => console.log('Overlay service running on port 8081'));
```

Install and run:

```bash
npm install express multer
node server.js
```

> If running N8N via Docker, `host.docker.internal` resolves to your host machine. On Linux, add `--add-host=host.docker.internal:host-gateway` to your Docker run command.

---

## Credentials Required

| Credential | Used In | How to Create |
|---|---|---|
| **Google Sheets OAuth2** | Both workflows | N8N → Credentials → Google Sheets OAuth2 API |
| **Google Drive OAuth2** | Workflow 2 | N8N → Credentials → Google Drive OAuth2 API |
| **Google Gemini (PaLM) API** | Workflow 1 | API key from [Google AI Studio](https://aistudio.google.com) |
| **hcti.io Basic Auth** | Workflow 2 | Username + API key from [htmlcsstoimage.com](https://htmlcsstoimage.com) |

---

## Installation

1. Clone or download this repository.
2. In N8N, go to **Workflows → ⋮ → Import from File**.
3. Import `Video_creation.json` first, then `Jobcard_automation_V2.json`.
4. In each workflow, open every node with a credential warning and re-link to your own credentials.
5. Update the Google Sheets document IDs in the following nodes:

   **In `Video_creation.json`:**
   - `Job feed` node → replace with your Sheet A document ID
   - `Clear previous sheet output` node → replace with your Sheet B document ID
   - `Append cleaned data` node → replace with your Sheet B document ID

   **In `Jobcard_automation_V2.json`:**
   - `Get row(s) in sheet` node → replace with your Sheet B document ID

6. Start your local overlay service on port `8081`.

## Running the Workflows

### Step 1 — Run `Video_creation`
- Click **Execute Workflow** (manual trigger).
- The workflow reads jobs → filters → cleans → sends to Gemini → generates Veo3 video.
- Script prompt and Veo3 prompt are written back to Sheet B.

### Step 2 — Populate `video_link` in Sheet B
- Upload your generated Veo3 videos to Google Drive.
- Paste the shareable links into the `video_link` column in Sheet B.
- Link format must be: `https://drive.google.com/file/d/FILE_ID/view?usp=sharing`

### Step 3 — Run `Jobcard_automation_V2`
- Click **Execute Workflow**.
- The workflow reads Sheet B, skips rows with no `video_link`, renders the HTML job card, fetches the video, merges both, and posts to the overlay service.
- Output: final `.mp4` with job card overlay.

---

## Troubleshooting

**Rows being skipped in Workflow 2**
The `If` node skips rows where `video_link` is empty. Populate the column in Sheet B first.

**Overlay service not reachable**
On Linux with Docker, pass `--add-host=host.docker.internal:host-gateway` in your Docker run command.

**Gemini returns malformed JSON**
The `Clean the prompt` node handles this — it falls back gracefully. Check the Gemini node output to debug.

**hcti.io returns 401**
Re-enter your hcti.io credentials in the `HTTP Request1` node under `httpBasicAuth`.

## License

MIT — free to use, modify, and share.

## Credits

Built with [N8N](https://n8n.io) · [Google Gemini](https://ai.google.dev) · [Veo3](https://deepmind.google/technologies/veo/) · [hcti.io](https://htmlcsstoimage.com) · FFmpeg
