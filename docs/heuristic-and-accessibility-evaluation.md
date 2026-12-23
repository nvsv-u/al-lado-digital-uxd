# Heuristic and Accessibility Evaluation (whole product)

> **Status:** Hito 2. The team's evaluation (sections 1 to 4) evaluates version 3 of the screens; every finding is linked to a version 4 change or to a written reason for not changing it. Section 5 adds the **cross-evaluation** made by another group of the course on version 2, received on 2026-12-22, and checks each of its problems against version 4.

## 1. Scope and method

**What we evaluate.** The whole product in version 3 (Figma page *pantallas v3*), 25 screens:
- main flow: `E0`–`E3`, `A1`–`A8`, `C3`, `C4`;
- secondary flow 1: `B1`–`B3`, `C1`, `C2`;
- secondary flow 2: `D1`, `D2`;
- the assistant's messages: `M1`, `M2`.

**Heuristic evaluation.** We use Nielsen's 10 usability heuristics, as in the course workshop.
- Two members inspected the flows independently; we then merged the findings.
- We agreed on one severity per finding: 0 = not a problem, 1 = cosmetic, 2 = minor, 3 = major, 4 = catastrophic.
- Another group of the course also evaluated the product (cross-evaluation, section 5). They worked on version 2, the Hito 1 screens, independently from us.

**Accessibility review.** We checked the WCAG 2.2 level AA criteria that static screens can show: contrast of text and of interface components, use of color, target size, text alternatives and plain language.
- Contrast was **computed** from the color variables of the Figma file (`color/tinta`, `color/tenue`, `color/acento`, etc.) with the WCAG formula, not estimated by eye.

## 2. Heuristic findings

| ID | Screen | Heuristic | Finding | Severity |
|---|---|---|---|---|
| H-01 | `A7` vs `M1` | H4 Consistency and standards | `A7` says "Te llamaremos un día antes para recordarte" (a call), but the reminder arrives by WhatsApp in `M1` | 3 |
| H-04 | `M1` | H9 Help users recognize, diagnose and recover from errors | When the assistant misreads a reply, the message does not offer a way to correct it ("Perfecto, quedó confirmado") | 3 |
| H-02 | `A5` | H1 Visibility of system status | "Te avisaremos por llamada o WhatsApp" does not say which channel, or that the WhatsApp messages are automatic | 2 |
| H-03 | `M1` | H7 Flexibility and efficiency of use | "escribe PERSONA" asks for one exact word in capitals. "quiero hablar con alguien" has no designed answer | 2 |
| H-05 | `D1` | H1 Visibility of system status | The assistant's summary counts "1 sin respuesta", but no row in "Solicitudes activas" shows who it is or what to do | 2 |
| H-07 | `C3` | H1 Visibility of system status | "No, todavía no" has no next step on screen. Celia does not know whether someone will call her or whether she must ask again | 2 |
| H-08 | `B1`, `B3`, `C1` | H4 Consistency and standards | The tab "Mi perfil" looks active but opens nothing (it is out of scope). The same happens with "Solicitudes" and "Personas y verificación" in `D1` | 2 |
| H-06 | `A2`–`A4` | H6 Recognition rather than recall | The step labels ("1. Trámite", "2. Cuándo", "3. Revisar") are small next to the large titles. The orange progress bar carries the step instead | 1 |
| H-09 | `A3` | H3 User control and freedom | The days are already set ("Ya lo dejamos listo: esta semana (martes 20 o jueves 22)"). To ask for another week, Celia must go to `A4` and use "Cambiar algo" | 1 |
| H-10 | `A6`, `D2` | H10 Help and documentation | "Verificado por la municipalidad" does not say what was verified. Our scope already declares this as undefined (README 4.1) | 1 |

**What works.** These are kept in version 4:
- One main action per screen, in orange (H8).
- A way out on the day of the meeting: "Algo no parece seguro: llamar a coordinación" in `C1` and "Llamar a una persona" in `A8` (H3, H9).
- The disabled "Registrar cierre" in `D2`, with its reason written under it (H5).
- The status line "Enviado → Confirmado → Listo" in `C4` (H1).

## 3. Accessibility findings

