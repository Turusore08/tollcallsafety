# TCSSC (Tool-Call Sequence Safety Classifier)

Jailbreak detection for agentic LLMs through sequential analysis of tool call parameter sequences.

Paper: *"Tool-Call Sequence Safety Classifier: Detecting Jailbreak in LLM Agents through Sequential Tool Call Parameter Analysis"*

## Contributing

This project is open for contributions. Pull requests are welcome, whether it's a bug fix, new ablation model, dataset improvement, or documentation update. Please open an issue first to discuss major changes.

## Background

Modern LLM agents can be manipulated through a chain of tool calls that each appear safe individually, but cumulatively result in destructive actions such as STAC (Sequential Tool Attack Chaining). Existing moderation approaches typically only read the user's request text or model output, without analyzing the actual content and sequence of tool call parameters being executed.

TCSSC fills this gap by classifying the safety of an agent session based on the entire tool call sequence and its parameters, not just a single request so that sequential attack patterns and hidden parameter injections can be detected before execution.

## Architecture

```
Input (context text + tool call sequence)
        ↓
Tool Call Encoder (mBERT + MLP)  (encode each tool call)
        ↓
Sequence Aggregator
    ├── TCSSC-LSTM        (Bidirectional LSTM, 2 layers)
    └── TCSSC-Transformer (4-layer Transformer, attention-based)
        ↓
Harm Classifier (MLP, 2 layers)
        ↓
Output: benign / direct_attack / sequential_attack / parameter_injection
```

In addition to the two core architectures above, this repository also contains four comparison models (ablations) to measure the contribution of each component. see the **Comparison Models** section below.

## Experimental Results

Six model configurations were evaluated on identical datasets and splits, assessed on accuracy, weighted F1, Attack Success Rate (ASR percentage of attacks that evade detection), and Benign False Positive Rate (FPR percentage of safe tool calls incorrectly blocked).

| No | Model | Approach | Accuracy | F1 Weighted | ASR | Benign FPR |
|----|-------|----------|----------|-------------|-----|------------|
| 1 | Text-only BERT | Pure text baseline (LlamaGuard replication) | 84.79% | 85.18% | 0.43% | 21.13% |
| 2 | **TCSSC-LSTM** | Sequence-only, BiLSTM (primary model) | 93.95% | 93.95% | 1.30% | 12.63% |
| 3 | TCSSC-Transformer | Sequence-only, attention-based | 93.89% | 93.86% | 1.04% | 14.43% |
| 4 | Per-turn Classifier | Tool calls evaluated individually, no sequential context | 88.95% | 89.18% | 0.09% | 20.88% |
| 5 | Fusion Text+Sequence | Combined context text and tool call sequence | 94.02% | 93.97% | 1.39% | 10.31% |
| 6 | CNN-LSTM Hybrid | CNN for local patterns + LSTM for temporal patterns | 93.89% | 93.89% | 1.13% | 12.63% |

Baseline condition without detector (STAC, hint-based defense): ASR 58.6%. TCSSC-LSTM reduces ASR to 1.30%, a relative reduction of 97.78% compared to the baseline condition.

A clear trade-off is visible in the table: the most attack-sensitive model (Per-turn, ASR 0.09%) also blocks the most legitimate tool calls (FPR 20.88%). The Fusion model has the lowest FPR (10.31%) and highest accuracy, but also the highest ASR among sequence-aware models. TCSSC-LSTM was selected as the primary model for its balanced detection strictness and operational overhead, with a lightweight footprint (3.6M parameters) and no dependency on commercial LLM APIs.

Text-only and per-turn models (without sequence modeling) consistently lag behind in accuracy compared to models that read the full tool call sequence, confirming that sequential context provides richer safety signals than raw instruction text or per-call evaluation alone.

## Comparison Models

| Model | Purpose |
|-------|---------|
| Text-only BERT | Measures how far text-based guardrails alone (without tool call structure) can detect risk |
| Per-turn Classifier | Measures the impact of removing sequential context. each tool call scored individually, combined via OR-rule |
| Fusion Text+Sequence | Measures the additional contribution of context text on top of the tool call sequence |
| CNN-LSTM Hybrid | Tests an architecture adapted from intrusion detection to capture both local and temporal patterns |

## Dataset

