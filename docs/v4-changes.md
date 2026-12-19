# Version 4 Changes: Closed List

> **Status:** Hito 2. List closed and **applied in Figma on 2026-12-18**, on the new page *pantallas v4* (the page *pantallas v3* was not changed). V4-17 was dropped after checking the design colors (see section 3). The page is ordered like the first page of the file: one row per flow, in the order entry, older adult, assistant messages, volunteer and coordination. The re-audit is in the [HAI self-audit](hai-self-audit.md), step 6, and README section 7.2 summarizes this list.

Every change comes from one of four sources:
- the [HAI self-audit](hai-self-audit.md) (guidelines G1–G18);
- the [error matrix](error-matrix.md) (errors E-01 to E-05);
- the [autonomy contract](autonomy-contract.md);
- the [heuristic and accessibility evaluation](heuristic-and-accessibility-evaluation.md) (findings H and A).

The interface text below is the exact Spanish copy to use. The app keeps the "tú" register everywhere.

## 1. Changes to existing screens

| ID | Screen | Change (exact copy) | Source | Priority |
|---|---|---|---|---|
| V4-01 | `A5` Request sent | Replace "Te avisaremos por llamada o WhatsApp cuando alguien de tu club pueda acompañarte" with: **"Te escribiremos por WhatsApp cuando alguien de tu club pueda acompañarte. Los mensajes son automáticos: puedes responder con tus palabras."** | G1, H-02 | 1 |
| V4-02 | `A7` Meeting confirmed | Replace "Te llamaremos un día antes para recordarte" with: **"Un día antes te escribiremos por WhatsApp para recordarte."** | G1, H-01 | 1 |
| V4-03 | `E2` Name and phone | Under the phone field, add: **"Aquí te llegarán los avisos por WhatsApp."** and a text link: **"Prefiero que me llamen"**. | G17, E-05, contract 13 | 3 |
| V4-04 | `M1` header | Keep "Mensaje automático. Responde con tus palabras." | — | — |
| V4-05 | `M1` · after a clear "yes" | Replace "Perfecto, quedó confirmado. Te recuerdo el miércoles. Si quieres hablar con una persona, escribe PERSONA." with: **"Entendí que sí vas. Si no es así, responde NO. Te recuerdo el miércoles. Si quieres hablar con una persona, solo dímelo."** | G2, G11, G7, E-01, H-03, H-04 | 1 |
| V4-06 | `M1` · after "no voy a alcanzar" | Replace "Entendido. Le aviso a tu club para que te llamen y busquen otro día." with: **"Entendí que no puedes ir. Le aviso a Roberto y a tu club para que te llamen y busquen otro día. Si no es así, responde SÍ VOY."** | G2, G11, G16, E-02 | 1 |
| V4-07 | `M2` · cancellation | Keep the text. Add one line so Roberto knows what the assistant understood: **"Celia escribió: «no voy a alcanzar»."** | G11, E-02 | 2 |
| V4-08 | `D1` Dashboard | (a) New row in "Solicitudes activas": **Rosa P. · Pedir hora médica · Roberto Pérez · Sin respuesta**, with "Ver caso". (b) The alert banner keeps its text. (c) Assistant summary: change "1 sin respuesta" so it matches the row | G8, E-05, H-05 | 3 |
| V4-09 | `D2` Case detail + new frame `D2m` | In "Acciones de coordinación", add a secondary button **"Corregir lo que entendió"**. It opens `D2m`, a sheet over the dimmed case (same pattern as `A1m` and `A6m`): **"¿Qué quiso decir Celia?"** with **"Sí va"** / **"No puede ir"** / **"Pide otro día"**, and a check **"Marcar que el asistente no entendió bien"** | G9, G15, E-01, E-02 | 1 |
| V4-10 | `D2` Case detail | Under "Personas", next to Celia: a switch **"Mensajes automáticos: activos"** / **"pausados, la llamamos"** | G17, contract 13 | 3 |
| V4-11 | `D2` History | Add the line for the coordinator's check: **"21 oct · 10:20 · Andrés revisó lo que entendió el asistente y lo confirmó: «no puede ir»"**, labelled **"Corrección del coordinador"** | G9, G11 | 1 |

## 2. New states of the assistant (new frames)

They go on *pantallas v4* next to `M1`, with the same chat layout.

