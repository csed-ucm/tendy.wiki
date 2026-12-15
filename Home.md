# Tendy

**Wiki home — the thin front door.** Full docs live in the repository `docs/` (rendered by [Zensical](https://zensical.org) at https://csed-ucm.github.io/tendy/) and decisions live in `docs/adr/` (materialized from GitHub Discussions). The published **CSCI 2025 (Springer LNCS)** paper is authoritative for all study findings.

Tendy is a research prototype comparing three attendance verification modalities — dynamic QR (active), BLE (passive), biometric liveness audit (social) — on the user-friction vs. institutional-trust trade-off. Key finding: "Invisible Friction" — BLE (SUS 59.6, F) scored lowest despite zero effort; biometric (75.7, C+) was unanimously rated most secure.

## Quick links

*   **Docs site:** https://csed-ucm.github.io/tendy/
*   **Architecture:** [`docs/architecture.md`](../docs/architecture.md)
*   **Quick start:** [`docs/quickstart.md`](../docs/quickstart.md)
*   **Features & findings:** [`docs/features.md`](../docs/features.md)
*   **Architecture decisions (ADRs):** [`docs/adr/index.md`](../docs/adr/index.md)
*   **Paper (PDF):** https://github.com/user-attachments/files/28654808/tendy.pdf
*   **Repository:** [github.com/csed-ucm/tendy](https://github.com/csed-ucm/tendy)
*   **Discussions:** [Discussions](https://github.com/csed-ucm/tendy/discussions) *(category ADRs — not enabled yet)*

## Notes for Copilot / agents

*   Read `docs/adr/` **before** proposing architecture changes (MADR format, status in frontmatter).
*   The paper (`paper/`) is authoritative for study findings — never re-derive SUS/statistics from memory.
*   The README is intentionally thin — do **not** duplicate wiki/docs content there.
*   Wiki updates happen through the wiki repo (`tendy.wiki.git`); sync via `scripts/wiki-sync.sh`.
*   Backend-first authority + ephemeral biometric policy are load-bearing — preserve both.
