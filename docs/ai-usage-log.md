**AI Usage Log: To the Digital Side (Al Lado Digital)**  
**Milestone:** Hito 1, Main Interfaces, and Hito 2 (from entry AI-09)  
   
 **Maintained by:** Nelson Sandoval (UX/UI Designer), who consolidates the declarations of every member  
   
 **Last updated:** 2026-12-22  
***How to read this log.*** *Each entry says which AI tool was used, by whom, for what, what it produced and, most importantly,* ***what the team decided to do with the output and why***. *AI output is treated as a draft: nothing in this repository is accepted just because a tool generated it. The decisions can be traced to documents in this repository (benchmark, interface evolution sheet, navigation flow).*  
  
---  
**1. Declaration by member**  
  
|  |  |  |  |  
| - | - | - | - |  
| **Member** |  **Role** |  **AI tools used** |  **Artifacts where AI assisted** |  
| Vicente Contreras |  Project Manager |  Claude (Anthropic) |  Team-level entries AI-02 to AI-10 (shared project account); AI-13 and AI-14 |  
| Nelson Sandoval |  UX/UI Designer |  Claude (Anthropic) and Gemini (Google) |  AI-01 (Gemini, generic wireframe kit, not used as screens) and the team-level entries AI-02 to AI-10 (shared project account); AI-11, AI-12 and AI-15 (Claude Code) |  
| Arturo Rivas |  UX Researcher / Analyst |  Claude (Anthropic) |  Team-level entries AI-02 to AI-10 (shared project account) |  
  
   
The sessions with Claude were run from the team's shared project account, so entries AI-02 to AI-10 are declared at team level and are not split by member. Gemini was used for AI-01. AI-11, AI-12 and AI-15 were run by Nelson Sandoval with Claude Code. AI-13 and AI-14 were run by Vicente Contreras with Claude, with access to the team's Figma file and to the local copy of this repository; the decisions in them were taken by Vicente and the team.  
  
---  
**2. Entries**  
**AI-01 · Generic wireframe kit (start of Delivery 3)**  
  
|  |  |  
| - | - |  
| **Field** |  **Detail** |  
| **Date** |  The kit files are dated 2026-10-07 and were added to the project Drive on 2026-10-15 |  
| **Tool** |  Gemini (a Python script that generated SVG files) |  
| **Used by** |  Nelson Sandoval |  
| **What was asked** |  A starting kit of low-fidelity SVG wireframes. The files in the Drive folder are 18 mobile screens (360×640), web variants and a component sheet |  
| **What the AI produced** |  A generic app kit: splash, onboarding, login, feed, dashboard, search, list, detail, profile, settings, notifications, **chat**, **cart / checkout**, bottom sheet and states. Gray rectangles, no text and no brand |  
| **Decisions** |  **Not used as the project's screens.** The kit was a generic app and several of its patterns do not belong to our product. The final set (A1 to D2) has **no feed, no cart or checkout and no chat**: a one-tap call ("Hablar con una persona", A1m) replaces the chat so we do not recreate the confusion of WhatsApp groups that our personas complain about. The low-fidelity wireframes in this repository are the team's own work |  
| **Verification** |  The final screens were designed from the navigation flow and the benchmark, and every screen has real Spanish content. Their codes and names are listed in [`screen-names.md`](screen-names.md "screen-names.md") |  
  
   
**AI-02 · Project context document and UX plan for Delivery 3**  
  
|  |  |  
| - | - |  
| **Field** |  **Detail** |  
| **Date** |  2026-10-21 |  
| **Tool** |  Claude (Anthropic), from the team's project |  
| **Used by** |  Team (shared project account) |  
| **What was asked** |  To review the Drive folder "Proyecto UX" (Deliveries 1 and 2), consolidate the project in one document and propose a plan for the navigation flow and wireframes |  
| **What the AI produced** |  A consolidation of what had been delivered (Canvas, personas, benchmark, journey), a glossary of unified terms, and a **proposal**: an information architecture, three navigation flows, an inventory of 24 screens and a MoSCoW prioritization |  
| **Decisions** |  The team **did not adopt the proposal as it was**. The final design differs from it in three ways: (1) **Sign-up was left out of the wireframes** (the proposal had a three-step registration). The access method is still undecided and the core value we test does not depend on it (see the scope, section 4.1). (2) **Volunteers propose a meeting** from the requests of their own network, instead of the coordinator assigning them as the proposal said, so the coordinator's dashboard is a follow-up tool (D1, D2). (3) **20 screens instead of 24**, grouped into one main and two secondary flows, because the course asks for a bounded scope |  
| **Verification** |  The facts in the document were checked against the files in Drive. The proposals were labeled as proposals and not as findings. The final screen list was checked against [`screen-names.md`](screen-names.md "screen-names.md") |  
  
   
**AI-03 · Rubric transcription and compliance review**  
  
|  |  |  
| - | - |  
| **Field** |  **Detail** |  
| **Date** |  2026-11-04 |  
| **Tool** |  Claude (Anthropic) |  
| **Used by** |  Team (shared project account) |  
| **What was asked** |  To put the Hito 1 rubric in a Markdown file, review the Drive folders and the repository against it, and estimate the evaluation |  
| **What the AI produced** |  A rubric checklist, a gap analysis and a prioritized list: missing AI Usage Log, scope not delimited, four personas instead of three, placeholders left in the interfaces |  
| **Decisions** |  The team accepted the findings that matched the rubric text and acted on them (see AI-04). The score estimate is a planning aid only and is not claimed anywhere in the repository |  
| **Verification** |  The findings were compared with the rubric text, with the files in Drive and with a clone of this repository (every README link resolved to an existing file, except the link to this log, which did not exist yet) |  
  
   
**AI-04 · README restructuring**  
  
