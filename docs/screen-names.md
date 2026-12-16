# Screen Names: English ↔ Spanish

The navigation flow uses English screen names. The wireframes in Figma are in Spanish, at our teaching assistant's request. This table matches both, using the screen code shared by the diagram and the Figma frames.

The current screens are **version 3** (Hito 2), on the Figma page *Wireframes v3*. The version 2 screens (Hito 1) are still on the page *Wireframes v2*. The "Version" column says in which versions each screen exists.

## Screens

### Entry · Celia, first contact (printed card and mobile)

| Code | Navigation flow (English) | Figma frame (Spanish) | Version |
|---|---|---|---|
| E0 | Printed card at the club | E0 · Tarjeta del club (impresa) | v3 (new) |
| E1 | Welcome | E1 · Bienvenida | v3 (new) |
| E2 | Name and phone | E2 · Tus datos | v3 (new) |
| E3 | We will call you | E3 · Te vamos a llamar | v3 (new) |

### Older adult · Celia (mobile)

| Code | Navigation flow (English) | Figma frame (Spanish) | Version |
|---|---|---|---|
| A1 | Home | A1 · Inicio | v2, v3 |
| A1m | Talk to a person | A1m · Hablar con una persona | v2, v3 |
| A2 | Choose the errand | A2 · Pedir ayuda 1/3 — Trámite | v2, v3 |
| A3 | Morning or afternoon (v2: choose days and time) | A3 · Pedir ayuda 2/3 — Cuándo | v2, v3 |
| A4 | Review and send | A4 · Pedir ayuda 3/3 — Revisar | v2, v3 |
| A5 | Request sent | A5 · Solicitud enviada | v2, v3 |
| A6 | Proposed meeting | A6 · Propuesta por aceptar | v2, v3 |
| A6m | Look for another day? (v2: look for someone else?) | A6m · No me acomoda | v2, v3 |
| A7 | Meeting confirmed | A7 · Encuentro confirmado | v2, v3 |
| A8 | Day of the meeting (in v3 it also announces the official site) | A8 · Hoy es tu encuentro | v2, v3 |
| A8m | Notice before the official site | A8m · Aviso: vas al sitio oficial | v2 only (merged into A8 in v3) |
| C3 | Celia confirms the result | C3 · Celia confirma el resultado | v2, v3 |
| C4 | My errands | C4 · Mis ayudas | v2, v3 |

### Volunteer · Roberto (mobile)

| Code | Navigation flow (English) | Figma frame (Spanish) | Version |
|---|---|---|---|
| B1 | Requests from the network | B1 · Solicitudes de la red | v2, v3 (unchanged) |
| B2 | Propose a meeting | B2 · Proponer encuentro | v2, v3 (unchanged) |
| B3 | My schedule | B3 · Mi agenda | v2, v3 (unchanged) |
| C1 | Meeting (volunteer) | C1 · Encuentro (voluntario) | v2, v3 (unchanged) |
| C2 | How did it go? | C2 · ¿Cómo resultó? (voluntario) | v2, v3 (unchanged) |

### Automated confirmations · WhatsApp messages

| Code | Navigation flow (English) | Figma frame (Spanish) | Version |
|---|---|---|---|
| M1 | Automated messages to Celia | M1 · Mensajes automáticos a Celia | v3 (new) |
| M2 | Automated messages to Roberto | M2 · Mensajes automáticos a Roberto | v3 (new) |

### Municipal coordinator · Andrés (desktop)

| Code | Navigation flow (English) | Figma frame (Spanish) | Version |
|---|---|---|---|
| D1 | Coordination dashboard | D1 · Panel de coordinación | v2, v3 |
| D2 | Case detail | D2 · Detalle del caso | v2, v3 |

## Elements outside the wireframes

| Navigation flow (English) | Spanish | Note |
|---|---|---|
| Sign-up / log in | Registro / inicio de sesión | v2: not wireframed. v3: replaced by the entry flow (name and phone, no password, `E2`) |
| Official site (e.g. CESFAM) | Sitio oficial (por ejemplo, CESFAM) | Opens outside the app |
| Phone call to the club or the coordinator | Llamada al club o a coordinación | Starts from `E0`, `A1m` or `A8`; happens outside the app |

## Navigation bars

| Role | English | Spanish (as shown on screen) | Opens |
|---|---|---|---|
| Older adult (v3) | No bottom bar. Home shows: Ask for help · pending errand · Call a person | Pedir ayuda · (pending errand card) · Llamar a una persona | A2 · C4 · A1m |
| Older adult (v2) | Home · My errands · Help | Inicio · Mis ayudas · Ayuda | A1 · C4 · A1m |
| Volunteer | Requests · My schedule · My profile | Solicitudes · Mi agenda · Mi perfil | B1 · B3 · not wireframed |
| Coordinator | Today · Requests · People and verification | Hoy · Solicitudes · Personas y verificación | D1 · not wireframed · not wireframed |

> Screens C3 and C4 belong to the older adult but follow the volunteer's report (C2), which is why they share the "C" code with the volunteer's meeting screens.
>
> Screens M1 and M2 are not app screens: they show the WhatsApp messages sent by the automated assistant. The small "Nota de diseño" labels in them explain how the assistant understood each reply and are not part of the message.
