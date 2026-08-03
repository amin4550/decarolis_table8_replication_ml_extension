# Generative AI Disclosure

## AI-Assisted Tools Used

The group used the following generative AI and AI-assisted tools during the development of this project:

- **ChatGPT (OpenAI)** was used for coding support, debugging, code organization, explanations of econometric and machine-learning methods, review of generated outputs, repository organization, and assistance with project documentation.
- **Claude (Anthropic)** was used for coding support, debugging, reviewing and revising Python implementations, evaluating the research design, comparing the analysis with the original paper and course requirements, diagnosing differences between the Python replication and the author’s Stata implementation, and assisting with the DML-IV, heterogeneity, stability, and causal-forest analyses.
- **Gemini (Google)** was used for coding support, debugging, reviewing Python implementations, and assisting with the development and evaluation of the machine-learning extension, including an earlier version of the causal-forest analysis.

No AI-generated code, result, or explanation was accepted solely on the basis of the tool’s response.

## Tasks for Which AI Assistance Was Used

AI-assisted tools were used for the following tasks:

- translating and reconstructing parts of the author’s Stata workflow in Python;
- writing, reviewing, revising, and reorganizing Python code;
- debugging the construction of the market-level dataset;
- identifying differences between Python and Stata missing-value and rounding behavior;
- implementing and checking the OLS and 2SLS replication of Table 8;
- constructing the published-versus-replicated comparison;
- designing and implementing the DML-IV extension;
- implementing region-level cross-fitting and cluster-robust inference;
- developing the pre-specified 2SLS heterogeneity analysis;
- implementing leave-one-region-out stability diagnostics;
- developing, debugging, and evaluating the exploratory causal IV forest;
- producing tables and figures from the analysis;
- improving the organization, naming, and documentation of the repository; and
- clarifying the economic interpretation and limitations of the methods.

The final submitted scripts are:

```
code/replication.py
code/ml_extension.py
```