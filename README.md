# 开源大模型能力排行与架构分析

> 排名来源：[Artificial Analysis Intelligence Index v4.0](https://artificialanalysis.ai/models/open-source)  
> 评测体系：10项独立评测 (GDPval-AA, τ²-Bench, Terminal-Bench Hard, SciCode, AA-LCR, AA-Omniscience, IFBench, Humanity's Last Exam, GPQA Diamond, CritPt)  
> 最后更新：2026-03-18

## 排行总览

| 分类 | Top 3 模型 | 能力指数范围 |
|------|-----------|----------|
| 大型 (>150B) | GLM-5 / Kimi K2.5 / Qwen3.5-397B-A17B | 45 - 50 |
| 中型 (40-150B) | Qwen3.5-27B / Qwen3.5-35B-A3B / NVIDIA Nemotron 3 Super 120B-A12B | 36 - 42 |
| 小型 (4-40B) | GLM-4.7-Flash / Qwen3-235B-A22B-Instruct-2507 / DeepSeek-V3.2 Speciale | 29 - 30 |
| 微型 (≤4B) | Qwen3.5-4B / Qwen3.5-2B / Qwen3.5-0.8B | 19 - 22 |


## 一、大型模型 (>150B) Top 15

### 排行榜

| 排名 | 模型 | 机构 | 总参数 | 激活参数 | 能力指数 | 架构类型 |
|------|------|------|--------|---------|---------|---------|
| 1 | GLM-5 (Reasoning) | Z AI (智谱) | 744B | 40B | 50 | 未知 |
| 2 | Kimi K2.5 (Reasoning) | Moonshot AI | 1000B | 32B | 47 | kimi_k25 |
| 3 | Qwen3.5-397B-A17B (Reasoning) | Alibaba (通义) | 397B | 17B | 45 | qwen3_5_moe |
| 4 | GLM-4.7 (Reasoning) | Z AI (智谱) | 357B | 32B | 42 | glm4 |
| 5 | MiniMax-M2.5 | MiniMax | 230B | 10B | 42 | minimax_m2 |
| 6 | DeepSeek-V3.2 (Reasoning) | DeepSeek (深度求索) | 685B | 37B | 42 | deepseek_v32 |
| 7 | Qwen3.5-122B-A10B (Reasoning) | Alibaba (通义) | 125B+ | 10B | 42 | qwen3_5_moe |
| 8 | MiMo-V2-Flash (Feb 2026) | Xiaomi (小米) | 309B | 15B | 41 | mimo_v2_flash |
| 9 | Kimi K2 Thinking | Moonshot AI | 1000B | 32B | 41 | kimi_k2 |
| 10 | GLM-5 (Non-reasoning) | Z AI (智谱) | 744B | 40B | 41 | 未知 |
| 11 | Qwen3.5-397B-A17B (Non-reasoning) | Alibaba (通义) | 397B | 17B | 40 | qwen3_5_moe |
| 12 | MiniMax-M2.1 | MiniMax | 230B | 10B | 39 | minimax_m2 |
| 13 | MiMo-V2-Flash (Reasoning) | Xiaomi (小米) | 309B | 15B | 39 | mimo_v2_flash |
| 14 | Step 3.5 Flash | StepFun (阶跃星辰) | 196B | 11B | 38 | step3p5 |
| 15 | Kimi K2.5 (Non-reasoning) | Moonshot AI | 1000B | 32B | 37 | kimi_k25 |

### 详细架构分析

#### 1. GLM-5 (Reasoning)
**机构**: Z AI (智谱) | **能力指数**: 50 | **总参数**: 744B | **激活参数**: 40B

配置未公开


#### 2. Kimi K2.5 (Reasoning)
**机构**: Moonshot AI | **能力指数**: 47 | **总参数**: 1000B | **激活参数**: 32B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | kimi_k25 | 模型类型 |
| architectures | KimiK25ForConditionalGeneration | 具体实现类 |
| hidden_size | 7168 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 61 | Transformer 层数 |
| num_attention_heads | 64 | 查询(Q)注意力头数 |
| num_key_value_heads | 64 | KV头数 |
| head_dim | 112 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | MHA | 注意力机制 |
| intermediate_size | 18432 | SwiGLU FFN 中间层维度 |
| vocab_size | 163,840 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| rope_theta | 50000.0 | RoPE 基频，越大越适合长上下文外推 |
| rope_scaling | YaRN, factor=64.0 | RoPE 缩放策略 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-05 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| num_local_experts | 384 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 2048 | 每个专家的 FFN 中间层维度 |
| n_shared_experts | 1 | 始终激活的共享专家数量 |
| routed_scaling_factor | 2.827 | 路由专家输出的缩放系数 |
| norm_topk_prob | True | TopK概率归一化 |
| vision_patch_size | 14 | Patch大小 |
| quant_method | compressed-tensors | 量化方法 |

#### 3. Qwen3.5-397B-A17B (Reasoning)
**机构**: Alibaba (通义) | **能力指数**: 45 | **总参数**: 397B | **激活参数**: 17B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_5_moe | 模型类型 |
| architectures | Qwen3_5MoeForConditionalGeneration | 具体实现类 |
| hidden_size | 4096 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 60 | Transformer 层数 |
| num_attention_heads | 32 | 查询(Q)注意力头数 |
| num_key_value_heads | 2 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (32Q/2KV, 16组) | 注意力机制 |
| vocab_size | 248,320 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| num_local_experts | 512 | MoE 路由专家总数 |
| num_experts_per_tok | 10 | 每个 token 激活的专家数 |
| moe_intermediate_size | 1024 | 每个专家的 FFN 中间层维度 |
| shared_expert_intermediate_size | 1024 | 共享专家（始终激活）的 FFN 维度 |
| vision_hidden_size | 1152 | 视觉编码器隐藏维度 |
| vision_num_layers | 27 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 4. GLM-4.7 (Reasoning)
**机构**: Z AI (智谱) | **能力指数**: 42 | **总参数**: 357B | **激活参数**: 32B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | glm4 | 模型类型 |
| architectures | Glm4ForCausalLM | 具体实现类 |
| hidden_size | 6144 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 61 | Transformer 层数 |
| num_attention_heads | 48 | 查询(Q)注意力头数 |
| num_key_value_heads | 2 | KV头数 |
| head_dim | 128 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (48Q/2KV, 24组) | 注意力机制 |
| intermediate_size | 23040 | SwiGLU FFN 中间层维度 |
| vocab_size | 151,552 | 词表大小 |
| max_position_embeddings | 32,768 | 最大上下文长度 |
| rope_theta | 10000.0 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-05 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |

#### 5. MiniMax-M2.5
**机构**: MiniMax | **能力指数**: 42 | **总参数**: 230B | **激活参数**: 10B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | minimax_m2 | 模型类型 |
| architectures | MiniMaxM2ForCausalLM | 具体实现类 |
| hidden_size | 3072 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 62 | Transformer 层数 |
| num_attention_heads | 48 | 查询(Q)注意力头数 |
| num_key_value_heads | 8 | KV头数 |
| head_dim | 128 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (48Q/8KV, 6组) | 注意力机制 |
| intermediate_size | 1536 | SwiGLU FFN 中间层维度 |
| vocab_size | 200,064 | 词表大小 |
| max_position_embeddings | 196,608 | 最大上下文长度 |
| rope_theta | 5000000 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| num_local_experts | 256 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| quant_method | fp8 | 量化方法 |

#### 6. DeepSeek-V3.2 (Reasoning)
**机构**: DeepSeek (深度求索) | **能力指数**: 42 | **总参数**: 685B | **激活参数**: 37B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | deepseek_v32 | 模型类型 |
| architectures | DeepseekV32ForCausalLM | 具体实现类 |
| hidden_size | 7168 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 61 | Transformer 层数 |
| num_attention_heads | 128 | 查询(Q)注意力头数 |
| num_key_value_heads | 128 | KV头数 |
| head_dim | 56 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | MHA | 注意力机制 |
| intermediate_size | 18432 | SwiGLU FFN 中间层维度 |
| vocab_size | 129,280 | 词表大小 |
| max_position_embeddings | 163,840 | 最大上下文长度 |
| rope_theta | 10000 | RoPE 基频，越大越适合长上下文外推 |
| rope_scaling | YaRN, factor=40 | RoPE 缩放策略 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |
| num_local_experts | 256 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 2048 | 每个专家的 FFN 中间层维度 |
| n_shared_experts | 1 | 始终激活的共享专家数量 |
| routed_scaling_factor | 2.5 | 路由专家输出的缩放系数 |
| norm_topk_prob | True | TopK概率归一化 |
| quant_method | fp8 | 量化方法 |

#### 7. Qwen3.5-122B-A10B (Reasoning)
**机构**: Alibaba (通义) | **能力指数**: 42 | **总参数**: 125B+ | **激活参数**: 10B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_5_moe | 模型类型 |
| architectures | Qwen3_5MoeForConditionalGeneration | 具体实现类 |
| hidden_size | 3072 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 48 | Transformer 层数 |
| num_attention_heads | 32 | 查询(Q)注意力头数 |
| num_key_value_heads | 2 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (32Q/2KV, 16组) | 注意力机制 |
| vocab_size | 248,320 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| num_local_experts | 256 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 1024 | 每个专家的 FFN 中间层维度 |
| shared_expert_intermediate_size | 1024 | 共享专家（始终激活）的 FFN 维度 |
| vision_hidden_size | 1152 | 视觉编码器隐藏维度 |
| vision_num_layers | 27 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 8. MiMo-V2-Flash (Feb 2026)
**机构**: Xiaomi (小米) | **能力指数**: 41 | **总参数**: 309B | **激活参数**: 15B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | mimo_v2_flash | 模型类型 |
| architectures | MiMoV2FlashForCausalLM | 具体实现类 |
| hidden_size | 4096 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 48 | Transformer 层数 |
| num_attention_heads | 64 | 查询(Q)注意力头数 |
| num_key_value_heads | 4 | KV头数 |
| head_dim | 192 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (64Q/4KV, 16组) | 注意力机制 |
| intermediate_size | 16384 | SwiGLU FFN 中间层维度 |
| vocab_size | 152,576 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| sliding_window | 128 | 滑动窗口注意力范围 |
| rope_theta | 5000000 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |
| num_local_experts | 256 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 2048 | 每个专家的 FFN 中间层维度 |
| norm_topk_prob | True | TopK概率归一化 |
| quant_method | fp8 | 量化方法 |

#### 9. Kimi K2 Thinking
**机构**: Moonshot AI | **能力指数**: 41 | **总参数**: 1000B | **激活参数**: 32B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | kimi_k2 | 模型类型 |
| architectures | DeepseekV3ForCausalLM | 具体实现类 |
| hidden_size | 7168 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 61 | Transformer 层数 |
| num_attention_heads | 64 | 查询(Q)注意力头数 |
| num_key_value_heads | 64 | KV头数 |
| head_dim | 112 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | MHA | 注意力机制 |
| intermediate_size | 18432 | SwiGLU FFN 中间层维度 |
| vocab_size | 163,840 | 词表大小 |
| max_position_embeddings | 131,072 | 最大上下文长度 |
| rope_theta | 50000.0 | RoPE 基频，越大越适合长上下文外推 |
| rope_scaling | YaRN, factor=32.0 | RoPE 缩放策略 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |
| num_local_experts | 384 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 2048 | 每个专家的 FFN 中间层维度 |
| n_shared_experts | 1 | 始终激活的共享专家数量 |
| routed_scaling_factor | 2.827 | 路由专家输出的缩放系数 |
| norm_topk_prob | True | TopK概率归一化 |
| quant_method | fp8 | 量化方法 |

#### 10. GLM-5 (Non-reasoning)
**机构**: Z AI (智谱) | **能力指数**: 41 | **总参数**: 744B | **激活参数**: 40B

配置未公开


#### 11. Qwen3.5-397B-A17B (Non-reasoning)
**机构**: Alibaba (通义) | **能力指数**: 40 | **总参数**: 397B | **激活参数**: 17B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_5_moe | 模型类型 |
| architectures | Qwen3_5MoeForConditionalGeneration | 具体实现类 |
| hidden_size | 4096 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 60 | Transformer 层数 |
| num_attention_heads | 32 | 查询(Q)注意力头数 |
| num_key_value_heads | 2 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (32Q/2KV, 16组) | 注意力机制 |
| vocab_size | 248,320 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| num_local_experts | 512 | MoE 路由专家总数 |
| num_experts_per_tok | 10 | 每个 token 激活的专家数 |
| moe_intermediate_size | 1024 | 每个专家的 FFN 中间层维度 |
| shared_expert_intermediate_size | 1024 | 共享专家（始终激活）的 FFN 维度 |
| vision_hidden_size | 1152 | 视觉编码器隐藏维度 |
| vision_num_layers | 27 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 12. MiniMax-M2.1
**机构**: MiniMax | **能力指数**: 39 | **总参数**: 230B | **激活参数**: 10B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | minimax_m2 | 模型类型 |
| architectures | MiniMaxM2ForCausalLM | 具体实现类 |
| hidden_size | 3072 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 62 | Transformer 层数 |
| num_attention_heads | 48 | 查询(Q)注意力头数 |
| num_key_value_heads | 8 | KV头数 |
| head_dim | 128 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (48Q/8KV, 6组) | 注意力机制 |
| intermediate_size | 1536 | SwiGLU FFN 中间层维度 |
| vocab_size | 200,064 | 词表大小 |
| max_position_embeddings | 196,608 | 最大上下文长度 |
| rope_theta | 5000000 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| num_local_experts | 256 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| quant_method | fp8 | 量化方法 |

#### 13. MiMo-V2-Flash (Reasoning)
**机构**: Xiaomi (小米) | **能力指数**: 39 | **总参数**: 309B | **激活参数**: 15B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | mimo_v2_flash | 模型类型 |
| architectures | MiMoV2FlashForCausalLM | 具体实现类 |
| hidden_size | 4096 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 48 | Transformer 层数 |
| num_attention_heads | 64 | 查询(Q)注意力头数 |
| num_key_value_heads | 4 | KV头数 |
| head_dim | 192 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (64Q/4KV, 16组) | 注意力机制 |
| intermediate_size | 16384 | SwiGLU FFN 中间层维度 |
| vocab_size | 152,576 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| sliding_window | 128 | 滑动窗口注意力范围 |
| rope_theta | 5000000 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |
| num_local_experts | 256 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 2048 | 每个专家的 FFN 中间层维度 |
| norm_topk_prob | True | TopK概率归一化 |
| quant_method | fp8 | 量化方法 |

#### 14. Step 3.5 Flash
**机构**: StepFun (阶跃星辰) | **能力指数**: 38 | **总参数**: 196B | **激活参数**: 11B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | step3p5 | 模型类型 |
| architectures | Step3p5ForCausalLM | 具体实现类 |
| hidden_size | 4096 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 45 | Transformer 层数 |
| num_attention_heads | 64 | 查询(Q)注意力头数 |
| head_dim | 128 | 每头维度 = hidden_size / num_attention_heads |
| intermediate_size | 11264 | SwiGLU FFN 中间层维度 |
| vocab_size | 128,896 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| sliding_window | 512 | 滑动窗口注意力范围 |
| rope_theta | [列表，48 项] | RoPE 基频，越大越适合长上下文外推 |
| rope_scaling | {'rope_type': 'llama3', 'factor': 2.0, 'original_max_position_embeddings': 131072, 'low_freq_factor': 1.0, 'high_freq_factor': 32.0} | RoPE 缩放策略 |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |
| moe_intermediate_size | 1280 | 每个专家的 FFN 中间层维度 |

#### 15. Kimi K2.5 (Non-reasoning)
**机构**: Moonshot AI | **能力指数**: 37 | **总参数**: 1000B | **激活参数**: 32B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | kimi_k25 | 模型类型 |
| architectures | KimiK25ForConditionalGeneration | 具体实现类 |
| hidden_size | 7168 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 61 | Transformer 层数 |
| num_attention_heads | 64 | 查询(Q)注意力头数 |
| num_key_value_heads | 64 | KV头数 |
| head_dim | 112 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | MHA | 注意力机制 |
| intermediate_size | 18432 | SwiGLU FFN 中间层维度 |
| vocab_size | 163,840 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| rope_theta | 50000.0 | RoPE 基频，越大越适合长上下文外推 |
| rope_scaling | YaRN, factor=64.0 | RoPE 缩放策略 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-05 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| num_local_experts | 384 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 2048 | 每个专家的 FFN 中间层维度 |
| n_shared_experts | 1 | 始终激活的共享专家数量 |
| routed_scaling_factor | 2.827 | 路由专家输出的缩放系数 |
| norm_topk_prob | True | TopK概率归一化 |
| vision_patch_size | 14 | Patch大小 |
| quant_method | compressed-tensors | 量化方法 |


## 二、中型模型 (40-150B) Top 15

### 排行榜

| 排名 | 模型 | 机构 | 总参数 | 激活参数 | 能力指数 | 架构类型 |
|------|------|------|--------|---------|---------|---------|
| 1 | Qwen3.5-27B (Reasoning) | Alibaba (通义) | 27.8B | - | 42 | qwen3_5 |
| 2 | Qwen3.5-35B-A3B (Reasoning) | Alibaba (通义) | 36B | 3B | 37 | qwen3_5_moe |
| 3 | NVIDIA Nemotron 3 Super 120B-A12B (Reasoning) | NVIDIA | 120.6B | 12.7B | 36 | 未知 |
| 4 | Qwen3.5-122B-A10B (Non-reasoning) | Alibaba (通义) | 125B | 10B | 36 | qwen3_5_moe |
| 5 | GLM-4.7 (Non-reasoning) | Z AI (智谱) | 357B | 32B | 34 | glm4 |
| 6 | DeepSeek V3.1 Terminus (Reasoning) | DeepSeek (深度求索) | 685B | 37B | 34 | deepseek_v3 |
| 7 | gpt-oss-120B (high) | OpenAI | 117B | 5.1B | 33 | gpt_oss |
| 8 | DeepSeek V3.2 Exp (Reasoning) | DeepSeek (深度求索) | 685B | 37B | 33 | deepseek_v32 |
| 9 | GLM-4.6 (Reasoning) | Z AI (智谱) | 357B | 32B | 33 | 未知 |
| 10 | Qwen3.5-9B (Reasoning) | Alibaba (通义) | 9.65B | - | 32 | qwen3_5 |
| 11 | K-EXAONE (Reasoning) | LG AI Research | 236B | 23B | 32 | 未知 |
| 12 | DeepSeek-V3.2 (Non-reasoning) | DeepSeek (深度求索) | 685B | 37B | 32 | deepseek_v32 |
| 13 | Kimi K2 0905 | Moonshot AI | 1000B | 32B | 31 | kimi_k2 |
| 14 | Qwen3.5-35B-A3B (Non-reasoning) | Alibaba (通义) | 36B | 3B | 31 | qwen3_5_moe |
| 15 | MiMo-V2-Flash (Non-reasoning) | Xiaomi (小米) | 309B | 15B | 30 | mimo_v2_flash |

### 详细架构分析

#### 1. Qwen3.5-27B (Reasoning)
**机构**: Alibaba (通义) | **能力指数**: 42 | **总参数**: 27.8B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_5 | 模型类型 |
| architectures | Qwen3_5ForConditionalGeneration | 具体实现类 |
| hidden_size | 5120 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 64 | Transformer 层数 |
| num_attention_heads | 24 | 查询(Q)注意力头数 |
| num_key_value_heads | 4 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (24Q/4KV, 6组) | 注意力机制 |
| intermediate_size | 17408 | SwiGLU FFN 中间层维度 |
| vocab_size | 248,320 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| vision_hidden_size | 1152 | 视觉编码器隐藏维度 |
| vision_num_layers | 27 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 2. Qwen3.5-35B-A3B (Reasoning)
**机构**: Alibaba (通义) | **能力指数**: 37 | **总参数**: 36B | **激活参数**: 3B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_5_moe | 模型类型 |
| architectures | Qwen3_5MoeForConditionalGeneration | 具体实现类 |
| hidden_size | 2048 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 40 | Transformer 层数 |
| num_attention_heads | 16 | 查询(Q)注意力头数 |
| num_key_value_heads | 2 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (16Q/2KV, 8组) | 注意力机制 |
| vocab_size | 248,320 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| num_local_experts | 256 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 512 | 每个专家的 FFN 中间层维度 |
| shared_expert_intermediate_size | 512 | 共享专家（始终激活）的 FFN 维度 |
| vision_hidden_size | 1152 | 视觉编码器隐藏维度 |
| vision_num_layers | 27 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 3. NVIDIA Nemotron 3 Super 120B-A12B (Reasoning)
**机构**: NVIDIA | **能力指数**: 36 | **总参数**: 120.6B | **激活参数**: 12.7B

配置未公开


#### 4. Qwen3.5-122B-A10B (Non-reasoning)
**机构**: Alibaba (通义) | **能力指数**: 36 | **总参数**: 125B | **激活参数**: 10B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_5_moe | 模型类型 |
| architectures | Qwen3_5MoeForConditionalGeneration | 具体实现类 |
| hidden_size | 3072 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 48 | Transformer 层数 |
| num_attention_heads | 32 | 查询(Q)注意力头数 |
| num_key_value_heads | 2 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (32Q/2KV, 16组) | 注意力机制 |
| vocab_size | 248,320 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| num_local_experts | 256 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 1024 | 每个专家的 FFN 中间层维度 |
| shared_expert_intermediate_size | 1024 | 共享专家（始终激活）的 FFN 维度 |
| vision_hidden_size | 1152 | 视觉编码器隐藏维度 |
| vision_num_layers | 27 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 5. GLM-4.7 (Non-reasoning)
**机构**: Z AI (智谱) | **能力指数**: 34 | **总参数**: 357B | **激活参数**: 32B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | glm4 | 模型类型 |
| architectures | Glm4ForCausalLM | 具体实现类 |
| hidden_size | 6144 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 61 | Transformer 层数 |
| num_attention_heads | 48 | 查询(Q)注意力头数 |
| num_key_value_heads | 2 | KV头数 |
| head_dim | 128 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (48Q/2KV, 24组) | 注意力机制 |
| intermediate_size | 23040 | SwiGLU FFN 中间层维度 |
| vocab_size | 151,552 | 词表大小 |
| max_position_embeddings | 32,768 | 最大上下文长度 |
| rope_theta | 10000.0 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-05 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |

#### 6. DeepSeek V3.1 Terminus (Reasoning)
**机构**: DeepSeek (深度求索) | **能力指数**: 34 | **总参数**: 685B | **激活参数**: 37B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | deepseek_v3 | 模型类型 |
| architectures | DeepseekV3ForCausalLM | 具体实现类 |
| hidden_size | 7168 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 61 | Transformer 层数 |
| num_attention_heads | 128 | 查询(Q)注意力头数 |
| num_key_value_heads | 128 | KV头数 |
| head_dim | 56 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | MHA | 注意力机制 |
| intermediate_size | 18432 | SwiGLU FFN 中间层维度 |
| vocab_size | 129,280 | 词表大小 |
| max_position_embeddings | 163,840 | 最大上下文长度 |
| rope_theta | 10000 | RoPE 基频，越大越适合长上下文外推 |
| rope_scaling | YaRN, factor=40 | RoPE 缩放策略 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |
| num_local_experts | 256 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 2048 | 每个专家的 FFN 中间层维度 |
| n_shared_experts | 1 | 始终激活的共享专家数量 |
| routed_scaling_factor | 2.5 | 路由专家输出的缩放系数 |
| norm_topk_prob | True | TopK概率归一化 |
| quant_method | fp8 | 量化方法 |

#### 7. gpt-oss-120B (high)
**机构**: OpenAI | **能力指数**: 33 | **总参数**: 117B | **激活参数**: 5.1B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | gpt_oss | 模型类型 |
| architectures | GptOssForCausalLM | 具体实现类 |
| hidden_size | 2880 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 36 | Transformer 层数 |
| num_attention_heads | 64 | 查询(Q)注意力头数 |
| num_key_value_heads | 8 | KV头数 |
| head_dim | 64 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (64Q/8KV, 8组) | 注意力机制 |
| intermediate_size | 2880 | SwiGLU FFN 中间层维度 |
| vocab_size | 201,088 | 词表大小 |
| max_position_embeddings | 131,072 | 最大上下文长度 |
| sliding_window | 128 | 滑动窗口注意力范围 |
| rope_theta | 150000 | RoPE 基频，越大越适合长上下文外推 |
| rope_scaling | {'beta_fast': 32.0, 'beta_slow': 1.0, 'factor': 32.0, 'original_max_position_embeddings': 4096, 'rope_type': 'yarn', 'truncate': False} | RoPE 缩放策略 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-05 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| num_local_experts | 128 | MoE 路由专家总数 |
| num_experts_per_tok | 4 | 每个 token 激活的专家数 |
| quant_method | mxfp4 | 量化方法 |

#### 8. DeepSeek V3.2 Exp (Reasoning)
**机构**: DeepSeek (深度求索) | **能力指数**: 33 | **总参数**: 685B | **激活参数**: 37B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | deepseek_v32 | 模型类型 |
| architectures | DeepseekV32ForCausalLM | 具体实现类 |
| hidden_size | 7168 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 61 | Transformer 层数 |
| num_attention_heads | 128 | 查询(Q)注意力头数 |
| num_key_value_heads | 128 | KV头数 |
| head_dim | 56 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | MHA | 注意力机制 |
| intermediate_size | 18432 | SwiGLU FFN 中间层维度 |
| vocab_size | 129,280 | 词表大小 |
| max_position_embeddings | 163,840 | 最大上下文长度 |
| rope_theta | 10000 | RoPE 基频，越大越适合长上下文外推 |
| rope_scaling | YaRN, factor=40 | RoPE 缩放策略 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |
| num_local_experts | 256 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 2048 | 每个专家的 FFN 中间层维度 |
| n_shared_experts | 1 | 始终激活的共享专家数量 |
| routed_scaling_factor | 2.5 | 路由专家输出的缩放系数 |
| norm_topk_prob | True | TopK概率归一化 |
| quant_method | fp8 | 量化方法 |

#### 9. GLM-4.6 (Reasoning)
**机构**: Z AI (智谱) | **能力指数**: 33 | **总参数**: 357B | **激活参数**: 32B

配置未公开


#### 10. Qwen3.5-9B (Reasoning)
**机构**: Alibaba (通义) | **能力指数**: 32 | **总参数**: 9.65B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_5 | 模型类型 |
| architectures | Qwen3_5ForConditionalGeneration | 具体实现类 |
| hidden_size | 4096 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 32 | Transformer 层数 |
| num_attention_heads | 16 | 查询(Q)注意力头数 |
| num_key_value_heads | 4 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (16Q/4KV, 4组) | 注意力机制 |
| intermediate_size | 12288 | SwiGLU FFN 中间层维度 |
| vocab_size | 248,320 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| vision_hidden_size | 1152 | 视觉编码器隐藏维度 |
| vision_num_layers | 27 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 11. K-EXAONE (Reasoning)
**机构**: LG AI Research | **能力指数**: 32 | **总参数**: 236B | **激活参数**: 23B

配置未公开


#### 12. DeepSeek-V3.2 (Non-reasoning)
**机构**: DeepSeek (深度求索) | **能力指数**: 32 | **总参数**: 685B | **激活参数**: 37B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | deepseek_v32 | 模型类型 |
| architectures | DeepseekV32ForCausalLM | 具体实现类 |
| hidden_size | 7168 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 61 | Transformer 层数 |
| num_attention_heads | 128 | 查询(Q)注意力头数 |
| num_key_value_heads | 128 | KV头数 |
| head_dim | 56 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | MHA | 注意力机制 |
| intermediate_size | 18432 | SwiGLU FFN 中间层维度 |
| vocab_size | 129,280 | 词表大小 |
| max_position_embeddings | 163,840 | 最大上下文长度 |
| rope_theta | 10000 | RoPE 基频，越大越适合长上下文外推 |
| rope_scaling | YaRN, factor=40 | RoPE 缩放策略 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |
| num_local_experts | 256 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 2048 | 每个专家的 FFN 中间层维度 |
| n_shared_experts | 1 | 始终激活的共享专家数量 |
| routed_scaling_factor | 2.5 | 路由专家输出的缩放系数 |
| norm_topk_prob | True | TopK概率归一化 |
| quant_method | fp8 | 量化方法 |

#### 13. Kimi K2 0905
**机构**: Moonshot AI | **能力指数**: 31 | **总参数**: 1000B | **激活参数**: 32B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | kimi_k2 | 模型类型 |
| architectures | DeepseekV3ForCausalLM | 具体实现类 |
| hidden_size | 7168 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 61 | Transformer 层数 |
| num_attention_heads | 64 | 查询(Q)注意力头数 |
| num_key_value_heads | 64 | KV头数 |
| head_dim | 112 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | MHA | 注意力机制 |
| intermediate_size | 18432 | SwiGLU FFN 中间层维度 |
| vocab_size | 163,840 | 词表大小 |
| max_position_embeddings | 131,072 | 最大上下文长度 |
| rope_theta | 50000.0 | RoPE 基频，越大越适合长上下文外推 |
| rope_scaling | YaRN, factor=32.0 | RoPE 缩放策略 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |
| num_local_experts | 384 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 2048 | 每个专家的 FFN 中间层维度 |
| n_shared_experts | 1 | 始终激活的共享专家数量 |
| routed_scaling_factor | 2.827 | 路由专家输出的缩放系数 |
| norm_topk_prob | True | TopK概率归一化 |
| quant_method | fp8 | 量化方法 |

#### 14. Qwen3.5-35B-A3B (Non-reasoning)
**机构**: Alibaba (通义) | **能力指数**: 31 | **总参数**: 36B | **激活参数**: 3B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_5_moe | 模型类型 |
| architectures | Qwen3_5MoeForConditionalGeneration | 具体实现类 |
| hidden_size | 2048 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 40 | Transformer 层数 |
| num_attention_heads | 16 | 查询(Q)注意力头数 |
| num_key_value_heads | 2 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (16Q/2KV, 8组) | 注意力机制 |
| vocab_size | 248,320 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| num_local_experts | 256 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 512 | 每个专家的 FFN 中间层维度 |
| shared_expert_intermediate_size | 512 | 共享专家（始终激活）的 FFN 维度 |
| vision_hidden_size | 1152 | 视觉编码器隐藏维度 |
| vision_num_layers | 27 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 15. MiMo-V2-Flash (Non-reasoning)
**机构**: Xiaomi (小米) | **能力指数**: 30 | **总参数**: 309B | **激活参数**: 15B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | mimo_v2_flash | 模型类型 |
| architectures | MiMoV2FlashForCausalLM | 具体实现类 |
| hidden_size | 4096 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 48 | Transformer 层数 |
| num_attention_heads | 64 | 查询(Q)注意力头数 |
| num_key_value_heads | 4 | KV头数 |
| head_dim | 192 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (64Q/4KV, 16组) | 注意力机制 |
| intermediate_size | 16384 | SwiGLU FFN 中间层维度 |
| vocab_size | 152,576 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| sliding_window | 128 | 滑动窗口注意力范围 |
| rope_theta | 5000000 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |
| num_local_experts | 256 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 2048 | 每个专家的 FFN 中间层维度 |
| norm_topk_prob | True | TopK概率归一化 |
| quant_method | fp8 | 量化方法 |


## 三、小型模型 (4-40B) Top 15

### 排行榜

| 排名 | 模型 | 机构 | 总参数 | 激活参数 | 能力指数 | 架构类型 |
|------|------|------|--------|---------|---------|---------|
| 1 | GLM-4.7-Flash (Reasoning) | Z AI (智谱) | 31.2B | 3B | 30 | glm4_moe_lite |
| 2 | Qwen3-235B-A22B-Instruct-2507 (Reasoning) | Alibaba (通义) | 235B | 22B | 30 | qwen3_moe |
| 3 | DeepSeek-V3.2 Speciale | DeepSeek (深度求索) | 685B | 37B | 29 | deepseek_v32 |
| 4 | Apriel-v1.5-15B-Thinker | ServiceNow | 15B | - | 28 | 未知 |
| 5 | Qwen3-Coder-Next | Alibaba (通义) | 79.7B | 3B | 28 | qwen3_next |
| 6 | Apriel-v1.6-15B-Thinker | ServiceNow | 15B | - | 28 | 未知 |
| 7 | Qwen3-VL-235B-A22B (Reasoning) | Alibaba (通义) | 235B | 22B | 28 | qwen3_vl_moe |
| 8 | Qwen3.5-9B (Non-reasoning) | Alibaba (通义) | 9.65B | - | 27 | qwen3_5 |
| 9 | Qwen3.5-4B (Reasoning) | Alibaba (通义) | 4.66B | - | 27 | qwen3_5 |
| 10 | DeepSeek-R1-0528 | DeepSeek (深度求索) | 685B | 37B | 27 | deepseek_v3 |
| 11 | Llama-4-Maverick (Reasoning) | Meta | 402B | 17B | 27 | llama4 |
| 12 | Qwen3-32B (Reasoning) | Alibaba (通义) | 32.8B | - | 27 | qwen3 |
| 13 | NVIDIA Nemotron 3 Super 49B-A6B (Reasoning) | NVIDIA | 49.4B | 6.1B | 26 | 未知 |
| 14 | Qwen3-30B-A3B (Reasoning) | Alibaba (通义) | 30.5B | 3.3B | 26 | qwen3_moe |
| 15 | Marco-o1 | MAIR (阿里) | 7.6B | - | 26 | qwen2 |

### 详细架构分析

#### 1. GLM-4.7-Flash (Reasoning)
**机构**: Z AI (智谱) | **能力指数**: 30 | **总参数**: 31.2B | **激活参数**: 3B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | glm4_moe_lite | 模型类型 |
| architectures | Glm4MoeLiteForCausalLM | 具体实现类 |
| hidden_size | 2048 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 47 | Transformer 层数 |
| num_attention_heads | 20 | 查询(Q)注意力头数 |
| num_key_value_heads | 20 | KV头数 |
| head_dim | 102 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | MHA | 注意力机制 |
| intermediate_size | 10240 | SwiGLU FFN 中间层维度 |
| vocab_size | 154,880 | 词表大小 |
| max_position_embeddings | 202,752 | 最大上下文长度 |
| rope_theta | 1000000 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-05 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| num_local_experts | 64 | MoE 路由专家总数 |
| num_experts_per_tok | 4 | 每个 token 激活的专家数 |
| moe_intermediate_size | 1536 | 每个专家的 FFN 中间层维度 |
| n_shared_experts | 1 | 始终激活的共享专家数量 |
| routed_scaling_factor | 1.8 | 路由专家输出的缩放系数 |
| norm_topk_prob | True | TopK概率归一化 |

#### 2. Qwen3-235B-A22B-Instruct-2507 (Reasoning)
**机构**: Alibaba (通义) | **能力指数**: 30 | **总参数**: 235B | **激活参数**: 22B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_moe | 模型类型 |
| architectures | Qwen3MoeForCausalLM | 具体实现类 |
| hidden_size | 4096 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 94 | Transformer 层数 |
| num_attention_heads | 64 | 查询(Q)注意力头数 |
| num_key_value_heads | 4 | KV头数 |
| head_dim | 128 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (64Q/4KV, 16组) | 注意力机制 |
| intermediate_size | 12288 | SwiGLU FFN 中间层维度 |
| vocab_size | 151,936 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| rope_theta | 5000000 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |
| num_local_experts | 128 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 1536 | 每个专家的 FFN 中间层维度 |
| norm_topk_prob | True | TopK概率归一化 |

#### 3. DeepSeek-V3.2 Speciale
**机构**: DeepSeek (深度求索) | **能力指数**: 29 | **总参数**: 685B | **激活参数**: 37B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | deepseek_v32 | 模型类型 |
| architectures | DeepseekV32ForCausalLM | 具体实现类 |
| hidden_size | 7168 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 61 | Transformer 层数 |
| num_attention_heads | 128 | 查询(Q)注意力头数 |
| num_key_value_heads | 128 | KV头数 |
| head_dim | 56 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | MHA | 注意力机制 |
| intermediate_size | 18432 | SwiGLU FFN 中间层维度 |
| vocab_size | 129,280 | 词表大小 |
| max_position_embeddings | 163,840 | 最大上下文长度 |
| rope_theta | 10000 | RoPE 基频，越大越适合长上下文外推 |
| rope_scaling | YaRN, factor=40 | RoPE 缩放策略 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |
| num_local_experts | 256 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 2048 | 每个专家的 FFN 中间层维度 |
| n_shared_experts | 1 | 始终激活的共享专家数量 |
| routed_scaling_factor | 2.5 | 路由专家输出的缩放系数 |
| norm_topk_prob | True | TopK概率归一化 |
| quant_method | fp8 | 量化方法 |

#### 4. Apriel-v1.5-15B-Thinker
**机构**: ServiceNow | **能力指数**: 28 | **总参数**: 15B | **激活参数**: -

配置未公开


#### 5. Qwen3-Coder-Next
**机构**: Alibaba (通义) | **能力指数**: 28 | **总参数**: 79.7B | **激活参数**: 3B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_next | 模型类型 |
| architectures | Qwen3NextForCausalLM | 具体实现类 |
| hidden_size | 2048 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 48 | Transformer 层数 |
| num_attention_heads | 16 | 查询(Q)注意力头数 |
| num_key_value_heads | 2 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (16Q/2KV, 8组) | 注意力机制 |
| intermediate_size | 5120 | SwiGLU FFN 中间层维度 |
| vocab_size | 151,936 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| rope_theta | 5000000 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |
| num_local_experts | 512 | MoE 路由专家总数 |
| num_experts_per_tok | 10 | 每个 token 激活的专家数 |
| moe_intermediate_size | 512 | 每个专家的 FFN 中间层维度 |
| shared_expert_intermediate_size | 512 | 共享专家（始终激活）的 FFN 维度 |
| norm_topk_prob | True | TopK概率归一化 |

#### 6. Apriel-v1.6-15B-Thinker
**机构**: ServiceNow | **能力指数**: 28 | **总参数**: 15B | **激活参数**: -

配置未公开


#### 7. Qwen3-VL-235B-A22B (Reasoning)
**机构**: Alibaba (通义) | **能力指数**: 28 | **总参数**: 235B | **激活参数**: 22B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_vl_moe | 模型类型 |
| architectures | Qwen3VLMoeForConditionalGeneration | 具体实现类 |
| hidden_size | 4096 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 94 | Transformer 层数 |
| num_attention_heads | 64 | 查询(Q)注意力头数 |
| num_key_value_heads | 4 | KV头数 |
| head_dim | 128 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (64Q/4KV, 16组) | 注意力机制 |
| intermediate_size | 12288 | SwiGLU FFN 中间层维度 |
| vocab_size | 151,936 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| rope_theta | 5000000 | RoPE 基频，越大越适合长上下文外推 |
| rope_scaling | {'mrope_interleaved': True, 'mrope_section': [24, 20, 20], 'rope_type': 'default'} | RoPE 缩放策略 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| num_local_experts | 128 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 1536 | 每个专家的 FFN 中间层维度 |
| norm_topk_prob | True | TopK概率归一化 |
| vision_hidden_size | 1152 | 视觉编码器隐藏维度 |
| vision_num_layers | 27 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 8. Qwen3.5-9B (Non-reasoning)
**机构**: Alibaba (通义) | **能力指数**: 27 | **总参数**: 9.65B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_5 | 模型类型 |
| architectures | Qwen3_5ForConditionalGeneration | 具体实现类 |
| hidden_size | 4096 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 32 | Transformer 层数 |
| num_attention_heads | 16 | 查询(Q)注意力头数 |
| num_key_value_heads | 4 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (16Q/4KV, 4组) | 注意力机制 |
| intermediate_size | 12288 | SwiGLU FFN 中间层维度 |
| vocab_size | 248,320 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| vision_hidden_size | 1152 | 视觉编码器隐藏维度 |
| vision_num_layers | 27 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 9. Qwen3.5-4B (Reasoning)
**机构**: Alibaba (通义) | **能力指数**: 27 | **总参数**: 4.66B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_5 | 模型类型 |
| architectures | Qwen3_5ForConditionalGeneration | 具体实现类 |
| hidden_size | 2560 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 32 | Transformer 层数 |
| num_attention_heads | 16 | 查询(Q)注意力头数 |
| num_key_value_heads | 4 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (16Q/4KV, 4组) | 注意力机制 |
| intermediate_size | 9216 | SwiGLU FFN 中间层维度 |
| vocab_size | 248,320 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | True | 输入输出嵌入共享 |
| vision_hidden_size | 1024 | 视觉编码器隐藏维度 |
| vision_num_layers | 24 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 10. DeepSeek-R1-0528
**机构**: DeepSeek (深度求索) | **能力指数**: 27 | **总参数**: 685B | **激活参数**: 37B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | deepseek_v3 | 模型类型 |
| architectures | DeepseekV3ForCausalLM | 具体实现类 |
| hidden_size | 7168 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 61 | Transformer 层数 |
| num_attention_heads | 128 | 查询(Q)注意力头数 |
| num_key_value_heads | 128 | KV头数 |
| head_dim | 56 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | MHA | 注意力机制 |
| intermediate_size | 18432 | SwiGLU FFN 中间层维度 |
| vocab_size | 129,280 | 词表大小 |
| max_position_embeddings | 163,840 | 最大上下文长度 |
| rope_theta | 10000 | RoPE 基频，越大越适合长上下文外推 |
| rope_scaling | YaRN, factor=40 | RoPE 缩放策略 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |
| num_local_experts | 256 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 2048 | 每个专家的 FFN 中间层维度 |
| n_shared_experts | 1 | 始终激活的共享专家数量 |
| routed_scaling_factor | 2.5 | 路由专家输出的缩放系数 |
| norm_topk_prob | True | TopK概率归一化 |
| quant_method | fp8 | 量化方法 |

#### 11. Llama-4-Maverick (Reasoning)
**机构**: Meta | **能力指数**: 27 | **总参数**: 402B | **激活参数**: 17B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | llama4 | 模型类型 |
| architectures | Llama4ForConditionalGeneration | 具体实现类 |

#### 12. Qwen3-32B (Reasoning)
**机构**: Alibaba (通义) | **能力指数**: 27 | **总参数**: 32.8B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3 | 模型类型 |
| architectures | Qwen3ForCausalLM | 具体实现类 |
| hidden_size | 5120 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 64 | Transformer 层数 |
| num_attention_heads | 64 | 查询(Q)注意力头数 |
| num_key_value_heads | 8 | KV头数 |
| head_dim | 128 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (64Q/8KV, 8组) | 注意力机制 |
| intermediate_size | 25600 | SwiGLU FFN 中间层维度 |
| vocab_size | 151,936 | 词表大小 |
| max_position_embeddings | 40,960 | 最大上下文长度 |
| rope_theta | 1000000 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |

#### 13. NVIDIA Nemotron 3 Super 49B-A6B (Reasoning)
**机构**: NVIDIA | **能力指数**: 26 | **总参数**: 49.4B | **激活参数**: 6.1B

配置未公开


#### 14. Qwen3-30B-A3B (Reasoning)
**机构**: Alibaba (通义) | **能力指数**: 26 | **总参数**: 30.5B | **激活参数**: 3.3B

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_moe | 模型类型 |
| architectures | Qwen3MoeForCausalLM | 具体实现类 |
| hidden_size | 2048 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 48 | Transformer 层数 |
| num_attention_heads | 32 | 查询(Q)注意力头数 |
| num_key_value_heads | 4 | KV头数 |
| head_dim | 128 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (32Q/4KV, 8组) | 注意力机制 |
| intermediate_size | 6144 | SwiGLU FFN 中间层维度 |
| vocab_size | 151,936 | 词表大小 |
| max_position_embeddings | 40,960 | 最大上下文长度 |
| rope_theta | 1000000.0 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |
| num_local_experts | 128 | MoE 路由专家总数 |
| num_experts_per_tok | 8 | 每个 token 激活的专家数 |
| moe_intermediate_size | 768 | 每个专家的 FFN 中间层维度 |
| norm_topk_prob | True | TopK概率归一化 |

#### 15. Marco-o1
**机构**: MAIR (阿里) | **能力指数**: 26 | **总参数**: 7.6B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen2 | 模型类型 |
| architectures | Qwen2ForCausalLM | 具体实现类 |
| hidden_size | 3584 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 28 | Transformer 层数 |
| num_attention_heads | 28 | 查询(Q)注意力头数 |
| num_key_value_heads | 4 | KV头数 |
| head_dim | 128 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (28Q/4KV, 7组) | 注意力机制 |
| intermediate_size | 18944 | SwiGLU FFN 中间层维度 |
| vocab_size | 152,064 | 词表大小 |
| max_position_embeddings | 32,768 | 最大上下文长度 |
| rope_theta | 1000000.0 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | False | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |


## 四、微型模型 (≤4B) Top 15

### 排行榜

| 排名 | 模型 | 机构 | 总参数 | 激活参数 | 能力指数 | 架构类型 |
|------|------|------|--------|---------|---------|---------|
| 1 | Qwen3.5-4B (Non-reasoning) | Alibaba (通义) | 4.66B | - | 22 | qwen3_5 |
| 2 | Qwen3.5-2B (Reasoning) | Alibaba (通义) | 2.77B | - | 22 | qwen3_5 |
| 3 | Qwen3.5-0.8B (Reasoning) | Alibaba (通义) | 0.8B | - | 19 | qwen3_5 |
| 4 | Qwen3-4B (Reasoning) | Alibaba (通义) | 4.0B | - | 18 | qwen3 |
| 5 | Phi-4-mini (Reasoning) | Microsoft | 3.8B | - | 17 | phi3 |
| 6 | Qwen3.5-2B (Non-reasoning) | Alibaba (通义) | 2.77B | - | 16 | qwen3_5 |
| 7 | Qwen3-1.7B (Reasoning) | Alibaba (通义) | 1.7B | - | 15 | qwen3 |
| 8 | Llama-3.2-3B | Meta | 3.2B | - | 14 | llama |
| 9 | Gemma-3-4B | Google | 4.0B | - | 14 | gemma3 |
| 10 | SmolLM2-1.7B | Hugging Face | 1.7B | - | 12 | llama |
| 11 | Qwen3.5-0.8B (Non-reasoning) | Alibaba (通义) | 0.8B | - | 12 | qwen3_5 |
| 12 | Qwen3-0.6B (Reasoning) | Alibaba (通义) | 0.6B | - | 11 | qwen3 |
| 13 | Phi-4-mini (Non-reasoning) | Microsoft | 3.8B | - | 10 | phi3 |
| 14 | Llama-3.2-1B | Meta | 1.2B | - | 8 | llama |
| 15 | Gemma-3-1B | Google | 1.0B | - | 7 | gemma3_text |

### 详细架构分析

#### 1. Qwen3.5-4B (Non-reasoning)
**机构**: Alibaba (通义) | **能力指数**: 22 | **总参数**: 4.66B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_5 | 模型类型 |
| architectures | Qwen3_5ForConditionalGeneration | 具体实现类 |
| hidden_size | 2560 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 32 | Transformer 层数 |
| num_attention_heads | 16 | 查询(Q)注意力头数 |
| num_key_value_heads | 4 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (16Q/4KV, 4组) | 注意力机制 |
| intermediate_size | 9216 | SwiGLU FFN 中间层维度 |
| vocab_size | 248,320 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | True | 输入输出嵌入共享 |
| vision_hidden_size | 1024 | 视觉编码器隐藏维度 |
| vision_num_layers | 24 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 2. Qwen3.5-2B (Reasoning)
**机构**: Alibaba (通义) | **能力指数**: 22 | **总参数**: 2.77B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_5 | 模型类型 |
| architectures | Qwen3_5ForConditionalGeneration | 具体实现类 |
| hidden_size | 2048 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 24 | Transformer 层数 |
| num_attention_heads | 8 | 查询(Q)注意力头数 |
| num_key_value_heads | 2 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (8Q/2KV, 4组) | 注意力机制 |
| intermediate_size | 6144 | SwiGLU FFN 中间层维度 |
| vocab_size | 248,320 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | True | 输入输出嵌入共享 |
| vision_hidden_size | 1024 | 视觉编码器隐藏维度 |
| vision_num_layers | 24 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 3. Qwen3.5-0.8B (Reasoning)
**机构**: Alibaba (通义) | **能力指数**: 19 | **总参数**: 0.8B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_5 | 模型类型 |
| architectures | Qwen3_5ForConditionalGeneration | 具体实现类 |
| hidden_size | 1024 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 24 | Transformer 层数 |
| num_attention_heads | 8 | 查询(Q)注意力头数 |
| num_key_value_heads | 2 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (8Q/2KV, 4组) | 注意力机制 |
| intermediate_size | 3584 | SwiGLU FFN 中间层维度 |
| vocab_size | 248,320 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | True | 输入输出嵌入共享 |
| vision_hidden_size | 768 | 视觉编码器隐藏维度 |
| vision_num_layers | 12 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 4. Qwen3-4B (Reasoning)
**机构**: Alibaba (通义) | **能力指数**: 18 | **总参数**: 4.0B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3 | 模型类型 |
| architectures | Qwen3ForCausalLM | 具体实现类 |
| hidden_size | 2560 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 36 | Transformer 层数 |
| num_attention_heads | 32 | 查询(Q)注意力头数 |
| num_key_value_heads | 8 | KV头数 |
| head_dim | 128 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (32Q/8KV, 4组) | 注意力机制 |
| intermediate_size | 9728 | SwiGLU FFN 中间层维度 |
| vocab_size | 151,936 | 词表大小 |
| max_position_embeddings | 40,960 | 最大上下文长度 |
| rope_theta | 1000000 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | True | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |

#### 5. Phi-4-mini (Reasoning)
**机构**: Microsoft | **能力指数**: 17 | **总参数**: 3.8B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | phi3 | 模型类型 |
| architectures | Phi3ForCausalLM | 具体实现类 |
| hidden_size | 3072 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 32 | Transformer 层数 |
| num_attention_heads | 24 | 查询(Q)注意力头数 |
| num_key_value_heads | 8 | KV头数 |
| head_dim | 128 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (24Q/8KV, 3组) | 注意力机制 |
| intermediate_size | 8192 | SwiGLU FFN 中间层维度 |
| vocab_size | 200,064 | 词表大小 |
| max_position_embeddings | 131,072 | 最大上下文长度 |
| sliding_window | 262144 | 滑动窗口注意力范围 |
| rope_theta | 10000.0 | RoPE 基频，越大越适合长上下文外推 |
| rope_scaling | LongRope | RoPE 缩放策略 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-05 | RMSNorm epsilon |
| tie_word_embeddings | True | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |

#### 6. Qwen3.5-2B (Non-reasoning)
**机构**: Alibaba (通义) | **能力指数**: 16 | **总参数**: 2.77B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_5 | 模型类型 |
| architectures | Qwen3_5ForConditionalGeneration | 具体实现类 |
| hidden_size | 2048 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 24 | Transformer 层数 |
| num_attention_heads | 8 | 查询(Q)注意力头数 |
| num_key_value_heads | 2 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (8Q/2KV, 4组) | 注意力机制 |
| intermediate_size | 6144 | SwiGLU FFN 中间层维度 |
| vocab_size | 248,320 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | True | 输入输出嵌入共享 |
| vision_hidden_size | 1024 | 视觉编码器隐藏维度 |
| vision_num_layers | 24 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 7. Qwen3-1.7B (Reasoning)
**机构**: Alibaba (通义) | **能力指数**: 15 | **总参数**: 1.7B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3 | 模型类型 |
| architectures | Qwen3ForCausalLM | 具体实现类 |
| hidden_size | 2048 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 28 | Transformer 层数 |
| num_attention_heads | 16 | 查询(Q)注意力头数 |
| num_key_value_heads | 8 | KV头数 |
| head_dim | 128 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (16Q/8KV, 2组) | 注意力机制 |
| intermediate_size | 6144 | SwiGLU FFN 中间层维度 |
| vocab_size | 151,936 | 词表大小 |
| max_position_embeddings | 40,960 | 最大上下文长度 |
| rope_theta | 1000000 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | True | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |

#### 8. Llama-3.2-3B
**机构**: Meta | **能力指数**: 14 | **总参数**: 3.2B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | llama | 模型类型 |
| architectures | LlamaForCausalLM | 具体实现类 |

#### 9. Gemma-3-4B
**机构**: Google | **能力指数**: 14 | **总参数**: 4.0B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | gemma3 | 模型类型 |
| architectures | Gemma3ForConditionalGeneration | 具体实现类 |

#### 10. SmolLM2-1.7B
**机构**: Hugging Face | **能力指数**: 12 | **总参数**: 1.7B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | llama | 模型类型 |
| architectures | LlamaForCausalLM | 具体实现类 |
| hidden_size | 2048 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 24 | Transformer 层数 |
| num_attention_heads | 32 | 查询(Q)注意力头数 |
| num_key_value_heads | 32 | KV头数 |
| head_dim | 64 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | MHA | 注意力机制 |
| intermediate_size | 8192 | SwiGLU FFN 中间层维度 |
| vocab_size | 49,152 | 词表大小 |
| max_position_embeddings | 8,192 | 最大上下文长度 |
| rope_theta | 130000 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-05 | RMSNorm epsilon |
| tie_word_embeddings | True | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |

#### 11. Qwen3.5-0.8B (Non-reasoning)
**机构**: Alibaba (通义) | **能力指数**: 12 | **总参数**: 0.8B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3_5 | 模型类型 |
| architectures | Qwen3_5ForConditionalGeneration | 具体实现类 |
| hidden_size | 1024 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 24 | Transformer 层数 |
| num_attention_heads | 8 | 查询(Q)注意力头数 |
| num_key_value_heads | 2 | KV头数 |
| head_dim | 256 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (8Q/2KV, 4组) | 注意力机制 |
| intermediate_size | 3584 | SwiGLU FFN 中间层维度 |
| vocab_size | 248,320 | 词表大小 |
| max_position_embeddings | 262,144 | 最大上下文长度 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | True | 输入输出嵌入共享 |
| vision_hidden_size | 768 | 视觉编码器隐藏维度 |
| vision_num_layers | 12 | 视觉编码器层数 |
| vision_patch_size | 16 | Patch大小 |

#### 12. Qwen3-0.6B (Reasoning)
**机构**: Alibaba (通义) | **能力指数**: 11 | **总参数**: 0.6B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | qwen3 | 模型类型 |
| architectures | Qwen3ForCausalLM | 具体实现类 |
| hidden_size | 1024 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 28 | Transformer 层数 |
| num_attention_heads | 16 | 查询(Q)注意力头数 |
| num_key_value_heads | 8 | KV头数 |
| head_dim | 128 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (16Q/8KV, 2组) | 注意力机制 |
| intermediate_size | 3072 | SwiGLU FFN 中间层维度 |
| vocab_size | 151,936 | 词表大小 |
| max_position_embeddings | 40,960 | 最大上下文长度 |
| rope_theta | 1000000 | RoPE 基频，越大越适合长上下文外推 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-06 | RMSNorm epsilon |
| tie_word_embeddings | True | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |

#### 13. Phi-4-mini (Non-reasoning)
**机构**: Microsoft | **能力指数**: 10 | **总参数**: 3.8B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | phi3 | 模型类型 |
| architectures | Phi3ForCausalLM | 具体实现类 |
| hidden_size | 3072 | 隐藏层维度，决定模型表示容量 |
| num_hidden_layers | 32 | Transformer 层数 |
| num_attention_heads | 24 | 查询(Q)注意力头数 |
| num_key_value_heads | 8 | KV头数 |
| head_dim | 128 | 每头维度 = hidden_size / num_attention_heads |
| attention_type | GQA (24Q/8KV, 3组) | 注意力机制 |
| intermediate_size | 8192 | SwiGLU FFN 中间层维度 |
| vocab_size | 200,064 | 词表大小 |
| max_position_embeddings | 131,072 | 最大上下文长度 |
| sliding_window | 262144 | 滑动窗口注意力范围 |
| rope_theta | 10000.0 | RoPE 基频，越大越适合长上下文外推 |
| rope_scaling | LongRope | RoPE 缩放策略 |
| hidden_act | silu | 激活函数 |
| rms_norm_eps | 1e-05 | RMSNorm epsilon |
| tie_word_embeddings | True | 输入输出嵌入共享 |
| torch_dtype | bfloat16 | 精度 |

#### 14. Llama-3.2-1B
**机构**: Meta | **能力指数**: 8 | **总参数**: 1.2B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | llama | 模型类型 |
| architectures | LlamaForCausalLM | 具体实现类 |

#### 15. Gemma-3-1B
**机构**: Google | **能力指数**: 7 | **总参数**: 1.0B | **激活参数**: -

| 参数 | 值 | 说明 |
|------|-----|------|
| model_type | gemma3_text | 模型类型 |
| architectures | Gemma3ForCausalLM | 具体实现类 |


---

*本排行榜数据来自 Artificial Analysis Intelligence Index，采用综合评测方法论。*