# A Resource for Enthymeme Detection in Controversial Political Discourse

1,482 tweets on immigration and COVID-19, annotated for **enthymemes** — arguments
that leave a premise or the conclusion unstated. Every tweet carries **five independent
annotations**, kept separate rather than collapsed into a single gold label, so that
annotator disagreement stays available as signal.

Each annotation is a full reconstruction of the argument: the propositions written out
into their premise and conclusion slots, the argument scheme that connects them, a
difficulty rating, and a categorical label.

This repository holds the dataset, the annotation guidelines under which it was
produced, and the annotation tool the annotators worked in. The resource is described
in:

> Pastor, M., & Oostdijk, N. (2026). *A Resource for Enthymeme Detection in
> Controversial Political Discourse.* arXiv:2606.12186 [cs.CL].
> <https://doi.org/10.48550/arXiv.2606.12186>

## Contents

| Path | What it is |
|---|---|
| `data/enthymemes.csv` | The dataset — 1,482 tweets × 67 columns |
| `data/fundamental_split_ids.json` | The canonical train/dev/test partition |
| `data/annotator_coverage.csv` | Which participant produced each annotation column, per tweet |
| `data/autofilled_review.txt` | Audit trail for the auto-completed slots |
| `tool/tweet-annotation-tool.html` | The annotation tool |
| `docs/annotation-guidelines.pdf` | Annotation guidelines v2.1 |
| `docs/annotation-guidelines.docx` | Same, editable |
| `docs/annotation-tool.png` | Screenshot of the annotation interface |

## At a glance

| | |
|---|---|
| Tweets | 1,482 |
| Annotations | 7,410 (5 per tweet) |
| Topics | vaccine/COVID-19 1,169 · immigration 313 |
| Splits | train 1,186 · dev 148 · test 148 |
| Majority label | `none` 980 · `premise` 439 · `conclusion` 63 |
| Participants | 5 primary annotators (A1–A5), 2 validators (V1–V2) |

Roughly 34% of tweets carry an implicit argument component by majority vote.

## The annotation task

For each tweet an annotator recorded two distinct things. The guidelines
(`docs/annotation-guidelines.pdf`, Section 2.2) keep them apart, and so does this
dataset:

**The annotation** is the reconstruction — the propositions of the argument, each
written out in full and placed in its slot (`p1`, `p2`, `p3`, `conclusion`), plus the
`scheme` connecting them. The proposition the annotator supplied rather than found in
the text is marked by appending `(implicit)`.

**The label** is the categorical decision that follows from it:

| Label | Meaning |
|---|---|
| `premise` | The conclusion and at least one premise are explicit; a further premise is left unstated |
| `conclusion` | The premises are explicit; the conclusion they support is left unstated |
| `none` | Nothing is missing, or the missing component falls outside the scope of the task |

![The annotation interface](docs/annotation-tool.png)

## `data/enthymemes.csv`

One row per tweet.

| Column | Description |
|---|---|
| `id` | Tweet ID |
| `tweet_text` | Tweet text, anonymised at source |
| `split` | `train`, `dev` or `test` |
| `ann{i}_label` | Label from annotation *i* — `premise`, `conclusion` or `none` |
| `ann{i}_implicit` | The reconstructed implicit component (empty when the label is `none`) |
| `ann{i}_p1`, `_p2`, `_p3` | Premise slots, written out in full |
| `ann{i}_conclusion` | Conclusion slot |
| `ann{i}_scheme` | The argument scheme, named or given in abstract form |
| `ann{i}_difficulty` | `easy`, `medium` or `hard` — how hard the annotator found the tweet |
| `ann{i}_comments` | Free-text remarks (validators only) |
| `ann{i}_autofilled` | Which slots were auto-completed; see below (*i* = 1–3 only) |
| `majority_label` | Majority vote across the five annotations |
| `recon{i}_type`, `recon{i}_text` | Redundant partial copy of `ann{i}_label` / `ann{i}_implicit` |
| `recon{i}_fact_checkable` | Empty in this release |

*i* runs from 1 to 5.

**Use `ann{i}_label` and `ann{i}_implicit` as the authoritative fields.** The `recon*`
columns come from a later extraction pass that did not cover every row; where populated
they are identical to the `ann*` fields.

