# MLLab-Bio: predicting TP53 mutations from gene expression

Final project for the Machine Learning Lab course, by Filippo Focaccia, Tommaso Vezzoli and Giulio Pirotta.

TP53 is the most frequently mutated gene in human cancer. This project asks whether a sample's
gene-expression profile is enough to tell (1) whether TP53 is mutated and (2) what kind of
mutation it carries, on two sources of data:

- **CCLE / DepMap** cancer cell lines (`OmicsExpressionProteinCodingGenesTPMLogp1.csv`,
  `OmicsSomaticMutations.csv`, `Model.csv`).
- **TCGA** tumour samples from cBioPortal (RNA-seq RSEM expression plus mutation calls), merged
  into `data/final_dataset_TCGA_cleaned.csv`: 1,566 samples (breast, bladder and glioblastoma),
  403 of them TP53-mutated.

## Method

1. Merge expression with mutation calls, one row per sample, and build the targets: a binary
   TP53-mutated flag, and a multiclass label with the variant type (TCGA: DEL / INS / SNP /
   not mutated; CCLE: SNV / deletion / insertion / substitution / not mutated).
2. Drop the 5% most anomalous samples with an Isolation Forest.
3. Keep only known TP53 target genes (list from [tp53.cancer.gov](https://tp53.cancer.gov/target_genes)),
   after checking that they correlate more with the label than an equal number of other genes.
4. Train logistic regression, random forest and XGBoost on an 80/20 split; for the multiclass
   task the rare classes are oversampled with SMOTE on the training set.

## Results (held-out 20%)

| Task | Data | Best model | Accuracy | F1 |
|---|---|---|---|---|
| Binary | TCGA | XGBoost | 0.90 | 0.78 (mutated class) |
| Binary | CCLE | XGBoost | 0.89 | 0.92 (mutated class) |
| Multiclass | TCGA | XGBoost | 0.82 | 0.42 (macro) |
| Multiclass | CCLE | XGBoost | 0.71 | 0.36 (macro) |

Expression separates mutated from wild-type samples well, but it does not reveal the variant type: the rare classes (deletions, insertions, substitutions) are mostly missed, and the multiclass accuracy comes from the large classes.

The top-ranked genes include canonical p53 targets such as MDM2, CDKN1A (p21), GDF15, DDB2 and EDA2R, which mutant p53 fails to switch on.

## Repository

| File | Content |
|---|---|
| `tcga.ipynb` | Builds the TCGA dataset from the cBioPortal files |
| `binary_tcga.ipynb`, `binary_ccle.ipynb` | Mutated vs not mutated |
| `multiclass_tcga.ipynb`, `multiclass_ccle.ipynb` | Variant-type classification |
| `open_txt.ipynb` | Scratch notebook for reading the raw files |
| `data/`, `mutations/` | Input data, stored with Git LFS |

## Running

The data files are stored with [Git LFS](https://git-lfs.com), about 2 GB in total, so install it
before cloning:

```bash
git lfs install
git clone https://github.com/TommasoVezzoli/MLLab-Bio.git
pip install numpy pandas scikit-learn xgboost imbalanced-learn matplotlib seaborn
```

The raw TCGA expression files read by `tcga.ipynb` (`mrna/`) are not in the repository; the
merged dataset it produces is. The notebook keeps the bladder, breast and brain studies; the ovarian, stomach and head-and-neck files it also reads are dropped by the merge loop.

## Limitations

- Each figure comes from a single random split, with no cross-validation or confidence interval.
- In CCLE, cell lines with more than one TP53 mutation appear once per mutation, so the same
  cell line can fall on both sides of the split.
