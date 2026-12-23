# To the Digital Side (Al Lado Digital)

User Experience Design for *To the Digital Side* (*Al Lado Digital* in Spanish)

## Index

- [1. Introduction](#1-introduction)
  - [1.1. The Problem](#11-the-problem)
  - [1.2. Our Solution](#12-our-solution)
  - [1.3. How This Repository Is Organized (UX Elements)](#13-how-this-repository-is-organized-ux-elements)
  - [1.4. Changes After Hito 1 Feedback](#14-changes-after-hito-1-feedback)
- [2. Team & Roles](#2-team--roles)
- [3. Strategy](#3-strategy)
  - [3.1. Value Proposition Canvas](#31-value-proposition-canvas)
  - [3.2. UX Personas](#32-ux-personas)
  - [3.3. Benchmarking](#33-benchmarking)
- [4. Scope](#4-scope)
  - [4.1. Scope Definition](#41-scope-definition)
  - [4.2. Customer Journey Map](#42-customer-journey-map)
- [5. Structure](#5-structure)
  - [5.1. Navigation Structure](#51-navigation-structure)
- [6. Skeleton](#6-skeleton)
  - [6.1. Low-Fidelity Wireframes](#61-low-fidelity-wireframes)
- [7. Surface](#7-surface)
  - [7.1. High-Fidelity Wireframes](#71-high-fidelity-wireframes)
  - [7.2. Interface Evolution](#72-interface-evolution)
- [8. Human-AI Interaction Layer (Hito 2)](#8-human-ai-interaction-layer-hito-2)
  - [8.1. AI Feature: Automated Confirmations Assistant](#81-ai-feature-automated-confirmations-assistant)
  - [8.2. HAI Self-Audit](#82-hai-self-audit)
  - [8.3. Error and Uncertainty Matrix](#83-error-and-uncertainty-matrix)
  - [8.4. Autonomy Contract](#84-autonomy-contract)
  - [8.5. Heuristic and Accessibility Evaluation](#85-heuristic-and-accessibility-evaluation)
  - [8.6. Evaluation Plan for the AI Behaviour (Wizard of Oz)](#86-evaluation-plan-for-the-ai-behaviour-wizard-of-oz)
- [9. AI Usage Log](#9-ai-usage-log)
- [10. Annex](#10-annex)

---

## 1. Introduction

### 1.1. The Problem

> I need to book a doctor's appointment online this week, and my family lives in another city.
> I don't want to give my passwords to a stranger.
> How will I know the errand was actually completed?

Many everyday errands have moved to online channels, and older adults depend on a relative being available to complete them. Peer facilitators and volunteers exist in senior citizens' clubs and municipalities, but coordination is informal (for example, WhatsApp groups) and gets lost along the way.

The challenge is well-defined and verifiable: **match a specific need with someone who can help, schedule the meeting, and record whether the errand was resolved**, building trust without exposing the requester's sensitive data.

| Gap | Description |
|---|---|
| Trust | Risk of exposing sensitive data or passwords to a stranger |
| Dependence | Constant reliance on a relative being available |
| Coordination | Informal arrangements get lost: missed appointments and postponed care |
| Uncertainty | Not knowing whether the errand was actually completed |

---

### 1.2. Our Solution

**To the Digital Side** (*Al Lado Digital*) is a platform that pairs older adults with trusted peer facilitators or volunteers to complete online errands together: in person, at an agreed time, with confirmation of the outcome, and **without sharing passwords with anyone**.

**Matching and scheduling**

- The older adult states the errand and when they are available
- Matching with a **verified** facilitator or volunteer
- Integrated scheduling: date, time and place of the meeting

**Guided in-person assistance**

- The person types their own passwords; the volunteer only accompanies them
- Verified profiles within a limited, known support network

**Traceability**

- A log to verify and mark the **status of each errand**
- Peace of mind through clear, recorded confirmations

**Automated confirmations (AI feature)**

- An automated assistant sends the confirmations and reminders by WhatsApp to the older adult (external) and to the volunteer (internal), and alerts the coordinator on the dashboard when a case needs a person
- It understands free replies such as "ya, ahí voy" or "no voy a alcanzar", and passes anything unclear to a person
- It never asks for passwords or health data, and it never closes a case or changes a time without the person's confirmation

**Simple and accessible interface**

- One question and one main action per screen, in everyday words
- Large text by default, short steps and no long forms
- A first contact that does not depend on the app: a printed card at the club with a phone number and a QR code

---

### 1.3. How This Repository Is Organized (UX Elements)

Every UX research technique in this repository sits under one of the five layers of the UX Elements model (Strategy, Scope, Structure, Skeleton, Surface), and each layer feeds the next.

| UX Element | Question it answers | Section | Techniques and deliverables |
|---|---|---|---|
| **Strategy** | Who is it for and why does it matter? | 3 | Value Proposition Canvas, UX Personas, Benchmarking |
| **Scope** | What exactly will we build, and what will we leave out? | 4 | Scope definition (1 main flow, which now starts at the first contact, and 2 secondary flows), Customer Journey Map |
| **Structure** | How do people move through it? | 5 | Navigation flow and navigation structure |
| **Skeleton** | Where does each element go? | 6 | Low-fidelity wireframes |
| **Surface** | How does it look and feel? | 7 | High-fidelity wireframes (version 4), interface evolution (v1 → v2 → v3 → v4) |
| **Human-AI layer** (Hito 2) | How does the AI behave, how can it fail, who is in control, and how do we evaluate it? | 8 | AI feature, HAI self-audit (18 guidelines), error and uncertainty matrix, autonomy contract, heuristic and accessibility evaluation, Wizard of Oz evaluation plan |

> **Language note:** this documentation is written in English. At our teaching assistant's request, the text **inside the interfaces** (wireframes) is in **Spanish**.

### 1.4. Changes After Hito 1 Feedback

The Hito 2 version of this repository corrects the Hito 1 deliverables. We received feedback from two sources: the **teaching assistants**, on the control deliveries before Hito 1, and the **teacher**, on the Hito 1 evaluation. The table lists that feedback, what we changed because of it, and where each change can be checked. The figures are the team's own count on the Figma screens and **have not been tested with users**.

| Feedback (source) | What we changed | Where to see it |
|---|---|---|
| **Teaching assistants, control deliveries.** Canvas, UX Personas, Benchmark, Customer Journey Map and wireframes were all rated *Good* (15 of 15). The only request was to write the text inside the interfaces in Spanish | No further correction was requested. The interfaces are in Spanish, and the documentation stays in English | [1.3](#13-how-this-repository-is-organized-ux-elements) (language note) |
| **Teacher, Hito 1, C1.** For an older adult with little digital experience, the app still shows too much information and too many clarifications | Version 3 of the interfaces: one question and one main action per screen, in everyday words. Words on the older adult's screens: 838 → 446. Home: 10 → 3 tappable elements. Asking for help: 6 → 3 decisions. `A8m` merged into `A8`; A– / A+ and the older adult's bottom bar removed | [7.1](#71-high-fidelity-wireframes), [7.2](#72-interface-evolution) |
| **Teacher, Hito 1, C1.** The previous step is missing: how the person reaches the app and whether she knows how to ask for help | The main flow now starts earlier, at the first contact: a printed card at the club with a phone number and a QR code (`E0`), welcome (`E1`), name and phone without a password (`E2`) and a call from her club (`E3`) | [4.1](#41-scope-definition), [5.1](#51-navigation-structure), [7.1](#71-high-fidelity-wireframes) |
| **Teacher, Hito 1, F1.** Good level of English, but at times the presentation was read directly and showed less preparation; improve the timing | For the Hito 2 presentation, each speaker works from short cue phrases instead of reading a full script, and the team runs two timed rehearsals of the 12 minutes (10 of presentation and 2 of pitch) | Hito 2 presentation |
| **Cross-evaluation, Hito 2.** Another group (Leonardo Castellón, Héctor Rosales, Cristóbal Ramos) evaluated version 2 with Nielsen's heuristics: 10 problems ranked by criticality, a top 5 with solutions, and three usability metrics | 7 of their 10 problems were already fixed in version 3, 2 are partly fixed and 1 is open (`A5` cannot show or cancel the request), now a next step. Their three metrics (completion rate, task time, SUS) were added to the evaluation plan | [8.5](#85-heuristic-and-accessibility-evaluation), [8.6](#86-evaluation-plan-for-the-ai-behaviour-wizard-of-oz) |
| **Teacher, for Hito 2.** Use the automation of internal and external confirmations as the base of the AI feature | Automated confirmations by WhatsApp to the older adult (`M1`) and the volunteer (`M2`); the coordinator only sees the exceptions (`D1`, `D2`). We read "external" as messages to the older adult and "internal" as messages to the volunteer and the coordinator (our assumption) | [1.2](#12-our-solution), [4.1](#41-scope-definition), [5.1](#51-navigation-structure) |
| **Teacher, Hito 1, R2.** Entry AI-05 declares AI in the layout of the Strategy documents, which Hito 1 did not allow | The entry stays as it was declared, with a note about the deduction. New AI use in Hito 2 is declared with its decisions (AI-09 to AI-15) | [9](#9-ai-usage-log), [AI Usage Log](docs/ai-usage-log.md) |
| **Not feedback: a consequence of the changes above (R3).** The navigation flow must cover the whole scope | The navigation flow was redrawn for version 3 (the first contact at the start of the main flow, the assistant lane, and `A8m` removed) and again for version 4 (the assistant states `M1b`–`M1f`, `D2m` and the *Demo asistente* flow). Every solid arrow matches a link in the Figma prototype | [5.1](#51-navigation-structure) |
| **Hito 2 requirement.** Audit the AI feature and evaluate the whole product | The HAI self-audit, the error matrix, the autonomy contract and the heuristic and accessibility evaluation produced 17 design changes, applied in **version 4** of the interfaces. The re-audit moved the AI feature from 4 to 13 guidelines met, with 3 partials declared | [7.2](#72-interface-evolution), [8](#8-human-ai-interaction-layer-hito-2) |
| **Not feedback: a consequence of the changes above.** The Customer Journey Map must show the new touchpoints | The map now shows the printed card with a QR code (`E0`), sign-up without a password and the call from her club (`E1`–`E3`), and the WhatsApp reminders (`M1`). Emotions, goals and pains did not change | [4.2](#42-customer-journey-map) |

---

## 2. Team & Roles

| Member | Role | Responsibility in this project |
|---|---|---|
| Vicente Contreras | Project Manager | Coordination, team cohesion, presentations and overall planning |
| Nelson Sandoval | UX/UI Designer | Formal deliverables (flows, wireframes, interfaces); keeps the [AI Usage Log](docs/ai-usage-log.md) up to date |
| Arturo Rivas | UX Researcher / Analyst | Benchmark, interviews and notes, and the conceptualization of needs |

---

## 3. Strategy

### 3.1. Value Proposition Canvas

*How we aligned the needs of older adults with our solution*

**Customer segment:** older adults who need to complete errands online and do not always have someone available to help them.

**Identified gaps:**

- **Trust:** the risk of exposing sensitive data or passwords to a stranger.
- **Dependence:** constant reliance on relatives being available.
- **Coordination:** informal arrangements that get lost, causing missed appointments and postponed care.
- **Uncertainty:** not knowing whether the errand was actually completed.

**How the solution responds:**

- **Pain relievers:** passwords are never shared, volunteers have verified profiles, and the support network is limited and known.
- **Gain creators:** peace of mind through recorded confirmations, and the chance to complete the errand on their own with guided assistance.

![Value Proposition Canvas](./assets/value-proposition-canvas-en.png)

---

### 3.2. UX Personas

*Three personas represent the three roles that the interfaces serve: the older adult who requests help, the volunteer who accompanies her, and the municipal coordinator who oversees the network.*

**What they are based on.** These are **proto-personas based on team assumptions**. **They have not yet been validated through interviews**; the next step is to validate them with older adults from a senior citizens' club, club volunteers and a municipal coordinator, and to revise the personas with what we learn. We state this limit openly so that nobody reads the quotes, emotions or indicators as research findings.

| Persona | Role | Key need | Digital level |
|---|---|---|---|
| **Celia Márquez**, 74, retired | Requester (primary persona) | Get help from someone she trusts without handing over her passwords | Low |
| **Roberto Pérez**, 67, retired | Volunteer and club peer facilitator | An ordered, simple way to know whom to help and when | Intermediate |
| **Andrés Rivera**, 40 | Municipal coordinator (desktop) | See on one screen who is waiting for help today and who is attending them | Medium-high |

> *"My children live far away and I don't want to bother them every time I need to book an appointment. If someone from the club goes with me, I'll do it myself, but I'm not giving my passwords to just anyone."* — Celia

> *"I learned to use the government portal on my own. If you give me a simple app without so many hoops, I'm happy to go with the other club members to get their things done."* — Roberto

> *"I can't rely on volunteers' good memory. I need to see on a screen how many seniors are waiting for help today and who is taking care of them."* — Andrés

![UX Persona 1](./assets/ux-personas-1.png)

![UX Persona 2](./assets/ux-personas-2.png)

![UX Persona 3](./assets/ux-personas-3.png)

A fourth proto-persona (Sofía Morales, 24, student volunteer) was developed in an earlier version. She has the same role as Roberto, so she uses the same volunteer screens. To keep the persona set to the three that drive the design decisions, she is shown in the [Annex](#10-annex) as a secondary persona.

---

### 3.3. Benchmarking

To identify best practices and opportunities for improvement in the design of *To the Digital Side*, we analyzed three existing tools that cover the problem space: older adults completing everyday errands online.

#### Initial exploration guide

We applied the same guide to every tool:

1. **Selection criteria:** each tool is classified by the problem it addresses (completing errands online) and by its user profile (older adults), as a direct competitor and design reference, a complementary tool, or an analogous one.
2. **What we record for each tool:** platform, version, capture date and how it is accessed.
3. **What we look at:** "the good" and "the bad", each backed by an annotated screenshot of our own and, for each problem, the usability heuristic it breaks.
4. **How we synthesize:** a four-action map (Increase, Include, Reduce, Remove) and a comparison table, ending with the gap our proposal covers.

#### Tools analyzed

| Tool | Type | Version / platform | Why it was chosen |
|---|---|---|---|
| **Espacio Mayor** (Fundación Conecta Mayor UC) | Direct competitor and design reference | v0.0.48, Android | Same profile and the same problem (online errands). Closest to our proposal, but with no in-person human help. Visual reference for its large text and icons |
| **App Mayor** (Fundación Conecta Mayor UC) | Complementary | v2.2.9, Android | Makes the phone easier to use and gives direct access to ChileAtiende by video call and phone, but does not complete errands |
| **ChileAtiende** | Analogous | Mobile website | The State's portal: the same errands for the general population. Shows how booking works today and which assisted channels exist |

#### How we explored them

For each tool we recorded **"the good"** and **"the bad"**, each backed by an annotated screenshot and, for the problems, a usability heuristic (Nielsen). We then summarized the findings with the **four-action model** (Increase, Include, Reduce, Remove).

| Tool | The good | The bad (heuristic) |
|---|---|---|
| **Espacio Mayor** | Large cards with image, bold title and short description. Bottom bar with icons and text. "Back" button with text | Titles cut off with "…" (recognition rather than recall). Sends the user to an external site that asks for national ID and ClaveÚnica **without warning**; without ClaveÚnica the flow ends (help and documentation; visibility of system status) |
| **App Mayor** | Modal with three large, named actions and a clear "Close". One-tap call to the 101 line (shortest path to human help) | Video service closed, and the user only finds out after entering (visibility; error prevention). Huge buttons but tiny text in the embedded web (consistency). Colors with no consistent meaning (consistency) |
| **ChileAtiende** | "Network of service points" menu split into in-person and remote. Step indicator with the current step highlighted. Calendar that disables unavailable days, plus a summary before confirming | Very small text (minimalist design; accessibility). Too many steps and a change of subdomain and brand (user control; consistency). reCAPTCHA and personal data with no contextual help (help and documentation) |

| **Increase** | **Include** | **Reduce** | **Remove** |
|---|---|---|---|
| Large buttons and text | Bottom bar with icons and labels | Small text and long access paths | Colors with no consistent meaning |
| Explicit actions in a modal | One-tap direct call | Truncated titles | Leaving for an external site without warning |
| Cards with image and short description | Visible assisted alternatives | Small web text inside an app | Finding out a service is closed only after entering |
| Step indicator when booking | **Human accompaniment at the moment of ClaveÚnica** (our differentiator) | | |

> The tools we analyzed help older adults on their own, through simplified interfaces or through the State's service channels (video call, call center and branches). None of them offers guided help from a trusted peer who accompanies the person while they type their own passwords, and that is the gap *To the Digital Side* addresses.

**Clarifications and restrictions**

- All three tools were analyzed on **October 3, 2026**, from the team's own screenshots, in the versions listed above. Later versions may differ.
- The analysis is based on screens only. **It was not tested with users.**
- Play Store screenshots were used only as a reference and not as evidence. Findings that we could not confirm on the screens were discarded.
- ChileAtiende's color contrast was measured at **5.7:1**, which is enough. The problem there is the **size** of the text, not the contrast.
- A "Companion Center" mentioned in a UNDP note could not be confirmed, so it is not part of the analysis.

![Benchmarking](./assets/benchmark-en.png)

For the complete analysis with annotated screenshots, see the [benchmark document](docs/benchmark-en.pdf).

---

## 4. Scope

### 4.1. Scope Definition

The solution covers **one main flow and two secondary flows**, one per role. Together they cover the whole life of one errand, from hearing about the service to its confirmed result. Everything else is deliberately left out (see the table below), because a design with many options and no hierarchy would hide the one thing we want to prove: that an older adult can get help from a trusted person **without ever handing over her passwords**.

In version 3 (Hito 2), following the Hito 1 feedback, the **main flow starts earlier**: it now includes the first contact, that is, how the older adult discovers the service and asks for help the first time (`E0` to `E3`). Screen `A8m` was merged into `A8`. The number of flows did not change.

| Flow | Role | Screens | Why it is in scope |
|---|---|---|---|
| **Main flow: discover the service, ask for help and accept a companion** | Older adult (Celia) | First contact: E0, E1, E2, E3. Asking for help: A1, A1m, A2, A3, A4, A5, A6, A6m, A7, A8 (14) | It contains the moment our proposal is about: the older adult asks, trusts a verified person and opens the official site herself. It starts at the first contact because an older adult with little digital experience must be able to begin without knowing the app: the printed card gives a phone number and a QR code, and the app only asks for a name and a phone number, with no password. It also contains the emotional low point of the journey (Decision) and the trust screens |
| **Secondary 1: propose a meeting and close the errand** | Volunteer (Roberto) and older adult | B1, B2, B3, C1, C2, C3, C4 (7) | Without someone who answers the request and without a recorded result, the main flow never ends. This is where the uncertainty gap is closed |
| **Secondary 2: follow up on cases** | Municipal coordinator (Andrés) | D1, D2 (2) | The coordinator needs to see who is waiting and who is attending, and which cases the assistant could not solve. This is what replaces the informal WhatsApp coordination |

**The automated confirmations are not a separate flow.** The WhatsApp messages `M1` (to Celia) and `M2` (to Roberto) confirm and remind the meetings inside these three flows, and the cases they cannot solve reach the coordinator (`D1`, `D2`). Following the Hito 1 feedback, they are the base of the product's AI feature.

**What is left out, and why**

| Left out | Reason |
|---|---|
| Sign-up with a password, and log-in | In version 3 the older adult is identified by her name and phone number (E2), or her club calls her and registers her first request (E3). We do not add another password for older adults to remember |
| Free chat with the AI | The assistant only confirms, reminds and passes the case to a person. An open chat would recreate the confusion of WhatsApp groups and would invite people to share sensitive data |
| Volunteer profile and weekly availability ("My profile" tab) | In the prototype, matching is shown by filtering the requests that fit the person. The tab appears in the bar for consistency but opens nothing |
| Verification of volunteers (identity, records, training) | The municipality does it outside the app. The screens only show the "Verified by the municipality" badge as a given. What exactly is verified is still to be defined |
| Coordinator tabs "Requests" and "People and verification", and registering an older adult on her behalf | Out of the core path: D1 already lists every request and D2 gives the case history. Manual assignment by the coordinator was replaced by volunteers proposing meetings from their own network |
| Statistics and KPIs | They need real usage data that does not exist yet |
| Notifying relatives | Removed on purpose: it is not in the Canvas, and Celia wants to depend less on her family |
| Chat between people and video call | A one-tap call replaces the chat so we do not recreate the confusion of WhatsApp groups. A video call is not in-person help |
| Free search of errands | The prototype offers four errands only, so a search box would add nothing (also a weakness we saw in Espacio Mayor) |
| Payments, ratings and favorites | Not needed to answer the problem |

**Traceability: from the Canvas to the screens**

| Pain identified in the Canvas | What the product does | Screens |
|---|---|---|
| Risk of giving passwords to a stranger | Reassurance on first contact and at the moment of typing, official site named and announced, verified volunteers, no password to join | E1, E2, A6, A8, C1 |
| Dependence on relatives | The older adult starts by phone or at her club, asks for help and accepts a companion by herself, in three short steps | E0 to E3, A1 to A4, A6 |
| Informal coordination that gets lost | Requests list for the network, meeting proposal with day, time and place, automated confirmations and reminders, coordination dashboard with the exceptions | A5, B1 to B3, M1, M2, D1 |
| Uncertainty about whether it was completed | Result in one tap, confirmation by the older adult, list of errands with a status line, case history with what the assistant did | C2 to C4, D2 |

---

### 4.2. Customer Journey Map

We combined the persona **Celia Márquez** with the features of the project to map how she would experience the service, from hearing about it to asking for help again.

**Scenario:** book a doctor's appointment online this week, with help from a club volunteer and without handing over her passwords.

The map follows five stages:

- **Awareness:** she hears about the service at her senior citizens' club.
- **Consideration:** she checks that the people are verified and trustworthy.
- **Decision:** she creates her profile and states the errand she needs.
- **Delivery & Use:** she meets her facilitator or volunteer, types her own passwords and completes the errand.
- **Loyalty & Advocacy:** she checks the status of the errand, asks for help again and tells her club peers.

**Journey stages and the interfaces that answer them**

| Stage | Where it happens | Interfaces |
|---|---|---|
| Awareness | At the senior citizens' club and municipal talks | `E0` (printed card with a phone number and a QR code) |
| Consideration | She checks that the people are verified and that her passwords stay with her | `E1` (welcome and reassurance), `A6` ("Verified by the municipality" badge) |
| Decision | She gives her name and phone, states the errand and when she is available | `E2`, `E3`, then `A1` to `A5` |
| Delivery & Use | She accepts the meeting, receives the confirmations, goes to the club and opens the official site herself | `A6`, `A6m`, `A7`, `M1`, `A8`; on the volunteer side `B1` to `B3`, `M2`, `C1`, `C2` |
| Loyalty & Advocacy | She confirms the result, checks the status and asks again | `C3`, `C4` ("ask again" reopens `A3`); the coordinator follows the case in `D1` and `D2` |

For each stage, the map covers the customer's activities, goals, touchpoints, emotions, pains and the solutions in *To the Digital Side*, as well as the business goal, KPIs, organisational activities, responsible parties and technology systems behind it.

> The emotions and indicators are hypotheses based on proto-personas, to be validated with real users. The map was updated for version 3 with the new touchpoints: the printed card with a QR code (`E0`), sign-up without a password and the call from her club (`E1`–`E3`), and the WhatsApp reminders of the automated assistant (`M1`).

![Customer Journey Map](./assets/customer-journey-v3-en.png)

---

## 5. Structure

### 5.1. Navigation Structure

The product is a **mobile app** with three sets of screens, one per role, plus **WhatsApp messages** sent by the automated assistant. The volunteer gets a bottom bar with **three tabs and a text label under every icon**, a pattern we adopted from Espacio Mayor. In version 3 the older adult has **no bottom bar**: her Home shows only two large actions and what she has pending, and every other screen has "Volver" or "Volver al inicio". The municipal coordinator works from a **desktop view**, because Andrés uses an office computer (a persona assumption).

| Role | Persona | Platform | Main navigation |
|---|---|---|---|
| Older adult (requester) | Celia Márquez | Mobile and WhatsApp | Home (`A1`): *Pedir ayuda* (Ask for help) · pending errand (opens *Mis ayudas*) · *Llamar a una persona* (Call a person) |
| Volunteer / peer facilitator | Roberto Pérez | Mobile | *Solicitudes* (Requests) · *Mi agenda* (My schedule) · *Mi perfil* (My profile, out of scope) |
| Municipal coordinator | Andrés Rivera | Desktop | *Hoy* (Today) · *Solicitudes* (Requests, out of scope) · *Personas y verificación* (People and verification, out of scope) |

**Flows** (screen codes match the wireframes in sections 6 and 7, and the scope in [4.1](#41-scope-definition)):

1. **Main flow. Older adult: discover the service, ask for help and accept a companion.** *First contact:* `E0` Printed card at the club (call, or scan the QR code) → `E1` Welcome → `E2` Name and phone → `E3` "We will call you" → `A1` Home; if she calls instead, her club creates the request with her. *Asking for help:* `A1` Home → `A2` Choose the errand → `A3` Morning or afternoon → `A4` Review and send → `A5` Request sent → `A6` Accept the proposed meeting (or `A6m` look for another day) → `A7` Meeting confirmed (asks whether she has ClaveÚnica) → `A8` Day of the meeting, which announces the official site before opening it. `A1m` (talk to a person) opens from Home, and the same help option appears on the day-of-meeting screen.
2. **Secondary 1. Volunteer and older adult: propose a meeting and close the errand.** `B1` Requests from the network → `B2` Propose a meeting → `B3` My schedule → `C1` Meeting → `C2` How did it go? When the volunteer reports the result (resolved or needs follow-up), `C3` asks Celia to confirm it; either answer leads to `C4` My errands, where "ask again" reopens `A3`.
3. **Secondary 2. Coordinator: follow up on cases.** `D1` Coordination dashboard ↔ `D2` Case detail. The dashboard lists the requests from every lane and their status, and highlights the cases the assistant passed to a person; in the prototype it has no links to or from the mobile screens.

The **automated confirmations** (`M1` Messages to Celia: proposal, reminder the day before, her free replies; `M2` Messages to Roberto: accepted proposal, cancellation; and, in version 4, the states `M1b` to `M1f` for an unclear reply, sensitive data, a voice note, the second reminder and a new capability) are not a flow of their own. They are system events inside the flows above, not taps: when Celia replies that she cannot go, the assistant tells Roberto and creates an alert in `D1`, recorded in `D2`.

The **navigation flow** came first: it decided which wireframes to design, with one wireframe for every box. The diagram below is the **version 4** flow. Each role has its own lane, and the automated assistant has a lane of its own for its WhatsApp messages; time runs from top to bottom, and the lanes line up so that you can see what each person sees at the same moment (for example, when Celia sends a request, it appears in the volunteer's list).

- **Solid arrows** are things a person taps. **Dashed arrows** are system events, assistant messages or actions by someone else (a proposal arriving, the agenda updating, a reply passed to the coordinator). They are not taps; in Figma, some of them are "(Prototipo)" shortcuts.
- Every solid arrow matches a link on the Figma page *pantallas v4*. Back buttons, "Volver al inicio" and the tab bars are listed in the diagram's notes rather than drawn. **Orange outlines** mark the six starting points of the Figma prototype; they are entry points for testing, not separate flows. The sixth, *Demo asistente*, walks through the assistant states (`M1` → `M1b` → … → `M1f` → `D1`) for the Wizard of Oz demo.
- **Pink boxes** mark the *trust moments*: the screens that announce what an official site will ask for and make clear that the person types their own passwords.
- **Teal boxes** are the WhatsApp messages of the automated assistant (`M1`, `M2` and the states `M1b` to `M1f`). **Green dashed boxes** are printed material (`E0`). **Yellow dashed boxes** are outside the wireframes (see the scope): the phone call to the club, the volunteer's and coordinator's sign-up, and the official site that opens outside the app.

![Navigation Flow](./assets/navigation-flow-en.png)

For the diagram as a document, see the [navigation flow (PDF)](docs/navigation-flow-en.pdf).

> **Version 4** adds no new path between app screens, so the diagram stays valid. It adds five states of the assistant's messages (`M1b` to `M1f`) and the coordinator's correction sheet (`D2m`, opened from `D2`). They are listed in the [screen name equivalences](docs/screen-names.md) and linked in the Figma prototype flow *Demo asistente*.

The volunteer lane in the diagram is labelled "Roberto, Sofía": both volunteer personas (Sofía is the secondary proto-persona in the [Annex](#10-annex)) use the same volunteer screens.

The diagram names each screen in English, while the wireframes are in Spanish. The [screen name equivalences](docs/screen-names.md) match every English name with its Spanish frame in Figma, using the shared screen code.

> The flow was read from the buttons and links in the wireframes. Screens marked "(Prototipo)" in Figma are shortcuts used to move between states in the mockup; in the real product, those transitions happen on their own (for example, a proposal arriving).

---

## 6. Skeleton

### 6.1. Low-Fidelity Wireframes

#### Paper sketch (first exploration)

Before the digital wireframes, Nelson Sandoval sketched the first idea of the main process on paper on **September 30, 2026**. The photo was taken and added to the repository on November 16, 2026.

![Paper sketch of the first idea: search for a volunteer and book a time](./assets/low-fi-paper-sketch-1.jpg)

The sketch shows the process *"Agendar hora"* (book a time): the user **searches for a volunteer** in a list (photo, name and a calendar icon) and then **books a time** in a form with the type of help, a description, a calendar and *"Agendar"* / *"Cancelar"* buttons. A note asks for a confirmation modal before booking. The bottom bar has *Home*, *history* (marked "subject to change") and *settings*.

What changed on the way to the digital wireframes:

| In the paper sketch | In the wireframes |
|---|---|
| The older adult searches for a volunteer and picks one | She states the errand and when she is available (`A2` to `A4`), and a verified volunteer from her network proposes the meeting, which she accepts or declines (`A6`, `A6m`) |
| Calendar to pick a date | Days and times she can make (`A3`), shown as large buttons |
| Confirmation modal before booking | A review step before sending (`A4`) |
| Bottom bar: Home, history, settings | Bottom bar with labels: *Inicio*, *Mis ayudas*, *Ayuda* |

#### Digital wireframes

The low-fidelity wireframes fix **layout, hierarchy and content** before any visual styling. They are grayscale, use real Spanish text, and cover **20 screens** plus a component sheet:

- **Main flow, older adult (A1 to A8m, 11 screens):** home with large shortcuts and A– / A+ text-size buttons, talking to a person, a three-step request (errand, days, review), request sent, accepting or declining a proposed meeting, confirmed meeting with a checklist of what to bring, and the day-of-meeting guide.
- **Secondary 1, volunteer (B1 to C2, 5 screens):** requests from the network, proposing a day and time, personal schedule, guided meeting and a one-tap outcome ("Resolved" or "Needs follow-up").
- **Secondary 1, older adult after the meeting (C3 to C4, 2 screens):** confirming the outcome and the list of errands, with "ask again".
- **Secondary 2, coordinator (D1 to D2, 2 desktop screens):** a dashboard with requests waiting, and a case detail with history and coordination actions.

![Low-fidelity wireframes: older adult](./assets/wireframes-low-fi-older-adult.png)

![Low-fidelity wireframes: volunteer](./assets/wireframes-low-fi-volunteer.png)

![Low-fidelity wireframes: coordinator](./assets/wireframes-low-fi-coordination.png)

In the low-fi screens, the club name and addresses are still bracketed placeholders (for example *[DIRECCIÓN]*). The high-fidelity screens replace them with fictional data.

The low-fi wireframes are the Hito 1 skeleton. The version 3 changes (section [7.2](#72-interface-evolution)) were made directly on the high-fidelity screens, on a new Figma page, so that the version 2 screens stay available for comparison.

All screens and the component sheet: [low-fi wireframes (PDF)](docs/wireframes-low-fi-es.pdf)
Figma file: [Low-fi wireframes](https://www.figma.com/design/iuQ3Dh1TUHm5OsJF83BBEb/al-lado-digital__low-fi-wireframes)

---

## 7. Surface

### 7.1. High-Fidelity Wireframes

The current interfaces are **version 4** (Hito 2), on the Figma page *pantallas v4*. Version 4 is version 3 plus the changes that came out of the Human-AI layer: the [HAI self-audit](#82-hai-self-audit), the [error matrix](#83-error-and-uncertainty-matrix), the [autonomy contract](#84-autonomy-contract) and the [heuristic and accessibility evaluation](#85-heuristic-and-accessibility-evaluation). It keeps the visual system of versions 2 and 3 (the same components, type and colors). There are 31 screens: 4 entry screens, 12 for the older adult, 5 for the volunteer, 7 automated message screens and 3 for the coordinator.

The design decisions that carry the most weight:

- **One question and one main action per screen, in everyday words.** Home went from 10 tappable elements to 3: *Pedir ayuda*, the pending errand and *Llamar a una persona*. Errands are named as people say them (*Hora al médico*, *Mi pensión*).
- **A way in that does not need the app** (`E0` to `E3`): a printed card at the club with a phone number and a QR code, and a sign-up that only asks for a name and a phone number, with no password. In version 4, `E2` says that the reminders arrive by WhatsApp and offers *Prefiero que me llamen*.
- **The password reassurance appears where it matters**: on first contact (`E1`) and at the moment of typing (`A8`), instead of on every screen. `A7` asks in advance whether she has ClaveÚnica, so the club can help her get one before the meeting.
- **Official sites are named and announced before leaving the app** (`A8`): one screen says which page opens and what it will ask for (national ID and ClaveÚnica).
- **Automated confirmations (AI)** (`M1` to `M1f`, `M2`): WhatsApp messages that confirm, remind and understand free replies. In version 4 the assistant **repeats what it understood** and offers a way to correct it, asks a closed question when it is unsure (`M1b`), protects sensitive data (`M1c`), hands voice notes to a person (`M1d`), sends a second reminder (`M1e`) and announces new capabilities (`M1f`).
- **The coordinator only handles the exceptions** (`D1`, `D2`, `D2m`): a row for people who did not reply, a button to correct what the assistant understood, a switch to pause the automated messages for one person, and a case history that records what the assistant and the coordinator did.
- **One accent color (orange), used only for the main action and the active item**, and large text by default.
- **Verified volunteers** show a "Verified by the municipality" badge (`A6`).

![High-fidelity wireframes v4: first contact](./assets/wireframes-hi-fi-v4-entry.png)

![High-fidelity wireframes v4: older adult](./assets/wireframes-hi-fi-v4-older-adult.png)

![High-fidelity wireframes v4: automated messages of the assistant](./assets/wireframes-hi-fi-v4-assistant-messages.png)

![High-fidelity wireframes v4: volunteer and result](./assets/wireframes-hi-fi-v4-volunteer.png)

![High-fidelity wireframes v4: coordinator](./assets/wireframes-hi-fi-v4-coordination.png)

**Navigable prototype (version 4):**

- [Older adult (Celia)](https://www.figma.com/proto/nFXlK3JkbD5MW7fky4NOvt/al-lado-digital__hd?node-id=154-675&page-id=154%3A673&starting-point-node-id=154%3A675)
- [First contact](https://www.figma.com/proto/nFXlK3JkbD5MW7fky4NOvt/al-lado-digital__hd?node-id=154-1191&page-id=154%3A673&starting-point-node-id=154%3A1191)
- [Volunteer (Roberto)](https://www.figma.com/proto/nFXlK3JkbD5MW7fky4NOvt/al-lado-digital__hd?node-id=154-826&page-id=154%3A673&starting-point-node-id=154%3A826)
- [Coordinator (Andrés)](https://www.figma.com/proto/nFXlK3JkbD5MW7fky4NOvt/al-lado-digital__hd?node-id=154-971&page-id=154%3A673&starting-point-node-id=154%3A971)
- [Day of the meeting (Celia)](https://www.figma.com/proto/nFXlK3JkbD5MW7fky4NOvt/al-lado-digital__hd?node-id=154-1134&page-id=154%3A673&starting-point-node-id=154%3A1134)
- [Demo of the assistant (Wizard of Oz)](https://www.figma.com/proto/nFXlK3JkbD5MW7fky4NOvt/al-lado-digital__hd?node-id=154-1233&page-id=154%3A673&starting-point-node-id=154%3A1233): `M1` → `M1b` → `M1c` → `M1d` → `M1e` → `M1f` → `D1` → `D2m` → `D2`

All version 4 screens: [high-fi wireframes v4 (PDF)](docs/wireframes-hi-fi-v4-es.pdf)
Version 3 screens: [high-fi wireframes v3 (PDF)](docs/wireframes-hi-fi-v3-es.pdf)
Version 2 screens (Hito 1): [high-fi wireframes v2 (PDF)](docs/wireframes-hi-fi-es.pdf)
Figma file: [High-fi wireframes](https://www.figma.com/design/nFXlK3JkbD5MW7fky4NOvt/al-lado-digital__hd) (pages *pantallas v4*, *pantallas v3* and *pantallas v2*)

> The data on the screens (names, dates, places, phone numbers, web addresses and the QR code) are fictional examples.

---

### 7.2. Interface Evolution

#### From the Canvas to the final interface

Each pain from the Value Proposition Canvas was first given a place in the Skeleton (layout and content) and then a look in the Surface.

| Pain in the Canvas | Skeleton (low-fi) decision | Surface (hi-fi v2) decision | Version 3 decision |
|---|---|---|---|
| Fear of giving passwords to a stranger | A day-of-meeting guide that says the person types her own passwords | The reassurance on every sensitive screen, a named official site announced before leaving the app, and the "Verified by the municipality" badge | The reassurance on first contact and at the moment of typing; sign-up without a password; ClaveÚnica asked before the meeting |
| Dependence on relatives | A request in three short steps with a summary before sending | Large type, A– / A+ control and a single orange action per screen | A way in by phone or at the club; three decisions to ask for help, in everyday words |
| Informal coordination that gets lost | Requests list for the network, a meeting proposal and a coordination dashboard | Proposals limited to the days and hours that suit the older adult, and a dashboard sorted by waiting time | Automated confirmations and reminders by WhatsApp; the coordinator only handles the exceptions |
| Not knowing whether it was completed | One-tap result and a confirmation by the older adult | Clear status and a "Resolved" mark in *My errands*, with "ask again" | A status line (*Enviado → Confirmado → Listo*) and a case history that records what the assistant did |

#### What changed between version 3 and version 4 of the interfaces

Version 4 applies the changes that came out of the Human-AI layer (section 8). Each change has a source: an HAI guideline (G), an error of the matrix (E) or a finding of the heuristic and accessibility evaluation (H, A). The full list, with the exact Spanish copy, is in [v4-changes.md](docs/v4-changes.md).

| Screen | Change in version 4 | Source |
|---|---|---|
| `A5`, `A7`, `E2` | Say that the messages arrive by WhatsApp and are automatic. `A7` no longer says "te llamaremos" (it contradicted `M1`). `E2` adds *Prefiero que me llamen* | G1, G17, H-01, H-02 |
| `M1` | The assistant repeats what it understood and offers a way to correct it ("Entendí que sí vas. Si no es así, responde NO"). A person is reached in any words ("solo dímelo") | G2, G7, G9, G11, E-01, E-02, H-03, H-04 |
| `M1b` (new) | Unclear reply: one closed question ("Responder SÍ o NO, por favor"), then a person | G10, E-01 |
| `M1c` (new) | Sensitive data: asks her to delete it and says it was not stored | G16, E-03 |
| `M1d` (new) | Voice note: says it cannot listen and that a person will call | G6, E-04 |
| `M1e` (new) | Second reminder at 18:00; at 09:00 on the day, the case goes to the coordinator | G8, E-05 |
| `M1f` (new) | Announces a new capability, also shown in `D1` | G18 |
| `M2` | Shows what Celia wrote, not only what the assistant understood | G11, E-02 |
| `D1` | A "Sin respuesta" row for people who did not reply | G8, E-05, H-05 |
| `D2`, `D2m` (new) | *Corregir lo que entendió* opens `D2m`, where the coordinator chooses what Celia meant and can mark the reading as wrong. A switch pauses the automated messages for one person. The history records the coordinator's check | G9, G11, G15, G17 |
| `C3` | Says what happens after "No, todavía no" | H-07 |
| `C4` | The current step of the status line is also marked with a dot, not only in orange | A-08 |

**Result of the re-audit:** the AI feature went from 4 to **13 guidelines met**, from 6 to 3 partials (G6, G15, G17, declared in the [self-audit](docs/hai-self-audit.md)) and from 6 to **0 not met**. The closed question says "por favor" because the team found the first wording too direct when trying the demo.

#### What changed between version 2 and version 3 of the interfaces

Version 3 answers the Hito 1 feedback: (1) simplify the screens for an older adult with little digital experience, (2) design how she discovers the app and asks for help the first time, and (3) use the automated confirmations as the base of the AI feature. Each change was checked against the [Laws of UX](https://lawsofux.com/).

| Screen | Change in version 3 | Reason (Hito 1 feedback) | Law of UX |
|---|---|---|---|
| A1 Home | **Reduce:** two actions (*Pedir ayuda* and *Llamar a una persona*) and only what is pending. The A– / A+ buttons, the four shortcuts, the password notice and the bottom bar were removed | Too much information for an older adult with little digital experience | Hick's Law; serial position effect; Zeigarnik effect |
| A1m Talk to a person | **Reduce:** one *Llamar ahora* button; outside opening hours, "we call you back the next day". The two destinations (coordination and club) were merged | Two destinations and a schedule to compare | Hick's Law; Fitts's Law |
| A2 Choose the errand | **Reduce:** everyday names with an icon (*Hora al médico*, *Mi pensión*, *Registro Social*, *Otra cosa*), without description or official-site label | Clarifications on every option | Cognitive load; mental model |
| A3 When | **Reduce:** one question, "¿En la mañana o en la tarde?". Days and place are already set. The calendar and the *Anterior* button were removed | Calendar, several days, time and place on one screen | Tesler's Law; Hick's Law |
| A4 Review | **Reduce:** a one-card summary, with large *Sí, pedir ayuda* and *Cambiar algo* buttons instead of three small "Cambiar" links | Small links and repeated notices | Fitts's Law; law of common region |
| A5 Request sent | **Reduce:** one sentence about how she will be told (call or WhatsApp). The status chip and the three steps were removed | Clarifications that do not help at that moment | Occam's razor |
| A6, A6m Proposal | **Modify:** "¿Puedes este día?" with person, day, time and place; *Sí, voy* / *No puedo*; declining in one sentence | Technical words and extra blocks | Law of common region; Jakob's Law |
| A7 Meeting confirmed | **Modify:** only what to bring and the reminder the day before; **new** question "¿Tienes ClaveÚnica?". The tags that looked like buttons were removed | Confusing tags; ClaveÚnica was only discovered on the official site | Law of similarity; peak-end rule |
| A8 Day of the meeting | **Reduce:** one screen with the password notice highlighted, the page that will open and what it will ask for. **`A8m` was merged into `A8`** | Two screens of instructions and a web address | Occam's razor; Von Restorff effect |
| C3, C4 Result and My errands | **Modify:** statuses in plain words and a status line *Enviado → Confirmado → Listo*; no bottom bar | Technical statuses | Law of uniform connectedness |
| E0 to E3 First contact | **New:** printed card with a phone number and a QR code, welcome, name and phone without a password, and who will call and when | How she reaches the app and asks for help the first time was missing | Jakob's Law; paradox of the active user |
| M1, M2 Automated messages | **New:** confirmations and reminders by WhatsApp to Celia and Roberto; the AI understands free replies and passes exceptions to a person | Use the automated confirmations as the AI feature | Postel's Law; Doherty threshold |
| D1, D2 Coordination | **Modify:** the day's summary from the assistant, an alert created by the assistant, and a case history with what it did | The coordinator only handles the exceptions | Tesler's Law; visibility of system status |
| A4, A5, E3, C4 Wording | **Modify:** *pedido* was replaced by *ayuda* on the older adult's screens: *¿Pedimos la ayuda?*, *Sí, pedir ayuda*, *Listo, ya pediste ayuda* and the status line *Enviado → Confirmado → Listo* | Not from the Hito 1 feedback but from the team's own review: *pedido* can be read as an order in a shopping app, and *ayuda* is the word of the Home button | Mental model; Jakob's Law |

The volunteer screens (B1 to C2) did not change.

**Results by the team's own count:** the words on the older adult's screens went from 838 to 446 (13 screens to 12), Home went from 10 tappable elements to 3, and asking for help went from 6 decisions to 3 (errand, morning or afternoon, send).

**Removed in version 3:** the A– / A+ buttons (text is large by default), the older adult's bottom bar, the calendar and multi-day selection, the small "Cambiar" links, screen `A8m`, and the official-site labels on each errand.

**Not added on purpose:** a free chat with the AI (the assistant only confirms, reminds and passes the case to a person) and sign-up with a password. The assistant never asks for passwords or health data, and never changes a time without the person's confirmation.

> These figures come from the team's own count on the version 2 and version 3 screens in Figma. **They have not been tested with users.** Still to validate with 3 to 5 older adults: whether the printed card and the QR code are understood, whether the assistant reads replies such as "ya po" correctly, and whether Celia can ask for help on her own.

The same table as a one-page sheet (in Spanish):

![Interface evolution v2 to v3](./assets/interface-evolution-v3-es.png)

#### What changed between version 1 and version 2 of the interfaces

We compared our screens with what the benchmark showed, and recorded **what we took, what we changed and what we stopped asking for**.

| Screen | Change in version 2 | Reason (benchmark and heuristic) |
|---|---|---|
| All | **One** accent color (orange), only for the main action and the active item | Espacio Mayor highlights the active item in orange. App Mayor's colors have no consistent meaning (consistency and standards) |
| A1 Home | **New:** large shortcuts with icon and label, A– / A+ text size, greeting | App Mayor's grid of large buttons; Espacio Mayor's text-size controls (recognition rather than recall; flexibility) |
| A1m Talk to a person | **New:** a sheet with explicit actions, with opening hours visible before calling | App Mayor's modal with named actions and one-tap call. App Mayor's video service closes without notice (visibility of system status; error prevention) |
| A2 Choose the errand | **Reduce:** cards with image, full title and official site. One tap moves forward (the "Continue" button was removed) | Espacio Mayor's cards. Its truncated titles are a problem (recognition; efficiency) |
| A2 to A4 Request steps | **Modify:** named steps, large Previous / Next buttons and a summary before sending | ChileAtiende's step indicator, large buttons and final summary (visibility; user control and freedom) |
| A3 Days and time | **Reduce:** weekly calendar with past days crossed out. The place is pre-filled (her club) with "Change" | ChileAtiende's calendar disables unavailable days. Too many steps to book is its weakness (error prevention; minimalism) |
| A6m Decline | **Reduce:** a sheet with two actions. The reasons form was removed | App Mayor's modal with large actions and a clear "Close" (minimalist design) |
| B2 Propose a meeting | **Reduce:** the volunteer chooses among options filtered by Celia's availability, instead of three lists | ChileAtiende offers only available days and hours (flexibility and efficiency) |
| A8, A8m Day of the meeting | **New:** Celia opens the official site from her own phone, with a verified direct link and a notice of what will be asked. The volunteer does not search for or open the site | Espacio Mayor sends users to an external site without warning. Our matrix adds accompaniment at ClaveÚnica (help and documentation; visibility; trust) |
| C2 Result | **Reduce:** one tap (two large buttons). The note is optional | App Mayor's large, explicitly named actions (minimalist design) |
| C4 My errands | **New:** "Ask again" on resolved errands | Espacio Mayor's favorites, to return quickly to what matters |
| D1 Dashboard | **New:** visible opening hours and an alert for requests without a companion for more than 3 days | App Mayor's closed service with no notice; Andrés's need to see who is waiting today (visibility of system status) |
| Menus | **Reduce:** shorter menus (volunteer with 3 tabs, coordination without Reports) and a filtered list ("Calzan conmigo") | Espacio Mayor's bottom bar of only three labeled icons |

**Results by the team's own count:** asking for help went from 8 decisions to 6, proposing a meeting from 7 taps to 4, and rejecting a proposal or reporting a result now takes 1 tap each (from 2).

**Not taken from the benchmark:** video call and embedded web (App Mayor), because our service is in person; free search (Espacio Mayor), because there are only four errands; reCAPTCHA and long data forms (ChileAtiende).

> These figures come from the team's own count on the version 1 and version 2 screens. **They have not been tested with users.** Still to validate with real older adults who match our personas: whether the orange accent stands out for people with low vision, whether A– / A+ is understood without explanation, and whether Celia recognizes the official sites by name.

The same table as a one-page sheet (in Spanish):

![Interface evolution v1 to v2](./assets/interface-evolution-es.png)

---

## 8. Human-AI Interaction Layer (Hito 2)

In Hito 2 the AI stops being a tool and becomes something we design. This section presents one AI feature, justified from the personas and the Customer Journey Map, and puts it through the module's standard: the 18 guidelines, error design, autonomy and evaluation. Each subsection summarizes a document in [docs/](docs/).

### 8.1. AI Feature: Automated Confirmations Assistant

An assistant sends **WhatsApp messages** about each meeting to the older adult (`M1`) and to the volunteer (`M2`). It understands free replies such as "ya, ahí voy" or "no voy a alcanzar", acts only as the [autonomy contract](#84-autonomy-contract) allows, asks one closed question when it is unsure, and passes to the municipal coordinator anything it cannot handle (`D1`, `D2`). It is not a chat, and it never asks for passwords or health data.

**Why it is needed.** It improves the *Delivery & Use* stage of Celia's journey, between accepting a meeting and the meeting itself, where today coordination is informal and gets lost. Celia replies in an app she already uses, and we expect her to answer in her own words (a team assumption, to be checked with the Wizard of Oz plan, RQ1). Roberto knows whether she is coming before he leaves home. Andrés only handles the exceptions.

**Why AI, and not a fixed rule or a person.** A reminder with fixed answers ("responde 1 o 2") does not understand "ya po, ahí estaré" or "mi hija me lleva otro día". A person calling everyone does not scale (12 reminders on our example day). The hard part of the task is understanding a free reply, and that is what the AI does; the decision that follows stays simple and limited.

Full specification (messages, intents with example replies, what happens when the assistant is unsure, the no-reply rule and the screens affected): [ai-feature.md](docs/ai-feature.md).

> The assistant is **simulated (Wizard of Oz)** in the prototype and in the presentation. No language model runs in this project.

### 8.2. HAI Self-Audit

We audited the assistant and the 7 screens where it acts or is announced (`E2`, `A5`, `A7`, `M1`, `M2`, `D1`, `D2`) with the 18 Guidelines for Human-AI Interaction (Amershi et al., 2019), following the course's 6-step procedure. Every judgment cites the screen and the element it is based on, and every partial says what is met and what is not.

| Judgment | Version 3 | Version 4 (re-audit) |
|---|---|---|
| Meets | 4 | **13** |
| Partial | 6 | **3** (G6, G15, G17, declared) |
| Does not meet | 6 | **0** |
| Not applicable | 2 (G13, G14: no personalization, a written design decision) | 2 |

The findings were prioritized by the error they enable, not by guideline, and each one led to a version 4 change ([7.2](#72-interface-evolution)). Full audit: [hai-self-audit.md](docs/hai-self-audit.md).

### 8.3. Error and Uncertainty Matrix

| ID | Error type | Example | Cost to the user | Designed response | Screen |
|---|---|---|---|---|---|
| E-01 | False positive | "ya po… no sé si alcanzo" read as "sí, voy" | High: lost meeting and trip | Echo of what it understood + closed question + correction by the coordinator | `M1`, `M1b`, `D2m` |
| E-02 | False negative | "mi hija me lleva otro día" not seen as a cancellation | High | A reply that is not a clear yes never confirms; echo; correction | `M1b`, `D2m` |
| E-03 | Sensitive data | Celia sends her RUT or a password | Very high: exposed data | Not stored; asks her to delete it; alert without the data | `M1c`, `D2` |
| E-04 | Out of scope | A voice note or another topic | Medium | Says what it cannot do; a person calls | `M1d`, `D1` |
| E-05 | No reply | Celia does not answer | Medium | Second reminder at 18:00; alert at 09:00; silence never cancels | `M1e`, `D1` |

Full matrix, with the cost scale and the errors we considered and left out: [error-matrix.md](docs/error-matrix.md).

### 8.4. Autonomy Contract

| Level | Actions of the assistant |
|---|---|
| **Does it alone** | Send the proposal and the reminders; ask a closed question; pass a case to the coordinator |
| **Does it and notifies** | Record a clear "yes" (and say what it understood); tell the volunteer that the older adult cannot go; answer sensitive data and alert without it |
| **Asks permission** | Propose another day (the volunteer proposes, the older adult accepts) |
| **Never does it** | Change the time or place; cancel because of silence; close a case; ask for or store passwords, ID numbers or health data; start a free chat; keep writing to someone who chose calls or was paused |

Each action is justified by the cost of the error and how easy it is to reverse: [autonomy-contract.md](docs/autonomy-contract.md).

### 8.5. Heuristic and Accessibility Evaluation

We evaluated the **whole product** (25 version 3 screens) with Nielsen's 10 heuristics, with severities from 0 to 4, and with the WCAG 2.2 AA criteria that static screens can show. Another group of the course also cross-evaluated the product.

- **10 heuristic findings:** 2 major (`A7` contradicted the WhatsApp reminder; no way to correct a misreading in `M1`), 5 minor and 3 cosmetic. 6 were fixed in version 4 and 4 were kept on purpose, with the reason written.
- **Accessibility:** every text color passes contrast (the lightest, `#555550`, reaches 6.69:1 on the gray cards), component borders pass 3:1, and icons always have a text label. Two findings were fixed: the current step in `C4` was marked only by color, and voice notes had no answer.

- **Cross-evaluation** by Leonardo Castellón, Héctor Rosales and Cristóbal Ramos, on version 2: 10 problems ranked by criticality (severity + frequency). **7 were already fixed in version 3**, 2 are partly fixed (back-control labels on two volunteer screens; the highlighted step in `C1`) and 1 is open: `A5` cannot show or cancel the request just sent, now a next step. Their individual lists add three more open points (urgent states in `D1`, the safety link in `C1`, no confirmation for *Reasignar*), also recorded as next steps.

Full evaluation, with the cross-evaluation in section 5: [heuristic-and-accessibility-evaluation.md](docs/heuristic-and-accessibility-evaluation.md).

### 8.6. Evaluation Plan for the AI Behaviour (Wizard of Oz)

The plan describes how we would test the assistant with **5 older adults, 1 volunteer and 1 coordinator** from a senior citizens' club, before building it. A team member plays the assistant from a test WhatsApp account and answers only with a written response table (the version 4 messages). Five tasks cover a confirmation, a reminder, an unclear reply, a cancellation and a request for a person; in two sessions the "assistant" misreads on purpose, to measure whether participants notice and correct it. Measures: correct interpretation rate, corrections, handovers to a person, time to reply, perceived trust (1–5) and acceptance of the "tú" register; and, for the app, the three metrics proposed by the cross-evaluation: task completion rate, task time and SUS. It includes informed consent, fictitious data only and a debriefing. The sessions are not part of the course (Hito 2 is its last milestone): the plan shows how they would run if the project continues.

In the presentation, the same simulation runs on the Figma flow *Demo asistente*, and we say openly that the assistant is simulated.

Full plan: [wizard-of-oz-plan.md](docs/wizard-of-oz-plan.md).

---

## 9. AI Usage Log

The team declares every use of AI assistance and the decisions we made about what it produced. The log is kept by the Designer and covers each member's contributions. It is in [docs/ai-usage-log.md](docs/ai-usage-log.md).

---

## 10. Annex

This section provides direct access to the documents delivered for each project phase.

### 3. Strategy Documents

- **[Value Proposition Canvas](docs/value-proposition-canvas--en.pdf)**
  Pains, gains and jobs of our customer segment, and how our value proposition responds to them
- **[UX Personas](docs/ux-personas-en.pdf)**
  Complete personas with profiles, frustrations, goals, interests and quotes, including the secondary proto-persona (Sofía Morales)
- **[Benchmark](docs/benchmark-en.pdf)**
  Analysis of Espacio Mayor, App Mayor and ChileAtiende, with annotated screenshots and a four-action matrix

### 4. Scope Documents

- **[Customer Journey Map](docs/customer-journey-en.pdf)**
  Journey of the persona Celia Márquez across five stages, with her pains and the solutions in *To the Digital Side*

### 5. Structure Documents

- **[Navigation Flow (version 4)](docs/navigation-flow-en.pdf)**
  How the older adult, the volunteer and the coordinator move through the screens, and which events connect their lanes
- **[Screen Name Equivalences](docs/screen-names.md)**
  English names used in the navigation flow and their Spanish frame names in Figma, for versions 2, 3 and 4

### 6. Skeleton Documents

- **[Paper Sketch](assets/low-fi-paper-sketch-1.jpg)**
  First idea of the main process, drawn on paper on September 30, 2026 (photo, text in Spanish)
- **[Low-Fidelity Wireframes](docs/wireframes-low-fi-es.pdf)**
  20 screens (older adult, volunteer and coordinator) plus the component sheet. Text in Spanish.

### 7. Surface Documents

- **[High-Fidelity Wireframes v4](docs/wireframes-hi-fi-v4-es.pdf)**
  The 31 version 4 screens (first contact, older adult, automated messages, volunteer and coordinator). Text in Spanish.
- **[Version 4 Changes](docs/v4-changes.md)**
  Every change from version 3 to version 4, with its source and the exact Spanish copy
- **[High-Fidelity Wireframes v3](docs/wireframes-hi-fi-v3-es.pdf)**
  The 25 version 3 screens (first contact, older adult, volunteer, automated messages and coordinator) and the interface evolution v2 → v3. Text in Spanish.
- **[High-Fidelity Wireframes v2](docs/wireframes-hi-fi-es.pdf)**
  The 20 Hito 1 screens with visual design, the component sheet and the interface evolution v1 → v2. Text in Spanish.
- **[Interface Evolution v2 → v3](assets/interface-evolution-v3-es.png)**
  One-page sheet: what we simplified and added after the Hito 1 feedback, with the Law of UX behind each change
- **[Interface Evolution v1 → v2](assets/interface-evolution-es.png)**
  One-page sheet: what we took from the benchmark, what we changed and what we stopped asking for

### 8. Human-AI Interaction Documents

- **[AI Feature](docs/ai-feature.md)**
  Behaviour of the automated confirmations assistant, justified from the personas and the Customer Journey Map
- **[HAI Self-Audit](docs/hai-self-audit.md)**
  The 18 guidelines judged with evidence, the prioritization and the re-audit on version 4
- **[Error and Uncertainty Matrix](docs/error-matrix.md)**
  Five errors of the assistant, their cost and the designed response with its screen
- **[Autonomy Contract](docs/autonomy-contract.md)**
  Who decides each action of the assistant, by cost of the error and reversibility
- **[Heuristic and Accessibility Evaluation](docs/heuristic-and-accessibility-evaluation.md)**
  Nielsen's heuristics and WCAG 2.2 AA on the whole product, and the cross-evaluation by another group
- **[Evaluation Plan (Wizard of Oz)](docs/wizard-of-oz-plan.md)**
  How the assistant would be tested with older adults, a volunteer and a coordinator

### 9. AI Usage Log

- **[AI Usage Log](docs/ai-usage-log.md)**
  Declaration of AI assistance and the decisions the team made about it

### Secondary proto-persona

![UX Persona 4: Sofía Morales](./assets/ux-personas-4.png)

*Sofía Morales, 24, student volunteer.* "I have the whole Friday afternoon free to help, but in the WhatsApp group I get lost among so many messages and I don't know who needs which errand or what time to go."