|  |  |  
| - | - |  
| **Field** |  **Detail** |  
| **Date** |  2026-11-04 |  
| **Tool** |  Claude (Anthropic) |  
| **Used by** |  Team (shared project account) |  
| **What was asked** |  To change the README so that it meets the rubric |  
| **What the AI produced** |  A draft of the new README sections: UX Elements table (1.3), scope definition with traceability (4.1), three personas (3.2), synthetic benchmark table and restrictions (3.3), the written interface evolution in English (7.2) |  
| **Decisions** |  (1) **Three personas** drive the design, to match the course requirement. The fourth (Sofía) has the same role as Roberto and moved to the Annex. (2) **One main and two secondary flows**, grouping the 20 existing screens without changing any wireframe. (3) The text says openly that the personas are proto-personas **not yet validated with interviews**. (4) The AI's wording about how the benchmark was done was **replaced** by the wording already in the repository, because the AI's version described a method that no project file confirms. (5) The note about placeholders in the high-fidelity screens was **kept** while the published PDF and PNGs still contained them |  
| **Verification** |  Screen counts (11 + 7 + 2 = 20), screen codes and Figma links were checked against [`screen-names.md` and the repository README. Every internal link was checked against the files in the repository (the link to this log was the only one pending)](screen-names.md "screen-names.md") |  
  
   
**AI-05 · Visual layout of the Strategy documents (Canvas, Personas, Benchmark, Journey Map)**  
  
|  |  |  
| - | - |  
| **Field** |  **Detail** |  
| **Date** |  Deliveries 1 and 2 (committed 2026-10-02 and 2026-10-09) |  
| **Tool** |  Claude (Anthropic) |  
| **Used by** |  Team (shared project account) |  
| **What was asked** |  To generate the visual design and layout of four documents: Value Proposition Canvas, UX Personas, Benchmark and Customer Journey Map |  
| **What the AI produced** |  The visual design and layout of those documents (in `assets/` and `docs/`: `value-proposition-canvas-en` / `value-proposition-canvas--en.pdf`, `ux-personas-1` to `ux-personas-4` / `ux-personas-en.pdf`, `benchmark-en`, and `customer-journey-v3-en` / `customer-journey-en.pdf`) |  
| **Decisions** |  The **content was the team's own**: the problem and customer analysis, the persona profiles, the benchmark observations and the journey stages. The AI was used only for the visual design, and the team published the layout it accepted. The benchmark screenshots are the team's own, taken on 2026-10-03 |  
| **Hito 1 feedback** |  The teacher noted that in Hito 1 AI could only assist the iteration of the HD interfaces, so one point was deducted in criterion R2 because of this entry. The team keeps the entry as it was declared |  
  
   
**AI-06 · Iteration of the high-fidelity interfaces (Delivery 3)**  
  
|  |  |  
| - | - |  
| **Field** |  **Detail** |  
| **Date** |  During Delivery 3 (October 2026) |  
| **Tool** |  Claude (Anthropic) |  
| **Used by** |  Team, with the Designer as owner of the HD interfaces (project roles) |  
| **What was asked** |  To help iterate the high-fidelity interfaces |  
| **What the AI produced** |  Three kinds of help: **(1)** layout and hierarchy proposals, **(2)** proposals for visual style and components, **(3)** a review of the screens against usability heuristics and accessibility. This is declared for the HD interfaces as a whole, not per screen |  
| **Decisions** |  The team **asked for several versions and chose among them**, and **accepted proposals with its own adjustments**. The final decisions are in section 4 |  
| **Verification** |  (1) Against the benchmark and the usability heuristics, recorded in the interface evolution sheet. (2) By walking through the Figma prototype, so that every arrow of the navigation flow matches a link. (3) By the Designer's visual review (contrast, sizes and consistency) |  
  
   
**AI-07 · Repository review, closure plan and drafting of this log**  
  
|  |  |  
| - | - |  
| **Field** |  **Detail** |  
| **Date** |  2026-11-15 and 2026-11-16 |  
| **Tool** |  Claude (Anthropic) |  
| **Used by** |  Team (shared project account) |  
| **What was asked** |  To review the repository against the rubric, prepare a closure plan and draft the final text of this log from the team's own declarations |  
| **What the AI produced** |  A checklist of gaps (missing log, placeholders in the HD screens, journey without associated interfaces) and the wording of this log |  
| **Decisions** |  The facts in this log (who used which tool, on which artifacts and what for) were **given by the team**; the AI only wrote them down, and where the team had not said, it left the detail out instead of guessing |  
  
   
**AI-08 · Cleaning the high-fidelity screens and closing the README gaps**  
  
|  |  |  
| - | - |  
| **Field** |  **Detail** |  
| **Date** |  2026-11-16 and 2026-11-17 |  
| **Tool** |  Claude (Anthropic), connected to the team's Figma file and Google Drive |  
| **Used by** |  Team (shared project account) |  
| **What was asked** |  To replace the placeholders in the high-fidelity screens, re-export them, and draft the README sections that the closure plan marked as missing |  
| **What the AI produced** |  **(1)** In the hi-fi Figma file, it replaced the 10 placeholder texts with the fictional values the team approved (club "Nuevo Amanecer", "Calle Ejemplo 1234, Temuco", "www.cesfam-ejemplo.cl/horas"). It also moved the bottom sheet of `A1m` 21 px down so that it reaches the bottom edge again after the text change. **(2)** It re-rendered the 10 screens that changed. It pasted them over the same positions in the three hi-fi PNG sheets, and replaced only those 10 pages in the hi-fi PDF (those pages are now images). The two "(Prototipo)" buttons were hidden only for the export and are visible again in Figma. **(3)** It drafted the English text of README 3.3 (initial exploration guide), 4.2 (journey stages and their interfaces), 5.1 (note on the volunteer lane) and 6.1 (description of the paper sketch and the table "paper sketch → wireframes") |  
| **Decisions** |  The team chose the fictional values and decided to keep the "(Prototipo)" buttons in Figma. It also chose to explain the placeholders of the low-fi screens in the README instead of editing that file. The paper sketch is Nelson's own work (drawn on 2026-09-30); its date was given by the team and the AI did not edit the image. The README texts only describe what the repository's own documents show; the reasons for the changes were not invented |  
| **Verification** |  No bracketed placeholder is left in the hi-fi Figma file, and the hi-fi PDF shows 0 matches (12 before). The three sheets and the changed PDF pages were checked visually. All anchors and file links in the README resolve. The changes were merged by the team in PR #3 |  
  
   
**AI-09 · Improvement plan after the Hito 1 feedback (Hito 2)**  
  
