[![Tejas Nayak — Full-stack engineer and AI developer from Karnataka, India. Building since 2021.](assets/tejas.svg)](https://tejasnayak.me)

<p align="center"><a href="https://tejasnayak.me"><img src="assets/portfolio.svg" width="32%" alt="Portfolio" /></a> <a href="https://www.linkedin.com/in/tejas-nayak-3110a7220/"><img src="assets/linkedin.svg" width="32%" alt="LinkedIn" /></a> <a href="https://www.kaggle.com/tejasnayak25"><img src="assets/kaggle.svg" width="32%" alt="Kaggle" /></a></p>

I’m **Tejas**, a full-stack developer from Karnataka. I wrote my first HTML in 10th grade. These days I split my time between building AI memory at **DACMI**, shipping Android features at **Giddly**, and developing **VNSutra**, my visual novel game engine.

![Four hackathon wins, ₹5 lakh in NAIN 2.0 funding for SoilSense, and a 2027 graduation](assets/record.svg)

[![DACMI — Memory across AI tools. FastAPI, SQLite and MCP.](assets/dacmi.svg)](https://app.dacmi.in)

**Why explain a project from scratch every time you switch assistants?** [DACMI](https://app.dacmi.in) combines keyword and semantic search, shows where answers came from, and lets you give another tool temporary access through MCP.

<details>
<summary><strong>Engineering note · How I cut the cost of storing memories</strong></summary>

I moved from Neo4j to an encrypted SQLite database per tenant. That brought the cost of the memory store down to roughly **1/65 of what it was**. I also took on a problem the database used to handle for me. What happens if two requests try to save different versions of the same file?

I use a Redis lock to coordinate writes and a generation check in Cloud Storage to stop an older copy from overwriting a newer one.

</details>

![VNSutra — Visual novel game engine for desktop and mobile](assets/vnsutra.svg)

**What happens if the player stays silent?** In VNSutra, a writer can turn that choice into a different scene, change a character’s expression, or take the story down another path.

I’m building the engine to bring branching dialogue, 2.5D scene composition, and character animation into one workflow, with exports for desktop and mobile. One detail I’m working on is getting a character to blink without losing the artist’s linework.

[![PrintIn — QR-based printing with Next.js, Tauri and Redis](assets/printin.svg)](https://printin.buildwithtba.in)

**About 5 minutes to 5 seconds.** That’s how much the wait dropped in a [PrintIn](https://printin.buildwithtba.in) field trial. Students scan a QR code, upload a file, and choose their settings. A Windows app handles the queue at the counter.

![Project archive — six builds](assets/archive.svg)

<p align="center"><img src="assets/fest.svg" width="49%" alt="Varnothsava · 20+ events and 500+ participants" /> <a href="https://github.com/tejasnayak25/brain-tumor-segmentation"><img src="assets/brain.svg" width="49%" alt="Brain tumor segmentation with PyTorch and MONAI" /></a></p>

<p align="center"><a href="https://github.com/tejasnayak25/3dmeet"><img src="assets/meet.svg" width="49%" alt="3Dmeet · real-time avatar meetings" /></a> <a href="https://github.com/tejasnayak25/sitescan"><img src="assets/scan.svg" width="49%" alt="Sitescan · AI web auditing" /></a></p>

<p align="center"><a href="https://github.com/tejasnayak25/manjari"><img src="assets/manjari.svg" width="49%" alt="Manjari · language learning" /></a> <img src="assets/soil.svg" width="49%" alt="SoilSense · ESP32 and multispectral sensing" /></p>

<details>
<summary><strong>Inside the six projects</strong></summary>

| Project | What I built |
| --- | --- |
| **Varnothsava** | A college fest platform for **20+ events and 500+ participants**, with Razorpay payments, QR check-in, and a Three.js interface. |
| **[Brain Tumor Segmentation](https://github.com/tejasnayak25/brain-tumor-segmentation)** | A 3D MRI segmentation pipeline using PyTorch and MONAI. Our team took **first place at MedhaDrishti** with this work. |
| **[3Dmeet](https://github.com/tejasnayak25/3dmeet)** | A browser meeting room where MediaPipe tracks expressions and movement to animate 3D avatars in real time. |
| **[Sitescan](https://github.com/tejasnayak25/sitescan)** | A Puppeteer-based website auditor that uses Gemini to suggest fixes for accessibility, performance, SEO, and security issues. |
| **[Manjari](https://github.com/tejasnayak25/manjari)** | A language-learning app with Gemini-generated quizzes and progress tracking in Firebase. |
| **SoilSense** | Our team secured **₹5 lakh in NAIN 2.0 funding** to explore soil analysis with an ESP32 and a multispectral sensor. |

</details>

![Experience — two internships](assets/experience.svg)

![Giddly · Android and Go · Dec 2025 to present](assets/job0.svg)

**Software Developer Intern at Giddly** · I’ve shipped **10+ React Native features** and built **30+ REST endpoints** in Go for ticketing, QR attendance, authentication, and data sync.

![WAKUWAKU Studio · Frontend · March to April 2025](assets/job1.svg)

**Front-End Developer Intern at WAKUWAKU Studio** · I fixed UI bugs and improved performance on [comicstrick.art](https://comicstrick.art) using Nuxt.js, Three.js, and Tailwind CSS.

![Beyond the screen — awards and community](assets/community.svg)

![5+ workshops, 150+ students and 100+ hackathon participants](assets/teaching.svg)

I co-lead **CodeTroopers** and serve as technical lead of my college’s open-source community. I’ve taught **150+ students** across workshops on web development, object detection, and OCR. I also helped organize Hackotsava and a mini hackathon.

**Four first places** · MedhaDrishti at Yugma TechFest 2.0, Monaithon, Plasma 2K24, and my college techfest hackathon. I also placed second at Hacknight 2024.

![Toolkit — code and design](assets/tools.svg)

<p align="center"><img src="assets/kit0.svg" width="49%" alt="Interfaces · React, Next.js, React Native" /> <img src="assets/kit1.svg" width="49%" alt="Services · Go, FastAPI, Node.js" /></p>

<p align="center"><img src="assets/kit2.svg" width="49%" alt="Data · PostgreSQL, SQLite, Redis" /> <img src="assets/kit3.svg" width="49%" alt="Graphics and AI · WebGL, PyTorch, MONAI" /></p>

<details>
<summary><strong>Languages, frameworks &amp; tools</strong></summary>

| Area | Tools |
| --- | --- |
| Languages | TypeScript, JavaScript, Python, Go, Java, C, C++ |
| Web & mobile | React, Next.js, React Native, Vue, Nuxt, Tailwind CSS |
| Backend | FastAPI, Node.js, Express, Django, Flask, WebRTC, Socket.IO |
| AI & vision | PyTorch, MONAI, TensorFlow, Hugging Face, Gemini, MediaPipe |
| Data & infrastructure | PostgreSQL, SQLite, Redis, Firebase, MongoDB, Docker, GCP, Vercel |
| Creative coding | Three.js, WebGL, PixiJS, GSAP, Blender |

</details>

**B.E. Computer Science & Engineering** · SMVITM · Class of June 2027 · **8.86/10 CGPA**

[![What are you building? Let's talk on LinkedIn.](assets/close.svg)](https://www.linkedin.com/in/tejas-nayak-3110a7220/)

[![Visit tejasnayak.me](assets/signature.svg)](https://tejasnayak.me)
