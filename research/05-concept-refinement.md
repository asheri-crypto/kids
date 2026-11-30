# Research 05: Concept Refinement (no rushing)
_Date: 2026-11-30 · Builds on: [04-app-research-redo.md](04-app-research-redo.md) · Decision: D-007 confirmed_

> **Principle:** we move through **gates**. We don't enter product design until this concept is clean, and we don't write production code until real kids and parents have tested a prototype. Rushed decisions are the most expensive ones.

---

## 1. The concept (version 1)

**A creative system that grows with every child from age 2 to 17.**
Kids **make** things (stories, worlds, games, music, films) with AI as a helper, so that **kids love it, parents feel safe, and teachers are proud**. It runs on phone, tablet and laptop, and is built to follow every major children's rule from day 1.

**The growth principle ("upgrade slowly"):** each age mode only unlocks what the child is developmentally ready for. Toddlers get no words and no chat. Reading, writing, AI freedom and sharing are added **step by step** as the child grows.

**Launch beachhead:** 🎨 **Make mode, ages 6–9.** The other modes come later, in order.

---

## 2. Evidence ledger: what is proven and what we still must prove

The founder asked that ideas be backed by real proof. Every claim is labelled honestly.

| Claim | Evidence level | Basis |
|-------|----------------|-------|
| Kids' apps can be acquired for $100M–$500M+ | ✅ **Proven** | Epic! (~$500M), Tynker (~$200M reported), Osmo ($120M), Toca Boca (140M+ downloads, bought by Spin Master) |
| Breaking children's privacy law costs huge fines | ✅ **Proven** | Epic Games paid **$275M** under COPPA (2022), the largest ever, plus $245M for dark patterns |
| Parents want interactive, quality, ad-free screen time and visible progress | 🟡 **Supported** | Lingokids 2026 survey (n=1,000 US parents), but Lingokids is a competitor and only ages 2–8 were covered |
| Making things helps children learn (constructionism) | 🟡 **Supported** | Papert, Resnick and Kafai (MIT); Scratch has 5M+ shared projects, and game-making studies exist. **Strong theory, but limited hard outcome data for ages 6–9.** |
| No giant owns AI creation for kids yet | 🟡 **Supported (as of Nov 2026)** | Only seed-stage players: Giant ($8M), Sparkli ($5M), NaukNauk ($20M). This can change quickly. |
| Nobody grows with a child from 2 to 17 | 🟡 **Supported** | Market map in research 04. **We still need to check smaller and regional players.** |
| Kids aged 6–9 will love "draw it → it comes alive" | ❓ **Hypothesis** | Must test with real kids (Gate 2) |
| Parents will pay a family subscription | ❓ **Hypothesis** | Must test willingness to pay (Gate 1) |
| A child will stay with us for years (2 → 17) | ❓ **Hypothesis** | It can only be proven over time. This is our biggest bet. |
| Safe AI generation is affordable per child | ❓ **Hypothesis** | Needs a technical cost study (Gate 3) |

**Rule:** a ❓ is never presented as a fact in a pitch.

---

## 3. Who we serve, and what each person needs

### 🧒 The child (6–9), our first user
- **Developmental stage:** concrete thinkers who love rules, fairness, collecting, humour and "making it mine". Their reading ability ranges widely, from just starting at 6 to fluent at 9.
- **Design consequence:** everything must work **without reading** (voice + icons), while **rewarding** reading for those who can.
- **Motor skills:** fingers are getting better but are not yet precise, so use big targets and forgiving drawing tools.
- **What they need:** *"I made this, it's mine, it's alive, and I can show someone."*

### 👨‍👩‍👧 The parent, who pays and gatekeeps
- **Pain:** guilt about screen time, fear of strangers, ads and bad AI output, and not being able to see progress.
- **What they need:** *"I trust what's in there, I can see what my child made and learned, and it ends calmly."*

### 👩‍🏫 The teacher, who brings it into school later (not the launch)
- **What they need:** *"It fits my lesson, takes no setup time, and shows me what each child did."*

---

## 4. The age ladder: what unlocks at each mode

This table is the heart of "grows with the child". Product design will refine it.

