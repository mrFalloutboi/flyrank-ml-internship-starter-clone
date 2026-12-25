# Capstone Report
## Machine Learning for Content Refresh Prioritization:
## A FlyRank Search Intelligence Case Study

**Author:** Muhammad Farooq Baig
**Track:** ML-Engineering
**Organization:** FlyRank AI
**Lane:** Content Refresh Prioritization
**Repository:** https://github.com/mrFalloutboi/flyrank-ml-internship-starter-clone
**Date:** December 2026

---

## 0. Abstract

This research investigates whether machine learning can
support the prioritization of website pages for content
review and potential optimization.

The study uses FlyRank's anonymized content-refresh
dataset, containing historical page-level information
relevant to search performance and content analysis.

The methodology involves defining a prediction task,
examining data quality and leakage risks, establishing
a transparent baseline, developing a machine-learning
model, and evaluating its performance using an
appropriate validation strategy.

[INSERT VERIFIED HEADLINE RESULT: State the selected
model, evaluation metric, baseline score, and model
score from your completed notebooks.]

The resulting analysis is intended to provide
decision-support recommendations that help content
teams prioritize human review without guaranteeing
improvements in search rankings.

---

## 1. Problem Framing

### 1.1 Research Problem

Website content requires ongoing evaluation to
identify pages that may benefit from updates or
further optimization.

However, reviewing every page manually can be
time-consuming, particularly when a website
contains a large number of pages.

The research problem is to determine whether
historical content and search-performance signals
can help prioritize pages for review.

### 1.2 Research Question

Can a machine-learning model provide useful
content-refresh prioritization compared with
a transparent rule-based baseline?

### 1.3 Unit of Analysis

The primary unit of analysis is an individual
website page represented by a record in the
anonymized dataset.

Each record contains information that may be
relevant to content performance and prioritization.

### 1.4 Expected Output

The intended output is a page-level score or
ranking that supports content review decisions.

Higher-priority pages would be considered for
human investigation before lower-priority pages.

### 1.5 Human Decision

A content editor or SEO analyst can use the
ranking to select pages for further review.

The model should support, rather than replace,
professional judgment.

### 1.6 Cost of Incorrect Decisions

A false positive may cause a team to spend time
reviewing a page that does not require attention.

A false negative may cause a potentially useful
content improvement opportunity to be overlooked.

Therefore, evaluation should consider the
practical consequences of both error types.

### 1.7 Why Machine Learning?

Rule-based prioritization provides a transparent
starting point but may not capture complex
relationships between multiple signals.

Machine learning can be evaluated as an
alternative approach for identifying patterns
in historical data.

Whether it improves prioritization must be
demonstrated through comparison with the baseline.

---

## 2. Data Safety

### 2.1 Data Source

The research uses the anonymized FlyRank
ML Internship content-refresh dataset.

The repository includes a starter dataset at:

data/raw/content_refresh_anonymized.csv

The dataset is intended for educational research
and experimentation within the internship.

### 2.2 Data Preparation

The data preparation process should document:

1. Dataset loading and inspection.
2. Missing-value analysis.
3. Data-type verification.
4. Feature selection.
5. Target definition.
6. Validation of the resulting dataset.

The final feature list and preprocessing steps
must match the executed experiment.

### 2.3 Feature Leakage

Data leakage occurs when information unavailable
at prediction time is used to train or evaluate
a model.

This can produce misleading performance estimates.

Particular attention is required for:

- trend_direction
- trend_pct
- Target-derived variables
- Fields containing future information
- Pseudonymous identifiers

Fields derived from the prediction target should
not be used as model inputs.

Pseudonymous client identifiers may be useful
for grouping observations during validation,
but should not automatically be treated as
predictive features.

### 2.4 Privacy Protection

The public report must not disclose:

- Private client identities
- Confidential website information
- Private URLs
- Sensitive business information
- Unapproved raw datasets

Only approved, anonymized information should
appear in the public repository.

### 2.5 Data Safety Verification

[VERIFY BEFORE SUBMISSION: Confirm that the
committed work/ directory contains no
client-identifying information or prohibited data.]

---

## 3. Baseline

### 3.1 Purpose

A baseline provides a simple reference against
which the machine-learning model can be evaluated.

Without a baseline, it is difficult to determine
whether a more complex approach provides
meaningful improvement.

### 3.2 Baseline Method

