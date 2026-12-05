# SGLang v1.0.0 maintenance

This stack starts at the [official SGLang v1.0.0 tag](https://github.com/sgl-project/sglang/releases/tag/v1.0.0), commit `168f85b3a1d85935da845cef2dd7fdd777329db1`. The [Phala maintenance branch](https://github.com/Phala-Network/sglang/tree/codex/sglang-v1.0.0-maintenance) carries the changes for DeepSeek V4.1 Flash 1017 with TP2, a LoRA adapter, TD-private Engram tables and native host HiCache on confidential B300 GPUs.

[stack.json](stack.json) pins the engine commit and each patch's source, SHA256 and result tree. [series](series) lists the replay order. Verify from a checkout containing the pinned Git objects:

```sh
python3 scripts/stack.py verify --stack-root versions/v1.0.0 --source /path/to/sglang
```

The Git and GHCR version for the priority-aware HRRN release is `sglang-v1.0.0-phala-deepseek-v4.1-tp2-r3`. The producer starts from the official `lmsysorg/sglang:v1.0.0` Linux/amd64 manifest `sha256:e48aa4d5616bcd0c6e817a91625b0664148b389be8d542fc987021ac8a0a2475`. Private B300 qualification uses the digest built from the merged maintenance PR. For deployment, pin the digest verified by the published release workflow and record its compose hash in `Phala-Network/confidential-models`.
