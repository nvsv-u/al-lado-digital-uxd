# Error and Uncertainty Matrix: Automated Confirmations Assistant

> **Status:** Hito 2 (2026-12-18). The designed responses are drawn in Figma in version 4 (page *pantallas v4*). This matrix is linked to the [HAI self-audit](hai-self-audit.md) (step 5) and to the [autonomy contract](autonomy-contract.md).

The assistant reads free replies, so it **will** make mistakes. This matrix lists the errors we expect, what each one costs the person who suffers it, and the response we designed for it. Every response has its own screen or state in the prototype.

## Cost scale

| Cost | Meaning |
|---|---|
| **4 · Very high** | Harm that cannot be undone, such as exposed personal data |
| **3 · High** | A lost meeting or a lost trip: the errand is delayed and trust in the service drops |
| **2 · Medium** | Someone is left waiting or unsure, but a person can fix it the same day |
| **1 · Low** | Annoyance only: an extra message, an extra alert |

## Matrix

| ID | Error type | Concrete example | Who pays and what it costs | Designed response | Screen / state (v4) | HAI guidelines |
|---|---|---|---|---|---|---|
| **E-01** | False positive | Celia writes "ya po… no sé si alcanzo" and the assistant reads it as "sí, voy" | **3 · High.** Roberto travels to the club and Celia does not come. The errand is delayed and Roberto loses trust in the confirmations | (1) The assistant always **repeats what it understood**: "Entendí que sí vas. Si no es así, responde NO". (2) Replies with doubt words ("no sé", "veremos", "creo") go to the closed question: "¿Vas a ir? Responder SÍ o NO, por favor". (3) In `D2`, the coordinator can correct the reading: "Corregir lo que entendió" | `M1` · state *Confirms (echo)*; `M1` · state *Unclear*; `D2` · action *Correct the reading* | G2, G9, G10, G11 |
| **E-02** | False negative | Celia writes "mi hija me lleva otro día" and the assistant does not see a cancellation | **3 · High.** Roberto keeps the meeting and travels for nothing; Celia thinks she already cancelled | (1) A reply that is not a clear "yes" never counts as a confirmation: it goes to the closed question. (2) Every reply gets an echo, so Celia sees that her cancellation was not understood. (3) In `D2`, the coordinator marks the reading as wrong ("No entendió bien"), which also records feedback | `M1` · state *Unclear*; `D2` · action *Correct the reading* and *Mark as misunderstood* | G9, G11, G15 |
| **E-03** | Sensitive data | Celia sends her RUT, her ClaveÚnica or a health detail ("tengo control del corazón") | **4 · Very high.** Her data is exposed in a chat, which is exactly what the product promises to avoid | (1) The assistant does **not** store or forward the message. (2) It answers at once: "Por seguridad, borra ese mensaje. Nunca te pediremos tus claves ni datos de salud. Tu dato no quedó guardado". (3) `D2` records "dato sensible recibido y no guardado", **without the data** | `M1` · state *Sensitive data*; `D2` · history line | G1, G16 |
| **E-04** | Out of scope | Celia sends a voice note, a photo, or asks "¿a qué hora atiende el CESFAM?" | **2 · Medium.** She gets no answer and does not know whether her message arrived. People who prefer speaking to writing are served worse | (1) The assistant says what it cannot do: "No puedo escuchar audios. Te llamará alguien de tu club hoy". (2) The case goes to `D1` with the reason "Mensaje de voz". (3) The way to reach a person accepts any wording ("quiero hablar con alguien"), not only the word PERSONA | `M1` · state *Out of scope*; `D1` · alert row | G6, G7, G10 |
| **E-05** | Uncertainty: no reply | Celia does not answer the reminder | **2 · Medium.** Roberto does not know whether to go; the meeting may be lost | (1) Second reminder at 18:00 the day before. (2) At 09:00 on the day of the meeting, the row "Sin respuesta" appears in `D1` and the coordinator calls. (3) Silence **never** cancels a meeting (contract, action 9). (4) Celia can choose to be called instead of receiving WhatsApp messages | `M1` · state *Second reminder*; `D1` · status *Sin respuesta*; `E2` · option *Prefiero que me llamen* | G8, G17 |

## Errors considered and left out

| Candidate | Why it is not in the matrix |
|---|---|
| Reminder sent at the wrong time or to the wrong person | Possible, but it is caused by wrong data in the meeting (time or phone), not by the AI's reading of a reply. The meeting data is entered by the volunteer in `B2` and confirmed by the older adult in `A6`, and the reminder repeats it, so she can see the mistake. It belongs to the heuristic evaluation, not to the AI's error design |
| The assistant answers a question it should not (medical or legal advice) | Prevented by scope: there is no free chat (README 4.1). Any question goes to E-04 |
| The assistant misreads a reply from the volunteer | His replies in `M2` only acknowledge a notice ("ok, gracias"). Misreading one changes no meeting: a new day goes through `B2` and the older adult's acceptance (autonomy contract, action 7), and the assistant never changes a time or a place (action 8). See [ai-feature.md](ai-feature.md), section 3.2 |

## Link to the self-audit

The prioritization of the HAI findings (self-audit, step 5) groups the guidelines by these errors. The order of priority follows the cost to the user: E-03 and E-01 first, then E-02, then E-04 and E-05.
