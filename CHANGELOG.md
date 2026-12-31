# Changelog

## Unreleased — 1.1.0-dev

**Reproducibility of the pinned environment.** Six analysis dependencies moved
(`fonttools`, `matplotlib`, `numpy`, `packaging`, `pandas`, `scipy`), including
`scipy` 1.16.3 to 1.18.1 and `numpy` 2.3.5 to 2.5.5. Regenerating `results.json`
against the new pins reproduces every published value except one:
`spearman_p_value` moved from `2.5462509960350714e-14` to `2.546250996035075e-14`,
a relative change of 1.4e-15, which is the last bits of a double. The committed
baseline was left unchanged, because it still reproduces; `requirements.txt` asks
for the baseline to be regenerated on a dependency change, and an unchanged
baseline is the result of having done so, not of having skipped it.

The published figure now has a content guard. `test_figure_is_regenerated`
asserted only that the file existed and was non-empty, so a blank canvas or a
panel that had lost its series would have passed. The two checks added alongside
it are structural rather than pixel-exact: FreeType rasterises glyphs differently
between versions, so a correct regeneration can differ from the committed PNG
across tens of thousands of pixels with identical content, and a pixel
comparison would fail on an unrelated system library.

The corrected analysis is available at [commit `6c41551`](https://github.com/brdaly/ai-wages/tree/6c41551d627e44ca6fb300a6e1167bbc978d679d).

**1. Truncated wage input.** `V1`'s `data/wage_data.csv` held 702 complete records
and part of the 703rd. Restoring the full 1,090 records increased the matched sample
from 454 to 672 occupations. Pearson *r* fell from 0.197 to 0.169 and Spearman *ρ*
from 0.333 to 0.288. The wage–exposure association remains modest and positive.

**2. Exposure measure.** `V1` described exposure as observed Claude usage.
Anthropic's March 2026 measure combines theoretical task feasibility and work-related
observed usage. It gives automation more weight than augmentation and weights tasks
by the time spent on them. Two zero values were corrected to match the source,
0.0926 for SOC 29-1131 and 0.0513 for SOC 29-2033.

**3. Interpretation.** `V1` suggested that the results overturned earlier forecasts.
The two measures differ in construction and date. The corrected analysis describes
the contrast and leaves forecast accuracy open.

**4. Wage dates.** The wage file matches a January 2020 O\*NET scrape byte for byte.
The values checked match May 2018 BLS medians. The source does not establish a
single year for all rows, so the May 2024 attribution has been removed.

All three inputs now match upstream bytes at `Anthropic/EconomicIndex` revision
`4e5f69fab13a9c3f7d0dcc31a6f893a9818738f6`, verified 2026-11-11.
`data/input_manifest.json` records per-file hashes, row counts, immutable URLs and
publication dates. Full before-and-after tables are in `CORRECTIONS.md`.

## V1 — 2026-08-11

First public release. **Please do not cite this version.** See
[CORRECTIONS.md](CORRECTIONS.md) for the complete record.
