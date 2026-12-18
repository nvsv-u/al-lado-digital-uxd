# Heuristic and Accessibility Evaluation (whole product)

> **Status:** Hito 2, closed on 2026-12-18. It evaluates version 3 of the screens. Every finding is linked to a version 4 change or to a written reason for not changing it (section 4).

## 1. Scope and method

**What we evaluate.** The whole product in version 3 (Figma page *pantallas v3*), 25 screens:
- main flow: `E0`–`E3`, `A1`–`A8`, `C3`, `C4`;
- secondary flow 1: `B1`–`B3`, `C1`, `C2`;
- secondary flow 2: `D1`, `D2`;
- the assistant's messages: `M1`, `M2`.

**Heuristic evaluation.** We use Nielsen's 10 usability heuristics, as in the course workshop.
- Two members inspected the flows independently; we then merged the findings.
- We agreed on one severity per finding: 0 = not a problem, 1 = cosmetic, 2 = minor, 3 = major, 4 = catastrophic.
- There was **no cross-evaluation** by another group, so this is the team's own evaluation.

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
