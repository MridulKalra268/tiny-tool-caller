# Tiny Tool Caller

Fine-tunes a small language model (Qwen2.5-1.5B-Instruct) to do one job: turn a plain-English request into a JSON tool call.

```text
Request:  What's the weather in Tokyo?
Output:   {"name": "get_weather", "arguments": {"location": "Tokyo"}}
```

Training uses QLoRA, so it fits on a single GPU.

## Setup

You need Python 3.10+ and, for training, an NVIDIA GPU.

```bash
pip install -r requirements.txt
export HF_TOKEN=your_token
```

The training data is [xlam-function-calling-60k](https://huggingface.co/datasets/Salesforce/xlam-function-calling-60k). It is gated, so accept its terms on Hugging Face first.

## Train

```bash
python train_tool_caller.py --no-push
```

To publish the model to your own Hugging Face account, use `--hub-model-id your-name/your-model` instead of `--no-push`.

## Test

The tests don't need a GPU or the training packages.

```bash
pip install pytest
python -m pytest tests
```

## Folders

| Path | What it has |
| --- | --- |
| `train_tool_caller.py` | Runs the whole pipeline |
| `tinytoolcaller/` | Data, formatting, model, training and metrics code |
| `scripts/` | Dataset stats and analysis helpers |
| `tests/` | Unit tests |
| `docs/PUBLICATION.md` | The original author's full write-up and results |

## Credits

Based on [strdst7/TinyToolCaller](https://github.com/strdst7/TinyToolCaller) by Nur Amirah Mohd Kamil. The model design, training pipeline and write-up are their work.

Changed here:

- JSON extraction now handles `{` and `}` inside text values, with tests for it
- Removed the duplicate project folder and planning files
- Simpler test workflow and a shorter README

## License

The original project includes both an Apache 2.0 and an MIT license. Both are kept: [LICENSE](LICENSE) and [LICENSE-MIT](LICENSE-MIT).