|  |  |  
| - | - |  
| **Field** |  **Detail** |  
| **Date** |  2026-12-15 |  
| **Tool** |  Claude (Anthropic), with read-only access to the team's Figma file and this repository |  
| **Used by** |  Team (shared project account) |  
| **What was asked** |  To make a plan that answers the teacher's Hito 1 feedback (simplify the screens for an older adult with little digital experience, design how she discovers the app and asks for help the first time, and use the automated confirmations as the AI feature), and to check it against the Laws of UX. **Without editing Figma** |  
| **What the AI produced** |  A plan document: the changes per screen, an entry flow with three ways in (phone, club, QR code), the automated confirmations with their limits, a table that links 21 Laws of UX to concrete changes, and an order of work. It read the Figma file and the repository; it changed nothing |  
| **Decisions** |  The team approved the plan and asked to apply it on a **new Figma page**, keeping the version 2 page unchanged (see AI-10). The plan's open questions (the AI rules for Hito 2, the list of laws used by the course, and the meaning of "internal and external confirmations") stay with the team |  
| **Verification** |  The screen problems in the plan were checked against the Figma screens (word and element counts by script) and against the teacher's written feedback |  
  
   
**AI-10 · Version 3 of the high-fidelity interfaces and documentation update (Hito 2)**  
  
