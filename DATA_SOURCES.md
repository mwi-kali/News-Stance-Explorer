# Data sources

## ARC stance corpus (`arc_stances_*.csv` and `arc_bodies_part*.csv`)

| | |
|---|---|
| Files | `data/arc_stances_train.csv` (14,233 rows, 780,585 bytes), `data/arc_stances_test.csv` (3,559 rows, 194,035 bytes), `data/arc_bodies_part1.csv` (2,224 rows, 1,298,731 bytes) and `data/arc_bodies_part2.csv` (2,224 rows, 1,293,025 bytes), all with LF line endings, committed |
| Source | [`UKPLab/coling2018_fake-news-challenge`](https://github.com/UKPLab/coling2018_fake-news-challenge), folder `data/fnc-1/corpora/ARC`, commit `6446c4459b520b7f7713bc66117917e341d899dc` |
| What it is | Claim and comment pairs labelled agree, disagree, discuss or unrelated, in the file format of the Fake News Challenge. The comments come from the New York Times "Room for Debate" pages, collected by Habernal et al. (NAACL 2018) for the Argument Reasoning Comprehension task |
| Terms | Apache License 2.0, the licence of the repository. A copy is in [data/ARC_LICENSE.txt](data/ARC_LICENSE.txt) and the NOTICE, with the one change made, in [data/ARC_NOTICE.md](data/ARC_NOTICE.md) |
| Citation | Hanselowski et al. (2018), A Retrospective Analysis of the Fake News Challenge Stance Detection Task, COLING 2018 |
| Accessed | September 24, 2024, the three files downloaded at the pinned commit and the checksums recorded. Licence and NOTICE read again on September 27, 2024 |
| SHA 256 of the published files | `arc_stances_train.csv` `fde51ffbd30ae9f09118e48d289241a0f08f623d9c361e60e4220fe8c3c46f49`, `arc_stances_test.csv` `2390dc812b55a24b850d84f9afebccd938b6d076e27295e8e50643fbfeaebf01`, `arc_bodies.csv` `a13f62cf28248e00a7ccaba8be3c29619eac2f1185465ff83158e0fafa1235d1` |
| SHA 256 of the committed body parts | `arc_bodies_part1.csv` `7d29324c1e3b3c6d394ebc5dd48daa8672caa593e74ae891cbfc4b45b7ec3215`, `arc_bodies_part2.csv` `d5c8f58746b91e4ef93b24fdf90af64695d2905079bc5a41e4e3c260894e5627` |

Apache 2.0 allows redistribution with the licence and the NOTICE, so the whole corpus is committed and the notebooks read it offline. The two stance files are the published files unchanged. The published `arc_bodies.csv` is 2,592,694 bytes, over the 2 MB limit that the pre-commit hook sets, so its 4,448 rows were split in order into two files of 2,224 rows each, Body ID 90000 to 92223 and 92224 to 94447. Stacking the two parts gives back the published table exactly. The published files can be fetched again into `data/raw/`, which git ignores, with one command.

```bash
mkdir -p data/raw && for f in arc_bodies.csv arc_stances_train.csv arc_stances_test.csv; do curl -sSfo "data/raw/$f" "https://raw.githubusercontent.com/UKPLab/coling2018_fake-news-challenge/6446c4459b520b7f7713bc66117917e341d899dc/data/fnc-1/corpora/ARC/$f"; done
```

### Columns

| File | Column | Meaning | Name in the notebooks |
|---|---|---|---|
| `arc_stances_*.csv` | `Headline` | the claim, a short sentence with a median of 6 words | `claim` |
| `arc_stances_*.csv` | `Body ID` | the integer ID of the comment in the body files | `body_id` |
| `arc_stances_*.csv` | `Stance` | `agree`, `disagree`, `discuss` or `unrelated` | `stance` |
| `arc_bodies_part*.csv` | `Body ID` | the comment's ID, 90000 to 94447 | `body_id` |
| `arc_bodies_part*.csv` | `articleBody` | the comment's text, sometimes with HTML entities or tags | `article` |

Every notebook decodes HTML entities, drops tags and invisible spaces, collapses whitespace and lowercases the label. The two stance files are pooled, since the published split repeats every test claim in training, and the notebooks hold out 37 claims chosen with seed 42 instead.

### Data audit

The counts come from the EDA and splitting notebooks.

| Check | Value |
|---|---|
| Stance rows in the two files | 17,792, of which 14,233 in the published train file and 3,559 in the test file |
| Comment rows | 4,448, every ID distinct |
| Rows that point at a missing comment | 0 |
| Labels outside the four, empty claims or comments after cleaning | 0 |
| Pairs labelled two ways | 1, the claim "Comment sections have failed" with comment 92411, labelled unrelated and disagree, both rows dropped |
| Exact duplicate rows | 194, kept once |
| Pairs, claims and comments after cleaning | 17,596, 186 and 4,448 |
| Agree, disagree, discuss, unrelated | 1,591 (9.0%), 1,773 (10.1%), 1,083 (6.2%), 13,149 (74.7%) |
| Pairs per claim | 4 to 510, median 72 |
| Related share per claim | 25.0% to 25.9% for all 186 claims |
| Comment length | median 91 words, 90% under 166, median 5 sentences, longest 22 |
| Claim length | 1 to 13 words, median 6 |
| Comments related to more than one claim | 0 |
| Unrelated pairs whose comment is related to another claim | 13,148 of 13,149 |
| Comments whose text repeats another ID exactly | 20, ten texts stored twice, each copy with the same claim and label as its twin |
| Published test claims that also appear in the published train file | 183 of 183 |

The related share sits at a quarter for every claim because the corpus builders added three comments from other debates as unrelated pairs for each comment that belongs to a claim. The files do not say so, and the counts leave little doubt. Two consequences follow. The 74.7% unrelated share says nothing about a real search result, and a comment's own text appears beside several claims, so holding out claims still leaves 96.1% of held out pairs with a comment seen in training. The splitting notebook measures what that does to the scores.

### What the data cannot show

Every text is an English reader comment from one American newspaper's debate pages. No news report, no other language and no reader outside that audience is in the corpus, and nothing here covers Kenyan news or Swahili. The comments carry no dates, so no model can be checked on later text.

The labels are one judgment per pair. The EDA notebook shows comments whose label a second reader could dispute, and the error analysis notebook finds that agree and discuss overlap heavily in the model's eyes, so part of the error on those labels may be disagreement about the label itself. The files hold no second annotation to measure that.

Most claims lean to one side, and the side words in the corpus are topic words. A model that scores well on the side of a claim it has seen in training has learned the claim, which the splitting notebook shows directly.

## Sentence embedding model

| | |
|---|---|
| What | `sentence-transformers/all-MiniLM-L6-v2`, a six layer MiniLM that maps a text to a vector of 384 numbers |
| Where | [Hugging Face](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) |
| Terms | Apache License 2.0, as stated on the model's Hugging Face page |
| How it is fetched | `sentence-transformers` downloads it from the Hugging Face hub on first use, about 90 MB, into the local Hugging Face cache, and later runs read the cache |
| Accessed | September 27, 2024 |

The model is used frozen, on CPU. The features notebook encodes every claim, comment and comment sentence once and saves the vectors to `data/processed/embeddings.npz`, which git ignores and every later notebook reads.

## Looked at and not used

* FNC-1 ([`FakeNewsChallenge/fnc-1`](https://github.com/FakeNewsChallenge/fnc-1)) has no licence file in its repository and states no terms in its README. The challenge site says only that the data comes from Emergent, so there is no permission to copy or share it.
* Emergent (Ferreira and Vlachos, 2016) is shared through Dropbox and Google Drive links in a project README, with no licence.
* AraStance ([`strombergnlp/ara-stance`](https://huggingface.co/datasets/strombergnlp/ara-stance), Alhindi et al., 2021) pairs Arabic claims from fact checking sites with news articles, labelled with the same four stances, under CC BY 4.0. It is closer to real news than ARC, but it is in Arabic and the sentence model here is English only. It would be the first second check to add, with a multilingual encoder.
* A search for a Kenyan or Swahili stance dataset with labelled claim and article pairs found none.
