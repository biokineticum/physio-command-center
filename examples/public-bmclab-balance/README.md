# Public Biomechanics Example — BMClab Balance Data Set (CC-BY-4.0)

> **Exploratory and educational use only.** These outputs illustrate measurement extraction and descriptive summaries on publicly available datasets. They are not clinical validations, medical assessments, or diagnostic tools.

## Dataset Source & License

- **Dataset:** Balance Data Set (BDS) — [`BMClab/datasets/BDS/BDSinfoCOP.txt`](https://github.com/BMClab/datasets/blob/master/BDS/BDSinfoCOP.txt) (Biomechanics and Motor Control Lab, UFABC, Brazil)
- **Citation:** Santos DA, Duarte M. (2016) *A public data set of human balance evaluations.* PeerJ 4:e2648. https://doi.org/10.7717/peerj.2648
- **License:** [Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Scope:** 1,930 posturography trials across 163 subjects (ages 18.3–85.8 years), 4 standing conditions (`Firm`/`Foam` × `Open`/`Closed` eyes).

## How to Load in Physio Command Center

Copy `bmclab_bds_balance.csv` into `inbox/` and run `streamlit run app.py`.

## Schema Profile (`analyze_any_dataset`)

- **Detected type:** `Custom Sports / Biomechanical Dataset`
- **Rows / Subjects:** 1,930 trials / 163 unique subjects (`Subject` auto-detected as identifier)
- **Grouping columns detected:** `Vision`, `Surface`, `AgeGroup`, `Gender`
- **Numeric metrics:** `Age`, `Height`, `Weight`, `BMI`, `Falls12m`, `FES_T`, `Best_T`, `COParea`, `COPvelo`, `COPmfreq`

## Key Computed Summaries

- Median `COPvelo`: **0.795 cm/s** (Young, Firm / Open) → **4.151 cm/s** (Old, Foam / Closed)
- Median `COParea`: **2.023 cm²** (Young, Firm / Open) → **23.274 cm²** (Old, Foam / Closed)

![BMClab COP Metrics by Condition](bmclab_bds_cop_by_condition.png)
