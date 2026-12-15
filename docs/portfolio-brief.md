# Portfolio brief

Reading this as: a software-engineer portfolio for recruiters and hiring managers, with a precise systems language, leaning toward a single-page engineering brief in IBM Plex Sans on cool paper, with one teal accent.

Audience: someone at a large tech company who has about a minute, often on a laptop, sometimes on a phone. The page has one job: make the production work obvious enough that the next step is an email or a loop, not a hunt through a template.

Source of facts: `AkhilRai_Resume_SDE.pdf` (extracted 15 Dec 2026). If a number is not in that file or in `.cursor/skills/faang-portfolio/reference.md`, it does not go on the site.

## What the live site is doing now

`index.html` is a Colorlib-style Bootstrap theme (Poppins, owl carousel, skill bars, a typing headline, a coffee counter). It introduces Akhil as a robotics enthusiast, lists CGPA 8.31, and leads with rover and student-council work. The resume says CGPA 8.61 and leads with software engineering at Morphle Labs (YC W20): assessment scale, video pipelines, firmware, and host hardening. A reviewer who opens the current URL meets a different person than the one on the resume.

## What strong engineering portfolios do

Recruiters at large companies screen the resume and GitHub first. A portfolio helps only when the link is opened and the first screen answers four questions, in order: who is this, what have they shipped, can they explain a decision, how do I reach them. A plain page that does that beats a decorated page that makes the reader search. Sources: [Finch](https://applyfinch.com/blog/software-engineer-portfolio-website), [José Alencar Rocha](https://josealencar.dev/blog/software-engineer-portfolio-website), [Grigora, citing Nielsen Norman Group](https://www.grigora.co/blog/do-recruiters-look-at-portfolio-websites/).

Patterns that held up on sites hiring managers can actually finish:

- Lead with a result, then the constraint. [Joe Brown](https://joebrown.io/) puts the number before the story. [Akash Dahad](https://akashdahad.com/work/) titles each study with the change (“−75% idle AI pods”).
- Three to five studies, each with the problem, the decision, and a number. [Em Harley](https://emharley.com/case-studies/) uses Problem / Approach / Outcome plus one key decision. [Oleksii Vasylenko](https://www.ovasylenko.com/portfolio) keeps each study to a metric, a constraint, and the outcome.
- Say what you owned, and what you withheld. [Raj Aryan](https://raj2503.github.io/work/) describes trade-offs without internal service names. Employer work can stay at resume altitude.
- Skip skill percentages, tutorial clones, typing animations, and counters that are not engineering results. Finch calls percentage bars a template artifact. Nobody knows what “Python: 95%” means, and the current site’s “500+ cups of coffee” spends the same space as a real metric.

Dials for this page: variance 6, motion 4, density 5. Developer-portfolio defaults are 6 / 5 / 4. Motion is lower because the reader is skimming, including on a phone. Density is slightly higher so four results sit on the first screen.

## Skills that govern the UI

Use these when the page is built or edited. The project skill `.cursor/skills/faang-portfolio/SKILL.md` is the one that must win on conflicts about copy and facts.

| Skill | What it is for here |
| --- | --- |
| `design-taste-frontend` | Read the audience before picking an aesthetic. Blocks the default AI portfolio: purple glow, Inter, three identical cards, serif dropped into a sans headline. |
| `frontend-design` | Tie the look to the subject (lab hardware, video, motion), keep one memorable move, and write copy that says what the system does. |
| `ui-ux-pro-max` | Searchable palettes, type, and UX rules. The search was run and then revised (below). Accessibility, 44px targets, and contrast still apply. |
| `high-end-visual-design` | Spacing, type size, and motion quality. Glass, glow, and a floating pill nav were set aside: they slow a one-minute read. |
| `impeccable` | Mode for this surface is Experience: the work leads, the chrome stays quiet. Run its context and craft floor before implementation. |
| `web-design-guidelines` | Review the built page against the Vercel interface guidelines before calling it done. |
| `canvas` | This preview lives beside chat. It shows structure and copy. It is not the production site. |

## Visual system

The design-system search returned a documentation landing page, OLED black (`#0F172A`), and acid green (`#22C55E`) with a text glow, set in JetBrains Mono. That is the generic “developer dark mode” these skills already flag. It was rejected.

Chosen system, locked for the whole page:

| Token | Value | Role |
| --- | --- | --- |
| Paper | `#F3F5F7` | Page background. Cool gray, readable in an office. |
| Ink | `#14181D` | Headings and body. |
| Secondary | `#3E4752` | Supporting sentences. |
| Hairline | `#D7DDE3` | Rules between sections. |
| Signal | `#0F6E62` | The only accent: links, the selected study, focus. |
| Signal ink | `#083F38` | Text on the accent, if a solid chip is needed. |

- Type: IBM Plex Sans for headings and body, self-hosted, `font-display: swap`. JetBrains Mono only for the four proof figures. No second display family, no italic word in a different face.
- Measure: body at most 68 characters. Left aligned. Page column `max-width: 1040px`.
- Space: 96px between sections on desktop, 48px below 768px. Horizontal padding 24px on small screens.
- Motion: color and underline only, about 160ms, `cubic-bezier(0.2, 0.8, 0.2, 1)`. No carousel, no typing, no scroll hijack. `prefers-reduced-motion: reduce` renders the final state.
- Contrast target: 4.5:1 for text. Visible focus. Hit targets at least 44px where the control is a button.
- Icons, when the site is built: one family, Phosphor, stroke 1.5. No emoji.

The memorable move is the proof band under the first sentence: four measured results, monospace figures, everything else quiet.

## Page

```
Akhil Rai                          Email   GitHub   LinkedIn

Software engineer, Morphle Labs
One sentence: assessment, live video, motion control.

10K+          81.48%         0.97 ms        89.94%
candidates    sensor traffic motion         genre model

Systems
[ Assessment ] [ Video ] [ Motion ] [ Hardening ] [ Classifier ]
The selected study: result, what was hard, what was chosen.
A short index of all five, so nothing important is behind a click.

Record
Morphle roles, NIT Surat, competitions, ratings.

Tools
Only what an interview can go deep on.

Contact
Email, phone, the same three links.
```

Nav is four text links: Systems, Record, Tools, Contact. It sticks. It does not become a glass island.

### Voice

Write the way the resume writes: concrete verbs, the number in the sentence, no slogan. The public page does not say “FAANG”, “passionate”, “Namaste”, or “hire me”. It reads as someone who already does the work.

Each system study has four parts:

1. Result, with the unit.
2. Constraint, in one or two sentences a recruiter can repeat.
3. Decision that is actually on the resume (server-authoritative scoring, on-demand FFmpeg, Redis snapshots, fail-closed gateway). Do not invent a trade-off.
4. Tools, last, as a short list.

### Studies to ship

1. **Assessment platform** — 10K+ candidates, peaks above 1,000 a day. Server-authoritative simulation checks, stateful sessions, recordings straight to object storage. Jun 2026–present, Morphle Labs.
2. **Live video** — MJPEG replaced with on-demand SRT through MediaMTX, LL-HLS, and local WebRTC. FFmpeg runs only while someone is watching. Same body of work: V4L2 snapshots, repair of crash-cut MP4s, disk-aware retention, authenticated playback, HLS backoff on a hidden tab.
3. **Motion and sensors** — Hardware traffic cut 81.48% with Redis RPC and incremental snapshots (intern, Dec 2025–Jun 2026). GRBL look-ahead of 128 bytes, throughput up 30%, controller kept from stalling. 100 kHz loop, 0.97 ms response, resolution under 1 micron. CAN completion-state corruption across cores fixed.
4. **Hardening and vision** — CIS Level 1 automation: topology discovery, fail-closed gateway provisioning, transactional SSH config, preflight validation, session-preserving reload. FastSAM–YOLO26 ONNX path: mask fusion, temporal voting for tissue classification, cached inference, parallel execution.
5. **Genre classifier** — Hybrid CNN-LSTM on log-mel spectrograms, 89.94% accuracy, Jan 2025–July 2025. FastAPI on Hugging Face Spaces, Flutter client. This is the public project. Link the repo and the live app only after the URLs are confirmed. The resume names them and does not include the URLs.

Rover awards stay in Record, not in the hero. They are strong (Rover Development Award, 1 of 6 among 1,000 finalists; IRC 2025, 14th among 100,000; IRDC 2025, top 12; ISRO URSC 2024, top 20 of 5,000) and they are not the current job.

### Tools block

Group the resume lists. Do not add ROS, GCP, or “data analysis” unless they return to the resume. Current lists: Python, C++, TypeScript, JavaScript, SQL; FastAPI, Flask, PostgreSQL, Redis, REST, concurrency, IPC/RPC, FFmpeg; AWS EC2, Docker, Linux, Nginx, MinIO, S3, systemd; TCP/IP, HTTP, WebRTC, SRT, HLS, LL-HLS, MediaMTX; React, Vite, Git, Pytest, LaTeX.

### Contact

- Email: raiakhil2802@gmail.com
- Phone: 
- GitHub: https://github.com/AkhilRai28
- LinkedIn: https://www.linkedin.com/in/akhil-rai28/
- Education line: B.Tech ECE, NIT Surat, CGPA 8.61, 2026

No contact form, no Office form, no “click here if you have a question”. CodeChef 1846, LeetCode 1805, Codeforces Specialist 1466, and 2000+ problems stay as text in Record. Profile URLs stay off the page until the handles are confirmed.

## Build notes for the next pass

The production page replaces `index.html` and drops the unused Bootstrap, carousel, and icon-font stack. Stack for the new page: static HTML, or a small Vite app if components earn their keep. Self-host the fonts. Ship one CSS file. No jQuery.

Before calling the build done: keyboard the nav, check 375 and 1280, confirm reduced motion, and run `web-design-guidelines` on the page. The canvas preview is `akhil-rai-portfolio.canvas.tsx` beside chat. It shows this structure and this copy. The live site stays the old template until that build happens.
