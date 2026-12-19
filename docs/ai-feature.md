# AI Feature: Automated Confirmations Assistant

> **Status:** Hito 2 (2026-12-18). Summarized in README section 8.1.
> The assistant's behaviour is **simulated (Wizard of Oz)** in the prototype and in the presentation. No language model runs in this project.

## 1. What the feature does

The assistant sends **WhatsApp messages** about each meeting:
- to the older adult (*external* confirmations, screen `M1`);
- to the volunteer (*internal* confirmations, screen `M2`).

It reads the **free replies** people write, such as "ya, ahí voy" or "no voy a alcanzar", and turns each reply into one of a few intents. When the intent is clear, it does what the [autonomy contract](autonomy-contract.md) allows for that intent. When it is not clear, it asks one closed question. If the reply is still unclear, it **passes the case to a person**: the municipal coordinator sees an alert on the dashboard (`D1`) and the full trace in the case history (`D2`).

The assistant does **one job only**: confirming and reminding meetings that people already agreed on. It is not a chat. It never asks for passwords or health data, and it never changes a time, a place or a case status without a person's confirmation.

This feature follows the teacher's feedback on Hito 1: *use the automation of internal and external confirmations as the base of the AI feature*. Our reading of "external" and "internal" is the team's assumption (see README section 1.4).

## 2. Why it is needed: personas and Customer Journey Map

### 2.1. From the personas

| Persona | Need stated in the persona | What the assistant does for them |
|---|---|---|
| **Celia Márquez**, 74, low digital level | Not depending on her children; knowing that the errand will really happen | She gets the reminder on WhatsApp, an app she already uses, and can answer in her own words, with no menu to learn. *That she will answer this way is a team assumption: the persona only states a low digital level and basic use of her phone. It is research question RQ1 of the [evaluation plan](wizard-of-oz-plan.md).* If she cannot go, one message is enough: "no voy a alcanzar" |
| **Roberto Pérez**, 67, volunteer | "An ordered, simple way to know whom to help and when" | He finds out whether Celia is coming **before** he leaves home. If she cancels, he is told and has nothing to do (`M2`: "No tienes que hacer nada") |
| **Andrés Rivera**, 40, municipal coordinator | "I can't rely on volunteers' good memory. I need to see on a screen how many seniors are waiting for help today" | He stops chasing every confirmation by phone and only handles the **exceptions**: cancellations, unclear replies and people who do not answer (`D1`) |

> The personas are proto-personas based on team assumptions. The needs above are taken from them and **have not been validated with users** (README 3.2).

### 2.2. From the Customer Journey Map

The feature improves the **Delivery & Use** stage of Celia's journey, between accepting a meeting (`A6`) and the meeting itself (`A8`).

| Stage | What happens today without the assistant | What changes with the assistant |
|---|---|---|
| Delivery & Use | The reminder depends on someone remembering to call. If Celia cannot go, she has to find out whom to tell. Roberto may travel to the club for nothing. This is the **"informal coordination that gets lost"** pain from the Value Proposition Canvas | Celia gets the reminder and replies in her own words. Roberto is told at once. The coordinator receives only what needs a person |
| Loyalty & Advocacy | Nobody knows whether the meeting took place | The case history (`D2`) records every message and every reading the assistant made. Combined with `C3`, this closes the **uncertainty** gap |

### 2.3. Why AI, and not a fixed rule or a person

| Option | Reply that Celia must write | What works | What fails |
|---|---|---|---|
| Scheduled reminder with fixed answers ("Responde 1 para sí, 2 para no") | "1" or "2" | Simple, predictable | Celia answers "ya po, ahí estaré" or "mi hija me lleva otro día". A fixed rule does not understand that, and the reply is lost: the same problem as today's WhatsApp groups |
| A person calls every older adult | — | Warm and flexible | Does not scale: on our example day, `D1` shows 12 reminders to send. It is the dependency on someone's memory that Andrés wants to remove |
| **AI assistant (our choice)** | Her own words | Understands free replies in Chilean Spanish and hands over to a person only what it cannot understand | Can misunderstand a reply. That is why the [error matrix](error-matrix.md), the autonomy contract and the [HAI self-audit](hai-self-audit.md) exist |

**Why there are no quick-reply buttons.** On 2026-12-16 the team considered adding WhatsApp quick-reply buttons ("Sí, voy", "No puedo ir", "Hablar con una persona") as the main way to answer. On 2026-12-18 the team decided to keep version 4 without them, for three reasons:
- Buttons could be drawn in the Figma demo, but the Wizard of Oz sessions, where real replies would be collected, are typed by hand from a WhatsApp account that can only send plain messages (interactive buttons need the WhatsApp Business Platform API). Showing buttons in the demo that we cannot test in the sessions would make the demo promise something we cannot check.
- When the assistant is unsure, the closed question ("Responder SÍ o NO, por favor") already gives a short, predictable answer, without a new element to learn.
- What we need to learn first is how older adults answer in their own words (RQ1 of the [evaluation plan](wizard-of-oz-plan.md)). Buttons would hide that.

The decision would be reviewed after the Wizard of Oz sessions, if the project continues.

AI is the right medium because the hard part of the task is **understanding a free reply**. The decision that follows (confirm, warn the volunteer, hand over) stays simple and is limited by the autonomy contract.

