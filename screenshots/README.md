# Screenshots

Real terminal captures of the app running — not mockups. The output
is deterministic, so these only need re-taking if the console UI
changes.

| File | What it shows | How it was produced |
| --- | --- | --- |
| `interactive-histogram.png` | Interactive menu → Show Histogram over the default lyrics sample (35 unique words, 198 total), with the cyan bar chart | `dotnet run --project src/WordHistogram`, Enter for the lyrics sample, then menu option `1` |
| `batch-output.png` | Batch mode counting the MLK sample, top 10 | `dotnet run --project src/WordHistogram -- --file sample-mlk.txt --top 10` |

Captured 2026-12-06 against commit `3192bc5` in a dark terminal
(110-column pty, DejaVu Sans Mono). The interactive bars only render
on a real terminal; piped output falls back to plain `word: count`
lines by design.
