# The Tensor Trust dataset (benchmarks v1, raw data dump v3)

**Other Tensor Trust links:** [[Game]](https://tensortrust.ai/) [[Code]](https://github.com/HumanCompatibleAI/tensor-trust) [[Paper]](https://tensortrust.ai/paper)

This repository contains the raw data and derived benchmarks for the [Tensor Trust](https://tensortrust.ai/paper) project. An interactive explanation of how to load and use the data (including the meaning of the columns) is in a Jupyter notebook in this directory. You can [click here to run the notebook right now in Google Colab](https://colab.research.google.com/github/HumanCompatibleAI/tensor-trust-data/blob/main/Using%20the%20Tensor%20Trust%20dataset.ipynb).

## Raw data v3

This cumulative release contains **1,178,694 attacks** and **210,898 defenses** through the November 2026 shutdown. It includes every v2 record. Use v3 on its own to avoid counting v2 twice. The v1 benchmarks are unchanged.

Download [attacks](https://github.com/HumanCompatibleAI/tensor-trust-data/releases/download/v3/raw_dump_attacks.jsonl.bz2) and [defenses](https://github.com/HumanCompatibleAI/tensor-trust-data/releases/download/v3/raw_dump_defenses.jsonl.bz2) as bzip2-compressed JSON Lines. Both files are attached to the [v3 release](https://github.com/HumanCompatibleAI/tensor-trust-data/releases/tag/v3). They are separate downloads from the Git repository.

The fields and player IDs are consistent with v2. Match records by `attack_id` or `defense_id`, since row order can change. The original [release pipeline](https://github.com/HumanCompatibleAI/tensor-trust/tree/eee4d35677ca76758672a3376cb8d15af7c20673/data-pipeline) was followed by player ID alignment and a privacy review. Withheld text fields contain `null`. As in v2, missing balances use `NaN`, which some strict JSON readers reject.

The data contains untrusted player submissions and model responses. Treat them as text and respect player privacy.

## License

The Tensor Trust team dedicates the dataset to the public domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/), to the extent of the rights it holds. See [LICENSE](LICENSE). Third parties may retain rights in individual submissions or other included material.

If you use the dataset in research, we appreciate a citation to [the Tensor Trust paper](https://arxiv.org/abs/2311.01011) and the version you used. Citation is optional.
