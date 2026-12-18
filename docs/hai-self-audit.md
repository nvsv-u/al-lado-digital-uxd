# HAI Self-Audit: Automated Confirmations Assistant

> **Status:** Hito 2, complete. Steps 1 to 5 confirmed by the team; step 6 (re-audit) done on version 4 of the screens, Figma page *pantallas v4*.

We evaluate our own AI feature with the 18 Guidelines for Human-AI Interaction (Amershi et al., 2019), following the course's instructions for the self-audit.

## Judgment scale

Judgments follow an adaptation of the procedure in Amershi et al. (2019), which rated each example on a 5-point semantic differential. We use a categorical judgment per guideline (Meets, Partial, Does not meet, Not applicable), oriented to design decisions. Every Partial specifies what is met and what is not, and every Not applicable explains why the guideline is irrelevant to the audited feature.

## Step 1. What we audit

**Feature.** The automated confirmations assistant described in [ai-feature.md](ai-feature.md). It sends WhatsApp messages to the older adult and the volunteer, interprets their free replies and passes to the municipal coordinator anything it cannot handle. Its purpose is that meetings are not lost because of informal coordination.

**Screens audited.** These are the screens where the assistant acts or is announced, in the version 3 Figma page *pantallas v3*:

| Code | Screen | Why it is in the audit |
|---|---|---|
| `E2` | Name and phone | The phone number is where the assistant writes |
| `A5` | Request sent | Announces how she will be told |
| `A7` | Meeting confirmed | Announces the reminder |
| `M1` | Automated messages to Celia | The assistant's messages and her replies |
| `M2` | Automated messages to Roberto | The assistant's messages to the volunteer |
| `D1` | Coordination dashboard | The assistant's daily summary and its alerts |
| `D2` | Case detail | The history of what the assistant did |

**Out of the audit.** The rest of the product (`E0`, `E1`, `E3`, `A1`–`A4`, `A6`, `A6m`, `A8`, `B1`–`B3`, `C1`–`C4`) has no AI. It is evaluated with Nielsen's heuristics and the accessibility review in the [heuristic and accessibility evaluation](heuristic-and-accessibility-evaluation.md).

**Note on evidence.** The orange lines "Nota de diseño · la IA entendió…" in `M1` and `M2` are annotations for readers of the wireframes. Users never see them, so they are **not** used as evidence for any guideline.

## Step 2. Applicability filter

We went through the 18 guidelines before judging them. Two do not apply. Both come from a written design decision, so the decision itself can be audited.

| Guideline | Judgment | Why it is irrelevant to this feature |
|---|---|---|
| **G13** Learn from user behavior | Not applicable | **Design decision:** the assistant does not personalize. It applies the same rules to every person, so that nobody's replies are read differently because of their history or their way of writing. This supports G6 (mitigate social biases). It is recorded in [ai-feature.md](ai-feature.md), section 4 |
| **G14** Update and adapt cautiously | Not applicable | **Follows from the G13 decision:** the assistant does not adapt its behaviour to the user over time, so there is no adaptation that could disrupt what the user sees. New or changed capabilities (for example, understanding voice notes) are a separate matter and are judged under **G18** |

The other **16 guidelines apply**: G1–G12 and G15–G18.

## Steps 3 and 4. Inspection and judgments

All three members take part, because G5 and G6 need diverse evaluators. For each applicable guideline, we answer the inspection question on the screens listed, with screenshots in hand. The questions are adapted to our feature.