## 3. Behaviour specification

### 3.1. Messages the assistant sends

| # | Message | To | When | Screen |
|---|---|---|---|---|
| 1 | Proposal: person, day, time and place. "¿Te sirve?" | Older adult | When a volunteer proposes a meeting (`B2`) | `M1` |
| 2 | Confirmation of what it understood | Older adult | After each clear reply | `M1` |
| 3 | Reminder the day before: time, person, what to bring, "Nunca te pediremos tus claves por aquí" | Older adult | **10:00 the day before** | `M1` |
| 4 | Second reminder | Older adult | **18:00 the day before**, only if there was no reply | `M1` |
| 5 | Accepted proposal | Volunteer | When the older adult accepts | `M2` |
| 6 | Cancellation: "Coordinación la llamará para buscar otro día. No tienes que hacer nada" | Volunteer | When the older adult cannot go | `M2` |
| 7 | Alert for a person | Coordinator (dashboard) | Cancellation, unclear reply after the closed question, sensitive data, or no reply at **09:00 on the day of the meeting** | `D1`, `D2` |

The app and the assistant use **"tú"**, the same register as every other screen of the product. This is to be checked in the Wizard of Oz sessions (see the [evaluation plan](wizard-of-oz-plan.md)).

### 3.2. Intents it recognizes

| Intent | Example replies (Spanish, as written by users) | What the assistant does | Autonomy level |
|---|---|---|---|
| **Confirms** | "ya, ahí voy", "sí", "ya po", "ok nos vemos" | Records the confirmation and says what it understood | Does it and notifies |
| **Cannot go** | "no voy a alcanzar", "no puedo", "me enfermé" | Tells the volunteer and creates an alert for the coordinator | Does it and notifies |
| **Asks for a change** | "¿y si es el viernes?", "¿puede ser más tarde?" | Does **not** change anything. Passes the request to the coordinator | Asks permission (of the people involved, through the coordinator) |
| **Unclear** | "ya po… no sé si alcanzo", "veremos" | Asks one closed question: "¿Vas a ir? Responder SÍ o NO, por favor" | Does it alone (asking is safe) |
| **Out of scope** | A voice note, a photo, a question about something else | Says what it cannot do and that her club will call her; passes the case to the coordinator | Does it and notifies |
| **Sensitive data** | An ID number (RUT), a password, a health detail | Does not store it. Asks her to delete the message and repeats "Nunca te pediremos tus claves". Creates an alert **without** the data | Does it and notifies |
| **Asks for a person** | "PERSONA", "quiero hablar con alguien" | Passes the case to the coordinator, who calls her | Does it alone |

**Replies from the volunteer.** The assistant also reads Roberto's free replies in `M2`: for example, "ok, gracias" is read as *received*. The team kept this from version 4 because Roberto also has a limited digital level, and reading his reply saves the coordinator from checking every notice by phone. His replies only acknowledge a notice. Anything that could change a meeting stays with people: a new day is proposed by him in `B2` and accepted by the older adult (autonomy contract, action 7), and the assistant never changes a time or a place (action 8).

### 3.3. What the assistant does when it is unsure

The assistant handles each reply in one of three bands, depending on how sure it is:

1. **Clear:** it acts as the table above says and **repeats what it understood** ("Entendí que sí vas. Si no es así, responde NO").
2. **Unsure:** it asks **one** closed question.
3. **Still unsure after the question, or out of scope:** it passes the case to a person (`D1`).

In the Wizard of Oz simulation, the person playing the assistant decides the band with a written table of replies. In a real product, the confidence threshold would have to be calibrated with real replies. That is out of this project's scope.

### 3.4. No reply

| Time | What happens |
|---|---|
| 10:00 the day before | Reminder (message 3) |
| 18:00 the day before | Second reminder, only if there was no reply (message 4) |
| 09:00 on the day of the meeting | The case appears in `D1` as "Sin respuesta". The coordinator calls the older adult |

The assistant never cancels a meeting because of silence. Only a person decides.

### 3.5. Screens affected

| Screen | Role of the assistant |
|---|---|
| `E2` Name and phone | The phone number is where the messages will arrive |
| `A5` Request sent | Says she will be told by WhatsApp and that the messages are automatic (version 4) |
| `A7` Meeting confirmed | Announces the WhatsApp reminder the day before (version 4) |
| `M1` Messages to Celia | All messages to the older adult |
| `M2` Messages to Roberto | All messages to the volunteer |
| `D1` Coordination dashboard | The assistant's daily summary and the alerts for a person |
| `D2` Case detail | The history of what the assistant sent, understood and did |

> **Inconsistency found while writing this specification:** `A7` says "Te llamaremos un día antes para recordarte" ("we will call you"), but the reminder arrives by WhatsApp in `M1`. It was judged in the HAI self-audit (G1) and fixed in version 4 (V4-02).

## 4. Limits and assumptions

- The assistant is **simulated**. There is no API or model in this project.
- We assume the older adult uses WhatsApp. If she does not, the coordinator calls her, as in the first contact (`E3`).
- Voice notes are not understood. This affects people who prefer speaking to writing, and it is recorded as error E-04 in the [error matrix](error-matrix.md).
- The assistant does not learn from each person (no personalization). The same rules apply to everyone, so that nobody is treated differently because of their history (HAI guidelines G6 and G13).
