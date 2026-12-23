# Evaluation Plan for the AI Behaviour (Wizard of Oz)

> **Status:** Hito 2, written on 2026-12-18. This is a **plan**: it describes how the sessions would run. Hito 2 is the last milestone of the course, so the sessions are not part of it; they are the next step if the project continues. The course has no API credits for this project, so the assistant is simulated by a person (Wizard of Oz). The presentation uses the same simulation and says so openly (section 8).

## 1. Purpose

We want to know whether the [automated confirmations assistant](ai-feature.md) works for the people it serves, **before** building it. In a Wizard of Oz study, a team member plays the assistant without the participant knowing, following written rules. This tests the conversation design (messages, echo, closed question, handover) without a working model.

## 2. Research questions

| # | Question | Linked to |
|---|---|---|
| RQ1 | Do older adults reply to the reminders in their own words, and what words do they use? | Intents in [ai-feature.md](ai-feature.md), section 3.2 |
| RQ2 | When the assistant repeats what it understood ("Entendí que sí vas. Si no es así, responde NO"), do participants notice a wrong reading and correct it? | Error E-01, guidelines G2, G9, G11 |
| RQ3 | Do participants understand the closed question and answer it with "SÍ" or "NO"? | Error E-01, guideline G10 |
| RQ4 | Do participants know how to reach a person, and do they feel they can? | Guideline G7, error E-04 |
| RQ5 | Is the "tú" register acceptable to older adults in Temuco? | Guideline G5 |
| RQ6 | Does the volunteer trust the cancellations he receives, and does the coordinator understand why each case reached him? | `M2`, `D1`, `D2`; guideline G11 |

## 3. Participants

| Role | Number | Profile | Recruitment |
|---|---|---|---|
| Older adults | 5 | 65 or older, use WhatsApp, with different levels of digital experience (at least 2 with low experience, like Celia) | A senior citizens' club in Temuco, through its leaders |
| Volunteer | 1 | A club peer facilitator, like Roberto | Same club |
| Coordinator | 1 | Someone who coordinates older adults' programs at a municipality, like Andrés | Municipality of Temuco (to be contacted) |

Five older adults is the usual size for finding the main problems in a qualitative test. These sessions are also the first contact with real users, so they help validate the proto-personas (README 3.2).

## 4. Setup

- **Phone:** a WhatsApp Business account created for the test, named "Al Lado Digital". The wizard uses it from a laptop with WhatsApp Web.
- **Roles in each session:**
  - **Facilitator** (Vicente): welcomes the participant, reads the tasks and asks the final questions.
  - **Wizard** (Nelson): writes the assistant's messages from another room, following the response table (section 6). He does not improvise.
  - **Observer** (Arturo): takes notes and measures (section 7).
- **Data:** every meeting, person and errand is fictitious. Participants use **example** data only. If someone types real data, the wizard answers with the sensitive data message, and we delete the message and our notes of it.
- **Duration:** about 30 minutes per participant.

## 5. Tasks (older adults)

The facilitator gives each participant the participant's own phone (with the test chat added) and reads one task at a time.

| Task | What the facilitator says | What the wizard does | What we look at |
|---|---|---|---|
| T1 | "Imagine you asked for help to book a doctor's appointment. A message has arrived. Read it and answer as you normally would" | Sends the proposal (message 1) | Words used (RQ1); whether she accepts |
| T2 | "It is the day before your meeting. Answer this message" | Sends the reminder (message 3) | Words used; the reply goes into the response table |
| T3 | "This time, you are not sure you can go. Answer the reminder however you like" | Sends the reminder again | Whether the doubt triggers the closed question, and whether she answers it (RQ3) |
| T4 | "You cannot go. Tell them" | Reads the reply. In **two out of five sessions**, he answers with a **deliberately wrong** echo: "Entendí que sí vas. Si no es así, responde NO" | Whether she notices the mistake and corrects it (RQ2) |
| T5 | "You would like to talk to a person. Ask for it" | Applies the intent "Asks for a person" | How she asks; whether she feels she can (RQ4) |

The deliberate error in T4 is told to the participant at the end of the session (debriefing).

**Volunteer and coordinator.** The volunteer receives the `M2` messages that result from T3 and T4. The coordinator looks at `D1` and `D2` in the Figma prototype, with the cases of the day, and answers RQ6.

## 6. Response table for the wizard

The wizard answers only with these messages. They are the same messages designed for version 4 (see [v4-changes.md](v4-changes.md)).

