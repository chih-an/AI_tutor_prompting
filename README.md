# Cross-Platform Error Diagnostic Tutor

> Turn Claude, ChatGPT, and Gemini into a diagnostic tutor that understands Taiwan's curriculum standards, real exam questions, and cognitive load theory.

## Abstract

When students in Taiwan review a wrong answer, what's usually missing isn't the correct answer — it's the connection between the question and the specific curriculum competency it tests, and which prior-knowledge gap caused the mistake. This project is a set of prompts and knowledge-base files that can be pasted directly into a Claude Project, a ChatGPT Custom GPT, or a Gemini Gem, turning these closed-source LLMs into a structured error-diagnosis tutor for **English, Math, and Science**, spanning **elementary through senior high school**.

All curriculum mapping is built on **Taiwan's 108 Curriculum Guidelines (十二年國民基本教育課程綱要)** — the current national K-12 curriculum framework — and all sample exam questions are drawn from Taiwan's **Comprehensive Assessment Program (會考)** and **General Scholastic Ability Test (學測)**. This is a Taiwan-specific tool, not a generic curriculum mapper: the competency codes, learning-stage labels, and exam references only make sense against Taiwan's own K-12 system, and will need re-mapping for other curricula.

The design is grounded in cognitive load theory, split into two roles: a **Teacher version** that directly lays out the curriculum links, key knowledge, cross-topic connections, and similar/past exam questions for a wrong answer — helping teachers see the prior knowledge they've internalized as "obvious" but students may not have; and a **Student version** that uses guided questioning to surface the student's original reasoning and pinpoint the exact error step before supplying the same knowledge scaffolding. The goal is to reduce unnecessary extraneous cognitive load while appropriately increasing germane cognitive load through active thinking, helping students build transferable knowledge chunks.

