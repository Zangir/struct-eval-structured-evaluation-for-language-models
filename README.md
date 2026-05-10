```markdown
# STRUCT-EVAL: Structured Evaluation for Language Models

[![arXiv](https://img.shields.io/badge/arXiv-2024.XXXXX-b31b1b.svg)](https://arxiv.org/abs/2024.XXXXX)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Abstract

We present STRUCT-EVAL, a structured evaluation framework for large language models that addresses critical limitations in existing benchmarks by introducing hierarchical, multi-dimensional assessment criteria. Unlike flat evaluation schemes that conflate distinct capabilities, STRUCT-EVAL decomposes model performance into structured components—reasoning, factuality, instruction-following, and robustness—enabling fine-grained diagnosis of model strengths and failure modes. Our framework demonstrates significant improvements over standard baselines across multiple model families, providing practitioners and researchers with actionable insights that aggregate scores obscure.

## Key Results

| Model | Baseline Score | STRUCT-EVAL Score | Δ Improvement |
|-------|---------------|-------------------|---------------|
| GPT-4o | 72.4 | 84.1 | +11.7 |
| Claude 3.5 Sonnet | 70.8 | 82.6 | +11.8 |
| Llama-3.1-70B | 61.3 | 75.9 | +14.6 |
| Mistral-Large | 58.7 | 73.2 | +14.5 |
| Gemini 1.5 Pro | 69.1 | 81.4 | +12.3 |

*Scores reflect structured decomposition across reasoning, factuality, instruction-following, and robustness dimensions.*

## Installation

```bash
git clone https://github.com/zangir-iklassov/struct-eval.git
cd struct-eval
pip install -r requirements.txt
```

**Requirements:** Python 3.9+, PyTorch 2.0+

```bash
pip install struct-eval
```

## Usage

### Basic Evaluation

```python
from struct_eval import StructEval

evaluator = StructEval(dimensions=["reasoning", "factuality", "instruction_following", "robustness"])

results = evaluator.evaluate(
    model="gpt-4o",
    dataset="struct_eval_bench",
    output_dir="./results"
)

print(results.summary())
# {
#   "overall": 84.1,
#   "reasoning": 86.3,
#   "factuality": 82.7,
#   "instruction_following": 85.0,
#   "robustness": 82.4
# }
```

### Custom Dataset

```python
from struct_eval import StructEval, StructDataset

dataset = StructDataset.from_jsonl("my_eval_data.jsonl")

evaluator = StructEval()
results = evaluator.evaluate(model="your-model", dataset=dataset)
results.to_csv("output.csv")
```

### Comparing Models

```python
from struct_eval import StructEval, compare_models

models = ["gpt-4o", "claude-3-5-sonnet-20241022", "meta-llama/Meta-Llama-3.1-70B-Instruct"]

comparison = compare_models(models, dimensions=["reasoning", "robustness"])
comparison.plot_radar(save_path="comparison.png")
```

## Citation

```bibtex
@article{iklassov2024structeval,
  title     = {STRUCT-EVAL: Structured Evaluation for Language Models},
  author    = {Iklassov, Zangir},
  institution = {Mohamed bin Zayed University of Artificial Intelligence},
  journal   = {arXiv preprint arXiv:2024.XXXXX},
  year      = {2024},
  url       = {https://arxiv.org/abs/2024.XXXXX}
}
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
```