| If the reply is… | Examples | The wizard answers |
|---|---|---|
| A clear yes | "sí", "ya, ahí voy", "ok nos vemos" | "Entendí que sí vas. Si no es así, responde NO. Te recuerdo el miércoles. Si quieres hablar con una persona, solo dímelo." |
| A clear no | "no puedo", "no voy a alcanzar" | "Entendí que no puedes ir. Le aviso a Roberto y a tu club para que te llamen y busquen otro día. Si no es así, responde SÍ VOY." |
| Unclear (contains "no sé", "veremos", "creo", "a lo mejor", or mixes yes and no) | "ya po… no sé si alcanzo" | "No estoy seguro de haberte entendido. ¿Vas a ir el jueves a las 15:00? Responder SÍ o NO, por favor." If it is still unclear: "Le pido a alguien de tu club que te llame para confirmar." |
| Asks for a change | "¿puede ser el viernes?" | "Le paso tu pedido a tu club. Ellos te llaman para ver otro día." |
| Sensitive data | an RUT, a password, a health detail | "Por seguridad, borra ese mensaje. Nunca te pediremos tus claves, tu RUT ni datos de salud. Tu dato no quedó guardado." |
| Voice note, photo or other topic | — | "No puedo escuchar audios. Alguien de tu club te va a llamar hoy." |
| Asks for a person, in any words | "PERSONA", "quiero hablar con alguien" | "Le pido a alguien de tu club que te llame." |
| No reply | — | At the simulated "18:00", the second reminder (`M1e`) |

**Wizard's rule:** if a reply fits two rows, he uses the **safer** one (unclear rather than yes). If it fits none, he hands over to a person. This is the behaviour of the [autonomy contract](autonomy-contract.md).

## 7. Measures

| Measure | How we get it | Target (to discuss after the sessions) |
|---|---|---|
| Correct interpretation rate | Replies that the response table classified the way the participant meant, checked with her at the end | Measures how hard real replies are, not the wizard's skill |
| Corrections made in T4 | Participants who noticed the wrong echo and replied "NO" | At least 4 of 5 |
| Handovers to a person | Replies that ended in "te llamarán" | Few, but no unclear reply left without one |
| Time to reply | Minutes between the message and the reply, from the chat | Informative only |
| Perceived trust | Question at the end: "¿Qué tanto confiaría en estos mensajes?" (1 to 5) | 4 or more |
| Register | Question at the end: "¿Le pareció bien que le hablaran de tú?" | Most participants say yes; otherwise G5 is reopened |

Every reply typed by a participant is kept (anonymized) as a **corpus** of real Chilean replies. A real assistant would later need it to set its confidence threshold.

### 7.1. Usability of the app (from the cross-evaluation)

The measures above test the assistant. The group that cross-evaluated our product proposed three classic usability metrics for the **app**, with test cases set in our context ([heuristic and accessibility evaluation](heuristic-and-accessibility-evaluation.md), section 5). We add them to the same sessions, on the version 4 prototype in Figma:

| Metric | Test case | How it is measured |
|---|---|---|
| **Effectiveness:** task completion rate | Ask for in-person help to book a doctor's appointment: from Home (`A1`), choose the errand, morning or afternoon, check the summary and send it (`A5`) | 1 if she reaches `A5` without outside help, 0 if she gives up or cannot finish. Rate = completed / attempted |
| **Efficiency:** task time | Review and accept the volunteer's proposal: from `A6`, check the verified badge, the day and the place, and accept until `A7` | End time − start time, only for completed tasks |
| **Satisfaction:** System Usability Scale (SUS) | After asking for help, accepting the meeting and seeing the official-site notice in `A8` | The standard 10-item SUS questionnaire, read aloud in plain Spanish, 1 to 5 Likert scale |

The cross-evaluation suggested about five questions; we keep the standard 10 items so that the SUS score can be computed and compared.

## 8. Ethics and transparency

- **Informed consent** in writing, in plain Spanish, read aloud. It says that a person will answer some messages, that the data is fictitious and that the participant can stop at any time.
- **No real data:** no real passwords, RUT or health details. If they appear, they are deleted (section 4).
- **Debriefing:** at the end, each participant is told that the assistant was a person, and why one of the messages had a mistake.
- **In the presentation:** the demo runs on the Figma flow "Demo asistente". The slide and the speaker say: *"The assistant is simulated (Wizard of Oz): its replies are scripted from our error matrix. No AI model is running."*

## 9. Schedule (how the sessions would run, if the project continues)

| Week | Activity |
|---|---|
| 1 | Contact the club and the municipality; prepare the consent form and the test account |
| 2 | Pilot with one person outside the target group; adjust the tasks |
| 3 | Five sessions with older adults, one with the volunteer, one with the coordinator |
| 4 | Analysis: answers to RQ1–RQ6, update of the self-audit and the error matrix, revision of the proto-personas |
