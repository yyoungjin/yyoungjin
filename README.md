<h1 align="center">Youngjin Noh</h1>

<p align="center">
  <img src="https://github.com/yyoungjin.png" width="150" style="border-radius: 50%;" alt="Youngjin Noh" />
</p>

<p align="center">
  <a href="https://github.com/yyoungjin"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-yyoungjin-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
  <a href="mailto:emzmfdudwls12@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-emzmfdudwls12%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://linkedin.com/in/yyoungjin"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Youngjin%20Noh-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://velog.io/@yyoungjin"><img alt="Velog" src="https://img.shields.io/badge/Velog-yyoungjin-20C997?style=for-the-badge&logo=velog&logoColor=white" /></a>
</p>

<p align="center">
  <img align="center" src="https://mazassumnida.wtf/api/v2/generate_badge?boj=emzmfdudwls" alt="Solved.ac profile" />
</p>

<div align="center">

  <h3>Hi, I'm Youngjin Noh.</h3>

  <p>
    Software Engineer on the Clumio team at Commvault, working on Amazon S3 backup and restore.
  </p>
  <p>
    I build backend systems and internal platforms in Python, Go, and Java/Kotlin with Spring.
  </p>
  <p>
    I like turning repetitive work into tools that a whole team can use.
  </p>

  <blockquote>
    Do not be afraid of not knowing. Be afraid of not learning.
  </blockquote>

</div>

---

## Current Focus

- Amazon S3 backup and restore at Clumio, checked against real AWS environments
- Transaction consistency, concurrency control, and asynchronous processing
- Internal platforms and workflow automation, including LLM-based analysis
- Cloud and on-premise infrastructure with Terraform, Docker, Ansible, and GitHub Actions

## Open Source

### [MiniStack](https://github.com/ministackorg/ministack)

A local AWS emulator written in Python. Merged fixes for its S3 service, each compared with real AWS and covered by regression tests:

| Merged PR | Fix | Issue |
| --- | --- | --- |
| [#3088](https://github.com/ministackorg/ministack/pull/3088) | Support inventory configurations; deleting one no longer deletes the bucket | [#3087](https://github.com/ministackorg/ministack/issues/3087) |
| [#3086](https://github.com/ministackorg/ministack/pull/3086) | Copy objects between AWS accounts when the bucket policy allows it | [#3085](https://github.com/ministackorg/ministack/issues/3085) |
| [#3081](https://github.com/ministackorg/ministack/pull/3081) | Send annotation events to EventBridge with their own event type | [#3080](https://github.com/ministackorg/ministack/issues/3080) |
| [#3072](https://github.com/ministackorg/ministack/pull/3072) | Include the object version ID in EventBridge events of versioned buckets | [#3071](https://github.com/ministackorg/ministack/issues/3071) |

## Featured Project

### [University Festival Pub Ordering System](https://github.com/yyoungjin/our-night-backend)

A team project in Kotlin, Spring Boot, PostgreSQL, and Redis. Guests at one table fill a shared cart from a QR code, and staff handle payment, cooking, and serving on a live POS screen.

- Two pubs ran it for three nights in May 2026: **755 orders** from **189 guests**
- **10,593 POS events**, all published to Redis Streams through a transactional outbox (p95 491 ms)
- Atomic cart updates and order commits with Lua scripts, version checks, and token locks
- A unique commit ID on every order, so a retry is saved only once

## Experience

| Company | Role | Period |
| --- | --- | --- |
| **Commvault** (Clumio Team) | Software Engineer | Oct 2026 – Present |
| **Moloco** (Ads Experience Team) | Software Engineer Intern | Sep 2026 – Oct 2026 |
| **Boeing Korea** | Backend Engineer Intern | Jul 2026 – Sep 2026 |
| **TheGrowth** (AX Team) | Software Engineer | Jan 2026 – Feb 2026 |
| **Molcube** (Dev Team) | Fullstack Engineer Intern | Sep 2025 – Dec 2025 |
| **Freelance** | Backend & AI Solutions Developer | Sep 2024 – Jul 2025 |
| **[TheKople](https://thekople.com)** | Co-founder, former CTO | Sep 2024 – Mar 2025 |

- **TheGrowth:** built an internal platform that lets non-engineering teams run Python workflows and check the results themselves
- **Molcube:** built a Django error-logging pipeline with Redis buffering that cut database writes to 20% of the previous design
- **TheKople:** led product and engineering for a global dating platform with more than 4,000 registered users

## Education & Achievements

- B.S. in Computer Science, Hanyang University (Aug 2026), GPA 4.15 / 4.5
- AWS Certified Solutions Architect – Associate
- Engineer Information Processing (Korea)
- Hanyang University Algorithm Competition, Excellence Award (3rd of 68 teams)
- OPIc English, Advanced Low
- Wrote a guard-duty scheduling program adopted by every training company at the Army Mechanized School
- Hanyang University Student Council, Executive Member

## Tech Stack

### Backend

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white" alt="Spring" />
  <img src="https://img.shields.io/badge/REST%20API-005571?style=for-the-badge" alt="REST API" />
</p>

### Frontend & Product

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
</p>

### Data & Infrastructure

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white" alt="Ansible" />
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
</p>

### AI & Automation

<p>
  <img src="https://img.shields.io/badge/LLM-412991?style=for-the-badge" alt="LLM" />
  <img src="https://img.shields.io/badge/RAG-111827?style=for-the-badge" alt="RAG" />
  <img src="https://img.shields.io/badge/RPA-FF6B00?style=for-the-badge" alt="RPA" />
  <img src="https://img.shields.io/badge/Workflow%20Automation-0F766E?style=for-the-badge" alt="Workflow Automation" />
</p>