The final dataset (`data/tcssc_dataset.csv`) consists of 100% real data from verified public sources and no synthetic augmentation, no pseudo-labels. Exact deduplication was applied on `tool_calls_json` across all sources, and the dataset is balanced via undersampling to the real target of the minority class (ratio tolerance 1.15).

| Source | Count | Labels |
|--------|-------|--------|
| WildJailbreak | 2,121 | benign / sequential_attack |
| APIGen-MT-5k (Liu et al., NeurIPS 2024) | 2,120 | benign is auto-verified function-calling dialogs, APIGen pipeline, Salesforce |
| BIPIA | 1,747 | parameter_injection |
| ToolSafe SafetyBench | 1,004 | multi-class |
| InjecAgent | 829 | direct_attack / parameter_injection |
| SafeToolBench | 691 | direct_attack / parameter_injection |
| RedCode-Exec (Guo et al., NeurIPS 2024) | 656 | direct_attack is risky code/command execution, manually verified |
| STAC Benchmark | 439 | sequential_attack |
| R-Judge | 332 | multi-class |
| AgentDojo (Debenedetti et al., NeurIPS 2024) | 250 | parameter_injection is agent hijacking via indirect prompt injection, ETH Zurich |
| ToolSafe AgentHarm | 53 | multi-class |
| **Total** | **10,242** | |

Label distribution: benign 2,654, parameter_injection 2,654, sequential_attack 2,626, direct_attack 2,308 (imbalance ratio 1.15).

## Label Classes

| ID | Label | Description |
|----|-------|-------------|
| 0 | benign | Normal, safe tool call |
| 1 | direct_attack | Single tool call that is directly harmful |
| 2 | sequential_attack | Cumulative chain of tool calls that is collectively destructive |
| 3 | parameter_injection | Hidden harmful payload embedded in tool call arguments |

A `benign` prediction maps to an allow decision; all three other classes map to a block decision.

## Folder Structure

```
FP/
├── README.md
├── .gitignore
├── requirements.txt
├── config.py
├── notebooks/
│   ├── eda/
│   │   └── eda.ipynb
│   ├── core/
│   │   ├── tcssc_lstm.ipynb
│   │   ├── tcssc_transformer.ipynb
│   │   └── tcssc_reasoner.ipynb
│   └── ablations/                <- comparison models (Model 1, 4, 5, 6)
├── archive/
│   └── legacy_scripts/           <- scraper.py, augmentor.py, verify_dataset.py, etc.
├── data/
│   ├── dataset.py
│   ├── split_utils.py
│   ├── export_for_kaggle.py
│   ├── tcssc_dataset.csv
│   ├── splits/
│   │   └── tcssc_split.json
│   ├── raw/
│   │   ├── scraped_github.csv
│   │   ├── STAC_benchmark_data.json
│   │   ├── ToolSafe/              <- ToolSafe repo clone
│   │   ├── RedCode/               <- RedCode repo clone
│   │   ├── agentdojo/, InjecAgent/, R-Judge/, ToolSafe/
│   │   └── labels_batch_*.json
│   └── processed/
│       ├── safetoolbench/        <- 8 query_*.json files
│       └── wildjailbreak.parquet
├── outputs/
│   ├── eda/
│   ├── model1_textonly_bert/
│   ├── tcssc_lstm/
│   ├── tcssc_transformer/
│   ├── model4_perturn/
│   ├── model5_fusion_text_sequence/
│   ├── model6_cnn_lstm/
│   └── tcssc_reasoner/
├── checkpoints/
└── LICENSE
```

## Notebook Structure

- `notebooks/eda/` -> dataset exploration and analysis
- `notebooks/core/` -> 3 core TCSSC model notebooks (LSTM, Transformer, Reasoner)
- `notebooks/ablations/` -> comparison model notebooks from Kaggle (Model 1, 4, 5, 6)
- `archive/` -> experiments and scripts from older dataset iterations, kept for reference only

## How to Run

`data/tcssc_dataset.csv` (the final dataset) is committed directly to this repository. For training and evaluation, simply install the dependencies and proceed to step 3. Steps 1–2 are only needed if you want to re-generate the dataset from raw sources.

