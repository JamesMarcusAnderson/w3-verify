# The W3 Standard — Auditing the Instruments You Trust

Version 1.0.0. This document is the citable method. The examinations it
summarizes are published on BareBoard (https://bareboard.org/watchmen.html).

## The question

"Who watches the watchmen?" — adapted from Juvenal, *Satires* VI (circa
100 AD): *Quis custodiet ipsos custodes?*

Every instrument on a bench exists to answer one question: what is really
inside this hardware? W3 turns that question around: the tools we trust
with our examinations — do we know what is inside *them*?

## The watchmen rules

- Your tool is the most privileged device in the lab.
- Open beats closed — if you cannot read the design, you cannot trust the tool.
- Verify, don't trust — build from source, hash the firmware, scan the tool itself.
- Air-gap for sensitive targets.

## The examination

For each tool, an examination records:

- **What it is** and what it does on the bench.
- **What is on the board** — the named chips and parts.
- **How open it is** — board design, firmware, and host software, license by license.
- **Whether you can verify it** — can an independent person rebuild or
  behaviorally check what the tool reports?
- **Anything to watch** — the public record: seizures, backdoors, clone wars,
  driver incidents, counterfeit epidemics.

## The seven-step audit (for any tool)

1. Find the model number and serial number printed on the device.
2. Look up the FCC ID; read the filing and its internal photos — that is the
   board, without opening it.
3. Find the datasheet and read the specs.
4. Check openness: search "schematics" and "firmware source" plus the model.
   Published by the maker = open. Only leaked copies = closed.
5. Check the public record: the model plus "lawsuit", "controversy",
   "backdoor", "bricked", "recall". Read what is dated and sourced.
6. Verify the behavior: one measurement you can check yourself — a known
   voltage, a known signal. If the tool agrees with reality, it passes step one.
7. Write it down: what you checked, what you found, what date. That is an audit.

## The audit checklist

- Design openness — are schematics and PCB layout public?
- Firmware openness — is the firmware source available and buildable?
- Host software — is the host-side code open? Can you read what it sends?
- Network behavior — if the tool has a network interface, scan it. If it
  phones home, air-gap it.
- USB descriptors — dump them. Unexpected interfaces are a red flag.
- Supply chain — who makes it, and what is their history?
- Operational hygiene — dedicated bench machine, no cloud sync, hashed firmware.

If the first three checks cannot be completed, treat the tool as untrusted
and sandbox it.

## How the examiners stay honest

- Show the board: photographs of the actual hardware.
- Name the chip: part numbers and markings, not "a mysterious black square".
- Link the datasheet for every identified component.
- Label confidence: confirmed, likely, unconfirmed.
- Cite sources: FCC filings, boot logs, manufacturer documents, community references.
- No sponsored findings; responsible disclosure first; nothing weaponizable;
  verified findings only.

We do not ask for your trust. We ask for your scrutiny.