The project uses a transparent rule-based
prioritization approach as its reference method.

The baseline should be understandable and
reproducible without requiring a trained
machine-learning model.

### 3.3 Baseline Evaluation

The baseline must be evaluated using the same
dataset split and metric as the selected model.

This ensures that differences in performance
are not caused by inconsistent evaluation
conditions.

### 3.4 Baseline Results

**Evaluation metric:** [INSERT METRIC]

**Baseline score:** [INSERT VERIFIED SCORE]

**Task base rate:** [INSERT VERIFIED BASE RATE]

### 3.5 Baseline Limitations

A rule-based method may not represent complex
relationships between different input variables.

However, its simplicity and interpretability
make it a useful reference.

A machine-learning model should only be
preferred when its measured performance
justifies the additional complexity.

---

## 4. Model / Analysis

### 4.1 Machine-Learning Task

The research examines a supervised
machine-learning approach to content-refresh
prioritization.

The task is to learn relationships between
historical page-level features and a defined
prediction target.

### 4.2 Target Definition

The prediction target must represent the
specific outcome used to evaluate content
prioritization.

**Exact target or proxy:**
[INSERT THE TARGET DEFINITION FROM YOUR
WEEK 5 MODEL NOTEBOOK.]

The target should be defined independently
of information that would be unavailable
when predictions are made.

### 4.3 Feature Selection

Features should be selected according to:

1. Relevance to the research question.
2. Availability at prediction time.
3. Data quality.
4. Leakage risk.
5. Interpretability.

**Exact model features:**

[INSERT THE FEATURE LIST USED IN YOUR
FINAL TRAINED MODEL.]

### 4.4 Excluded Features

Potentially problematic features include
target-derived fields and identifiers that
could introduce leakage or inappropriate
memorization.

**Final excluded features:**

[INSERT THE ACTUAL EXCLUSION LIST AND
REASONS FROM YOUR NOTEBOOK.]

### 4.5 Model Selection

The selected model should be compared with
the baseline using a consistent validation
procedure.

**Selected algorithm:** [INSERT MODEL NAME]

**Hyperparameters:** [INSERT FINAL SETTINGS]

**Random seed:** [INSERT SEED]

### 4.6 Why This Method?

The model is intended to support the
identification of patterns across multiple
page-level signals.

Its suitability depends on predictive
performance, interpretability, and
reliability under the chosen validation
strategy.

---

## 5. Evaluation

### 5.1 Validation Strategy

A suitable validation strategy should
estimate performance on observations that
were not used to train the model.

Where multiple pages belong to the same
client, grouped validation can help assess
generalization across clients.

Where observations have a meaningful
time order, time-aware validation may
be necessary.

**Validation method actually used:**
[INSERT FROM WEEK 6 VALIDATION AUDIT.]

### 5.2 Why This Split?

The split should reflect the intended
real-world use of the model.

It must also reduce the risk of
information leakage between training
and evaluation data.

**Reason for the selected split:**
[INSERT YOUR DOCUMENTED JUSTIFICATION.]

### 5.3 Evaluation Metrics

Relevant evaluation measures may include:

- Precision at K
- ROC-AUC
- Accuracy
- Precision and recall
- Lift over baseline

Only metrics actually calculated in the
experiment should be reported as results.

### 5.4 Model vs Baseline

**Metric:** [INSERT]

**Task base rate:** [INSERT]

**Baseline performance:** [INSERT]

**Model performance:** [INSERT]

**Difference or lift:** [INSERT]

All reported values must come from the
same evaluation split.

### 5.5 Error Analysis

Model errors should be examined to
understand where predictions are unreliable.

Important questions include:

- Which observations were incorrectly prioritized?
- Which relevant observations were missed?
- Are errors concentrated in particular groups?
- Do errors reveal weaknesses in the features?
- Does the model generalize beyond the
  training observations?

**Observed error patterns:**

[INSERT ACTUAL FINDINGS FROM YOUR
VALIDATION AND ERROR ANALYSIS.]

### 5.6 Evaluation Limitations

Performance measured on historical data
does not guarantee future performance.

Changes in search behavior, website content,
and data distributions may affect results.

The evaluation should therefore be
interpreted as evidence about the tested
dataset and validation conditions.

---

## 6. Interpretation

### 6.1 Understanding the Results

The model's predictions should be interpreted
as estimates based on patterns in the
available data.