Eight columns are empty throughout and are kept only so the schema matches the working
files: `ann1_comments`, `ann2_comments`, `ann3_comments`, and `recon1..5_fact_checkable`.
Comments were recorded by validators only.

### Soft labels

Because the five annotations are kept separate, a soft label is a one-liner:

```python
import pandas as pd
df = pd.read_csv("data/enthymemes.csv")
labels = df[[f"ann{i}_label" for i in range(1, 6)]]
soft = labels.apply(lambda r: r.value_counts(normalize=True), axis=1).fillna(0)
```

## `data/fundamental_split_ids.json` — train/dev/test

The canonical partition, drawn once with a fixed seed and used for every experiment
reported in the paper. Use it rather than resplitting, so that results stay comparable.

```json
{ "seed": 452858, "train": [478, 2007, ...], "dev": [...], "test": [...] }
```

1,186 / 148 / 148 tweet IDs, disjoint and covering the dataset exactly. The `split`
column in `enthymemes.csv` is derived from this file and agrees with it on every row, so
either may be used:

```python
import json, pandas as pd
split = json.load(open("data/fundamental_split_ids.json"))
df = pd.read_csv("data/enthymemes.csv")
train = df[df.id.isin(split["train"])]        # or: df[df.split == "train"]
```

## `data/annotator_coverage.csv` — who annotated what

**The column index is not a stable annotator identity.** Annotation columns were filled
per batch, so `ann3` does not refer to the same person in every row. Any per-annotator
analysis — agreement, bias, learning curves — must go through this file rather than
assuming a column name means one person.

| Column | Description |
|---|---|
| `id` | Tweet ID |
| `split` | `train`, `dev` or `test` |
| `batch` | Which annotation batch the tweet belongs to |
| `ann{i}_participant` | `A1`–`A5` (primary annotators) or `V1`–`V2` (validators) |
| `ann{i}_role` | `primary` or `validation` |

The reference batch is the only one annotated by all five primary annotators; it is the
basis for the inter-annotator agreement figures in the paper. Every other tweet received
three primary annotations plus two independent validation annotations, bringing all
tweets to five. Two of the primary annotators also served as validators, on batches they
had not annotated themselves; no participant validated their own work.

Participants are pseudonymous. The people who carried out the annotation are named in
the Acknowledgements of the paper; the mapping from those names to A1–A5 and V1–V2 is
not published.

Validation annotations carry `label`, `implicit`, `difficulty` and `comments`, but not
the slots or the `scheme` — the validation pass recorded a judgement and a
reconstruction, not a full slot-by-slot decomposition. This is why the slot and scheme
columns are sparser in the columns holding validation annotations.

## `tool/tweet-annotation-tool.html` — the annotation tool