| ID | Criterion (WCAG 2.2) | Screen | Finding | Result |
|---|---|---|---|---|
| A-01 | 1.4.3 Contrast (minimum): 4.5:1 for normal text | All | Ratios computed from the color variables of the Figma file. Every text color passes on every background: `color/tinta` `#1A1A1A` ≥ 15.5:1, `color/tinta-2` `#3A3A37` ≥ 10.2:1, `color/tenue` `#555550` = 7.5:1 on white, 6.69:1 on `#F2F2F0` and 6.71:1 on `#FDF0E7`; white on the orange button `#B54708` = 5.43:1; orange text on light orange = 4.86:1. **Correction:** a first measurement taken from the PNG exports showed failures (4.05:1), but those colors were anti-aliased pixels at the edge of small letters, not the design colors | Pass |
| A-02 | 1.4.11 Non-text contrast: 3:1 for borders of components | All | The card and field borders use `color/borde` `#8A8A86`: 3.47:1 on white, 3.09:1 on `#F2F2F0` and 3.10:1 on `#FDF0E7` | Pass |
| A-03 | 1.4.1 Use of color | `D1`, `D2` | States are told apart by text and by dashed vs. solid borders, not only by color | Pass |
| A-08 | 1.4.1 Use of color | `C4` | In "Enviado → Confirmado → Listo", the current step is marked **only by color** (orange) | **Fails** |
| A-04 | 2.5.8 Target size (minimum): 24×24 px | Mobile screens | Main and secondary buttons are full width and about 48 px high. Text links ("+ Agregar una nota (opcional)" in `C2`, and "Prefiero que me llamen", new in v4) have a line height of about 24 px | Pass; to keep in v4 |
| A-05 | 3.1.5 Reading level (AAA, used as a guide) | `A1`–`A8`, `M1` | Everyday words, one question per screen; 446 words on the older adult's screens | Pass |
| A-06 | 1.1.1 Non-text content | All | Every icon appears next to a text label (lock, shield, phone, clock, the icons of the errands). No icon carries meaning alone | Pass |
| A-07 | Equal access (no specific criterion) | `M1` | Voice notes are not understood, so people who cannot write easily get no answer | **Fails**; see error E-04 |

## 4. Changes for version 4

