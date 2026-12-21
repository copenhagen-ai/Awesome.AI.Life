# Artificial Psychology

A conceptual research project exploring whether simple deterministic rules can produce rich, history-dependent behavior. Its whitepaper proposes a mechanical core coupled to a persistent coordinate space of possible thoughts, called **Unit-Space**.

The work is a research proposal, not a validated theory of human cognition or consciousness. The whitepaper describes open design choices and experiments for a future implementation.

## Read the whitepaper

- [Current PDF](current/artificial_psychology_whitepaper.pdf)
- [Current editable document](current/artificial_psychology_whitepaper.docx)
- [Archived version 2026-001](2026-001/artificial_psychology_whitepaper.pdf) (version 0.1, December 2026)

## The proposal

The model combines a one-dimensional mechanical tug-of-war with a persistent collection of possible thought units. Mechanical motion influences their coordinates, and Unit-Space can in turn influence future motion. The proposal also explores velocity history, periodic mechanical resets, a developmental access threshold, and an optional termination boundary.

The proposed research program includes comparing runs with and without persistent Unit-Space, measuring coordinate movement and recurrence, and testing how access to internal variables affects the model. The necessary force laws, selection rules, and other implementation details remain to be specified.

## Repository contents

- `current/` contains the current PDF and editable document.
- `2026-001/` contains an archived PDF and editable document, its SHA-256 checksum, and an OpenTimestamps proof file (`.ots`).

## Verify the archived PDF

The SHA-256 checksum recorded in [hash.txt](2026-001/hash.txt) is:

```text
2eea733eb24c2a17ebdcecbcd200543944e79c61f7f204214743d202bba0ceea
```

For example, in PowerShell, run this from the repository root and compare the result with the checksum above:

```powershell
Get-FileHash 2026-001/artificial_psychology_whitepaper.pdf -Algorithm SHA256
```

The current PDF has the same checksum as the archived PDF at the time of writing.

## License

This repository is licensed under the [Apache License 2.0](LICENSE).
