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
