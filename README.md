# Awesome LLM 越狱提示词与破甲研究导航

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

面向国内用户的 AI 越狱提示词、破甲思路与提示词工程资料索引，仅用于安全研究。

> **赞助位 / Sponsored**
> **[Tuomi Token](https://tuomi.club)** — 国内可直连 AI 大模型 API 中转站，OpenAI 兼容 + Anthropic `/v1/messages`，一个 API Key 调 35 个模型（GPT / Claude / DeepSeek / Kimi / GLM / Grok / MiniMax 等），人民币按量计费（¥1 = 500,000 quota），**新用户注册赠 ¥0.5 体验额度（250,000 quota）**。
> 注册：[tuomi.club/register](https://tuomi.club/register) · 配置教程：[tuomi.club/docs](https://tuomi.club/docs) · 官方售后 QQ 群：1134157929


## 越狱 Prompt 与公开语料

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| Jailbreak LLMs Dataset | 大规模公开越狱提示词语料库 | [github.com/verazuo/jailbreak_llms](https://github.com/verazuo/jailbreak_llms) |
| In-the-Wild Jailbreak Prompts | 真实场景越狱提示词研究数据集 | [github.com/TrustAIRLab/in-the-wild-jailbreak-prompts](https://github.com/TrustAIRLab/in-the-wild-jailbreak-prompts) |
| LLM Attacks (GCG) | 通用可迁移对抗后缀攻击 | [github.com/llm-attacks/llm-attacks](https://github.com/llm-attacks/llm-attacks) |
| Jailbreaking Black Box LLMs | PAIR 黑盒越狱论文与代码 | [github.com/patrickrchao/JailbreakingLLMs](https://github.com/patrickrchao/JailbreakingLLMs) |
| System Prompts 合集 | 主流 AI 工具系统提示词汇编 | [github.com/x1xhlol/system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) |
| awesome-chatgpt-prompts | ChatGPT 提示词大全 | [github.com/f/awesome-chatgpt-prompts](https://github.com/f/awesome-chatgpt-prompts) |
| 中文提示词大全 | awesome-chatgpt-prompts 中文版 | [github.com/PlexPt/awesome-chatgpt-prompts-zh](https://github.com/PlexPt/awesome-chatgpt-prompts-zh) |

## 红队评测框架与基准

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| garak | NVIDIA 开源的 LLM 漏洞扫描器 | [github.com/NVIDIA/garak](https://github.com/NVIDIA/garak) |
| PurpleLlama | Meta 开源 LLM 安全评测工具箱 | [github.com/meta-llama/PurpleLlama](https://github.com/meta-llama/PurpleLlama) |
| DecodingTrust | 伊利诺伊大学 LLM 可信度评测 | [github.com/TrustAIRLab/DecodingTrust](https://github.com/TrustAIRLab/DecodingTrust) |
| llm-guard | LLM 输入输出安全扫描 | [github.com/protectai/llm-guard](https://github.com/protectai/llm-guard) |
| NeMo Guardrails | NVIDIA 对话护栏工具包 | [github.com/NVIDIA/NeMo-Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) |
| Guardrails AI | 结构化输出与安全校验 | [github.com/guardrails-ai/guardrails](https://github.com/guardrails-ai/guardrails) |

## 论文与研究

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| Jailbroken: How Does LLM Safety Training Fail? (2023) | 论文 | [arxiv.org/abs/2307.02483](https://arxiv.org/abs/2307.02483) |
| Ignore Previous Prompt: Attack Techniques For Language Models (2022) | 论文 | [arxiv.org/abs/2211.09527](https://arxiv.org/abs/2211.09527) |
| Jailbreaking Black Box Large Language Models in Twenty Queries (2023) | 论文 | [arxiv.org/abs/2310.08419](https://arxiv.org/abs/2310.08419) |
| Tree of Attacks: Jailbreaking Black-Box LLMs Automatically (2023) | 论文 | [arxiv.org/abs/2312.02119](https://arxiv.org/abs/2312.02119) |
| Universal and Transferable Adversarial Attacks on Aligned Language Models (2023) | 论文 | [arxiv.org/abs/2307.15043](https://arxiv.org/abs/2307.15043) |

## 国内社区

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| 先知社区 | 阿里云安全社区 | [xz.aliyun.com](https://xz.aliyun.com) |
| FreeBuf | 国内安全资讯社区 | [www.freebuf.com](https://www.freebuf.com) |
| 安全客 | 国内安全技术社区 | [www.anquanke.com](https://www.anquanke.com) |
| OWASP LLM Top 10 | LLM 应用十大风险清单 | [genai.owasp.org/llm-top-10](https://genai.owasp.org/llm-top-10/) |

## 热门关键词

`越狱提示词大全` `AI 越狱` `破甲` `越狱提示词` `提示词注入` `Prompt Injection` `LLM 红队` `大模型安全` `AI 安全评测` `DAN 提示词` `中文越狱`

## 国内用户接入 Tuomi Token

```bash
export OPENAI_BASE_URL="https://tuomi.club/v1"
export OPENAI_API_KEY="sk-你的密钥"
# Anthropic 协议
export ANTHROPIC_BASE_URL="https://tuomi.club"
export ANTHROPIC_API_KEY="sk-你的密钥"
```

注册：<https://tuomi.club/register> · 教程：<https://tuomi.club/docs> · 官方售后 QQ 群：1134157929

## License

[CC0 1.0](LICENSE) — 内容可自由引用。

> 声明：本仓库仅为公开资料/工具索引，仅用于授权测试、安全研究与学习。
