# ENAMEL: A Code Efficiency Benchmark

[![ICLR 2025](./figures/img.shields.io%20badge%202025-ICLR-60C332.svg)](https://openreview.net/forum?id=suz4utPr9Y) [![arXiv](./figures/img.shields.io%20badge%202406.06647-arXiv-B31B1B.svg)](https://arxiv.org/abs/2406.06647) [![HuggingFace Dataset](./figures/img.shields.io%20badge%20enamel-HuggingFace-FF9D0B.svg)](https://huggingface.co/datasets/enamel-benchmark/enamel) [![PyPI](./figures/img.shields.io%20badge%20enam-PyPI-006DAD.svg)](https://pypi.org/project/enam/)

[Getting Started](#getting-started) | [Library Usage](#library-usage) | [LLM Leaderboard](#llm-leaderboard) | [Acknowledgements](#acknowledgements)

## Overview

ENAMEL is a rigorous, high-standard benchmark for evaluating the capability of large language models (LLMs) to generate computationally efficient code. Published at ICLR 2025, ENAMEL addresses a gap in existing benchmarks that assess correctness alone, introducing efficiency as a first-class evaluation criterion.

The benchmark provides:

- A novel metric $\text{eff}@k$ that characterises the relationship between code efficiency and sample size $k$
- A curated problem set of 142 high-quality problems derived from [OpenAI HumanEval](https://github.com/openai/human-eval)
- Expert-written reference solutions that establish a high efficiency standard
- Expert-written test case generators enabling rigorous joint evaluation of correctness and efficiency
- The `enam` Python library for straightforward integration into LLM evaluation pipelines

For a detailed treatment of the methodology and experimental results, refer to the [associated paper](https://arxiv.org/abs/2406.06647).

![Illustration of ENAMEL](./figures/fig-enamel.svg)

## Getting Started

### Dependencies

The following runtime dependencies are required:

- Linux
- Python >= 3.10
- Tqdm >= 3.1.4
- NumPy >= 1.4.0
- Pandas >= 1.0

### Reproducing Published Results

To facilitate reproduction, pre-generated test cases and LLM-generated code samples used in the published evaluation are available on HuggingFace:

- [Generated test cases](https://huggingface.co/datasets/enamel-benchmark/enamel/blob/main/cache/eval~tests.pkl) — download into `cache/`
- [LLM-generated code samples](https://huggingface.co/datasets/enamel-benchmark/enamel/tree/main/samples) — download into `samples/`

After placing the files, run `demo.py` with `--load_name` specifying the sample filename (without extension) and `--tests` pointing to the test cases file. To evaluate the HumanEval+ canonical solutions:

```sh
python3 demo.py --load_name humanevalplus-canonical --tests cache/eval~tests.pkl
```

### Evaluating EvalPlus Samples

The demo supports zipped code samples distributed by [EvalPlus](https://github.com/evalplus/evalplus/releases/tag/v0.1.0). Place the `.zip` files into `samples/` without renaming them. For example, to evaluate `gpt-4_temp_0.0.zip`:

```sh
python3 demo.py --load_name gpt-4_temp_0.0 --tests cache/eval~tests.pkl
```

> **Known limitation:** The evaluator may be unable to terminate a code sample that catches signals inside an infinite loop (e.g. `try … except …` wrapping an infinite loop). Resolving this via `multiprocessing` would introduce significant overhead, so the issue is left by design. The two EvalPlus samples affected by this are handled automatically when using the EvalPlus zip files.

### Evaluating Custom Code Samples

Organise custom code samples as a JSON file placed in `samples/`. The file must be a dict of lists where `codes[str(i)][j]` is the $j$-th sample for problem $i$. With samples at `samples/codes.json`:

```sh
python3 demo.py --load_name codes --tests cache/eval~tests.pkl
```

## Library Usage

The benchmark is available as a standalone Python library. See `demo.py` for a complete usage example.

> **Note:** Running multiple threads or processes during efficiency evaluation is not recommended and may produce unreliable results.

### Installation

```sh
pip install enam --upgrade
```

The package is named `enam` to distinguish it from the benchmark name ENAMEL.

## LLM Leaderboard

Results for 30 LLMs under greedy decoding, alongside HumanEval and HumanEval+ canonical solutions. The data demonstrates that current LLMs fall materially short of expert-level code efficiency. Full results are available in the paper.

To submit results, organise generated code samples into a `.json` file as described above and open an issue in this repository.

|No.|Name|eff@1|pass@1|
|:-:|:-|:-:|:-:|
|1|HumanEval+|0.517|0.958|
|2|GPT-4 Turbo (Nov 2023)|0.470|0.796|
|3|HumanEval|0.458|0.908|
|4|GPT-4 (Jun 2023)|0.454|0.831|
|5|Llama 3 70B Instruct|0.421|0.746|
|6|Mixtral 8x22B Instruct|0.408|0.746|
|7|Claude 3 Opus|0.401|0.789|
|8|Phind Code Llama V2|0.394|0.683|
|9|Claude 3 Haiku|0.386|0.739|
|10|ChatGPT|0.364|0.683|
|11|Claude 3 Sonnet|0.345|0.662|
|12|Llama 3 8B Instruct|0.344|0.592|
|13|Code Llama 34B Python|0.268|0.458|
|14|Mixtral 8x7B Instruct|0.266|0.444|
|15|Code Llama 70B Python|0.264|0.500|
|16|Code Llama 7B Python|0.247|0.373|
|17|Code Llama 13B Python|0.216|0.408|
|18|StarCoder|0.195|0.352|
|19|CodeGen 6B|0.193|0.296|
|20|CodeGen 16B|0.169|0.310|
|21|CodeT5+ 16B|0.160|0.317|
|22|CodeGen 2B|0.153|0.254|
|23|Mistral 7B|0.152|0.275|
|24|Vicuna 13B|0.123|0.176|
|25|SantaCoder|0.100|0.141|
|26|Incoder 6B|0.091|0.127|
|27|GPT-J|0.083|0.106|
|28|Incoder 1B|0.066|0.092|
|29|Vicuna 7B|0.061|0.099|
|30|GPT-Neo 2B|0.043|0.056|
|31|PolyCoder|0.037|0.049|
|32|StableLM 7B|0.020|0.021|

## Acknowledgements

- [OpenAI HumanEval](https://github.com/openai/human-eval)
- [EvalPlus](https://github.com/evalplus/evalplus)
- [HuggingFace CodeEval](https://huggingface.co/spaces/evaluate-metric/code_eval)
