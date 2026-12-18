# Autonomy Contract: Automated Confirmations Assistant

> **Status:** Hito 2, closed on 2026-12-18 together with the [error matrix](error-matrix.md). Version 4 of the screens shows every level (see [v4-changes.md](v4-changes.md)).

The contract says, for every action the assistant can take, **who decides**: the assistant or a person. Each classification is justified by two things: **the cost of the error** if the assistant gets it wrong, and **how easy it is to reverse**.

## Levels

| Level | Meaning |
|---|---|
| **Does it alone** | The assistant acts without telling anyone. Only for actions whose error costs little and is easy to reverse |
| **Does it and notifies** | The assistant acts and tells the people affected what it did and what it understood, so they can correct it |
| **Asks permission** | The assistant proposes; a person (the older adult, the volunteer or the coordinator) decides |
| **Never does it** | The assistant cannot do it under any circumstance. The interface does not offer it |

## Contract

| # | Action | Level | Cost of the error | Reversibility | Justification | Where it is visible |
|---|---|---|---|---|---|---|
| 1 | Send the proposal and the reminders (10:00 and 18:00 the day before) | Does it alone | Low: an extra or badly timed message is annoying, nothing more | Nothing to reverse | Sending the information already agreed is the assistant's main job. Fixed times keep it predictable (G3) | `M1`, `M2` |
| 2 | Ask one closed question when a reply is unclear | Does it alone | Low: one extra message | Nothing to reverse | Asking is the safe way out of doubt (G10) | `M1` |
| 3 | Pass a case to the coordinator (unclear reply, out of scope, "PERSONA", no reply at 09:00) | Does it alone | Low: the coordinator gets one alert too many | The coordinator closes the alert | Handing over to a person is the fallback for everything else. A false alarm costs less than a lost meeting | `D1`, `D2` |
| 4 | Record "confirmed" when the reply is clear (no doubt words such as "no sé", "veremos", "creo") | Does it and notifies | **High** if wrong: Roberto goes to the club and Celia does not come (error E-01) | Easy before the meeting: Celia replies "NO", or the coordinator corrects it in `D2` | The assistant repeats what it understood ("Entendí que sí vas. Si no es así, responde NO"), so the error can be caught (G2, G9, G11) | `M1`, `D2` |
| 5 | Tell the volunteer that the older adult cannot go | Does it and notifies | Medium: if the reply was misread, Roberto does not go and Celia waits (error E-02) | Medium: the coordinator can call both | Telling Roberto in time saves him a trip. The coordinator is alerted at the same time and checks by phone | `M2`, `D1`, `D2` |
| 6 | Reply to sensitive data (asks to delete it, repeats "Nunca te pediremos tus claves") and alert without the data | Does it and notifies | **Very high** if it ignored the data or stored it | A stored password cannot be "un-seen" | It must act at once to protect her, and it must never keep the data (error E-03) | `M1`, `D2` |
| 7 | Propose another day or time | Asks permission | Medium-high: a new date that does not suit someone | Medium: it needs a new round of messages | A new date affects two people. The volunteer proposes it in `B2`, and the older adult accepts it in `A6` or in `M1` | `M2`, `A6`, `M1` |
| 8 | Change the time or the place of a confirmed meeting | **Never does it** | High: someone arrives at the wrong place or time | Hard: the person may already be on the way | Only people agree on a meeting. Stated in `D2`: "El asistente nunca cierra un caso ni cambia una hora sin que la persona lo confirme" | `D2` |
| 9 | Cancel a meeting because of silence | **Never does it** | High: the older adult loses her help without having asked to | Hard | Silence is not a decision. At 09:00 the case goes to a person (action 3) | `D1` |
| 10 | Close a case or mark an errand as resolved | **Never does it** | High: the errand looks done when it is not (uncertainty gap) | Hard: nobody checks a closed case | Only Celia's confirmation in `C3` closes the result. "Registrar cierre" in `D2` stays disabled until then | `C3`, `D2` |
| 11 | Ask for, store or show passwords, ID numbers or health data | **Never does it** | **Very high**: exposure of sensitive data | Not reversible | It contradicts the core of the proposal: "help by your side, never your passwords" | `M1` reminder, `D2` note "Nunca claves ni datos de salud" |
| 12 | Start a free conversation on other topics | **Never does it** | Medium: confusion like in today's WhatsApp groups, and an invitation to share sensitive data | — | Free chat was left out of the scope on purpose (README 4.1) | — |
| 13 | Keep writing to a person who chose to be called, or whom the coordinator paused | **Never does it** | Medium: messages she asked not to receive | — | It respects the global control (G17): "Prefiero que me llamen" in `E2`, or the coordinator's switch in `D2` | `E2`, `D2` |

## Consistency with the HAI guidelines

- **G7, invocation:** a person is always reachable, in any wording ("quiero hablar con alguien" works as well as "PERSONA"), and through "Llamar a una persona" in `A1`.
- **G8, dismissal:** ignoring a message costs nothing. Silence never cancels anything (action 9); it leads to a second reminder and then to a person (actions 1 and 3).
- **G9, correction:** every "Does it and notifies" action can be corrected. Celia replies "NO" to the echo, and the coordinator uses "Corregir lo que entendió" in `D2` (actions 4–6).
- **G10, doubt:** under doubt, the assistant asks one closed question or hands over (actions 2 and 3). It never guesses.
- **G17, global controls:** Celia can choose "Prefiero que me llamen" in `E2`, and the coordinator can pause the assistant for one person in `D2` (action 13).

## Decisions taken on 2026-12-18

- Action 7 (another day) stays as **Asks permission**. The volunteer proposes the new day and the older adult accepts it. The assistant only carries the messages.
- The global control of G17 goes in two places: `E2`, for the older adult when she gives her phone, and `D2`, for the coordinator, for one person at a time. `A7` stays as it is, so its only question is still ClaveÚnica.
