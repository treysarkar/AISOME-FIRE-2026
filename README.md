# AISoMe @ FIRE 2026: Cross-Lingual Climate Stance Detection in Hindi and Bengali

Overview paper of the **Artificial Intelligence on Social Media (AISoMe)** track at **FIRE 2026** (Forum for Information Retrieval Evaluation, December 17–20, 2026, Indian Statistical Institute, Kolkata, India).

This repository releases the evaluation dataset of the track and summarises the task, the evaluation and the official results.

## The Task

Given a YouTube comment written in **Hindi** or **Bengali**, identify its stance towards the claim

> "Climate change and global warming is a serious concern"

| Label | Meaning |
|---|---|
| Favour | The comment agrees with the claim |
| Against | The comment disagrees with the claim |
| None | The comment is neutral towards the claim |

The task is **cross-lingual**: the training data is in English, while the evaluation data is in Hindi and Bengali.

## AISoMe 2026 Evaluation Dataset

The evaluation dataset consists of **1,000 YouTube comments** (500 in Hindi and 500 in Bengali), collected from YouTube videos related to climate change posted by popular media channels. Each comment carries one gold-standard stance label.

| Language | Favour | Against | None | Total |
|---|---|---|---|---|
| Bengali | 200 | 200 | 100 | 500 |
| Hindi | 200 | 200 | 100 | 500 |
| **Total** | **400** | **400** | **200** | **1,000** |

**Folder Structure -**

```
AISOME-FIRE-2026/
├── Hindi_500_test data.xlsx      # 500 Hindi comments: ID, comment text, gold stance label
├── Bangla_500_test data.xlsx     # 500 Bengali comments: ID, comment text, gold stance label
└── README.md
```

## Training Data

No track-specific training data was released. Participants could train on two existing English stance datasets:

| Dataset | Description |
|---|---|
| GWSD (Luo et al., 2020) | Global Warming Stance Detection dataset |
| SemEval-2016 Task 6 (Mohammad et al., 2016) | Climate-change subset: tweets labelled for the target "Climate Change is a Real Concern" |

Participants were also allowed to use other publicly available datasets, and were encouraged to translate the training data into Hindi and Bengali or to augment it with synthetically generated data.

## Evaluation

Participants received the comment IDs and the text of the comments, but not the gold-standard labels. Each team could submit up to **three runs per language**. All runs were scored against the hidden gold-standard labels using the **macro-averaged F1 score**.

## Results

Macro-F1 scores of all submitted runs. Teams are ordered by their best score in each track; "–" marks a run that was not submitted.

**Hindi Track**

| Rank | Team | Run 1 | Run 2 | Run 3 | Best |
|---|---|---|---|---|---|
| 1 | TextTitans | 0.7878 | 0.8156 | 0.3874 | **0.8156** |
| 2 | Nirnay | 0.7717 | 0.7657 | 0.7337 | **0.7717** |
| 3 | Chads | 0.6142 | 0.6916 | 0.7001 | **0.7001** |
| 4 | Neural Nexus | 0.6267 | 0.6555 | 0.6838 | **0.6838** |
| 5 | AIRS | 0.6364 | 0.6165 | 0.4924 | **0.6364** |
| 6 | DU Polaris | 0.5991 | 0.5299 | 0.5840 | **0.5991** |
| 7 | TechZ | 0.4747 | 0.5817 | 0.4146 | **0.5817** |
| 8 | BhashaStance | 0.3681 | 0.5768 | 0.5807 | **0.5807** |
| 9 | AI We Care | 0.3067 | 0.5454 | 0.1718 | **0.5454** |
| 10 | TokenX | 0.5131 | 0.1085 | 0.4870 | **0.5131** |
| 11 | YOSO | 0.4828 | – | – | **0.4828** |
| 12 | NexaNLP | 0.4768 | – | – | **0.4768** |
| 13 | DuoExplorers | 0.4655 | 0.1142 | 0.1286 | **0.4655** |
| 14 | NLPFusion | 0.4505 | 0.4323 | 0.4602 | **0.4602** |
| 15 | Squad4 | 0.4222 | 0.4288 | 0.4561 | **0.4561** |

**Bengali Track**

| Rank | Team | Run 1 | Run 2 | Run 3 | Best |
|---|---|---|---|---|---|
| 1 | Nirnay | 0.8904 | 0.8851 | 0.8315 | **0.8904** |
| 2 | Neural Nexus | 0.6990 | 0.7456 | 0.7732 | **0.7732** |
| 3 | Chads | 0.6874 | 0.7369 | 0.7176 | **0.7369** |
| 4 | TextTitans | 0.7209 | 0.3022 | 0.5070 | **0.7209** |
| 5 | AIRS | 0.6727 | 0.6531 | 0.5281 | **0.6727** |
| 6 | DU Polaris | 0.6491 | 0.6024 | 0.6328 | **0.6491** |
| 7 | BhashaStance | 0.4220 | 0.6002 | 0.6430 | **0.6430** |
| 8 | TechZ | 0.6112 | 0.6366 | 0.4705 | **0.6366** |
| 9 | YOSO | 0.5694 | – | – | **0.5694** |
| 10 | Squad4 | 0.4699 | 0.4756 | 0.5274 | **0.5274** |
| 11 | AI We Care | 0.2596 | 0.4782 | 0.1212 | **0.4782** |
| 12 | NexaNLP | 0.4721 | – | – | **0.4721** |
| 13 | NLPFusion | 0.4307 | 0.4160 | 0.4337 | **0.4337** |
| 14 | DuoExplorers | 0.4170 | 0.1148 | 0.1449 | **0.4170** |
| 15 | TokenX | 0.2178 | 0.0814 | 0.2032 | **0.2178** |

## Track Organisers

| Name | Affiliation |
|---|---|
| Saugata Sarkar | Hyland, Kolkata, India |
| Moumita Basu | Bhawanipur Global Campus, Kolkata, India |
| Kripabandhu Ghosh | Indian Institute of Science Education and Research Kolkata, India |
| Saptarshi Ghosh | Indian Institute of Technology Kharagpur, India |

## License

The AISoMe 2026 evaluation dataset is licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/). To view a copy of this license, visit CC BY-NC-SA 4.0.

## Citation

If you use this dataset, please cite the following paper:

```bibtex
@inproceedings{sarkar-etal-2026-aisome,
    title = "Overview of FIRE 2026: Artificial Intelligence on Social Media (AISoMe) track",
    author = "Sarkar, Saugata  and
      Basu, Moumita  and
      Ghosh, Kripabandhu  and
      Ghosh, Saptarshi",
    booktitle = "Proceedings of FIRE 2026 - Forum for Information Retrieval Evaluation",
    month = dec,
    year = "2026",
    address = "Kolkata, India"
}
```

## Contact

For any inquiries, feedback, or collaboration opportunities, please contact treysarkar[at]gmail[dot]com.
