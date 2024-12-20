# News Stance Explorer

The notebooks ask whether a reader comment agrees with a claim, disagrees with it, discusses it or is about something else, on the ARC stance corpus of 17,596 claim and comment pairs. For a fact checker sorting a pile of search results, that splits into two jobs, finding the comments about the claim and telling which side each takes. The first job works. A two stage model finds the comments about a claim it has never seen, and a low cutoff on its related probability finds 90.7% of related comments in 38.6% of the reading time. The second does not. No model here tells an agreeing comment from a disagreeing one better than always answering disagree, and controlled experiments show why.

![Python](https://img.shields.io/badge/python-3.12-blue)

## The question

The project asks how much of a stance a model can read from a claim and a comment it has never seen. The notebooks break that into smaller questions. How is the corpus built, and what in it could let a model look better than it is? Which split gives an honest test? Which features see the topic and which see the side? Does a model built on a small sentence encoder beat word counts by more than the noise, and where? Can the related probability be read as a probability, where should a fact checker set the cutoff, and what does it save? What does the model read, what does it ignore, and how does it treat a handful of new texts?

## The data

`data/` holds the ARC stance corpus of Hanselowski et al. (COLING 2018), reader comments from the New York Times "Room for Debate" pages paired with short claims. After cleaning, 17,596 pairs over 186 claims and 4,448 comments remain, labelled 9.0% agree, 10.1% disagree, 6.2% discuss and 74.7% unrelated. Every claim has between 25.0% and 25.9% related pairs, because the corpus builders added three comments from other debates for each comment that belongs to a claim, so the unrelated share is a property of the corpus and says nothing about a real search result. Every unrelated pair but one borrows a comment that is related to another claim, and the published train and test files share all 183 test claims. The notebooks pool both files and hold out 37 whole claims (3,364 pairs) with seed 42, leaving 149 claims (14,232 pairs) for training and every model choice. [DATA_SOURCES.md](DATA_SOURCES.md) gives the source, the licence, the one change made to the files, the meaning of each column, the data audit and the datasets left out.

## Results

Each model is chosen with five folds grouped by claim on the 149 training claims, refitted on all 149 and scored once on the 37 held out claims. The intervals come from 500 resamples of the held out claims. The figures come from the Model Comparison notebook with seed 42.

| Model | CV macro F1 (mean ± sd) | Held out macro F1 (95% interval) | Held out FNC score (95% interval) | Held out relatedness accuracy | Held out side accuracy |
|---|---|---|---|---|---|
| Majority class, always unrelated | 0.214 ± 0.000 | 0.214 (0.213 to 0.214) | 0.424 (0.422 to 0.426) | 0.747 | n/a |
| TF-IDF with logistic regression | 0.334 ± 0.010 | 0.289 (0.251 to 0.326) | 0.436 (0.381 to 0.495) | 0.624 | 0.444 |
| Sentence embeddings with logistic regression | 0.430 ± 0.019 | 0.424 (0.384 to 0.468) | 0.616 (0.571 to 0.667) | 0.845 | 0.528 |
| Two stage, related from nine similarity scores, then the stance from embeddings | 0.470 ± 0.017 | 0.460 (0.404 to 0.513) | 0.644 (0.575 to 0.706) | 0.898 | 0.524 |

Macro F1 averages the F1 of the four stances, so a model gains nothing from the unrelated majority. The FNC score is the Fake News Challenge's weighted score as a share of the best possible, which gives a quarter point for related against unrelated and three quarters more for the exact stance of a related pair. Side accuracy is the share right among agree and disagree pairs that receive a side.

The two stage model wins. On the same resampled claims it leads the sentence embedding model by 0.016 to 0.058 in macro F1, and the embedding model leads TF-IDF by 0.102 to 0.170. The lead is in relatedness, where the two stage model finds 93.9% of unrelated pairs at a precision of 92.5%. The FNC score flatters weak models, since the majority class earns 0.424 without naming a stance and the TF-IDF interval contains that value. A learning curve from 10 to 149 training claims shows the two stage model still improving, from a macro F1 of 0.419 to 0.460, and the TF-IDF model getting worse, from 0.342 at 20 claims to 0.289.

The TF-IDF model's relatedness accuracy of 0.624, below a constant answer, comes from remembering comments. It calls 39.6% of held out unrelated pairs related when it learned the comment under the comment's own claim, against 9.1% when it did not. The two embedding models show no such gap (14.4% against 15.6%, and 5.5% against 8.9%). On random folds of pairs, which repeat every claim, the same TF-IDF model would have reported a side accuracy of 63.0% instead of 48.7%, and a rule that guesses each claim's training majority side reaches 73.7% without reading the comment. The Splitting Without Leakage notebook gives the details.

No model reads the side. On the held out agree and disagree pairs, always answering disagree is right 58.2% of the time, and every model and every size of training set stays below that. The Error Analysis notebook finds the side no better when the model is most decided (54.1% in the most decided quarter). The Controlled Experiments notebook finds out why. Pairing comments with the wrong claim drops the share of related comments called related from 85.4%, 74.8% and 71.5% for agree, disagree and discuss to 3.8%, 6.5% and 5.5%, so the model reads the claim's topic. Negating the claim flips only 12.7% of sides, and deleting every negation word from the comments flips 4.4%, against 4.1% for deleting as many other words. The encoder puts a claim and its negation at a median cosine of 0.939, so the direction of the claim never reaches the model.

For a fact checker the useful output is the related probability. It ranks held out pairs with an AUC of 0.944, though it runs too high in the middle of the scale because of balanced class weights. A cutoff of 0.2, chosen on the training claims for 95% recall, finds 90.7% of held out related comments while flagging 38.7% of the pile. At 200 words a minute that is 653 of the pile's 1,695 minutes, against 421 minutes and 78.6% of related comments at the default 0.5.

## The notebooks

Read the notebooks in this order. The Text Features and Embeddings notebook runs first when the notebooks are executed together, since it encodes the corpus and saves the vectors to `data/processed/embeddings.npz` for the notebooks after it. Every notebook reads the committed CSV files, cleans the text the same way and holds out the same 37 claims. The run times come from the committed run on a laptop CPU, about eleven minutes in all, and move with the load on the machine.

| Notebook | Question it answers | Run time |
|---|---|---|
| [Exploratory Data Analysis](notebooks/News_Stance_Explorer_Exploratory_Data_Analysis_%28EDA%29.ipynb) | How is the corpus built, how far does word overlap get, and does anything counted separate the sides? | about 10 seconds |
| [Splitting Without Leakage](notebooks/News_Stance_Explorer_Splitting_Without_Leakage.ipynb) | What does a random split wrongly report, how much does a claim's lean give away, and does a model remember comments across a claim split? | about two minutes, ten TF-IDF fits |
| [Text Features and Embeddings](notebooks/News_Stance_Explorer_Text_Features_and_Embeddings.ipynb) | What does each overlap and embedding feature measure, what does the encoder organise comments by, and which features are worth keeping? | about four minutes, most of it encoding the corpus |
| [Model Comparison](notebooks/News_Stance_Explorer_Model_Comparison.ipynb) | Which of four models wins on held out claims, by how much, on which stances, and would more claims help? | about two and a half minutes |
| [Error Analysis and Calibration](notebooks/News_Stance_Explorer_Error_Analysis_and_Calibration.ipynb) | Where do the errors fall, can the related probability be trusted, where should the cutoff sit and what does it save in reading time? | about 20 seconds |
| [Controlled Experiments on What the Model Reads](notebooks/News_Stance_Explorer_Controlled_Experiments_on_What_the_Model_Reads.ipynb) | Does the model read the claim, its direction, the negations in a comment, and which part of the comment? | about two minutes, most of it encoding edited comments |
| [Scoring the Example Articles](notebooks/News_Stance_Explorer_Scoring_the_Example_Articles.ipynb) | What does the model say about nine new texts, and what moves the answer when the claim or the text changes? | about 20 seconds |

## Quickstart

```bash
make setup       # uv sync --locked into .venv
make notebooks   # rerun every notebook in place, the features notebook first, and keep the outputs
make check       # ruff, then execute every notebook without saving
```

The corpus is committed, so the only download is the sentence model, about 90 MB from the Hugging Face hub on first use. After that every notebook runs offline. The model comparison, error analysis, experiments and scoring notebooks read `data/processed/embeddings.npz`, so run `make notebooks` or the features notebook once before opening any of those four alone. `uv run --with jupyterlab jupyter lab` opens the notebooks without adding jupyterlab to the project. `make help` lists every target.

## Project structure

```text
News-Stance-Explorer/
├── data/
│   ├── ARC_LICENSE.txt          Apache License 2.0 of the ARC corpus
│   ├── ARC_NOTICE.md            source, NOTICE and the one change made to the files
│   ├── arc_bodies_part1.csv     comments 90000 to 92223, 2,224 rows
│   ├── arc_bodies_part2.csv     comments 92224 to 94447, 2,224 rows
│   ├── arc_stances_test.csv     published test pairs, 3,559 rows
│   └── arc_stances_train.csv    published train pairs, 14,233 rows
├── notebooks/
│   ├── News_Stance_Explorer_Exploratory_Data_Analysis_(EDA).ipynb
│   ├── News_Stance_Explorer_Splitting_Without_Leakage.ipynb
│   ├── News_Stance_Explorer_Text_Features_and_Embeddings.ipynb
│   ├── News_Stance_Explorer_Model_Comparison.ipynb
│   ├── News_Stance_Explorer_Error_Analysis_and_Calibration.ipynb
│   ├── News_Stance_Explorer_Controlled_Experiments_on_What_the_Model_Reads.ipynb
│   └── News_Stance_Explorer_Scoring_the_Example_Articles.ipynb
├── .gitattributes
├── .gitignore
├── .pre-commit-config.yaml
├── DATA_SOURCES.md
├── Makefile
├── README.md
├── pyproject.toml
└── uv.lock
```

`data/processed/` is written by the features notebook and ignored by git, and `data/raw/` is kept free for a fresh download of the published files.

## Tech stack

| Part | Choice |
|---|---|
| Language | Python 3.12 |
| Environment | uv with `uv.lock`, `package = false` |
| Data | pandas, NumPy |
| Text features | scikit-learn TF-IDF, word overlap and negation counts |
| Sentence embeddings | sentence-transformers with `all-MiniLM-L6-v2`, frozen, on PyTorch CPU |
| Models and metrics | scikit-learn logistic regression, grouped cross validation, PCA and nearest neighbours, bootstrap intervals over claims |
| Plots | seaborn on matplotlib |
| Notebook execution | Jupyter through nbclient and ipykernel |
| Lint and format | ruff, pre-commit |

## Limitations and next steps

Every text is an English reader comment from one newspaper's debate pages, and the held out test is 37 claims, so the intervals are wide and one cryptic claim, "No, it can't denounce" with 510 pairs, pulls every pooled score down. The corpus has no news reports and nothing from Kenya or in Swahili, and nothing here shows how the model would behave on either.

The claim split keeps claims apart and cannot keep comments apart, since 96.1% of held out pairs use a comment seen in training. The embedding models show no sign of remembering comments, but a split that also kept comments apart would remove more than half of the training pairs, and that trade has not been tested.

The related probability is too high in the middle of its scale. Recalibrating it on out of fold scores would let a fact checker read it as a frequency, and the cutoff of 0.2 should be chosen again on any new corpus.

The side is the main open problem. A frozen encoder that compares two separate vectors cannot see which way a claim points, so the next step is a model that reads the claim and the comment together, such as a small cross encoder fine tuned on the training claims, tested with the same claim split and the same negation experiments. AraStance, under CC BY 4.0, would give a second check on news articles with a multilingual encoder.