The tool the annotators worked in. It is a single self-contained HTML file: open it in a
browser, no server, no build step, no installation. Everything runs client-side and
nothing is uploaded anywhere — the annotator's data never leaves their machine. The one
external dependency is [PapaParse](https://www.papaparse.com/), loaded from a CDN for
CSV parsing, so a network connection is needed on first load.

### Using it

1. Open `tool/tweet-annotation-tool.html` in a browser.
2. **Choose File** (left) — load a batch: a CSV with at least `id` and `tweet_text`
   columns. Rows missing either are skipped.
3. Annotate. The tweets appear in the sidebar and can be worked through in any order;
   each carries a status badge (`not started`, `partial`, or the label assigned).
4. **Download CSV** — writes `annotations.csv`.

To resume an interrupted batch, load the original batch CSV first, then the previously
downloaded `annotations.csv` through the **second** file input; completed work is
restored and the sidebar updates.

There is also a dark mode toggle, remembered across sessions.

### Fields

| Field | Notes |
|---|---|
| Difficulty Rating | `Easy` / `Medium` / `Hard` — recorded for analysis, no bearing on the label |
| Premise 1, Premise 2, Premise 3 | Premise slots, one proposition each, written out in full |
| Conclusion | Conclusion slot |
| Scheme | Free text — the scheme by name or in abstract form |
| Premise / Conclusion / None | The label buttons |

Mark a proposition you supplied yourself by appending `(implicit)` to it. The tool does
not do this for you — it is a writing convention, and it is how the implicit component
is recovered downstream.

### Output format

`annotations.csv` has one row per tweet in the loaded batch, with these columns:

| Column | Description |
|---|---|
| `id` | Tweet ID, carried over from the input |
| `annotation` | The label — `premise`, `conclusion`, `none`, or empty if not annotated |
| `p1`, `p2`, `p3` | Premise slots |
| `conclusion` | Conclusion slot |
| `scheme` | Scheme field |
| `difficulty` | `easy`, `medium`, `hard`, or empty |

Every tweet in the batch is written out, annotated or not, so the file always round-trips
back into the tool. This is the schema of the per-annotator files from which
`enthymemes.csv` was merged: the dataset's `ann{i}_p1`, `ann{i}_scheme`,
`ann{i}_difficulty` and so on are these columns, one block per annotation.

## Auto-completed slots

569 slot cells in `ann1`–`ann3` were auto-completed after annotation, for cases where an
annotator gave a label and an implicit component but did not fill in the full
premise/conclusion breakdown. `ann{i}_autofilled` lists which slots were completed for
that row, e.g. `p2;conclusion`. `data/autofilled_review.txt` shows all 569 with the
tweet and the annotator's own implicit text alongside.

What the completion did and did not touch:

- It only ever filled **empty explicit slots**. No annotator text was altered or moved.
- It never touched the implicit component: **none** of the 569 cells contain
  `(implicit)`. Every implicit reconstruction in this dataset is annotator-written.
- It never touched labels, schemes, difficulty ratings or `majority_label`.
- The text was taken from the tweet: the median completed cell draws **100%** of its
  content words from the tweet, 83% draw at least 80%, and 29% are verbatim substrings.
  The remainder are light normalisations — turning a rhetorical question into a
  declarative, resolving a pronoun, dropping an attribution.

To work with annotator-written slots only, blank the flagged cells:

```python
import pandas as pd
df = pd.read_csv("data/enthymemes.csv")
for i in (1, 2, 3):
    flags = df[f"ann{i}_autofilled"].fillna("")
    for slot in ("p1", "p2", "p3", "conclusion"):
        df.loc[flags.str.contains(slot, regex=False), f"ann{i}_{slot}"] = pd.NA
```

## Annotation guidelines

`docs/annotation-guidelines.pdf` is the manual the annotators worked from. It defines
the phenomenon, separates the annotation from the label, sets out the scope conditions
(the implicit component must take a stance on one of the two topics; at least two
argument segments must be explicit), lists the configurations that are deliberately
excluded, and gives the nine argument schemes most frequently met in the data, each with
an attested example.

The guidelines are not tied to this dataset. Only the topic inventory in Section 3.2 is
specific to immigration and COVID-19; the rest applies to implicit argument components
in short social media text generally, and can be reused or adapted for another domain.
If you use them, please cite the paper.

## Ethics and provenance

The tweets come from the dataset of Flaccavento et al. (2025), released with links
stripped and personally identifiable information removed. Remaining user mentions refer
to public figures and institutions. Because the source dataset was released in
anonymised form without tweet or author IDs, the texts cannot be rehydrated from X, nor
traced back to the accounts that produced them; the anonymised texts are therefore
redistributed directly, following the precedent set by the source dataset.

The annotation campaign collected no personal data beyond the annotations themselves.
All participants gave informed consent to take part and to be named in the
Acknowledgements of the paper.

The data contains political speech on immigration and vaccination, including hostile
generalisations about social groups. The reconstructed implicit components make such
claims explicit by design — that is the point of the resource — and they represent the
views of the tweet authors as read by the annotators, not those of the authors of this
resource.

## Citation

```bibtex
@article{pastor2026enthymeme,
  title   = {A Resource for Enthymeme Detection in Controversial Political Discourse},
  author  = {Pastor, Martial and Oostdijk, Nelleke},
  journal = {arXiv preprint arXiv:2606.12186},
  year    = {2026},
  doi     = {10.48550/arXiv.2606.12186}
}
```

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — see `LICENSE`. You may share
and adapt the material for any purpose, including commercially, provided you give
appropriate credit.

## Acknowledgements

Produced as part of the HYBRIDS project, a Marie Skłodowska-Curie Doctoral Network
funded by the European Union under grant no. 101073351 and the UK Research and
Innovation (UKRI) Horizon Funding Guarantee, and the AI-CODE project, funded under the
European Union's Horizon Europe research and innovation programme, grant agreement
no. 101135437.