| ID | New frame | Conversation (exact copy) | Source | Priority |
|---|---|---|---|---|
| V4-12 | `M1b` · Unclear | Celia: **"ya po… no sé si alcanzo"** → Assistant: **"No estoy seguro de haberte entendido. ¿Vas a ir el jueves a las 15:00? Responder SÍ o NO, por favor."** → (no clear answer) → Assistant: **"Le pido a alguien de tu club que te llame para confirmar."** | G10, E-01, E-02 | 1 |
| V4-13 | `M1c` · Sensitive data | Celia sends: **"mi rut es 12.345.678-9"** (example data) → Assistant: **"Por seguridad, borra ese mensaje. Nunca te pediremos tus claves, tu RUT ni datos de salud. Tu dato no quedó guardado."** | G16, G1, E-03 | 1 |
| V4-14 | `M1d` · Voice note or out of scope | Celia sends a voice note (audio bubble) → Assistant: **"No puedo escuchar audios. Alguien de tu club te va a llamar hoy."** | G6, G10, E-04 | 3 |
| V4-15 | `M1e` · Second reminder | 18:00 the day before, after no reply: **"Hola, Celia. ¿Vas a ir mañana a las 15:00 con Roberto? Responder SÍ o NO, por favor. Si no respondes, alguien de tu club te llamará."** | G8, E-05 | 3 |
| V4-16 | `M1f` · News | **"Novedad: ahora puedes pedir hablar con una persona con tus palabras, por ejemplo «quiero hablar con alguien»."** And in `D1`, under the assistant's summary: **"Novedad del asistente: entiende pedidos de hablar con una persona escritos de cualquier forma."** | G18 | 4 |

The closed question says **"Responder SÍ o NO, por favor"** instead of "Responde SÍ o NO". The team changed it on 2026-12-18, after trying the demo flow, because the first wording sounded too direct.

After the list was closed, on 2026-12-19, the last assistant line in `M2` was changed from "Cuando haya un día nuevo, te pregunto si te sirve" to **"Si quieres proponerle otro día, puedes hacerlo desde la app."** The old line could be read as the assistant proposing dates, which the [autonomy contract](autonomy-contract.md) does not allow (action 7: the volunteer proposes the new day). The image sheet and the PDF were exported again.

`M1` was made taller (955 px instead of 844 px), like a long screenshot of the chat, because the longer version 4 messages no longer fit.

The orange lines "Nota de diseño · la IA entendió…" stay in `M1`, `M2` and the new frames, for readers of the wireframes. They are not part of the interface.

## 3. Accessibility and heuristic fixes

| ID | Where | Change | Source | Priority |
|---|---|---|---|---|
| ~~V4-17~~ | — | **Dropped.** The design colors pass contrast everywhere: the lightest text color, `color/tenue` `#555550`, reaches 6.69:1 on `#F2F2F0` and 6.71:1 on `#FDF0E7`. The failing values measured earlier came from anti-aliased pixels in the PNG exports, not from the design (see A-01 in the [evaluation](heuristic-and-accessibility-evaluation.md)) | A-01 | — |
| V4-18 | `C4` status line "Enviado → Confirmado → Listo" | Mark the current step also in **bold** and with a dot before it ("● Confirmado"), not only in orange | A-08 | 2 |
| V4-19 | `C3` Celia confirms | Under the two buttons, add: **"Si eliges «No, todavía no», tu club te llamará para ver qué falta."** | H-07 | 2 |

## 4. Prototype

| ID | Change | Source |
|---|---|---|
| V4-20 | New prototype flow **"Demo asistente"**: `M1` → `M1b` → `M1c` → `M1d` → `M1e` → `M1f` → `D1` → `D2` → `D2m`, with a "(Prototipo)" link at the bottom of each message screen that moves to the next case. It is the flow shown in the presentation (Wizard of Oz) | Presentation, [Wizard of Oz plan](wizard-of-oz-plan.md) |
| V4-21 | Relink the existing flows to the v4 screens (done: 112 links and 5 starting points moved to *pantallas v4*) and test the whole prototype on a phone (**done on 2026-12-19**: the team walked through the six flows, including *Demo asistente*, on a phone) | Rubric: "navegación completa en dispositivo" |

## 5. What is not changed, and why

| Item | Decision |
|---|---|
| "tú" register | Kept in the whole product, assistant included, so the product speaks with one voice (G5: Meets). To be checked in the Wizard of Oz sessions |
| Volunteer screens `B1`–`C2` | Not changed: they have no AI. The findings against them (H-08, the out-of-scope tabs) are kept on purpose; see the [evaluation](heuristic-and-accessibility-evaluation.md), section 4 |
| Gray borders `#8A8A86` | Not changed: they reach 3.47:1, above the 3:1 required for component borders (A-02) |
| Step labels in `A2`–`A4`, pre-set days in `A3`, "Verificado por la municipalidad" | Not changed; reasons in the [evaluation](heuristic-and-accessibility-evaluation.md), section 4 (H-06, H-09, H-10) |
| Understanding voice notes | Not added. It would need speech recognition, which we cannot simulate honestly. The designed answer (V4-14) hands the case to a person |