They should not be interpreted as proof
that particular content changes will
cause ranking improvements.

### 6.2 Feature Importance

Feature importance or model interpretation
can help identify which variables
contribute to the model's predictions.

**Most influential features:**

[INSERT VERIFIED FEATURE IMPORTANCE
OR MODEL INTERPRETATION RESULTS.]

### 6.3 Practical Meaning

The results should be translated into
language understandable to content
editors and SEO analysts.

For example, a high-priority prediction
indicates that a page may deserve
additional investigation.

It does not automatically establish
which content change should be made.

### 6.4 Unexpected Findings

Unexpected results and negative findings
are important parts of research.

**Observed surprises or negative results:**

[INSERT FINDINGS FROM YOUR EXPERIMENTS.]

### 6.5 Interpretation Limitations

Feature importance does not establish
causation.

The model may capture correlations that
change over time or differ across websites.

Human review remains necessary.

---

## 7. Recommendation

### 7.1 Proposed Decision-Support Workflow

The analysis can support a structured
content-review process:

1. Generate page-level prioritization scores.
2. Rank pages according to the selected metric.
3. Review the highest-priority candidates.
4. Examine the content and available context.
5. Decide whether a refresh is appropriate.
6. Record the decision and subsequent observations.

### 7.2 Intended Users

The proposed output is relevant to:

- SEO analysts
- Content managers
- Marketing teams
- Content editors

### 7.3 Practical Application

A FlyRank content editor could use a
prioritized list to organize a review queue.

The editor would examine the recommended
pages and determine which actions are
appropriate.

Possible decisions include further
investigation, content updates, or
no immediate action.

### 7.4 Confidence

Confidence in the recommendations depends
on the validation evidence.

**Evidence-supported confidence statement:**

[INSERT A CONCLUSION CONSISTENT WITH
YOUR FINAL VALIDATION RESULTS.]

### 7.5 Limitations

The approach has several limitations:

- Predictions are not guaranteed.
- Historical relationships may change.
- Results may not generalize to every website.
- Human review is required.
- Observational predictions do not
  demonstrate causal effects.

The system should be treated as a
decision-support tool rather than
an automated guarantee of SEO success.

---

## 8. Reproducibility

### 8.1 Repository

The project repository is available at:

https://github.com/mrFalloutboi/flyrank-ml-internship-starter-clone

### 8.2 Environment

The project uses Python and the dependencies
specified in the repository.

**Python version:** [INSERT VERIFIED VERSION]

**Relevant package versions:**
[INSERT FROM YOUR EXECUTION ENVIRONMENT.]

### 8.3 Installation

Clone the repository:

git clone https://github.com/mrFalloutboi/flyrank-ml-internship-starter-clone.git

Enter the project directory:

cd flyrank-ml-internship-starter-clone

Install dependencies:

pip install -r requirements.txt

### 8.4 Reference Pipeline

The repository includes a reference
pipeline that can be executed using:

python scripts/run_all.py

This command runs the reference workflow.

Any additional experiments used for the
reported capstone results must also be
documented separately.

### 8.5 Experiment Notebooks

Relevant project notebooks include:

- work/notebooks/w05_model.ipynb
- work/notebooks/w06_validation_audit.ipynb
- work/notebooks/w07_action_playbook.ipynb
- work/notebooks/capstone.ipynb

### 8.6 Random Seeds

**Final experiment seed:** [INSERT]

Random seeds should be documented
to support reproducibility.

### 8.7 Evaluation Evidence

If a sealed or blind holdout evaluation
is claimed, the repository must contain:

1. The code that constructs the holdout frame.
2. The resulting evaluation metrics file.

**Committed evidence locations:**

[INSERT PATHS TO VERIFIED ARTIFACTS.]

### 8.8 Reproducibility Limitations

Results may vary across software versions
or execution environments.

All reported findings should be traceable
to committed code and reproducible outputs.

---

## 9. Acknowledgments & Data Credit

This research was developed as part of
the FlyRank Machine Learning Engineering
Internship.

Built on the FlyRank ML Internship dataset.

Data and project framework provided by:

[FlyRank AI](https://flyrank.ai)

The research acknowledges the importance
of responsible data handling, reproducible
experimentation, transparent evaluation,
and careful interpretation of machine-learning
results.

The findings are presented as educational
research and decision-support evidence,
not as guaranteed predictions of search
engine behavior.
