# Research 07: Boundaries, Problem Statement & Suggested Solutions
_Date: 2026-11-30 · Gate 0 (Refine) · Builds on: [06-problem-rwanda-growth.md](06-problem-rwanda-growth.md)_

---

## 1. A fact that shapes our boundaries

| Indicator (Rwanda) | Value | Source |
|--------------------|-------|--------|
| Internet penetration | **~32–38%** of the population (2025–26, depending on source) | ITU via TechCabal; DataReportal; Internet Society |
| Households owning a **smartphone** | **~34%** | TechCabal / GSMA reporting (2025) |
| People using **mobile internet** | **~20–21%** | GSMA (2025) |
| Typical smartphone price | ~$160 | TechCabal (2025) |
| Coverage | 3G reaches 99%, 4G reaches 96% of people. **Cost, not coverage, is the barrier.** | GSMA |

**What this means for us:**
1. Our users in Rwanda are the **~1/3 of households with a smartphone, tablet or laptop**: mostly urban and Kigali families, plus private and better-equipped schools. That is **enough to test, pilot and prove the product**, but **Rwanda alone is not the revenue engine**. Scale comes from East Africa and global markets (D-010 order).
2. **Data is expensive** even for families with devices. The app must work **offline-first** and use very little data. This is a product requirement, not a nice-to-have.
3. A **shared family phone** counts as access. We design for a child borrowing a parent's phone, not only for children with their own tablet.

---

## 2. Boundaries: what we do and what we don't

### ✅ IN scope (Make mode launch)
- **Children aged 6–9.** Other ages come later, one at a time (D-010).
- Children who can use **a phone, tablet or laptop at home or school**, including a **shared** family device.
- **Creativity**: generating ideas, elaborating them, storytelling, visual and sound expression, and creative confidence.
- **Home use** (parent-controlled) and **school use** (teacher-guided).
- **Kinyarwanda + English.**
- Rwanda as the **testbed**.

### ❌ OUT of scope (we say no to these, even when tempted)
| Not doing | Why |
|-----------|-----|
| Children with no access to any device | An honest limit (D-006). We can't serve everyone. |
| Reading/maths remediation, exam prep, homework tutoring | A different problem, and giants own it |
| AI chat buddy / companion | Regulation risk (EU KIDS Act, AI Act) and child wellbeing (D-009) |
| Public social network, DMs, follower counts | Safety risk, and not our problem |
| Streaming videos/cartoons for kids to watch | That's consumption, the opposite of our mission |
| AI that makes the art *for* the child | It replaces creativity instead of growing it |
| "Brain training", IQ or "brain capacity" claims | Not measurable (FTC v. Lumosity, D-011) |
| Ads, selling data, loot boxes | Banned by our principles (D-001, D-009) |
| Diagnosing learning difficulties or giving therapy | A medical/clinical area, out of our competence |
| Building hardware | Too costly; we use devices families already have |

### 🟡 Grey zone (decide later, with evidence)
- Teen community features (Create mode, much later)
- Paid physical products (printed storybooks, plush toys)
- Ages 10–12 (Build mode). It is the next step, but not until Make is proven.

---

## 3. The problem statement (version 1, for founder approval)

### One sentence
> **Children aged 6–9 spend growing amounts of time consuming content made by others, but rarely get the tools, time or encouragement to turn their *own* ideas into something real. Many grow up unsure they can be creative, even though Rwanda's curriculum names creativity and innovation as a core competence.**

### Full statement
| Part | Content |
|------|---------|
| **Who** | Children aged 6–9 with access to a phone, tablet or laptop (at home or school), plus their parents and teachers. Starting in Rwanda. |
| **What is wrong** | Screen time is mostly **watching and consuming**. When children *want* to create, the blank page, their limited reading and writing, and tools made for adults stop them. Their ideas stay in their heads, and their work is rarely seen or celebrated. |
| **Why it matters** | Creative thinking is a skill the world now measures (OECD PISA 2022) and Rwanda requires (CBC). Yet **only about half of students believe their creativity can grow** (PISA 2022). In the largest long-term study we found (US, ~300,000 tests), **creativity scores fell from 1990**, especially **elaboration**, and most of all among **kindergarten to grade 6**. |
| **Evidence level** | ✅ Policy (CBC) · ✅ Global measure (PISA) · 🟡 Long-term decline (US-only study) · ❓ **Rwanda-specific child data does not exist publicly, so we will collect it** |

### Root causes (why the problem exists)
1. **Consumption beats creation by default.** Most kids' apps and video platforms are built for watching.
2. **The blank-page problem.** A 6-year-old has big ideas but limited reading, writing and fine-motor skills, so making something feels hard.
3. **No audience, no confidence.** When nobody sees and celebrates a child's creation, the child stops believing they're creative.
4. **Teachers lack time and tools** to practise the creativity competence in crowded lessons.
5. **Little local content.** Few stories reflect Rwandan places, culture or Kinyarwanda, and kids rarely see themselves as *makers* of stories.

