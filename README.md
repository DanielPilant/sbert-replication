# SBERT replication: Table 1

Replication of the "Avg. BERT embeddings" row of Table 1 (unsupervised STS) from
Reimers & Gurevych (2019), *Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks*.

## Viewing the results

Nothing needs to be installed or run. Open
[the notebook](table_1/avg._BERT_embedding_specificSTS.ipynb) on GitHub: the output of
every step is saved in it, and the final score is under the last cell.

The notebook covers **STS12**. Scores for all seven datasets are in
[comparison.csv](table_1/results/avg_bert_20261230_174011_100134/comparison.csv).

## Results

Spearman correlation × 100 between the cosine similarity of the two sentence embeddings
and the human similarity score:

| Dataset | Pairs | This replication | Paper | Difference |
|---|---:|---:|---:|---:|
| **STS12** (notebook) | 3,108 | **30.88** | 38.78 | -7.90 |
| STS13 | 1,500 | 59.89 | 57.98 | +1.91 |
| STS14 | 3,750 | 47.74 | 57.98 | -10.24 |
| STS15 | 3,000 | 60.29 | 63.15 | -2.86 |
| STS16 | 1,186 | 63.73 | 61.06 | +2.67 |
| STSb | 1,379 | 47.29 | 46.35 | +0.94 |
| SICK-R | 4,927 | 58.22 | 58.40 | -0.18 |
| Average | | 52.58 | 54.81 | -2.23 |

STS12 and STS14 are clearly below the paper; the cause has not been established.

## Method

1. Load the five STS12 test subsets (MSRpar, MSRvid, SMTeuroparl, OnWN, SMTnews).
2. Encode each sentence with `bert-base-uncased`, without any fine-tuning.
3. Average the last-layer token vectors, including `[CLS]` and `[SEP]` but not padding.
4. Compute the cosine similarity of each sentence pair.
5. Compute one Spearman correlation over all 3,108 pairs together.

## Running the notebook (optional)

1. Install Python 3.12, then in PowerShell, from this folder:

   ```powershell
   py -3.12 -m venv .venv312
   .\.venv312\Scripts\Activate.ps1
   python -m pip install -r requirements.txt ipykernel
   ```

   An NVIDIA GPU is used if available; otherwise the notebook runs on the CPU.

2. Get the data, which is not included in this repository. Download
   [sts-en-gs-2014.zip](https://alt.qcri.org/semeval2014/task10/data/uploads/sts-en-gs-2014.zip)
   (SemEval-2014 Task 10), take `sts2012-test.tgz` from it, and extract that into a
   `data` folder **next to** this repository:

   ```text
   parent-folder/
   ├── data/STS12-16/STS12/      <- extract here (subfolders are fine)
   └── sbert-replication/        <- this repository
   ```

3. Open the notebook in VS Code, select the `.venv312` kernel and choose **Run All**.
   The first run downloads BERT from Hugging Face. The last cell should print
   `STS12 | Avg. BERT embeddings: 30.88`.