| Guideline | Inspection question for our feature | Screens to inspect |
|---|---|---|
| G1 Make clear what the system can do | Before the first message, does Celia know that an automated assistant will write to her, and what it can and cannot do? | `E2`, `A5`, `A7`, `M1` header |
| G2 Make clear how well the system can do what it can do | Does any message say that the assistant may have misunderstood her? | `M1` |
| G3 Time services based on context | Do the messages arrive at a sensible moment (time of day, distance from the meeting)? | `M1` (10:00 and 18:00 the day before), `M2` |
| G4 Show contextually relevant information | Does each message carry what is needed for that meeting: person, day, time, place, what to bring? | `M1`, `M2` |
| G5 Match relevant social norms | Are the tone, the "tú" register and the words right for a 74-year-old woman in Temuco? | `M1`, `M2` |
| G6 Mitigate social biases | Could someone be served worse: replies with spelling mistakes, Chilean slang, voice notes, people who cannot read well? | `M1`, `D1` |
| G7 Support efficient invocation | Is it easy to reach the assistant, or a person through it, when needed? | `M1` ("escribe PERSONA"), `A1m` |
| G8 Support efficient dismissal | Can she ignore a message at no cost? What happens if she does not reply? | `M1`, `D1` |
| G9 Support efficient correction | If the assistant misreads a reply, can Celia, Roberto or Andrés correct it with little effort? | `M1`, `M2`, `D2` |
| G10 Scope services when in doubt | When a reply is unclear, does the assistant ask or hand over instead of guessing? Is that state designed? | `M1`, `D1` |
| G11 Make clear why the system did what it did | Can each person see what the assistant understood and why it acted? | `M1`, `M2`, `D2` history |
| G12 Remember recent interactions | Does the assistant keep the context of the conversation, so nobody repeats themselves? | `M1`, `M2` |
| G15 Encourage granular feedback | Can anyone say that one specific reading or message was wrong? | `M1`, `D2` |
| G16 Convey the consequences of user actions | After a reply, is she told what will happen next because of it? | `M1`, `M2` |
| G17 Provide global controls | Can Celia choose calls instead of WhatsApp? Can the coordinator pause the assistant? | `E2`, `A7`, `D1` |
| G18 Notify users about changes | Is there a way to tell people when the assistant gains or changes a capability? | `M1`, `D1` |

### Audit table: version 3

Judgments on version 3 of the screens (Figma page *pantallas v3*). The last column is filled in step 6, after the version 4 changes.

**Summary:** 4 Meets (G3, G4, G5, G12), 6 Partial (G1, G6, G7, G8, G11, G16), 6 Does not meet (G2, G9, G10, G15, G17, G18) and 2 Not applicable (G13, G14).

