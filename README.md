# qwen3.5-4b-ninepoin4-v3-dataset

用于微调 **[ninepoin4/qwen3.5-4b-ninepoin4-v3-lora](https://huggingface.co/ninepoin4/qwen3.5-4b-ninepoin4-v3-lora)** 的中文口语聊天与自适应思维链数据集。

- **Hugging Face LoRA 权重**：<https://huggingface.co/ninepoin4/qwen3.5-4b-ninepoin4-v3-lora>

## 真实对话示例 / Examples

![同题对比：原版 Qwen3.5-4B vs ninepoin4-v3-lora](assets/compare_base_vs_v3.png)

![深夜唠嗑：多轮短气泡（关思考）](assets/chat_latenight_multiturn.png)

## 文件说明

- `sft_v3_merged.jsonl`（**997 条**）：SFT 主训练集
  - `enable_thinking: false`：**595 条**（微信式短气泡多轮对话，含少量无害日常吐槽/轻粗口）
  - `enable_thinking: true`（短/中思考）：**347 条**（13～64 字冷静笔记式中文思考 + 自然回复）
  - `enable_thinking: true`（长独白深思考）：**55 条**（180～227 字分层思考 + 简短多气泡回复）
- `dpo_v2_pairs.jsonl`（**104 条**）：DPO 偏好对（`chosen` 自然短句 vs `rejected` 原版 Qwen3.5-4B AI 味回复）
- `eval_prompts.jsonl`（**24 条**）/ `long_eval_prompts.jsonl`（**4 条**）：独立测试题

---

## English Summary

Training and evaluation data used for **[ninepoin4/qwen3.5-4b-ninepoin4-v3-lora](https://huggingface.co/ninepoin4/qwen3.5-4b-ninepoin4-v3-lora)** (based on `Qwen/Qwen3.5-4B`).

- **LoRA Weights (Hugging Face)**: <https://huggingface.co/ninepoin4/qwen3.5-4b-ninepoin4-v3-lora>
- `sft_v3_merged.jsonl` (997 rows): 595 no-think casual Chinese chat examples + 347 short/medium adaptive-thinking examples + 55 long-monologue deep-thinking examples.
- `dpo_v2_pairs.jsonl` (104 rows): Preference pairs comparing natural short replies (`chosen`) against unmodified Qwen3.5-4B outputs (`rejected`).
- `eval_prompts.jsonl` (24 rows) & `long_eval_prompts.jsonl` (4 rows): Held-out evaluation prompts.

Note: Contains mild, harmless colloquial Chinese banter/swearing.
