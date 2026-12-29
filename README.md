<div align="center">

# 👋 Jesse Wang

#### CS & Applied Math @ UMass Amherst · Quantitative Researcher @ Long Iron Technologies · Incoming SWE Intern @ Amazon

I'm a first-generation college student studying Computer Science and Applied Mathematics at the **University of Massachusetts Amherst**. I like modeling uncertainty and building systems from the bottom up, whether that means simulating competing market makers in C++, building backtesting and risk tools in Python, or fine-tuning a model on MRI scans.

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=7AA2F7&center=true&vCenter=true&width=480&lines=Simulating%20markets%20in%20C%2B%2B20;Teaching%20dealers%20to%20quote;Building%20a%20better%20chess%20engine;Training%20models%20to%20read%20medical%20scans" alt="Typing SVG" />

</div>

---

## 📈 Experience

- **Long Iron Technologies** · Quantitative Researcher · *Oct 2026 – Present*<br>Building backtesting and data infrastructure in Python for systematic equity research.
- **Minutemen Alternative Investment Fund (MAIF)** · Junior Quantitative Analyst · *Oct 2026 – Present*<br>Built the pre-trade risk layer for the fund's event-driven Python trading system. It screens every strategy signal against pluggable rules (order notional cap, unit-size cap, kill switch) and is covered by 125 pytest unit tests.
- **Amazon** · Incoming Software Engineering Intern · *Summer 2027*
- **FIRST Robotics Competition Team 2170** · Programming & Electronics Captain · *Aug 2023 – Jun 2026*<br>Grew the team from 28 to 63 students, taught a Java curriculum through GitHub code reviews, and built a real-time YOLO vision system reaching 85% mAP at under 25 ms latency.

---

## 💼 Featured Projects

<div align="center">

<table>
<tr>
<td width="50%" valign="top">

### ⚖️ Equilibrium
**Market-making simulator**

Dealers, noise traders, informed traders and a large institutional order meet in one limit order book, and the dealers learn to quote through regret matching. Tested on 39,700 held-out seeds: the learned maker beat the best fixed spread against fixed-spread rivals and lost to it against other learned dealers. CI runs 500+ C++ test cases on every push.

`C++20` `Python` `CMake` `WebAssembly`