| Finding | Severity | Decision | Change |
|---|---|---|---|
| H-01 | 3 | Change | V4-02: `A7` says the reminder arrives by WhatsApp |
| H-04 | 3 | Change | V4-05, V4-06: echo of what the assistant understood, with a way to correct it |
| H-02 | 2 | Change | V4-01: `A5` names WhatsApp and says the messages are automatic |
| H-03 | 2 | Change | V4-05, V4-16: any wording reaches a person |
| H-05 | 2 | Change | V4-08: "Sin respuesta" row in `D1` |
| H-07 | 2 | Change | V4-19: `C3` tells Celia what happens after "No, todavía no" |
| H-08 | 2 | **Not changed** | The tabs stay so that the navigation looks the same as the finished product, as declared in README 4.1. We will say in the presentation that they are out of scope |
| H-06 | 1 | **Not changed** | The progress bar already shows the step, and the titles carry the question. Making the labels larger would add the clutter the Hito 1 feedback asked us to remove |
| H-09 | 1 | **Not changed** | Pre-set days are a deliberate v3 decision (Tesler's Law, README 7.2). "Cambiar algo" in `A4` covers the exception |
| H-10 | 1 | **Not changed** | Out of scope: what the municipality verifies is still undefined (README 4.1) |
| A-08 | — | Change | V4-18: the current step in `C4` is also marked in bold and with a dot |
| A-07 | — | Change | V4-14: an answer for voice notes that hands the case to a person |

## 5. Cross-evaluation by another group

**Who and what.** Leonardo Castellón, Héctor Rosales and Cristóbal Ramos evaluated *Al Lado Digital* with Nielsen's heuristics (course activity *Pruebas Heurísticas*, teacher Jaime Díaz). Each one made an individual list; together they merged it into 10 problems, rated each one by **criticality = severity (0–4) + frequency (0–4)**, averaged the three ratings and proposed solutions for the 5 most critical. They also proposed three usability metrics, which we added to the [evaluation plan](wizard-of-oz-plan.md), section 7.

**Which version.** They evaluated **version 2** (Hito 1): their findings mention screen `A8m`, the A– / A+ buttons, the bottom bar with *Ayuda*, the calendar and the small *Cambiar* links, which no longer exist since version 3. So we checked each problem against **version 4**, the current one.

### 5.1. Their 10 problems, by criticality

Criticality is the average of the three evaluators, **rounded** to one decimal (their document truncated it). ★ marks their top 5, the ones with a proposed solution.

| ID | Problem (their wording, summarized) | Heuristic | Criticality (avg) | Status in version 4 | What we do |
|---|---|---|---|---|---|
| 1 ★ | Inconsistent and duplicated back controls: *Volver*, *Anterior*, *Mi agenda*, *Volver al inicio*; two back controls in the request steps | Consistency and standards | 5.7 | **Partly fixed in v3.** The duplicated *Anterior* button was removed; every screen has one back control at the top left. The label still names the destination on two volunteer screens (*Mi agenda* in `C1`, *Inicio* in `C4`) | Kept: naming the destination tells the person where they go. Use one label, *Volver*, if the project continues |
| 3 ★ | *Cambiar* shown as a small underlined link instead of a button | Consistency and standards | 5.7 | **Fixed in v3.** `A4` has the secondary button *Cambiar algo* | — |
| 7 ★ | *Solicitud enviada* (`A5`) only offers *Volver al inicio*: the request cannot be seen, edited or cancelled | User control and freedom | 5.3 | **Open.** `A5` still has one action. The request does appear on Home (`A1`, *Lo que tienes pendiente*) and Celia can call a person from there, but there is no *Ver mi solicitud* or *Cancelar solicitud* | **Next step:** their solution, *Ver mi solicitud* and *Cancelar solicitud* with a confirmation, in `A5` |
| 10 ★ | *Hoy es tu encuentro* (`A8`) shows the in-person steps as a sequence with status (step 3 highlighted), as if the app knew the progress | Match between system and the real world | 5.3 | **Fixed in v3 for `A8`**, which no longer shows steps. The same pattern remains on the **volunteer's** screen `C1`, where step 3 (*Celia escribe su clave*) is highlighted in orange | Kept in `C1`: the highlight marks the most important step, not progress. Draw the three steps with the same style if the project continues |
| 8 ★ | `D2` shows the state *Encuentro confirmado* with the main button *Confirmar encuentro* | Visibility of system status | 5.0 | **Fixed in v3.** `D2` only shows the actions that match the state (*Buscar otro día*, *Reasignar*, *Corregir lo que entendió*, and *Registrar cierre* disabled until Celia confirms) | — |
| 6 | Past days only crossed out in gray; multi-day selection explained in small text (`A3`) | Visibility of system status | 4.7 | **Fixed in v3.** `A3` asks one question, morning or afternoon; days are pre-set | — |
| 2 | Redundant navigation: *Mis ayudas* as a card and a tab; *Ayuda* tab opens the same sheet as *Hablar con una persona* | Consistency and standards | 4.3 | **Fixed in v3.** The older adult's bottom bar was removed; Home has three actions | — |
| 4 | Dense notice before the official site (`A8m`) | Aesthetic and minimalist design | 4.0 | **Fixed in v3.** `A8m` was merged into `A8`: one card says which page opens and what it asks for | — |
| 9 | Labels shaped like buttons that cannot be tapped (*Cédula*, *Celular con batería*, *Tus claves*) in `A7` | Consistency and standards | 4.0 | **Fixed in v3.** `A7` says it in one line of text: "Lleva tu cédula y tu celular." | — |
| 5 | *A–* and *A+* buttons with no label (`A1`) | Recognition rather than recall | 3.7 | **Fixed in v3.** The buttons were removed: text is large by default | — |

**Result:** of their 10 problems, **7 were already fixed in version 3**, before we received the evaluation, 2 are partly fixed and 1 is open. Two independent evaluations reaching the same problems supports the version 3 simplification.

### 5.2. Other findings from their individual lists

These were not in their final 10, but they still apply to version 4.

| Finding | Evaluator | Status in version 4 | What we do |
|---|---|---|---|
| In `D1`, *Requiere seguimiento* looks the same as *Propuesta por aceptar*, although it is more urgent | Cristóbal Ramos | **Open.** Both use the solid outline style | Next step: give urgent states their own style (it also helps A-03, use of color) |
| *Algo no parece seguro: llamar a coordinación* is a small underlined link at the bottom of `C1` | Cristóbal Ramos | **Open** | Next step: make it a secondary button |
| *Reasignar: devolver a la lista* in `D2` is hard to undo and does not ask for confirmation | Héctor Rosales | **Open** | Next step: a confirmation step, consistent with the [autonomy contract](autonomy-contract.md) |
| Date and time formats change between screens ("Jue 22", "Jueves 22 de octubre, 15:00", "19 oct · 10:02") | Leonardo Castellón | **Partly.** The older adult's screens use the long format; the coordinator's history uses the short one | Kept on purpose for the coordinator's history, where space is short |
| No error or failure states are designed | Leonardo Castellón | **Partly fixed in v4** for the assistant (`M1b` to `M1e`, see the [error matrix](error-matrix.md)). App failures (no connection, the official site is down) are still not drawn | Next step |
| The font shows the zero with a slash in times and dates | Cristóbal Ramos | **Not changed** | The slashed zero is a feature of *Atkinson Hyperlegible*, chosen for low-vision readers so that 0 and O are not confused |

**Teacher's note on their work:** the process was complete and their top 5 was well chosen; the teacher asked them to order the problems by criticality and to round the averages. We applied both in table 5.1.