|  |  |  
| - | - |  
| **Field** |  **Detail** |  
| **Date** |  2026-12-16 |  
| **Tool** |  Claude (Anthropic), connected to the team's Figma file |  
| **Used by** |  Team (shared project account) |  
| **What was asked** |  (1) To create a new page in the HD Figma file, based on *Wireframes v2* (now *pantallas v2*), and apply the changes in the plan (AI-09). (2) To change the sheet "Evolución v1 → v2" into "Evolución v2 → v3" and record the changes. (3) To update the Markdown files of this repository (README, `screen-names.md` and this log) |  
| **What the AI produced** |  **(1)** The page *Wireframes v3* (now *pantallas v3*): 12 simplified older-adult screens (`A8m` merged into `A8`), 4 new entry screens (`E0` to `E3`), 2 automated message screens (`M1`, `M2`), `D1` and `D2` with the assistant's activity, all built with the existing components, type and color variables. The page *Wireframes v2* (now *pantallas v2*) and the component sheet were not changed. **(2)** The sheet "Evolución v2 → v3" with 13 changes, their reason and the Law of UX behind each one. **(3)** The prototype links of v3 relinked to v3 screens (43 relinked, 13 added) and 5 flow starting points. **(4)** The English text of README 1.2, 1.3, 4.1, 4.2, 5.1, 6.1, 7.1, 7.2 and 9, a new version of `screen-names.md`, and entries AI-09 and AI-10 of this log |  
| **Decisions** |  Eight decisions (D1 to D8), one group for each request of the Hito 1 feedback: 6 kept or new, 1 kept from version 2, 1 rejected. They are listed in the decision trace right after this table. The team decided to keep version 2 on its own page for comparison |  
| **Verification** |  Words and tappable elements were counted by script on the v2 and v3 screens (838 → 446 words on the older adult's screens; 10 → 3 tappable elements on Home). Each changed screen was checked visually in Figma. No prototype link on the v3 page points to a v2 screen. **Not tested with users** |  
  
   
***AI-10 · Decision trace for version 3***  
Each decision answers one request of the teacher's Hito 1 feedback. The AI proposed the changes in the plan (AI-09). The team approved applying them on a new page and kept version 2 unchanged for comparison.  
**Feedback 1: "Simplify the screens for an older adult with little digital knowledge"**  
- **D1. Home reduced to one main action. KEPT** (accepted from the plan).  
  - *What:* `A1` now has only *Pedir ayuda*, a pending-errand card and *Llamar a una persona*. We removed the A– / A+ text control, the four shortcuts, the password notice and the bottom bar.  
  - *Why:* Celia (low digital level) had 10 tappable elements on Home and 6 decisions to ask for help. Fewer choices means less time and fewer errors (Hick's Law). The main action is now 88 px high, so it is easy to hit (Fitts's Law).  
  - *Check:* counted by script on v2 and v3: 10 → 3 tappable elements; 6 → 3 decisions.  
  - *Not validated:* whether Celia understands *Pedir ayuda* without help.  
- **D2. Request flow cut to the minimum, with defaults filled in by the system. KEPT.**  
  - *What:* `A2` has four options without descriptions. `A3` asks only "morning or afternoon", and the place comes pre-filled (her club). `A4` is a single summary with *Enviar pedido* and *Cambiar algo*. `A5` lost the status chip and the three steps.  
  - *Why:* the system takes on the complexity (place, days) instead of the user (Tesler's Law). Each screen asks for one thing (Miller's Law).  
  - *Check:* words on Celia's screens 838 → 446; flow walked in the prototype.  
  - *Not validated:* the club and days shown are example data.  
- **D3. Password rule kept and made more visible exactly where it matters. KEPT.**  
  - *What:* `A8` shows "Escribe tú tu clave. Roberto no la mira ni la anota." before the official site opens, with the "verified link" label. `A8m` was merged into `A8` (one screen less).  
  - *Why:* it is the core promise of the product (README 1.2). The warning now sits on the screen where the risk appears, not on Home. Merging `A8m` removes a step.  
  - *Check:* no v3 screen asks for or stores a password.  
**Feedback 2: "Design the entry flow (how the user discovers the app and asks for help the first time)"**  
- **D4. Three ways in, all through people she already trusts. NEW** (proposal accepted).  
  - *What:* a phone call, the printed club card (`E0`, with a QR code) and the QR code lead to a short welcome (`E1`), two data fields without a password (`E2`) and a confirmation call (`E3`).  
  - *Why:* the benchmark tools (Espacio Mayor, App Mayor) assume the person already has the app. Celia discovers services through her club and by phone, not in an app store (Jakob's Law: use what she already knows).  
  - *Check:* in the prototype the entry screens lead to Home (`E1` → `E2` → `E3` → `A1`), and "Entrada (primera vez)" is a flow starting point.  
  - *Not validated:* the number and the QR code are fictional; discovery was not tested with older adults.  
- **D5. "Llamar a una persona" present as the exit on every critical screen. KEPT from v2.**  
  - *What:* `A1`, `A1m` and `A8` keep a one-tap call. We did not add an in-app chat.  
  - *Why:* same reasoning as AI-01: a chat recreates the WhatsApp group confusion our personas describe.  
**Feedback 3: "Use the automation of internal and external confirmations as the base of the AI function"**  
- **D6. The AI works through WhatsApp messages, not through a new screen she must learn. NEW.**  
  - *What:* `M1` (to Celia) and `M2` (to Roberto): reminder, confirmation, rescheduling. Free replies such as "ya, ahí voy" or "no voy a alcanzar" are understood (Postel's Law: be tolerant with what she writes).  
  - *Why:* WhatsApp is the channel she already uses, so there is nothing new to learn (Jakob's Law). Here "external" means messages to the older adult and "internal" means messages to the volunteer and the coordinator. This is the team's assumption and is not confirmed with the teacher.  
- **D7. Hard limits for the AI, shown in the design. NEW.**  
  - *What:* the assistant never asks for passwords or health data, never closes a case and never changes a time without a person confirming. If Celia's reply is unclear, her status becomes "Requiere llamada" and the coordinator (`D1`, `D2`) sees it with a *Buscar otro día* button.  
  - *Why:* the project's trust is its main value, and a wrong automatic action on an older adult costs more than a slower one. The coordinator keeps the final decision.  
  - *Check:* the limits appear in the note under the coordination actions in `D2` and in `M1` ("Nunca te pediremos tus claves por aquí").  
- **D8. Volunteer screens (`B1` to `C2`) left unchanged. REJECTED** (change not applied).  
  - *Why:* the feedback targets the older adult. Roberto has an intermediate level, and changing his screens would blur which improvements answer which comment.  
**Open items.** None of the v3 figures were tested with older adults; a test with 3 to 5 users is planned. The course's own list of 20 laws was not available, so the 21 laws used come from Laws of UX. The AI rules for Hito 2 were not confirmed with the teacher.  
**AI-11 · Repository review, v3 exports and navigation flow v3 (Hito 2)**  
  
|  |  |  
| - | - |  
| **Field** |  **Detail** |  
| **Date** |  2026-12-16 |  
| **Tool** |  Claude Code (Anthropic), with read-only access to the team's Figma file |  
| **Used by** |  Nelson Sandoval |  
| **What was asked** |  (1) To check the README, `screen-names.md` and this log (drafted in AI-10) against the Figma file before the delivery. (2) To export the version 3 screens and build the image sheets and the PDF for the repository. (3) To draw the version 3 navigation flow from the version 2 diagram, which was an SVG. (4) To draft README section 1.4 (changes after the Hito 1 feedback) and to add the team's decision trace to AI-10 |  
| **What the AI produced** |  **(1)** A review with four corrections to the README: the coordinator gets an alert on the dashboard, not a WhatsApp message (1.2); if Celia calls, her club answers (5.1); the club registers her request in `E3`, not in `E0` or `E1` (4.1); the volunteer sheet of version 2 showed `C3` and `C4` in their version 2 form, so a version 3 sheet was needed (7.1). **(2)** Four image sheets of the v3 screens, the interface evolution v2 → v3 image and a 26-page PDF, first built from 1x screenshots and then rebuilt from a 2x PNG and vector PDF export of each frame, made with the Figma connector. **(3)** The navigation flow v3 (SVG, PNG and PDF), drawn by a script from the 56 prototype links on the page *Wireframes v3* (now *pantallas v3*). **(4)** The text of README 1.4, the update of README 5.1, and this entry. The AI-10 decision trace was written by the team; the AI only formatted it and corrected two checks so that they match the Figma file |  
| **Decisions** |  (1) The team accepted the four README corrections. (2) The team kept version 3 only in high fidelity; the low-fi wireframes stay as the Hito 1 skeleton (README 6.1). (3) The team asked for the navigation flow v3 to be based on the version 2 diagram (same lanes, colors and arrow types). The AI proposed a separate lane for the assistant's messages. (4) The team asked for the 1x images to be replaced with a 2x export and a vector PDF from Figma. (5) The team decided that the scope counts one main flow and two secondary flows: the first contact (`E0`–`E3`) is the start of the main flow, and the automated confirmations (`M1`, `M2`) are the base of the AI feature, not a separate flow |  
| **Verification** |  The volunteer screens `B1` to `C2` were compared pixel by pixel between v2 and v3 (identical). Every solid arrow of the navigation flow v3 was checked against the 56 links and the 5 flow starting points read from the Figma file. Every link in the README resolves to an existing file. The sheets, the PDF and the diagram were checked visually |  
  
   
  
**AI-12 · Wording change on the older adult's screens (Hito 2)**  
  
| **Field** | **Detail** |  
| - | - |  
| **Date** | 2026-12-16 |  
| **Tool** | Claude Code (Anthropic), with edit access to the team's Figma file and to the local copy of this repository |  
| **Used by** | Nelson Sandoval |  
| **What was asked** | To replace the word *pedido* on the older adult's screens, because it can be confused with an order in a shopping app, and to say before editing whether *solicitud* or another word was better. After the approval, to update the images, the PDF and the texts of this repository. Later, to record the change as a new row of the sheet "Evolución v2 → v3" and to update this entry |  
| **What the AI produced** | A proposal with the new texts and the change on the page *Wireframes v3* (now *pantallas v3*): `A4` ("¿Pedimos la ayuda?", button "Sí, pedir ayuda"), `A5` ("Listo, ya pediste ayuda"), `E3`, the status line of `C4` ("Enviado → Confirmado → Listo") and the two quotes on the sheet "Evolución v2 → v3". Then the new image sheets, the PDF, the README texts and this entry. Finally, a new row on the sheet "Evolución v2 → v3" (type *Modifica*, reason, laws and screens), the same row in the table of README 7.2, and the new export of the sheet (image and last page of the PDF) |  
| **Decisions** | (1) Nelson rejected *pedido* because it suggests a purchase. (2) Nelson accepted the AI's proposal to use *ayuda*, the word of the Home button, instead of *solicitud*, which sounds like paperwork for an older adult. (3) The volunteer and coordinator screens keep *solicitud*. (4) Nelson asked to record the change on the evolution sheet, not only in this log, so the sheet shows every change of version 3. (5) The AI proposed *mental model* and *Jakob's Law* as the laws behind the change, and Nelson accepted them |  
| **Verification** | The four changed screens were checked visually in Figma (no clipped or overflowing text). A version was saved in Figma before editing. The evolution sheet was checked visually after adding the row (14 rows, no clipped text). **Not tested with users** |  
  
**AI-13 · Hito 2 plan and the Human-AI documents**  
  
| **Field** | **Detail** |  
| - | - |  
| **Date** | 2026-12-17 and 2026-12-18 |  
| **Tool** | Claude (Anthropic), from the team's project |  
| **Used by** | Vicente Contreras |  
| **What was asked** | (1) To plan Hito 2 against the course rubric and the instructions for the HAI self-audit. (2) To draft, phase by phase, the Human-AI documents from this repository and the version 3 screens: `ai-feature.md`, `hai-self-audit.md`, `error-matrix.md`, `autonomy-contract.md`, `heuristic-and-accessibility-evaluation.md` and `wizard-of-oz-plan.md`. (3) To integrate them into the README (sections 1.3, 1.4, 7 and 8) |  
| **What the AI produced** | A phased plan with a gap diagnosis; drafts of the six documents, including a pre-assessment of the 18 guidelines with evidence from each screen, five candidate errors, a 13-action autonomy contract, ten heuristic findings and the evaluation plan; and the README sections |  
| **Decisions** | (1) **No deliverable was cut** when the presentation date (2026-12-23) was set; the plan was reorganized into five phases instead. (2) The AI's pre-assessment flagged the "tú" register as a possible G5 problem; Vicente **kept "tú" in the whole product**, assistant included, so the product speaks with one voice, and the question moved to the Wizard of Oz plan (RQ5). (3) Vicente **adopted the no-reply rule** proposed by the AI (10:00 reminder, 18:00 second reminder, alert at 09:00 on the day). (4) With no course API credits, the team chose a **Wizard of Oz demo in Figma** and a documented plan, which the rubric accepts. (5) Vicente reviewed the 18 judgments and **confirmed them** for the team before the version 4 changes. (6) A contrast failure reported by the AI was **rejected** after checking it: it had been measured on anti-aliased pixels of the PNG exports; the design colors pass (see A-01) |  
| **Verification** | Every judgment of the self-audit cites a screen and an element that were checked on the Figma screens. Contrast ratios were computed from the color variables of the Figma file. Internal links of the README were checked against the files of the repository. **Not tested with users** |  
  
**AI-13 · Decisions per artifact**  
  
Each Human-AI document drafted with the AI carries at least three decisions of the team. Decisions (1) to (6) above are assigned here to the document they belong to; the others are written in the documents themselves and were not recorded in this log before.  
  
| **Artifact** | **Decisions of the team** |  
| - | - |  
| `ai-feature.md` | (1) The team adopted the **no-reply rule** proposed by the AI (10:00 reminder, 18:00 second reminder, alert at 09:00 on the day). (2) **Silence never cancels a meeting**: only a person decides, because cancelling without a reply would leave the older adult without help she did not give up (section 3.4). (3) What the assistant does not understand (voice notes, photos, other topics) is **not interpreted**: the assistant says what it cannot do and her club calls her |  
| `hai-self-audit.md` | (1) The team reviewed and **confirmed the 18 judgments** before the version 4 changes; all three members took part. (2) G13 and G14 are **not applicable because of a written design decision**: the assistant does not personalize, so nobody is treated differently because of their history or their way of writing, and the decision itself can be audited. (3) The orange design notes **do not count as evidence**, because users do not see them; only the interface counts |  
| `error-matrix.md` | (1) A **1–4 cost scale seen from whoever suffers the error** (older adult, volunteer or coordinator), not from the system. (2) **Two candidate errors were left out**, with their reason: a reminder at the wrong time or to the wrong person comes from wrong meeting data, not from the AI's reading; medical or legal advice is prevented by the scope (no free chat). (3) **Priority follows the cost to the user**: E-03 and E-01 first, then E-02, then E-04 and E-05; this order drives step 5 of the self-audit |  
| `autonomy-contract.md` | (1) Action 7 (another day) stays as **Asks permission**: the volunteer proposes, the older adult accepts and the assistant only carries the messages. (2) The **G17 global control goes in `E2` and `D2`**; `A7` stays as it is, so its only question is still ClaveÚnica. (3) **Never does it** for cancelling because of silence (action 9) and for closing a case (action 10): only Celia's confirmation in `C3` closes a result, because nobody checks a case closed by mistake |  
| `heuristic-and-accessibility-evaluation.md` | (1) A contrast failure reported by the AI was **rejected** after checking it: it had been measured on anti-aliased pixels of the PNG exports (A-01). (2) **Four findings are not changed**, each with its reason: H-08 (out-of-scope tabs kept), H-06 (larger step labels would bring back the clutter the Hito 1 feedback asked us to remove), H-09 (pre-set days, Tesler's Law) and H-10 (municipal verification still undefined). (3) **Method:** two members inspected the whole version 3 product (25 screens) independently and then merged the findings, with one agreed severity from 0 to 4 per finding; the lack of a cross-evaluation is declared |  
| `wizard-of-oz-plan.md` | (1) With no course API credits, a **Wizard of Oz demo in Figma** and a documented plan; the sessions take place after Hito 2. (2) **One deliberate mistake**: in two of five sessions the wizard repeats a wrong reading, to measure whether participants notice and correct it (RQ2); each participant is told afterwards. (3) **Wizard's rule**: if a reply fits two rows, he uses the safer one (unclear rather than yes); if it fits none, he hands over to a person, as in the autonomy contract |  
| `v4-changes.md` | (1) The **"tú" register is kept** in the whole product, assistant included, so it speaks with one voice; it will be checked with RQ5. (2) **V4-17 was dropped** after checking that the design colors pass contrast everywhere (lowest 6.69:1). (3) The closed question says **"Responder SÍ o NO, por favor"** instead of "Responde SÍ o NO": the team changed it after trying the demo flow, because the first wording sounded too direct |  
  
---  
**AI-14 · Version 4 of the interfaces in Figma**  
  
| **Field** | **Detail** |  
| - | - |  
| **Date** | 2026-12-18 |  
| **Tool** | Claude (Anthropic), with edit access to the team's Figma file |  
| **Used by** | Vicente Contreras |  
| **What was asked** | To create the page *pantallas v4* without changing *pantallas v3*, apply the closed list of changes in `docs/v4-changes.md`, build the prototype flow *Demo asistente*, order the page like the first page of the file, and export the image sheets and the PDF of version 4 |  
| **What the AI produced** | A copy of the version 3 screens with the prototype relinked to the new page (112 links, 5 starting points); the text changes; six new frames (`M1b` to `M1f`, `D2m`) built from the existing chat bubbles and buttons; the flow *Demo asistente*; and the files `assets/wireframes-hi-fi-v4-*.png` and `docs/wireframes-hi-fi-v4-es.pdf` |  
| **Decisions** | (1) The new page is named *pantallas v4*, following the names of the existing pages. (2) After trying the demo, Vicente **changed the closed question** from "Responde SÍ o NO" to "Responder SÍ o NO, por favor", because the first wording sounded too direct. (3) Vicente asked to **order the page by rows**, as on the first page of the file (entry, older adult, assistant messages, volunteer, coordination). (4) The correction sheet `D2m` follows the team's existing pattern for sheets (`A1m`, `A6m`): a full screen with the background dimmed. (5) The confirmation after "Prefiero que me llamen" was **not drawn**, and this is declared as a remaining partial of G17 |  
| **Verification** | Each changed screen was checked visually (no clipped or overlapping text; `M1` was made taller and the action row of `D2` wraps after two issues were found). The prototype links were checked to point to the version 4 page. The prototype has **not yet been walked through on a phone** (the team did it on 2026-12-19; see V4-21 in `v4-changes.md`). **Not tested with users** |  
  
**AI-15 · Review of the Hito 2 repository and closing corrections**  
  
| **Field** | **Detail** |  
| - | - |  
| **Date** | 2026-12-18 |  
| **Tool** | Claude Code (Anthropic), with read access to the team's Figma file and edit access to the local copy of this repository |  
| **Used by** | Nelson Sandoval |  
| **What was asked** | To review the repository and the version 4 screens against the Hito 2 rubric, to make a plan of the corrections still needed, and to apply in this repository the ones the team approves |  
| **What the AI produced** | A review of the repository against each rubric criterion and a plan of corrections, kept outside this repository. In this repository, so far: the paragraph "Why there are no quick-reply buttons" in `ai-feature.md` (section 2.3), written from the team's decision; and the table "AI-13 · Decisions per artifact", which assigns at least three team decisions to each Human-AI document, taken from what the documents already say; the current names of the Figma pages, added as "(now *pantallas v…*)" in AI-10 to AI-12; a broken link to README 4.1 in section 4 of this log; and the reason, given by the team, for reading the volunteer's replies (`ai-feature.md`, section 3.2) and for leaving that reading out of the error matrix. Then, in a second phase approved by the team: the older adult answering "in her own words" is now marked as a team assumption to be checked with RQ1 (`ai-feature.md` 2.1, README 8.1); in Figma, the last assistant line of `M2` was changed to "Si quieres proponerle otro día, puedes hacerlo desde la app." (wording proposed by the AI), because the old line suggested that the assistant proposes dates, against action 7 of the autonomy contract, and the image sheet and the PDF were exported again (recorded in `v4-changes.md`); and three README fixes (the number of a section link in 1.4, the missing prototype link to the flow *Día del encuentro*, and the order of the demo path). Finally, the first reason in "Why there are no quick-reply buttons" was reworded to separate the two simulations: the Figma demo, where buttons could be drawn, and the Wizard of Oz sessions on WhatsApp, which can only send plain messages. Since Hito 2 is the last milestone of the course, the Wizard of Oz plan (status and section 9), `ai-feature.md` 2.3 and README 8.6 now describe the sessions as how they would run if the project continues, instead of as something scheduled after Hito 2. *This entry is updated as the corrections are applied* |  
| **Decisions** | (1) The team **kept version 4 without quick-reply buttons**, which it had considered on 2026-12-16, and asked to write the reason in `ai-feature.md`. (2) The team **confirmed** that all three members took part in the HAI self-audit and that two members ran the heuristic evaluation independently, as the documents say. (3) The team kept the "Used by" field of this log as it is for now. (4) The team checked the decisions proposed for each document in "AI-13 · Decisions per artifact" and confirmed that they had taken them but had not recorded them. (5) The team **confirmed the version 4 behaviour when the older adult cannot go**: the assistant tells the volunteer without asking her first, repeats what it understood ("Si no es así, responde SÍ VOY") and alerts the coordinator, who can correct the reading in `D2m` (autonomy contract, action 5). Asking first would add one more step for her and, if she did not answer, the volunteer would find out too late. (6) The team **accepted the version 4 decision that the assistant also reads the volunteer's free replies** in `M2`. At the team's request, the AI wrote the reason in `ai-feature.md` (section 3.2) and, in the error matrix, why a misread reply from the volunteer is not one of the errors: his replies only acknowledge a notice, and anything that could change a meeting stays with people. (7) Of three wordings proposed by the AI for the first reason against buttons, the team chose the one that separates the Figma demo from the Wizard of Oz sessions, so that the demo does not show something the sessions cannot test. (8) Instead of running a pilot before the delivery, the team kept the Wizard of Oz study as a plan and changed its wording from "after Hito 2" to "if the project continues", because there is no later milestone; the four-week schedule stays as the description of how the study would be done. Still open: whether the heuristic evaluation follows the course workshop's format (the workshop results have not been returned yet). *Closed on 2026-12-22: the cross-evaluation by another group, made in the course workshop and added in AI-16, follows that format and includes the teacher's note* |  
| **Verification** | The review checked every internal link of the README and of the documents, and the prototype links and flows on the Figma page *pantallas v4*. The reasons for not using buttons were checked against the Wizard of Oz plan (WhatsApp account, RQ1). A version was saved in Figma before changing `M2`; the new screen was checked visually, and only the changed line differs in the re-exported sheet. Internal links of the README and the documents were checked again. **Not tested with users** |  
  
---  
**AI-16 · Analysis of the cross-evaluation**  
  
| **Field** | **Detail** |  
| - | - |  
| **Date** | 2026-12-22 |  
| **Tool** | Claude (Anthropic), from the team's project |  
| **Used by** | Vicente Contreras |  
| **What was asked** | To analyze the heuristic cross-evaluation made by another group (Leonardo Castellón, Héctor Rosales, Cristóbal Ramos) and the teacher's note on it, and to integrate whatever is useful into the repository |  
| **What the AI produced** | Section 5 of `heuristic-and-accessibility-evaluation.md`: the 10 problems ordered by criticality with the averages rounded, each checked against version 4 (7 already fixed in version 3, 2 partly fixed, 1 open), and six more findings from the individual lists; section 7.1 of `wizard-of-oz-plan.md` with their three usability metrics; a row in README 1.4 and updates to README 8.5 and 8.6 |  
| **Decisions** | (1) Vicente asked to **integrate the cross-evaluation** into the repository before the delivery. (2) The AI noticed that the other group **evaluated version 2**, not version 3 or 4, because their findings mention `A8m`, the A– / A+ buttons and the bottom bar. **The team checked it** and decided to compare each problem against version 4 instead of copying it as a new problem. (3) **The team decided** to round the averages (**not truncate** them) and to order the problems by criticality, as the teacher asked the other group. (4) **The team kept** the SUS questionnaire at its **standard 10 items**, not the five questions the other group suggested, so that the score can be computed. (5) **The team decided** to record the open problems as next steps, without changing Figma the day before the delivery. (6) The "What we do" column was proposed by the AI; **the team reviewed and confirmed it on 2026-12-22** |  
| **Verification** | Each status was checked against the version 4 screens (the exported sheets and the Figma page *pantallas v4*). The criticality averages were recomputed from the three evaluators' tables. **Not tested with users** |  
  
---  
**3. Artifacts: where AI was used**  
  
|  |  |  |  |  
| - | - | - | - |  
| **Artifact** |  **Section** |  **AI used?** |  **Entry** |  
| Value Proposition Canvas |  3.1 |  Yes, visual layout only |  AI-05 |  
| UX Personas |  3.2 |  Yes, visual layout only |  AI-05 |  
| Benchmark (screenshots, texts and matrix) |  3.3 |  Yes, visual layout only. Screenshots and observations are the team's own |  AI-05 |  
| Customer Journey Map |  4.2 |  Yes, visual layout only |  AI-05 |  
| Navigation flow diagram |  5.1 |  No, the team's own work |    |  
| Navigation flow diagram v3 (SVG, PNG and PDF) |  5.1 |  **Yes**, drawn by script from the prototype links, based on the version 2 diagram |  AI-11 |  
| Hi-fi v3 image sheets and PDF (`assets/wireframes-hi-fi-v3-*`, `docs/wireframes-hi-fi-v3-es.pdf`) |  7.1 |  **Yes**, assembled from screenshots of the team's Figma file |  AI-11, AI-12 |  
| Paper sketch (`assets/low-fi-paper-sketch-1.jpg`) |  6.1 |  No, drawn by Nelson Sandoval. Its description in the README was drafted with the AI |  AI-08 (text only) |  
| Low-fi wireframes (20 screens) |  6.1 |  No, the team's own work. The generic kit from AI-01 was not used |  AI-01 (not used) |  
| **Hi-fi wireframes v2 (20 screens)** |  7.1 |  **Yes**, iteration of the HD interfaces; placeholder replacement and re-export |  AI-06, AI-08 |  
| **Hi-fi wireframes v3 (25 screens)** |  7.1 |  **Yes**, built in Figma with the AI from the plan in AI-09 |  AI-09, AI-10, AI-12 |  
| Interface evolution sheet v1 → v2 (image and PDF page) |  7.2 |  No, the team's own work |    |  
| Interface evolution sheet v2 → v3 (Figma) |  7.2 |  **Yes** |  AI-10, AI-12 |  
| Interface evolution text in the README |  7.2 |  Yes, English text drafted with the AI |  AI-04, AI-10 |  
| `docs/screen-names.md` |  5.1 |  Version 2: the team's own work. Version 3 update drafted with the AI |  AI-10 |  
| **Hi-fi wireframes v4 (31 screens), image sheets and PDF** |  7.1 |  **Yes**, built in Figma with the AI from the closed list of changes |  AI-14 |  
| Human-AI documents (`ai-feature.md`, `hai-self-audit.md`, `error-matrix.md`, `autonomy-contract.md`, `heuristic-and-accessibility-evaluation.md`, `wizard-of-oz-plan.md`, `v4-changes.md`) |  8 |  **Yes**, drafted with the AI; judgments confirmed by the team |  AI-13, AI-15, AI-16 |  
| README and this log |  1 to 10 |  Yes |  AI-02 to AI-04, AI-07 to AI-16 |  
  
   
  
---  
**4. Decision trace for the high-fidelity artifacts**  
*This section traces* ***version 2*** *(Hito 1). The decision trace for* ***version 3*** *is in entry AI-10 (decisions D1 to D8), and the changes are listed in README 7.2 ("What changed between version 2 and version 3").*  
**What the AI contributed (AI-06):** layout and hierarchy proposals, proposals for visual style and components, and a review against heuristics and accessibility.  
**What the team did with it (AI-06):** it asked for several versions and chose among them, and it accepted proposals with its own adjustments.  
**Criteria behind the decisions.** The decisions below can be checked against four things that are documented in this repository:  
1. **The password rule:** the older adult always types her own passwords (README, sections 1.2 and 7.1).  
2. **The benchmark:** each change cites a problem found in Espacio Mayor, App Mayor or ChileAtiende, or a pattern that works there (README 3.3 and the [interface evolution sheet).](../assets/interface-evolution-es.png "../assets/interface-evolution-es.png")  
3. **The personas:** a low digital level (Celia), an intermediate one (Roberto) and a coordinator on a desktop (Andrés) (README 3.2).  
4. **The scope:** one main flow and two secondary flows (README [4.1](../README.md#41-scope-definition)).  
**Decisions, by group of screens.** They are the ones recorded in the team's own [interface evolution sheet; this log does not attribute each one to the AI or to the team separately:](../assets/interface-evolution-es.png "../assets/interface-evolution-es.png")  
  
|  |  |  |  |  |  
| - | - | - | - | - |  
| **Screens** |  **What we kept** |  **What we changed or rejected** |  **Why (our judgment)** |  **How we checked it** |  
| **Older adult, A1 to A8m** |  Large shortcuts with icon and label, text-size control (A– / A+), a three-step request with a summary before sending, the reassurance about passwords on every sensitive screen |  Removed the "Continue" button on step 1 (one tap advances); pre-filled the place with the person's club and a "Change" option; reduced declining a proposal to a sheet with two actions and **removed the reasons form**; added a notice before leaving for the official site |  Fewer decisions and taps for a person with low digital skill (8 decisions down to 6); avoid leaving for an external site without warning, a problem we found in Espacio Mayor; clear actions with a visible "Close", as App Mayor does |  Compared each screen with the annotated benchmark screenshots and Nielsen's heuristics. Decisions and taps counted by the team on the v1 and v2 screens. Walked through the Figma prototype. **Not tested with users** |  
| **Volunteer, B1 to C2** |  Requests from the network, one-tap outcome, three-tab bottom bar |  The volunteer chooses among options **filtered by the older adult's availability**, instead of three lists (7 taps down to 4); the note on the result became **optional**; the volunteer no longer searches for or opens the official site: the older adult opens it herself |  ChileAtiende only offers available days and hours, which prevents errors; keeping the password rule means the older adult must be the one who opens the site and types her own passwords |  As above, plus a check of the navigation flow so that every tap has a matching link in the Figma prototype |  
| **Older adult after the meeting, C3 to C4** |  Confirmation by the older adult and the list of errands with status |  Added "Ask again" on resolved errands, which repeats the errand without choosing it again |  Espacio Mayor's favorites let people return quickly to what matters; errands are not daily, so repeating one should be easy |  Compared with the benchmark; not tested with users |  
| **Coordinator, D1 to D2** |  Dashboard sorted by waiting time and a case history that records who, what and when, never passwords or health data |  Added visible opening hours and an **alert for requests without a companion for more than 3 days**; shorter menus (no "Reports") |  App Mayor's closed service with no notice is a problem; Andrés needs to see who is waiting today (persona need) |  Compared with the persona's quote and the benchmark; not tested with users |  
| **Component sheet and visual style** |  Bottom bar with icon and label, large cards, step indicator |  **One** accent color (orange), used only for the main action and the active item; everything else neutral |  Color must mean the same thing on every screen; App Mayor uses the same red for unrelated actions (consistency and standards) |  Compared with the benchmark and reviewed visually by the Designer. **Still to validate with real users:** whether orange stands out for low vision, whether A– / A+ is understood without explanation, and whether the older adult recognizes the official sites by name |  
  
   
**What is still open.** None of the figures above has been tested with users (see README 7.2).  