### "How might we…" questions (these guide product design)
- How might we make **starting** a creation as easy as picking up a crayon?
- How might we let a child who **can't yet read or write well** still tell a full story?
- How might we make a child's idea **come alive** so they feel proud and want to make more?
- How might we help parents and teachers **see and celebrate** the child's growth?
- How might we do all this **while keeping screen time short and healthy**?

---

## 4. Suggested solutions

### Candidate solution features
| # | Solution | Root cause it attacks | Verdict |
|---|----------|-----------------------|---------|
| **S1** | **Paper → Alive** ⭐: the child draws on **real paper with real crayons**, takes a photo, and the app brings the drawing to life (it moves, talks, plays) | 1, 2, 3 | ✅ **Core of the MVP** |
| **S2** | **Idea Sparks**: playful prompts that beat the blank page ("a fish who wants to fly…"), shown in pictures and read aloud | 2 | ✅ **Core of the MVP** |
| **S3** | **Voice Storyteller**: the child tells the story out loud in Kinyarwanda or English, and the app turns it into an illustrated storybook using *their* drawings | 2, 5 | ✅ Second release |
| **S4** | **Class Challenge**: a teacher sets a 10-minute creative challenge and the class gallery fills up. Aligned with the CBC. | 4 | ✅ For the Term 2 school pilot |
| **S5** | **Growth Portfolio + Skills Map**: "look how your drawings grew since December", plus a parent/teacher view of ideas, detail and storytelling | 3 | ✅ Second release |
| **S6** | **Show the World**: parent-approved video export to share on WhatsApp and elsewhere | 3, growth | ✅ MVP (simple version) |
| ✗ | AI generates pictures from the child's words | Replaces the child's creativity | ❌ Rejected |
| ✗ | AI chat friend | Regulation and wellbeing | ❌ Rejected |
| ✗ | Points, leaderboards, streaks | Addictive design, D-001 | ❌ Rejected |
| ✗ | Public kids' social feed | Safety | ❌ Rejected |

### ⭐ Why "Paper → Alive" (S1) is the heart of the product
- **Real crayons and real paper** train fine-motor skills and hand drawing, and keep screen time **short**. The screen is only the "magic moment". This answers parents' guilt and UNICEF Shift 8 (digital should not replace hands-on activities).
- It works on **any phone with a camera**, even a cheap shared one, which suits Rwanda's reality.
- **Elaboration is rewarded.** The more detail a child draws (arms, eyes, a hat), the more the character can do. This targets the exact skill that declined most in Kim's study.
- **The work is 100% the child's.** The AI animates their drawing; it never replaces it.
- **It is proven to be technically possible.** Meta released research and open-source code that animates children's drawings of human figures, plus a dataset of ~178,000 children's drawings collected with consent (licence to be checked before any use).
- **It is extremely shareable.** "Look, my drawing is dancing!" is exactly the kind of moment parents send on WhatsApp.

### The MVP core loop (holiday prototype → Term 2 pilot)
```
 Idea Spark (S2)  →  Draw on paper  →  Snap photo  →  It comes alive (S1)
        ↑                                                        ↓
   Next idea  ←  Portfolio saves it  ←  Show family (S6)  ←  Play with it
```

---

## 5. Data: what we can get online, and what only we can collect

### Founder's question
> *"Can't we find real data about kids online somewhere? Government contracts should come later, after we know the product works."*

**Answer:** **Yes, a lot of useful data is public and free**, and you're right that government contracts come later. But be clear about what online data **can** and **cannot** prove:

| Online (secondary) data **CAN** prove | Only our own testing (primary data) **CAN** prove |
|----------------------------------------|---------------------------------------------------|
| The problem exists (creativity matters, the decline, policy) | That **our** product helps **Rwandan** children be more creative |
| Market size and device access in Rwanda | That kids **love** it and come back without being pushed |
| The education context (enrollment, learning levels) | That parents **trust** it and would **pay** |
| Technical help (drawing datasets, scoring tools) | That teachers **would use** it in class |