| Guideline | Screen / flow | Judgment | Evidence | Linked error (matrix) | Design change and re-audit |
|---|---|---|---|---|---|
| G1 | `A5`, `A7`, `M1` | Partial | **Meets:** the header of `M1` says "Mensaje automático. Responde con tus palabras", and the reminder says "Nunca te pediremos tus claves por aquí". **Does not meet:** before the first message, no screen says that an automated assistant will write to her. `A5` says "Te avisaremos por llamada o WhatsApp", and `A7` says "Te llamaremos un día antes para recordarte", which contradicts the WhatsApp reminder in `M1` | E-03 | **V4-01, V4-02, V4-03:** `A5`, `A7` and `E2` now say that the messages arrive by WhatsApp and are automatic. **Re-audit: Partial → Meets** |
| G2 | `M1` | Does not meet | "Perfecto, quedó confirmado" (after "ya, ahí voy") and "Entendido. Le aviso a tu club…" (after "no voy a alcanzar") are presented as facts. Nothing tells Celia that the assistant may have misunderstood her | E-01 | **V4-05, V4-06:** every reading is repeated with a way out: "Entendí que sí vas. Si no es así, responde NO". **Re-audit: Does not meet → Meets** |
| G3 | `M1`, `M2` | Meets | The reminder arrives the day before the meeting ("Miércoles 21 de octubre" for a meeting on Thursday 22), in daytime. The assistant only writes about meetings already agreed; it does not interrupt in other moments | — | — |
| G4 | `M1`, `M2` | Meets | Each message carries what that meeting needs: person ("Roberto Pérez, de tu club"), day and time ("jueves 22 a las 15:00"), place ("club Nuevo Amanecer" in `M2`) and what to bring ("Lleva tu cédula y tu celular") | — | — |
| G5 | `M1`, `M2` | Meets | Short, cordial messages that greet her by name ("Hola, Celia") and use everyday words. The assistant uses "tú", the same register as every other screen of the product (`E1`–`C4`), so the product speaks with one voice. The register will be checked with older adults in the Wizard of Oz sessions | — | — |
| G6 | `M1`, `D1` | Partial | **Meets:** the assistant uses no personal history and applies the same rules to everyone (see G13). **Does not meet:** it only understands written text. People who send voice notes, or who write with spelling mistakes or Chilean slang, may be misread or left without an answer, and no response is designed for them | E-04 | **V4-14:** a voice note now gets an answer and a person (`M1d`). The assistant still understands only text, and we have not tested slang or spelling mistakes with users (planned in the [Wizard of Oz plan](wizard-of-oz-plan.md), RQ1). **Re-audit: Partial → Partial (declared)** |
| G7 | `M1` | Partial | **Meets:** the messages arrive on their own, so Celia never has to "open" the assistant. **Does not meet:** to reach a person she must write an exact word in capitals ("escribe PERSONA"). A natural request such as "quiero hablar con alguien" has no designed answer | E-04 | **V4-05, V4-16:** a person is reached in any words ("Si quieres hablar con una persona, solo dímelo"; `M1f` shows "quiero hablar con alguien"). **Re-audit: Partial → Meets** |
| G8 | `M1`, `D1` | Partial | **Meets:** Celia can ignore any message, and silence cancels nothing. **Does not meet:** what happens after silence is not designed. `D1` counts "1 sin respuesta" in the assistant's summary, but no row in "Solicitudes activas" shows who it is or what the coordinator should do | E-05 | **V4-08, V4-15:** second reminder at 18:00 (`M1e`) and a "Sin respuesta" row in `D1`. **Re-audit: Partial → Meets** |
| G9 | `M1`, `M2`, `D2` | Does not meet | If the assistant misreads a reply, neither Celia nor Roberto has a way to correct it, and `D2` offers "Buscar otro día", "Reasignar" and "Registrar cierre", but no action to correct what the assistant understood | E-01, E-02 | **V4-05, V4-06, V4-09:** Celia replies "NO" or "SÍ VOY" to the echo; the coordinator uses "Corregir lo que entendió" in `D2`, which opens `D2m`. **Re-audit: Does not meet → Meets** |
| G10 | `M1` | Does not meet | No state is designed for an unclear reply ("ya po… no sé si alcanzo"). The prototype only shows clear replies, so we cannot see the assistant ask or step back | E-01, E-04 | **V4-12:** `M1b` asks one closed question ("¿Vas a ir el jueves a las 15:00? Responder SÍ o NO, por favor.") and, if the doubt remains, hands the case to a person. **Re-audit: Does not meet → Meets** |
| G11 | `M1`, `M2`, `D2` | Partial | **Meets:** the history in `D2` explains the assistant's reading to the coordinator: "Celia respondió «no voy a alcanzar». El asistente lo entendió como «no puede ir» y avisó a Roberto". **Does not meet:** Celia and Roberto never see what the assistant understood. The lines "Nota de diseño · la IA entendió…" are annotations, not interface | E-01, E-02 | **V4-05, V4-06, V4-07, V4-11:** Celia sees what the assistant understood, Roberto sees Celia's own words in `M2`, and the `D2` history records the coordinator's check. **Re-audit: Partial → Meets** |
| G12 | `M1`, `M2` | Meets | The assistant keeps the thread of each meeting: Roberto's "ok, gracias" is read as an acknowledgement of the cancellation, and Celia does not have to repeat the day or the person in her replies | — | — |
| G13 | — | Not applicable | Design decision: no personalization (see step 2) | — | — |
| G14 | — | Not applicable | Follows from G13: no adaptation over time (see step 2) | — | — |
| G15 | `M1`, `D2` | Does not meet | Nobody can say that one specific message or reading was wrong. `D2` records the assistant's readings but offers no way to mark one as misunderstood | E-02 | **V4-09:** in `D2m` the coordinator can mark one specific reading as wrong ("Marcar que el asistente no entendió bien"). Celia and Roberto can correct a reading, but they cannot flag a bad message as such. **Re-audit: Does not meet → Partial (declared)** |
| G16 | `M1`, `M2` | Partial | **Meets:** after "no voy a alcanzar", Celia is told what happens next: "Le aviso a tu club para que te llamen y busquen otro día"; Roberto is told "No tienes que hacer nada". **Does not meet:** when Celia sends sensitive data, nothing tells her what happens to it (whether it is stored or seen by someone) | E-03 | **V4-13:** after sensitive data, `M1c` says "Tu dato no quedó guardado". **Re-audit: Partial → Meets** |
| G17 | `E2`, `D1` | Does not meet | There is no global control. Celia gives her phone in `E2` but cannot choose to be called instead of receiving WhatsApp messages, and the coordinator cannot pause the assistant for a person | E-05 | **V4-03, V4-10:** Celia can choose "Prefiero que me llamen" in `E2`, and the coordinator can pause the automated messages for her in `D2`. The confirmation Celia sees after choosing calls is not drawn. **Re-audit: Does not meet → Partial (declared)** |
| G18 | `M1`, `D1` | Does not meet | There is no way to tell Celia, Roberto or the coordinator that the assistant gained or changed a capability (for example, if it learns to understand voice notes) | — | **V4-16:** `M1f` announces a new capability to Celia, and `D1` shows the same note to the coordinator. **Re-audit: Does not meet → Meets** |

