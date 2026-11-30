<div align="center">

# Hey, I'm Amir Abu Hajer 👋

**Software & AI/ML Engineer | Computer Vision, Real-Time Systems & Full-Stack**  
*B.Eng. Software Engineering @ Seneca Polytechnic (Graduating April 2027) | Toronto / Mississauga, ON*

[![Portfolio](https://img.shields.io/badge/Portfolio-amirabuhajer.ca-0f172a?style=flat-square&logo=vercel&logoColor=white)](https://amirabuhajer.ca)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-amirabuhajer-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amirabuhajer/)
[![Email](https://img.shields.io/badge/Email-amirabuhajer%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:amirabuhajer@gmail.com)

</div>

---

### What I Build

I like building fast software that solves real, annoying problems. Most of my work sits at the intersection of **computer vision**, **real-time backends**, and **full-stack web apps**, mostly in Python, C++, TypeScript, PyTorch, OpenCV, and Next.js.

- **DeafDive (AI/ML & Founding Engineer):** Built a real-time ASL sign-language recognition system (`Python`, `PyTorch`, `OpenCV`) hitting **95% accuracy** across 2,500 held-out samples with **under 200 ms latency** across 500+ words, while leading an **18-person** engineering team.
- **Rue Productions (Co-op, Computer Vision):** Wired `C++` and `Python` modules into a CGI rendering pipeline and optimized bitmap filtering and vector processing for a **~30% speedup**, backed by regression testing.
- **Quantigo AI (Co-op, Software Engineer):** Built responsive `Next.js`/`React` search across **10,000+ AI datasets** and wrote data-prep pipelines for normalization, deduplication, and JSON/CSV validation.
- **PocketRide (Co-op, Full-Stack Developer):** Built automated GPS ride-matching, fare estimation, and REST APIs for 4 core trip workflows.

---

### Open-Source Projects (and Why I Built Them)

Every project below started from a real headache I ran into myself or during a co-op. Clone any of them, run one command, and try the live web UI locally.

| Project | The Story & What It Does | Stack | CI |
| :--- | :--- | :--- | :---: |
| **[VoltTakeover ON](https://github.com/amirabuhajer/volttakeover-ontario)** | Wanted an EV lease in Ontario on a strict monthly budget, got tired of gas cars hiding under "Hybrid" and surprise 13% HST + transfer fees. Scrapes 6 Ontario marketplaces, blocks non-plug-ins, and ranks deals by real monthly cost. | `Node.js` `Express` `Cheerio` `SSE` `Docker` | [![CI](https://github.com/amirabuhajer/volttakeover-ontario/actions/workflows/ci.yml/badge.svg)](https://github.com/amirabuhajer/volttakeover-ontario/actions/workflows/ci.yml) |
| **[EdgeVision Bench](https://github.com/amirabuhajer/edgevision-bench)** | Got tired of throwaway scripts while keeping ASL latency under 200 ms and speeding up CGI filters. Profiles frame-by-frame latency (**694 FPS** @ 640×480, `p95 = 1.65 ms`), compares naive vs. vectorized filters (**2,524×** speedup), and flags SSIM/PSNR visual regressions. | `Python` `OpenCV` `NumPy` `ONNX` `FastAPI` | [![CI](https://github.com/amirabuhajer/edgevision-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/amirabuhajer/edgevision-bench/actions/workflows/ci.yml) |
| **[GeoDispatch](https://github.com/amirabuhajer/geodispatch)** | Built after my PocketRide co-op to test spatial indexing and dispatch math myself. Custom **Base32 Geohash**, **Quadtree KNN** (**484×** faster at 25k drivers), and **Hungarian** batch matching (**10.1%** lower pickup ETA) on a live Toronto Canvas map. | `TypeScript` `Node.js` `WebSockets` `Canvas` | [![CI](https://github.com/amirabuhajer/geodispatch/actions/workflows/ci.yml/badge.svg)](https://github.com/amirabuhajer/geodispatch/actions/workflows/ci.yml) |
| **[DataSieve](https://github.com/amirabuhajer/datasieve)** | Born out of messy training datasets and 10,000+ record catalogs at Quantigo AI. Pure-Python **MinHash + LSH** dedup (**17.7×** faster, 99.98% pairs skipped), **Luhn-checked PII redaction**, schema checks, and **2,627 QPS** catalog search. | `Python` `FastAPI` `MinHash/LSH` `Pytest` | [![CI](https://github.com/amirabuhajer/datasieve/actions/workflows/ci.yml/badge.svg)](https://github.com/amirabuhajer/datasieve/actions/workflows/ci.yml) |
| **[FRDM-K64F & ESP32 Dashboard](https://github.com/amirabuhajer/SEP600_Project)** | Embedded IoT sensor dashboard (`LDR` + `LM35DZ`) over UART with two-way remote LED control and online linear-regression forecasting. | `C` `C++` `ESP32` `FRDM-K64F` | n/a |
| **[L'Agence French](https://github.com/amirabuhajer/L-Agence-French)** | Multi-chapter French learning web app with synthesized Web Audio API sound effects, GSAP transitions, and quiz drills, live on Vercel. | `JavaScript` `HTML5` `CSS3` `GSAP` | n/a |

---

### Tools I Reach For

| Area | Stack |
| :--- | :--- |
| **Languages** | Python, TypeScript, JavaScript, C++, C, Java, Rust, SQL, PHP |
| **AI / ML & Vision** | PyTorch, TensorFlow, OpenCV, ONNX Runtime, scikit-learn, NumPy |
| **Frontend** | React, Next.js, HTML5 Canvas, Modern CSS, Accessibility |
| **Backend & Data** | Node.js, Express, FastAPI, REST APIs, WebSockets, SSE, PostgreSQL, MongoDB |
| **Cloud & Testing** | AWS (EC2, Lambda, S3), Docker, GitHub Actions, Linux, Playwright, Pytest, Jest |

---

<div align="center">

Graduating **April 2027** and looking for full-time **Software Engineering** or **AI/ML** roles.  
Say hi at **[amirabuhajer@gmail.com](mailto:amirabuhajer@gmail.com)** or connect on **[LinkedIn](https://www.linkedin.com/in/amirabuhajer/)**.

</div>
