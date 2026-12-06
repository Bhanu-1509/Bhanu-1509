<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" alt="Bhanu Bariar: machine learning for web security, backed by C++ systems" width="100%">
</picture>

<p align="center">
  <b>M.Tech CSE, IIIT Guwahati</b> &nbsp;·&nbsp; Open to machine learning internships in 2027 &nbsp;·&nbsp; <a href="mailto:bariardcool321@gmail.com">Email me</a>
</p>

## About me

I'm a machine learning student working on **malicious URL detection**: spotting phishing and other harmful links before people click them. I build the datasets, engineer the features, and develop models that use the links between web pages and learn even when labeled data is scarce.

I also like working close to the system. I've written a multi-threaded load balancer in C++ and a full-stack web app.

- **Studying:** M.Tech in Computer Science and Engineering at IIIT Guwahati (2026 – 2028)
- **Research interests:** graph-based learning, semi-supervised learning, web security
- **Looking for:** a machine learning internship in 2027

## Research

My research projects build on each other: one dataset and two ways of learning from it.

```mermaid
flowchart LR
    A[Labeled seed URLs] --> B[Crawl pages and links]
    B --> C[(EntroURLBench)]
    C --> D[URLTrust<br/>learns from links]
    C --> E[ASTriA<br/>learns from few labels]
    D --> F{Safe or malicious?}
    E --> F
```

### URLTrust: trust propagation over hyperlinks
*Co-author*

**Problem:** Attackers can disguise a URL's text, and they can build link farms to make a bad page look popular.

**Approach:** Treat the web as a graph. Each page starts with a trust score from its own features, then passes trust along its links. Unlike PageRank, links between dissimilar pages count for less.

`Graph algorithms` `PageRank-style diffusion` `XGBoost` `Random Forest`

### ASTriA: learning from few labels
*Co-author*

**Problem:** New malicious URLs appear constantly, and labeling them by hand is slow and expensive.

**Approach:** Start three classifiers on a small labeled set. When two of them confidently agree on an unlabeled URL, it becomes training data for the third. The final answer is a majority vote.

`Semi-supervised learning` `Pseudo-labeling` `Ensembles` `Feature selection`

### EntroURLBench: a benchmark dataset
*Research internship, IIIT Guwahati* · [Analysis notebook](https://github.com/Bhanu-1509/IEEE_INDICON_NOTES)

**Problem:** Many URL datasets only list addresses, with nothing about page content or how pages link together.

**Approach:** Crawl outward from labeled URLs, and record page content, entropy, and links. The notebook covers significance tests, link-graph analysis, and keyword patterns.

| Labeled seed URLs | URLs after crawling | Hyperlinks |
| :-: | :-: | :-: |
| **11,430** | **41,166** | **2.6 million** |

`Python` `pandas` `scikit-learn` `NetworkX` `SciPy` `NLTK`

## Projects

### [Distributed Load Balancer](https://github.com/Bhanu-1509/Distributed-load-balancer)

Spreads incoming traffic across several servers and keeps working when one of them fails.

- **Three routing strategies:** Round Robin, Least Connections, and IP Hash
- **Self-healing:** a background thread checks each server, removes failed ones, and restores them when they recover
- **Concurrent:** one thread per client, a mutex-protected server pool, and `poll()` for forwarding data

`C++17` `POSIX sockets` `Multithreading` `Linux`

### [WarTrack](https://github.com/Bhanu-1509/war-track)

Keeps product warranties, receipts, and documents in one place.

- **Secure accounts:** registration and login with JSON Web Tokens, and protected routes on both client and server
- **REST API:** separate endpoints for accounts, products, documents, and uploads
- **Cloud storage:** files are stored on Cloudinary

`React` `Node.js` `Express` `MongoDB` `Tailwind CSS`

### More repositories

| Repository | What it does | Built with |
| :-- | :-- | :-- |
| **[Scheduler](https://github.com/Bhanu-1509/Scheduler)** | Generates university timetables with a genetic algorithm, avoiding room and teacher clashes. | Python, Django |
| **[Task Manager](https://github.com/Bhanu-1509/Task-Manager)** | A to-do list that saves your tasks in the browser. | HTML, CSS, JavaScript |
| **[Tomato](https://github.com/Bhanu-1509/Tomato)** | A food-ordering web page with search and a shopping cart. | HTML, CSS, JavaScript |
| **[IEEE INDICON Notes](https://github.com/Bhanu-1509/IEEE_INDICON_NOTES)** | The analysis notebook behind EntroURLBench. | Python, Jupyter |

## Experience

**Research Intern, IIIT Guwahati** · Jul – Oct 2025
- Built EntroURLBench by collecting and cleaning large-scale URL data
- Engineered entropy, lexical, and structural features for detecting phishing URLs
- Worked with faculty on reproducibility and data quality

**Software Intern, Sasken Technologies** · Jun – Jul 2025
- Built a C++ load balancer with real-time server health monitoring
- Applied Linux process scheduling, memory management, sockets, and IPC

## Education and certifications

| | | |
| :-- | :-- | :-- |
| **M.Tech, Computer Science and Engineering** | IIIT Guwahati | 2026 – 2028 |
| **B.Tech, Computer Science and Engineering** | Techno India University, CGPA 8.66 / 10 | 2022 – 2026 |

- Google Cloud Computing: GCCP and Generative AI Program (Silver Star League)
- SAP S/4HANA Essentials

## Toolkit

**Machine learning** <br>
![Python](https://img.shields.io/badge/Python-1f3a5f?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1f3a5f?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-1f3a5f?style=flat-square)
![pandas](https://img.shields.io/badge/pandas-1f3a5f?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1f3a5f?style=flat-square&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-1f3a5f?style=flat-square&logo=scipy&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-1f3a5f?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-1f3a5f?style=flat-square&logo=jupyter&logoColor=white)

**Systems** <br>
![C++](https://img.shields.io/badge/C%2B%2B-1b6b52?style=flat-square&logo=cplusplus&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-1b6b52?style=flat-square&logo=linux&logoColor=white)
![Git](https://img.shields.io/badge/Git-1b6b52?style=flat-square&logo=git&logoColor=white)

**Web and data** <br>
![JavaScript](https://img.shields.io/badge/JavaScript-4a5568?style=flat-square&logo=javascript&logoColor=white)
![React](https://img.shields.io/badge/React-4a5568?style=flat-square&logo=react&logoColor=white)
![Express](https://img.shields.io/badge/Express-4a5568?style=flat-square&logo=express&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4a5568?style=flat-square&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-4a5568?style=flat-square&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4a5568?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4a5568?style=flat-square&logo=mysql&logoColor=white)

## Get in touch

I'm happy to talk about internships, research, or web security. Email me at [bariardcool321@gmail.com](mailto:bariardcool321@gmail.com).