| | 🧸 Play (2–5) | 🎨 **Make (6–9) ← launch** | 🧩 Build (10–12) | 🚀 Create (13–17) |
|---|---|---|---|---|
| **Input** | Touch, draw, voice sounds | Draw, voice, icons, simple words | Draw, type, logic blocks | Type, script/code, pro tools |
| **Text on screen** | None | Short words with voice read-aloud | Sentences | Full text |
| **AI freedom** | Fixed "magic" effects only, no generation from free speech | Chooses from **safe options** and fills in kid ideas within guardrails | Wider generation, still filtered | Co-creator with review |
| **Who the AI talks to** | Nobody, because there is no chat | Narrated prompts, no open chat | Task-focused help | Task-focused help |
| **Sharing** | Family only | Family, plus class (via teacher) | + curated public gallery | + moderated community |
| **Messaging** | None | None | None (under 13) | Moderated, opt-in, age-checked |
| **Session shape** | Very short, with a natural ending | Short, with a "story done, time to show someone" ending | Project-based | Project-based |
| **Parent role** | Co-plays | Sees creations + skills map | Sees projects + skills | Teen-controlled sharing, parent oversight by agreement |

---

## 5. Make mode (6–9): the core loop (concept level, not yet design)

1. **Imagine:** the child picks a spark ("a dragon who's scared of the dark") or draws one.
2. **Make:** the child draws characters, chooses places, and records voices or sounds.
3. **Bring to life:** the AI animates their drawings and turns their choices into a playable little story or world. **The child's drawing stays the child's drawing.** We animate it and never replace it.
4. **Play:** the child plays inside what they made.
5. **Show:** they share it with family (and with their class, if school mode is on). The session ends naturally on "Show someone!"
6. **Grow:** quietly, in the background, the **skills map** records storytelling, sequencing, creativity and vocabulary for the parent.

---

## 6. The AI's job description

**The AI DOES:**
- Bring the child's own drawings and ideas to life (animation, voice, sound)
- Offer **choices**, so the child is always the author
- Read text aloud, and help early readers
- Adapt difficulty to the child's level
- Refuse unsafe content and steer kindly back

**The AI NEVER:**
- Pretends to be the child's friend, or says it loves or misses them (no companion bonding)
- Chats freely with children under 13
- Makes the creation *for* the child
- Nudges kids to stay longer, come back or buy things (dark patterns)
- Uses children's data to train models without explicit, separate parental consent
- Generates content outside age-specific, tested safety rules

---

## 7. Trust & compliance foundation (staying out of trouble)

### What the founder worried about
> *"fines and getting a lifetime in jail that would cause us lifetime regret"*

**Honest answer:** for privacy and design rules, the real danger is **very large fines, forced product shutdowns and destroyed trust**, not jail. Prison risk comes from **criminal** acts: hiding or failing to report child sexual abuse material, lying to regulators, or knowingly endangering children. We avoid all of that by design and with professional help. **Fear is the right instinct; it just has to be turned into a system.**

### The legal map (the main rules, as of Nov 2026)
| Rule | Where | Key points for us | Penalty example |
|------|-------|-------------------|-----------------|
| **COPPA**, amended (compliance deadline 22 Apr 2026, **now actively enforced**) | USA, under 13 | Verifiable parental consent before collecting data; separate consent for any third-party sharing; strong data security | Epic Games: **$275M** |
| **GDPR (Art. 8)** + **UK Age Appropriate Design Code** | EU/UK | High privacy by default, data minimisation, no nudge techniques | Up to 4% of global turnover |
| **EU AI Act, Art. 5(1)(b)** (prohibitions enforced since Aug 2026) | EU | **Banned:** AI that exploits children's age-related vulnerabilities to distort their behaviour in a harmful way. The 2026 amendment adds further child-protection prohibitions. | Up to **€35M or 7%** of global turnover |
| **EU KIDS Act** (proposed Sept 2026, in negotiation) | EU | Bans streaks, autoplay, infinite scroll and re-engagement pushes; covers AI chatbots and companions | Still under negotiation |
| **Apple Kids / Google Families** policies | App stores | No third-party ads or tracking, parental gates | Removal from the store |
| **Child-abuse material reporting duties** | USA (and elsewhere) | If any user upload exists, we must detect it, remove it and report it to the authorities | **Criminal exposure if ignored** |

### Our commitments (built in, not bolted on)
1. **Privacy by design:** collect the minimum, store children's data per region, no third-party trackers, no ads.
2. **Parent-first accounts:** parents create and control child profiles, and consent is verified.
3. **No dark patterns:** no streaks, no autoplay, no guilt-trip messages, no loot-box style purchases.
4. **AI safety pipeline:** age-specific filters on input and output, human-reviewed templates, red-team testing, and incident logs.
5. **Uploads handled responsibly:** image/voice moderation, plus detection and reporting procedures.
6. **Professional help before launch:**
   - a **children's privacy lawyer**
   - a **kids' privacy certification** (FTC-approved COPPA safe harbor programmes, e.g. kidSAFE, PRIVO, ESRB Privacy Certified)
   - a **child-safeguarding policy** for the whole team

