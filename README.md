# W3-Verify — Who Watches the Watchmen?

A citable standard for auditing the instruments on a hardware bench: the logic
analyzers, debug probes, programmers, and meters that sit between you and the
device you are examining.

A tool that sits between you and a target can shape everything you observe.
A closed chip, an unverifiable firmware blob, a driver you cannot inspect:
each one is a place where trust replaces evidence. That is acceptable only
when it is a conscious choice. W3-Verify makes the choice conscious.

**Version:** 1.0.0
**Origin:** The W3 ("Who Watches the Watchmen?") examinations published on
BareBoard — https://bareboard.org/watchmen.html
**Coverage:** 28 instruments — 21 with full examinations, 7 summarized.

## How to cite

> Anderson, J. M. *W3-Verify: Who Watches the Watchmen? — A Standard for
> Auditing Bench Instruments*, version 1.0.0, 2026.
> https://github.com/JamesMarcusAnderson/w3-verify

Cite the version you applied. The instrument list and verdicts live in
`INSTRUMENTS.md`; the method lives in `STANDARD.md`.

## How to apply it

Run the seven-step audit in `STANDARD.md` on any instrument before trusting
it with a sensitive target:

1. Find the model and serial number printed on the device.
2. Look up the FCC ID and read the filing, including the internal photos.
3. Find the datasheet and read the specifications.
4. Check openness: published schematics and firmware source mean open;
   leaked-only copies mean closed — and that is a finding, not a shopping list.
5. Check the public record: lawsuits, backdoors, recalls, bricking incidents.
6. Verify the behavior against a measurement you can check yourself.
7. Write it down: what you checked, what you found, and the date.

If design, firmware, and host software cannot be inspected, treat the tool
as untrusted and sandbox it.

## The pattern the examinations found

The most trustworthy tools are the ones whose designs and firmware can be
rebuilt from source. Where a closed component exists, it should be isolated
to transport (USB) rather than measurement — and its limitations stated
plainly.

## License

No license file is included in this release. The license for this standard
is the maintainer's pending decision; until one is published, all rights
are reserved by the author. The underlying examinations remain available
to read, free, at bareboard.org.