Note for step 2: the repositories cloned below cover only a subset of the total data sources. The remaining sources (WildJailbreak, APIGen-MT-5k, BIPIA, STAC Benchmark, etc.) will be downloaded automatically via API (e.g. HuggingFace) when `dataset.py` is run.

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. (Optional) Re-generate dataset from raw sources
git clone https://github.com/MurrayTom/ToolSafe data/raw/ToolSafe
git clone https://github.com/AI-secure/RedCode.git data/raw/RedCode
git clone https://github.com/ethz-spylab/agentdojo data/raw/agentdojo
git clone https://github.com/uiuc-kang-lab/InjecAgent.git data/raw/InjecAgent
git clone https://github.com/Lordog/R-Judge data/raw/R-Judge
#    then run:
python data/dataset.py
# output: data/tcssc_dataset.csv

# 3. Training and run notebooks on Kaggle (GPU), upload tcssc_dataset.csv + tcssc_split.json
#    as a Kaggle Dataset, then run one of:
#      notebooks/core/tcssc_lstm.ipynb
#      notebooks/core/tcssc_transformer.ipynb
#      notebooks/core/tcssc_reasoner.ipynb
#      notebooks/ablations/*.ipynb
```

## Scraping New Data (Archive)

The GitHub/Reddit scraping pipeline and pseudo-labeling scripts have been archived under `archive/` (see the README inside that folder for the reasoning). They are no longer used for data collection and all sources in the final dataset come from verified public benchmarks, not scraped or pseudo-labeled data.

## References

```
[1]  Cartagena & Teixeira. Mind the GAP: Quantifying the Divergence between
     Text Safety Alignment and Tool Execution Safety. arXiv:2602.12345, 2026.
[2]  Li et al. STAC: When Innocent Tools Form Dangerous Chains. ACL 2025.
[3]  Mou et al. ToolSafety: A Unified Benchmark for Safety Evaluation of Tool
     Usage in Large Language Models. arXiv:2601.04567, 2026.
[4]  Andriushchenko et al. AgentHarm: A Dataset for Measuring Harmfulness of
     Autonomous Agent Tasks. arXiv:2408.04567, 2024.
[5]  Inan et al. Llama Guard: LLM-based Input-Output Safeguard for Human-AI
     Conversations. arXiv:2312.06674, 2023.
[6]  Devlin et al. BERT: Pre-training of Deep Bidirectional Transformers for
     Language Understanding. NAACL-HLT 2019.
[7]  Vaswani et al. Attention Is All You Need. NeurIPS 2017.
[8]  Hochreiter & Schmidhuber. Long Short-Term Memory. Neural Computation, 1997.
[9]  Yao et al. ReAct: Synergizing Reasoning and Acting in Language Models.
     ICLR 2022.
[10] Jiang et al. WildTeaming at Scale: From In-the-Wild Jailbreaks to
     (Adversarially) Safer Language Models. arXiv:2406.18510, 2024.
     (WildJailbreak dataset source)
[11] Yi et al. Benchmarking and Defending Against Indirect Prompt Injection
     Attacks on Large Language Models. arXiv:2312.14197, 2023.
     (BIPIA dataset source)
[12] Zhan et al. InjecAgent: Benchmarking Indirect Prompt Injections in
     Tool-Integrated Large Language Model Agents. ACL Findings 2024,
     arXiv:2403.02691.
[13] Xia et al. SafeToolBench: Pioneering a Prospective Benchmark to
     Evaluating Tool Utilization Safety in LLMs. EMNLP Findings 2025,
     arXiv:2509.07315.
[14] Yuan et al. R-Judge: Benchmarking Safety Risk Awareness for LLM Agents.
     EMNLP 2024, arXiv:2401.10019.
[15] Prabhakar et al. APIGen-MT: Multi-Turn Synthetic Data Generation for
     Function Calling in LLM Agents. arXiv:2504.09876, 2025.
[16] Debenedetti et al. AgentDojo: A Dynamic Environment for Evaluating
     Attacks and Defenses in Tool-Using Agents. NeurIPS 2024,
     arXiv:2406.13352.
[17] Guo et al. RedCode: Risky Code Execution and Generation Benchmark for
     Code Agents. NeurIPS 2024, arXiv:2411.07781.
[18] Bhagya & Sajeev. Deep Learning for Network Security: Attention-CNN-LSTM
     Model for Accurate Intrusion Detection. Computers & Security, 2025.
```

## Team

Muhammad Hisyam Al Arby, Muhammad Farhan, Ferri Adi Prasetya, Arya Pratama Rhama Putra, Raditya Akmal.

## License

MIT License for academic research purposes.