### Public sources we can use now (no contract needed)
| Source | What it gives us | Where |
|--------|------------------|-------|
| **NISR Census 2022 (RPHC5)**: Housing & Households thematic report | Household ownership of ICT devices and internet access, by district (Excel tables + microdata) | statistics.gov.rw · microdata.statistics.gov.rw |
| **NISR EICV7** (2023/24) education thematic report | School attendance by household type | statistics.gov.rw |
| **MINEDUC Education Statistical Yearbook 2024/25** | Number of schools, pupils by grade, private vs public | mineduc.gov.rw (summary: KT Press) |
| **NESA LARS 2025** (learning achievement at P3, P6, S3) | Literacy and numeracy levels, urban/rural gaps | nesa.gov.rw |
| **Rwanda Foundational Learning Strategy 2024**, **ESSP 2024–2029** | Government priorities (to quote in pitches) | UNESCO Planipolis |
| **DataReportal Digital 2026: Rwanda**, ITU, GSMA | Internet, smartphone and mobile-internet use | datareportal.com · gsma.com |
| **OECD PISA 2022 Vol. III: Creative Thinking** | Global creativity data, with **public microdata** | oecd.org |
| **Kim (2011), The Creativity Crisis** | The long-term creativity decline (US) | Creativity Research Journal |
| **Meta Amateur Drawings dataset** (~178k children's drawings, consented, annotated) | Technical: building and testing "Paper → Alive" | Meta AI / GitHub (**check the licence**) |
| **Child creativity datasets**: Univ. of Minnesota DRUM (children's "uses for objects" task); **MOTES corpus** (UNT, for scoring children's divergent thinking) | Benchmarks and tools to **score** our creativity measures | conservancy.umn.edu · motes.unt.edu |
| **OSF divergent-thinking datasets** (CC-BY) | Scoring methods: fluency, originality, elaboration | osf.io |

### 🚫 Data rules
- We **never** collect, scrape or buy personal data about real children from the internet. We use only **aggregate statistics** and **properly licensed research datasets**.
- Our own testing uses **parental consent** (Law 058/2021), **child assent**, minimal data, **no faces**, and anonymous codes instead of names.
- **No government contract is needed** for family and community testing. For schools, the **head teacher's permission** plus parent consent is enough for product testing (confirm with each school). **Government partnership comes later, after proof** (founder's decision).

---

## 6. Next steps (still Gate 0, this week)
1. **Founder approves** sections 2 (boundaries), 3 (problem statement) and 4 (solutions), or edits them.
2. **Pull the real numbers** from the NISR census Excel tables (device ownership in Kigali vs other provinces) and LARS 2025. → research 08 (context fact sheet)
3. **Build the test kit** (consent form in Kinyarwanda + English, parent interview guide, kid session plan with creativity measures).

## Sources
- TechCabal, Rwanda hits 38% internet penetration: https://techcabal.com/2025/06/12/rwanda-internet-penetration-rate/
- DataReportal, Digital 2026: Rwanda: https://datareportal.com/reports/digital-2026-rwanda
- GSMA via The New Times, Rwanda could connect 1M new internet users by 2031: https://www.newtimes.co.rw/article/39106/news/technology/rwanda-could-connect-one-million-new-internet-users-by-2031---report/amp
- Internet Society Pulse, Rwanda: https://pulse.internetsociety.org/reports/rw
- NISR, RPHC5 Thematic Report, Housing & Households Characteristics: https://statistics.gov.rw/sites/default/files/documents/2025-02/RPHC5%20Thematic%20Report_Housing%20and%20Households%20Characteristics.pdf
- NISR, RPHC5 Main Indicators Report: https://www.statistics.gov.rw/sites/default/files/documents/2025-02/RPHC5_MainIndicatorsReport_Final.pdf
- NISR microdata catalogue, Census 2022: https://microdata.statistics.gov.rw/index.php/catalog/109/datafile/F2/V290
- NISR, EICV7 Education thematic report: https://statistics.gov.rw/sites/default/files/documents/2025-04/EICV7_Thematic%20Report%20Education_N.pdf
- KT Press, 15 takeaways from the 2025 Education Statistical Yearbook: https://www.ktpress.rw/2026/03/a-mixed-school-bag-15-major-takeaways-from-the-2025-education-statistical-yearbook/
- Rwanda ESSP 2024–2029: https://planipolis.iiep.unesco.org/sites/default/files/ressources/Rwanda_The_Education_Sector_Strategic_Plan__ESSP__2024-2029.pdf
- NESA, LARS 2025 findings: https://www.nesa.gov.rw/online-services/mineduc-releases-lars-2025-findings
- NESA, LARS 2021 executive summary: https://www.nesa.gov.rw/fileadmin/user_upload/NESA/Ressources/Reports/LARS_2021_EXECUTIVE_SUMMARY.pdf
- Rwanda Foundational Learning Strategy 2024: https://planipolis.iiep.unesco.org/sites/default/files/ressources/rwanda_Foundational_Learning_Strategy_2024.pdf
- OECD, PISA 2022 Results Vol. III: https://www.oecd.org/en/publications/pisa-2022-results-volume-iii_765ee8c2-en.html
- Kim 2011 (PDF): https://gwern.net/doc/psychology/novelty/2011-kim.pdf
- Meta AI, Amateur Drawings dataset: https://ai.meta.com/blog/ai-dataset-animation-drawings/
- Paper, A Method for Animating Children's Drawings of the Human Figure: https://arxiv.org/pdf/2303.12741v2
- MIT CSAIL project page, Animated Drawings: https://people.csail.mit.edu/liyifei/publication/children-animated-drawings/
- University of Minnesota DRUM, children's divergent thinking data: https://conservancy.umn.edu/items/ae457b87-002a-4579-8fd4-1df244f04f2b
- MOTES corpus (UNT): https://motes.unt.edu/resources.html
- OSF, divergent thinking datasets: https://osf.io/a9qnc · https://osf.io/qcmex
