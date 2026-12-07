# Changelog

## 1.1.0 — 2026-12-07

Supersedes `V1`, which should no longer be cited.

Three things were wrong in `V1` and are corrected here.

**1. Truncated wage input.** `V1`'s `data/wage_data.csv` held 703 records — an exact
prefix of the 1,090-record upstream file. The joined sample was therefore 454
occupations rather than 672. Pearson *r* moves 0.197 → 0.169 and Spearman *ρ* moves
0.333 → 0.288. The positive wage–exposure association remains, and remains modest.

**2. Mischaracterised exposure measure.** `V1` described its input as measuring "where
AI is actually used, from real Claude conversations mapped to occupational tasks." It is
Anthropic's March 2026 *hybrid* observed-exposure measure, which combines theoretical
task feasibility with work-related observed usage, weights automation more heavily than
augmentation, and aggregates using task-time weights.

**3. Overstated interpretation.** `V1` framed the result as "close to the mirror image of
where it was predicted to hit." The corrected note makes the narrower, supportable
claim: a descriptive contrast between measures of different vintages and construction,
not evidence that an earlier forecast has been falsified.

Also corrected: two exposure rows that differed from the immutable upstream source with
no recorded transformation (SOC 29-1131 was 0, upstream 0.0926; SOC 29-2033 was 0,
upstream 0.0513), and the wage file's provenance — it is byte-identical to a January 2020
O\*NET scrape whose checked values match May 2018 BLS medians, so a uniform year remains
unverified and the earlier May 2024 attribution was unsupported.

All three inputs now match upstream bytes at `Anthropic/EconomicIndex` revision
`4e5f69fab13a9c3f7d0dcc31a6f893a9818738f6`, verified 2026-11-11.
`data/input_manifest.json` records per-file hashes, row counts, immutable URLs and
publication dates. Full before-and-after tables are in `CORRECTIONS.md`.

## V1 — 2026-08-11

First public version. **Superseded by 1.1.0; please do not cite.** See above for what
was wrong and `CORRECTIONS.md` for the complete record.