## Step 5. Prioritization

The failing guidelines are grouped by the error they enable, from the [error matrix](error-matrix.md). The priority comes from the cost to the user, not from the number of guidelines.

| Priority | Guidelines | Error they enable | Cost to the user | Change planned for version 4 |
|---|---|---|---|---|
| **1** | G1, G16 | **E-03.** Sensitive data in the chat with no designed answer, and no screen that announces the assistant | 4 · Very high: exposed data | `M1` state *Sensitive data*; `A5` and `A7` announce the assistant and the WhatsApp channel |
| **1** | G2, G9, G10, G11 | **E-01.** A doubtful reply read as "yes", presented as a fact and impossible to correct | 3 · High: lost meeting and lost trip | Echo of what it understood with "responde NO"; `M1` state *Unclear*; `D2` action *Correct the reading* |
| **2** | G9, G11, G15 | **E-02.** A cancellation not recognized, with no way to mark the reading as wrong | 3 · High | Same echo and *Unclear* state; `D2` action *Mark as misunderstood* |
| **3** | G6, G7, G10 | **E-04.** Voice notes and natural requests for a person have no answer | 2 · Medium | `M1` state *Out of scope*; any wording reaches a person; alert in `D1` |
| **3** | G8, G17 | **E-05.** Silence with no designed outcome, and no way to choose calls instead of messages | 2 · Medium | `M1` state *Second reminder*; `D1` status *Sin respuesta*; `E2` option *Prefiero que me llamen*; `D2` switch to pause the assistant for a person |
| **4** | G18 | Changes to the assistant are not announced | 1 · Low: less trust over time | `M1` message *Novedad*, and the same note in `D1` |

All six "Does not meet" and all six "Partial" judgments have a planned change. The full list of changes, with the Figma frames, is in [v4-changes.md](v4-changes.md).

## Step 6. Redesign and re-audit

The changes were made in Figma on the page *pantallas v4* (the page *pantallas v3* stays as it was) and are listed with their exact copy in [v4-changes.md](v4-changes.md). We inspected each changed screen again with the same inspection question as in step 3.

| Judgment | Version 3 | Version 4 |
|---|---|---|
| Meets | 4 (G3, G4, G5, G12) | **13** (G1, G2, G3, G4, G5, G7, G8, G9, G10, G11, G12, G16, G18) |
| Partial | 6 (G1, G6, G7, G8, G11, G16) | **3** (G6, G15, G17) |
| Does not meet | 6 (G2, G9, G10, G15, G17, G18) | **0** |
| Not applicable | 2 (G13, G14) | 2 (G13, G14) |

**Partials that remain (declared, not hidden):**

- **G6, social biases.** The assistant understands only text. Voice notes now reach a person (`M1d`), but whether Chilean slang and spelling mistakes are read correctly can only be known with real replies. This is RQ1 of the [Wizard of Oz plan](wizard-of-oz-plan.md).
- **G15, granular feedback.** Only the coordinator can mark a reading as wrong (`D2m`). Older adults correct a reading by replying, which fixes the case but does not tell us the assistant failed. We kept it this way so that Celia does not get one more instruction to learn.
- **G17, global controls.** The controls exist (`E2`, `D2`), but the screen Celia sees after choosing "Prefiero que me llamen" is not drawn.

## Reference

Amershi, S., Weld, D., Vorvoreanu, M., Fourney, A., Nushi, B., Collisson, P., Suh, J., Iqbal, S., Bennett, P. N., Inkpen, K., Teevan, J., Kikin-Gil, R., & Horvitz, E. (2019). Guidelines for Human-AI Interaction. In *Proceedings of the 2019 CHI Conference on Human Factors in Computing Systems (CHI '19)*. ACM. https://doi.org/10.1145/3290605.3300233