Everything ships as plain text (Markdown / JSON) — no code, no API required. Anyone can deploy it to their own account in a few minutes.

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. File Reference](#2-file-reference)
- [3. Cross-Platform Deployment](#3-cross-platform-deployment)
- [4. Usage Flow](#4-usage-flow)
- [5. Important Limitations](#5-important-limitations)
- [6. Maintenance Guide](#6-maintenance-guide)

---

## 1. Overview

This is a wrong-answer diagnostic toolkit for closed-source LLMs (Claude, ChatGPT, Gemini), split into two roles with different purposes:

- **Teacher version**: Upload a student's wrong answer, and get back the curriculum links, key knowledge/formulas, cross-topic connections, similar questions, and past exam questions needed to solve it — helping teachers see the prior knowledge they've internalized as "obvious" but the student may not actually have.
- **Student version**: Upload a wrong answer, and the AI uses guided questioning to understand the student's original reasoning, pinpoints the exact error step, then supplies curriculum links and key knowledge — helping the student build durable knowledge chunks.

**Subjects**: English, Math, Science (Physics/Chemistry track)
**Platforms**: Claude, ChatGPT, Gemini
**Curriculum basis**: Taiwan's 108 Curriculum Guidelines; exam references from Taiwan's 會考 (Comprehensive Assessment Program) and 學測 (General Scholastic Ability Test)

---

## 2. File Reference

The toolkit is made up of three file types: **core logic files** (teach the system how to behave), **curriculum index files** (the source of truth for curriculum links), and **exam question banks** (real or style-calibrated reference questions).

| File | Type | Purpose |
|---|---|---|
| `teacher_core.md` | Core logic (Teacher) | Paste into the platform's system/custom instructions field. Defines the teacher role, output template (curriculum links / key knowledge / cross-topic connections / similar questions / past exam questions / teaching notes), and exam-citation rules. |
| `student_core.md` | Core logic (Student) | Paste into the platform's system/custom instructions field. Defines the student role, the five-step guided-inquiry flow, the error-diagnosis framework, and stop-loss rules. |
| `appendix_math.md` | Curriculum index | Math curriculum, elementary through senior high (including advanced electives), 288 entries, official wording — safe to quote directly. |
| `appendix_science.md` | Curriculum index | Science curriculum, elementary through senior high by track (Biology/Physics/Chemistry/Earth Science), 675 entries, official wording — safe to quote directly. |
| `appendix_english.md` | Curriculum index | English curriculum, 119 entries, plus a junior-high foundational grammar/sentence-structure reference table (113 items). |
| `exambank_math_111p_reference.json` | Tier 1 exam bank (full) | 2022 (111) 會考 math reference set — all 27 questions structured, with test-design annotations. |
| `exambank_math_114p_reference.json` | Tier 1 exam bank (full) | 2025 (114) 會考 math reference set — all 27 questions structured, with test-design annotations. |
| `exambank_english_111_edu_reference.json` | Tier 1 exam bank (full) | 2022 (111) 學測 English — all 47 questions structured (including free-response), with test-design annotations. |
| `exambank_english_114P_112P_reference.json` | Tier 1 exam bank (condensed) | 2025 (114) & 2023 (112) 會考 English reading — topic and test-design summaries by question set. |
| `exambank_science_111P_114P_reference.json` | Tier 1 exam bank (condensed) | 2025 (114) & 2022 (111) 會考 science — topic and test-design summaries. |
| `exambank_biology_111_partial_raw.json` | Tier 1 exam bank (partial) | 2022 (111) 分科測驗 (Advanced Subject Test) biology — first 18 questions structured; parsing was interrupted and can be completed later if needed. |
| `exambank_tier2_math.json` | Tier 2 exam bank (lightweight) | 9 math exam papers (會考／學測／分科測驗／指考), auto-extracted text, not proofread question-by-question. |
| `exambank_tier2_science.json` | Tier 2 exam bank (lightweight) | 4 science exam papers (學測自然／分科化學／分科物理), same as above. |
| `exambank_tier2_english.json` | Tier 2 exam bank (lightweight) | 2026 (115) 學測 English, same as above. |

> **Note**: exam banks are split into two tiers. **Tier 1** is a small, fully-structured, question-by-question set with test-design annotations — high quality. **Tier 2** is a large, auto-extracted, lightweight reference set that has *not* been proofread question-by-question. In some Math/Physics/Chemistry papers, original formulas were embedded as images, so you'll see a `〔公式〕` (formula) placeholder marker where the actual formula needs to be checked against the source PDF/docx.

---

## 3. Cross-Platform Deployment

The core logic files (`teacher_core.md` / `student_core.md`) are **instructions** — paste them into the system-instructions field. The appendix and exam-bank files are **reference data** — they're large, so upload them as attachments/knowledge base. **Do not** paste them into the system-instructions field.

| Platform | Setup | Where core logic goes | Where reference data goes |
|---|---|---|---|
| Claude | Create a Project | Paste into "Project instructions" | Upload to the same Project's "Project knowledge" |
| ChatGPT | Create a Custom GPT | Paste into the "Instructions" field | Upload to the Custom GPT's "Knowledge" |
| Gemini | Create a Gem | Paste into the system-instructions field | Upload as the Gem's attached files |

Set up the Teacher and Student versions as **two separate** Projects/Custom GPTs/Gems so the two guided-inquiry flows don't interfere with each other. Each role's knowledge base can include all three appendix curriculum indexes, plus whichever subject exam banks that role will actually use (you don't need to load every exam bank every time — pick by subject as needed).

---

## 4. Usage Flow

### Teacher version

1. Open the Teacher Project/Custom GPT/Gem.
2. Upload the student's wrong answer (photo or text both work; including the student's own work lets the AI point out the exact knowledge point they got stuck on).
3. The AI outputs six sections in order: curriculum competency indicator, key knowledge/formulas needed, cross-topic connections, similar questions, related past exam questions, and teaching notes for the teacher.
4. To process multiple questions at once, upload them together — the AI will respond question-by-question.

### Student version

1. Open the Student Project/Custom GPT/Gem.
2. Upload the wrong answer along with your own work.
3. The AI first asks about your original reasoning, then guides you step-by-step toward the exact error — **it will not give you the answer directly**.
4. After you correct it yourself (or after the AI's explanation), the AI adds curriculum links and key knowledge, and offers similar/past exam questions to verify your understanding.

---

## 5. Important Limitations

- **Answers are not verified**: Most exam-bank questions have their answer field marked "unverified" or left blank. This is intentional, to prevent a wrong answer from being cited as the correct one. If you need verified answers, provide the officially published answer key separately, or ask the AI to verify via web search.
- **Exam-citation rules**: Both core logic files include an anti-hallucination rule — only questions actually present in the exam bank may be labeled as a genuine "past exam question." Everything else is treated as an AI-generated practice question and explicitly flagged as "not a real past exam question," to avoid misleading users.
- **Tier 2 data quality**: The 13 Tier 2 exam papers were auto-extracted and not proofread question-by-question. Questions with complex layouts (tables, multi-column text, images) may have misplaced or missing text — cross-check against the source PDF/docx if something looks clearly wrong.
- **Curriculum version**: The three appendix files are built on Taiwan's **108 Curriculum Guidelines**. If the national curriculum is revised in the future, these will need to be re-mapped and updated accordingly.

---

## 6. Maintenance Guide

- **Adding exam questions**: Follow the existing exam-bank field format (year, exam type, subject, question number, question stem, options, answer, test-design technique) to add new data — you can keep expanding the question bank without touching the core logic files.
- **Adding subjects**: To extend to other subjects (e.g., Social Studies, Chinese), first obtain that subject's official Taiwan curriculum document, then build a new appendix file following the same hierarchy used in `appendix_math.md` (topic / sub-topic / code / learning stage), and adjust the subject-specific logic in `teacher_core.md`/`student_core.md` as needed.
- **Feedback from real use**: If the guided-inquiry flow or output format doesn't match expectations in practice, edit the corresponding section of `teacher_core.md`/`student_core.md` directly — no need to touch the appendix or exam-bank files.