[![Repo](https://img.shields.io/badge/Repo-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JesseW2158/Equilibrium)
[![Live Demo](https://img.shields.io/badge/Live_Demo-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://jesse-h-wang.vercel.app/play/equilibrium/)

</td>
<td width="50%" valign="top">

### ♟️ Prism
**UCI chess engine**

Magic bitboards, alpha-beta search and a transposition table, running natively, in the browser and as a Lichess bot. I directed AI coding agents to build it and owned the design, testing and release decisions. Verified over 2,000 self-play games with zero illegal moves, time losses or crashes.

`C++20` `CMake` `WebAssembly`

*Source is currently private.*

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🦾 VARA
**Voice-controlled robot arm · HackHarvard 2026**

Turns a spoken request into a new robot-arm skill. It writes the success test first, has an LLM generate six candidate programs, and scores each one over five randomized MuJoCo trials. Built with a team.

`Python` `MuJoCo` `Daytona` `Grok`

[![Repo](https://img.shields.io/badge/Repo-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JesseW2158/VARA)

</td>
<td width="50%" valign="top">

### 💓 PulseLine
**Agentic AI medical voice assistant · MITES**

A 24/7 assistant for patient calls and online requests, with real-time voice transcription and call routing over WebSockets, backed by a FastAPI server and a PostgreSQL patient database. Won the MITES Semester Achievement Award.

`Python` `FastAPI` `PostgreSQL` `Twilio` `OpenAI Realtime API`

[![Repo](https://img.shields.io/badge/Repo-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/PulseLine-Agent/PulseLine)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🗺️ ZooMap
**3D campus map**

A 3D map of the UMass Amherst campus with a crowd heatmap, walking routes, class schedules and activities. Built at a hackathon in November 2026.

`TypeScript`

[![Repo](https://img.shields.io/badge/Repo-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JesseW2158/ZooMap)
[![Visit](https://img.shields.io/badge/Visit-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://zoomap.biz)

</td>
<td width="50%" valign="top">

### 🌌 Particle Simulation
**Real-time graphics with LWJGL**

Renders thousands of spheres through instanced rendering in modern OpenGL, built directly on LWJGL with no game engine in between.

`Java` `LWJGL` `OpenGL`

[![Repo](https://img.shields.io/badge/Repo-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JesseW2158/Particle-Simulation)

</td>
</tr>
</table>

</div>

**Also:** my earlier [Java chess engine](https://github.com/JesseW2158/Chess), with alpha-beta search, Zobrist hashing and a tapered evaluation.

**Open source:** two open pull requests to [TiDB](https://github.com/pingcap/tidb), [#75420](https://github.com/pingcap/tidb/pull/75420) and [#75437](https://github.com/pingcap/tidb/pull/75437).

---

## 🔬 Research

- **Columbia University** · *Dec 2025 – Oct 2026*<br>Built a multiple-instance learning model in PyTorch to assess clear cell renal cell carcinoma from CT scans on the MMIST-ccRCC benchmark, with Prof. Adam Lin.
- **University of Connecticut** · *Sep 2024 – Jun 2026*<br>Fine-tuned Meta AI's Segment Anything Model 2 on The Cancer Imaging Archive's Brain Tumor Progression dataset under Prof. Dongjin Song, reaching a mean IoU of 0.5.

## 🏆 Recognition

- **Amazon Future Engineer Scholar** (2026)
- **MITES Semester Achievement Award** for PulseLine, and **Best of MITES** for writing on the limitations of AI
- **NCWIT Aspirations in Computing**, National Honorable Mention
- **3rd place** at the Quinnipiac University Hackathon and at MIT Blueprint

---

## 🛠️ Technical Stack

<div align="center">

### Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logoColor=white&logo=cplusplus)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-00599C.svg?style=for-the-badge&logo=c&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1.svg?style=for-the-badge&logo=PostgreSQL&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330.svg?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logoColor=white&logo=typescript)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)

### Machine Learning & Data Science
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000.svg?style=for-the-badge&logo=Keras&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Ultralytics](https://img.shields.io/badge/Ultralytics-111F68.svg?style=for-the-badge&logo=ultralytics&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)

### Frameworks & Tools
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logoColor=white&logo=githubactions)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logoColor=white&logo=cmake)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logoColor=white&logo=pytest)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logoColor=white&logo=react)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Django](https://img.shields.io/badge/Django-092E20.svg?style=for-the-badge&logo=django&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=for-the-badge&logo=Twilio&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-5586A4?style=for-the-badge&logo=opengl&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=for-the-badge&logo=greensock&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)
![Anaconda](https://img.shields.io/badge/Anaconda-44A833.svg?style=for-the-badge&logo=anaconda&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)

</div>

---

## 📊 GitHub Analytics

<div align="center">

<img height="165" src="https://github-stats-extended.vercel.app//api?username=JesseW2158&show_icons=true&include_all_commits=true&count_private=true&theme=tokyonight&hide_border=true" alt="GitHub Stats" />
<img height="165" src="https://github-stats-extended.vercel.app//api/top-langs/?username=JesseW2158&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top Languages" />

<img src="https://streak-stats.demolab.com?user=JesseW2158&theme=tokyonight&hide_border=true" alt="GitHub Streak" />

</div>

---

## 📫 Let's Connect

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-jesse--h--wang.vercel.app-000000?style=for-the-badge&logoColor=white&logo=vercel)](https://jesse-h-wang.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-jesse--h--wang-0077B5?style=for-the-badge&logoColor=white&logo=linkedin)](https://www.linkedin.com/in/jesse-h-wang/)
[![Email](https://img.shields.io/badge/Email-jessehaowang@gmail.com-D14836?style=for-the-badge&logoColor=white&logo=gmail)](mailto:jessehaowang@gmail.com)

</div>

---

<div align="center">

### 🐍 Contribution Snake

![snake gif](https://raw.githubusercontent.com/JesseW2158/JesseW2158/output/github-contribution-grid-snake-dark.svg)

</div>

---

<div align="center">

![Profile Views](https://komarev.com/ghpvc/?username=JesseW2158&color=blueviolet&style=for-the-badge)

**Thanks for visiting! Feel free to explore my repositories and reach out if you'd like to collaborate.** ⭐

</div>
