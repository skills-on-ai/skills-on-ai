---
name: methane-emergency-communication
description: Use when asked to compose, structure, teach, or check a METHANE report (also written M/ETHANE) — the standard message first responders and control rooms use to pass critical information in the opening minutes of a major incident, from the UK's Joint Emergency Services Interoperability Principles (JESIP). Distinct from [[medical-sbar-handoff]] (a clinical handover of one patient), [[incident-response-plan]] (a plan, not a live message), [[crisis-communication-plan]] (external messaging to media and the public), and [[government-emergency-management-plan]] (the whole-of-government plan); this skill is the short, live, structured report.
---

# METHANE Emergency Communication

METHANE is a mnemonic for the seven items a first responder passes to
their control room when a serious or major incident is unfolding. It
comes from JESIP, the UK programme that helps police, fire and rescue,
and ambulance services (and other responders) work together. Its purpose
is shared situational awareness: every agency hears the same facts, in
the same order, so units can be sent to the right place with the right
equipment. Each agency sends its own message to its own control room;
the first resources on scene send it first, without waiting for a full
picture.

Where the situation is serious but not yet a declared major incident, the
same message is sent as **ETHANE**: the M is dropped, and the incident is
kept under review in case it escalates.

## Input required

- **What the sender can observe now**, in their own words, even if
  partial or unconfirmed.
- **Where they are**, with the best locator available.
- **Which agency the sender belongs to**, and who else they can see on
  scene.
- **The receiving channel** (radio, phone, secure messaging), because
  it affects length, wording, and what locators it accepts.

If details are missing, state assumptions or ask the questions below
once, then proceed.

## Questions to ask first

If key facts are missing, ask in **one batch of at most five
questions**, skipping any already answered:

1. Is this a live incident (draft the report now) or a training,
   exercise, or template request?
2. Has a major incident been declared or put on standby, by whom, and
   at what time?
3. What is the exact location, and which locators does the receiving
   control room accept (postcode, grid reference, GPS, what3words)?
4. What is known or suspected about hazards, access, and casualties?
5. Which agencies are already there, and what else is needed?

For a live incident, do not hold the report for answers: send what is
known, mark the rest "unknown", and update.

## The seven items

| Letter | Item | What to say |
|---|---|---|
| **M** | Major incident | Whether a major incident is declared, or on standby; by which agency; at what time. If none is declared, say so and send ETHANE. |
| **E** | Exact location | Street, junction, building number, landmark, postcode, grid reference, GPS coordinates, or what3words where the receiver accepts it. Name the nearest unambiguous reference. |
| **T** | Type of incident | The nature of the event in plain words: a road traffic collision, explosion, structural collapse, fire, hazardous release, and how many vehicles, buildings, or sites are involved. |
| **H** | Hazards | Hazards present, suspected, and those that could arise: fire, smoke, chemicals, live electricity, unstable structures, traffic, crowds, weather, and any threat to responders. |
| **A** | Access | Safe routes in and out for emergency vehicles, routes to avoid, and the location of any rendezvous point (RvP). Egress matters as much as ingress. |
| **N** | Number of casualties | Estimated number, type, and severity: injured, trapped, uninjured, and dead, if known. State that numbers are estimates. |
| **E** | Emergency services | Which agencies are already on scene, how many resources, and what extra or specialist resources are needed. |

## How to compose a METHANE report

1. Establish the facts you have **seen**, and separate them from what
   you have **been told** or **suspect**.
2. Decide the M: declared, standby, or not declared (then use ETHANE).
3. Fix the location first among the facts, because every other item is
   useless if units go to the wrong place. Confirm it by a second
   reference where you can.
4. Write each item in a short sentence or phrase, in the fixed order,
   so the receiver knows where they are in the message.
5. Mark unknowns as "unknown" or "not yet confirmed" rather than leaving
   a gap or guessing.
6. Read it back (or have it read back) and send it without delay.
7. Update it as facts change: new hazards, changed access, revised
   casualty numbers, additional resources. Number or time-stamp each
   version.

## Output format

Give the report in this order, one line per item, then a one-line
update marker:

```text
METHANE — [time] — [sender, role, agency] — version [n]
M  Major incident: [declared by X at time | standby | not declared (ETHANE)]
E  Exact location: [locator; second reference]
T  Type: [plain-words description]
H  Hazards: [present | suspected | potential]
A  Access: [safe routes in and out; routes to avoid; RvP]
N  Number of casualties: [estimated; severity; trapped]
E  Emergency services: [on scene; additional needed]
Unknown / to confirm: [list]
```

For radio use, offer a spoken version that drops labels where the order
is already understood, plus a written version for logs.

## Ground rules

- **Fixed order, short phrases.** The order is the value: receivers
  listen for each item in turn.
- **Facts first, then suspicion.** Label what is suspected as suspected.
- **Plain language.** Avoid agency jargon, acronyms, and codes the other
  services may not share.
- **Do not delay for completeness.** An early partial report beats a
  late full one; update it.
- **No identifying detail beyond need.** Casualty numbers and severity
  are enough; names and personal data do not belong in an open radio
  message.
- **Do not invent.** If a figure, location, or hazard is not given,
  mark it unknown rather than filling it in.
- **This is not operational authority.** The skill drafts and checks
  messages; command decisions, declarations, and tactics belong to the
  responsible commanders and local procedures.

## Self-check before answering

- Are all seven items present, in order, with the M stating who declared
  and when, or that none was declared?
- Is the location specific enough that a crew who has never been there
  could find it, with a second reference?
- Are hazards listed as present, suspected, and potential?
- Does access cover both entry and exit, and name an RvP?
- Are casualty figures marked as estimates, with severity?
- Does the final E say both who is there and what is still needed?
- Are unknowns labelled, not guessed?

## Common pitfalls

- **Vague location** — "the big junction near the shops" sends units to
  the wrong place; give a postcode, grid reference, or coordinates.
- **Skipping the M** — leaving out whether a major incident is declared
  leaves other agencies unsure of the response level.
- **Hazards omitted because they are "obvious"** — the next crew to
  arrive may not see what you see.
- **Entry without exit** — vehicles block each other if egress and the RvP
  are not stated.
- **Casualty numbers stated as fact** — early counts change; call them
  estimates and update.
- **Wanting the full picture first** — silence while gathering facts
  delays everyone's response.
- **Never updating** — a stale first message becomes misleading.
- **Mixing in decisions or blame** — the report states the situation; it
  does not assign cause or direct other agencies.
- **Assuming one agency's report covers all** — each agency reports to
  its own control room.

## Example prompt

> I'm the first police officer at a three-vehicle collision with a
> lorry on its side across the A38 at Marsh Mills roundabout, Plymouth.
> Fuel is leaking, two people look trapped, and I count five casualties.
> No major incident declared. Write the M/ETHANE message for the radio.

## Learn more

- [JESIP: M/ETHANE](https://www.jesip.org.uk/methane) — the official
  model, aide memoires, and completion form.
- [[ethane-emergency-communication]] for the six-part version used below the major-incident threshold.
- [[medical-sbar-handoff]] for the parallel structured format used to
  hand over a single patient.
- [[incident-response-plan]] and [[government-emergency-management-plan]]
  for the plans that a METHANE report feeds.
- [[crisis-communication-plan]] for external messaging once the
  emergency response is underway.
- [[first-aid]] and [[urgent-emergency-care]] for care at the scene.
- [[ooda-loop]] for the observe-orient-decide-act cycle that the report
  supports.
