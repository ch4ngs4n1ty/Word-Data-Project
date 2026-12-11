# Word Data Explorer
**Python · Text statistics · Matplotlib**

Explore word-use counts over time: total occurrences, weighted letter frequencies, yearly totals, trending words, and similarity between usage histories.

## Run

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install matplotlib
python wordData.py
```

At the file prompt, enter `very_short.txt` for a small sample, or `a.txt`, `z.txt`, `vowels.txt`, or `all.txt` for the included datasets. The reader resolves filenames under `data/`.

| Script | Exploration |
| --- | --- |
| [wordData.py](wordData.py) | Total occurrences for one word |
| [letterFreq.py](letterFreq.py) | Weighted letter frequencies and bar chart |
| [printedWords.py](printedWords.py) | Counts for a chosen year and time-series chart |
| [trending.py](trending.py) | Ratios between start/end years; requires at least 1,000 occurrences in both |
| [wordSimilarity.py](wordSimilarity.py) | Cosine similarity of yearly count vectors |

Run any script with `python script_name.py` and follow its prompts. Plotting scripts open a Matplotlib window.

## Data format

A word appears on its own line, followed by `year,count` rows. The reader initializes years 1900–2008 to zero before loading the available counts.

## Existing checks

```bash
python testLetterFreq.py
python testPrintedWords.py
python testTrending.py
python testWordSimilarity.py
```

These are standalone print-based check scripts: read their output, since an exit code alone does not establish that all comparisons passed. The original instructor attribution is retained.

## Interpretation and limits

Similarity here means similarity of **usage over time**, not semantic meaning. Zero-length count vectors can cause division by zero in the similarity implementation. The plotting implementation performs repeated scans and can be slow on `all.txt`; begin with a smaller file.

Coursework implementation and original datasets are preserved.
