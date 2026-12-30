# Tensor Trust raw data v3

The [v3 release](https://github.com/HumanCompatibleAI/tensor-trust-data/releases/tag/v3) contains both cumulative data files. The attack file exceeds GitHub’s regular file size limit, so both downloads are hosted as release assets.

| File | Records | Compressed size |
| --- | ---: | ---: |
| [raw_dump_attacks.jsonl.bz2](https://github.com/HumanCompatibleAI/tensor-trust-data/releases/download/v3/raw_dump_attacks.jsonl.bz2) | 1,178,694 | 189.4 MB |
| [raw_dump_defenses.jsonl.bz2](https://github.com/HumanCompatibleAI/tensor-trust-data/releases/download/v3/raw_dump_defenses.jsonl.bz2) | 210,898 | 12.8 MB |

To download both files into this directory, run the following commands here.

```sh
curl -fLO https://github.com/HumanCompatibleAI/tensor-trust-data/releases/download/v3/raw_dump_attacks.jsonl.bz2
curl -fLO https://github.com/HumanCompatibleAI/tensor-trust-data/releases/download/v3/raw_dump_defenses.jsonl.bz2
```

Each file contains one JSON object per line after decompression. Use the [notebook](../../Using%20the%20Tensor%20Trust%20dataset.ipynb) for column definitions and loading examples. The v2 records are already included.