---

## 8. The founder's reading: notes from the Toca Boca author's book
The founder is reading a book on making digital content for kids, written by a former Toca Boca team member, which describes what belongs in content for each age.
**Action:** add notes **in your own words** (no copied passages) to `notes/book-notes.md` as you read. I'll check our age ladder (section 4) against the book's age guidance and update it.
**Needed:** the exact book title and author, so it can be cited properly.

---

## 9. The gate plan (how we avoid rushing)

| Gate | What happens | We only pass when… |
|------|--------------|--------------------|
| **0. Refine** ← *we are here* | Concept, evidence ledger, age ladder, AI rules, compliance foundation | The founder approves this document |
| **1. Listen** | Interviews: 15 parents of 6–9 year-olds, 10 kids (with parents present), 5 teachers | We know what kids want to make, what parents fear, and whether they'd pay |
| **2. Test with paper & clicks** | Paper and clickable prototypes of the Make loop, tested with 10–15 kids | Kids ask to do it again *without* us pushing, and parents say "I'd trust this" |
| **3. Product design** | Full UX/UI design system, tech architecture (one codebase for phone/tablet/laptop), AI cost and safety study, legal review | The design is tested, costs are understood, and the lawyer signs off on the approach |
| **4. Build the MVP** | Make mode only, with a small set of features done very well | Internal safety testing passes |
| **5. Closed beta** | 50–100 families, private | Retention, delight and zero safety incidents |
| **6. Launch** | Public launch of Make mode, then the next mode | — |

---

## 10. Open questions for the founder
1. The book's **title and author**?
2. **Which markets do we launch in first** (e.g. US/UK/EU vs. home market)? This decides which laws apply first and the language of the app.
3. **Team:** who builds this (founder's skills, co-founders, designers, developers)?
4. **Working name:** do we choose now, or at Gate 3 (branding)? *Recommendation: Gate 3.*

## Sources
- Federal Register, COPPA amended rule (22 Apr 2025): https://www.federalregister.gov/documents/2025/04/22/2025-05904/childrens-online-privacy-protection-rule
- Davis Polk, FTC prioritizes COPPA enforcement: https://www.davispolk.com/insights/client-update/ftc-prioritizes-coppa-enforcement-new-compliance-obligations-take-effect
- Hunton, COPPA compliance deadline: https://www.hunton.com/privacy-and-cybersecurity-law-blog/coppa-rule-amendment-compliance-deadline-approaches
- US DOJ, Epic Games $275M COPPA penalty: https://www.justice.gov/opa/pr/epic-games-inc-developer-fortnite-video-game-agrees-275-million-penalty-and-injunction
- CNBC, Epic Games $520M total: https://www.cnbc.com/2022/12/19/epic-games-to-pay-520-million-in-fines-to-ftc.html
- EU AI Act Article 5 (Commission service desk): https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-5
- FPF, Red lines under the EU AI Act: https://fpf.org/blog/red-lines-under-the-eu-ai-act-understanding-manipulative-techniques-and-the-exploitation-of-vulnerabilities/
- European Commission, enforcement from 2 August 2026: https://digital-strategy.ec.europa.eu/en/news/commission-starts-enforcing-ai-act-rules-and-new-transparency-requirements-2-august
- Council of Europe Observatory, 2026 revision of the AI Act: https://merlin.obs.coe.int/article/10598
- 5Rights, AI systems that exploit children's vulnerabilities now illegal in the EU: https://5rightsfoundation.com/ai-systems-that-exploit-the-vulnerabilities-of-children-are-now-illegal-in-the-eu/
- Resnick, Constructionism 2014 (Scratch): https://web.media.mit.edu/~mres/papers/constructionism-2014.pdf
- Brennan 2015, Constructivist Foundations: https://scratched.gse.harvard.edu/sites/default/files/user_photos/26/brennan_2015_07_constructivistfoundations.pdf
- Johnson et al. 2016, Make or Shake (UCL): https://discovery.ucl.ac.uk/1501039/1/Johnson%20et%20al%202016%20Make%20or%20Shake%20-%20An%20Empirical%20Study%20of%20the%20Value%20of%20Making%20in%20Learning%20about%20Computing%20Technology%20AAM.pdf
- Plus all sources listed in research 04.
