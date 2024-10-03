# Source and licence of the ARC corpus and what was changed

`arc_stances_train.csv`, `arc_stances_test.csv`, `arc_bodies_part1.csv` and `arc_bodies_part2.csv` hold the ARC stance corpus as published in [`UKPLab/coling2018_fake-news-challenge`](https://github.com/UKPLab/coling2018_fake-news-challenge/tree/6446c4459b520b7f7713bc66117917e341d899dc/data/fnc-1/corpora/ARC) at commit `6446c4459b520b7f7713bc66117917e341d899dc`. That repository is released under the Apache License 2.0, and a copy is in [ARC_LICENSE.txt](ARC_LICENSE.txt).

The repository's NOTICE file reads as follows.

```
Copyright 2018
Ubiquitous Knowledge Processing (UKP) Lab
Technische Universität Darmstadt
```

The corpus is described in Hanselowski et al., COLING 2018, the paper that looks back at the Fake News Challenge stance detection task. Its texts are reader comments from the New York Times "Room for Debate" pages, collected for the Argument Reasoning Comprehension work of Habernal et al. (NAACL 2018).

One change was made. The two stance files are byte for byte the published files. The published `arc_bodies.csv` (2,592,694 bytes) is larger than the 2 MB limit on committed files, so its 4,448 rows were split in order into `arc_bodies_part1.csv` (Body ID 90000 to 92223) and `arc_bodies_part2.csv` (Body ID 92224 to 94447), each with the original header. Reading both parts and stacking them gives back the published table exactly. No text, ID or label was changed.
