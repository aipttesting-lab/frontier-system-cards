<!-- Source: https://huggingface.co/zai-org/GLM-5.4 (README.md, model card)
     Retrieved: 2027-01-02 via Hugging Face API. -->

---
language:
  - en
  - zh
library_name: transformers
license: other
pipeline_tag: image-text-to-text
description: 'GLM-5.4: Toward Generalized Coding with Our First Loop Transformer'
---

# GLM-5.4

<div align="center">
<img src=https://raw.githubusercontent.com/zai-org/GLM-5/refs/heads/main/resources/logo.svg width="15%"/>
</div>
<p align="center">
    👋 Join our <a href="https://raw.githubusercontent.com/zai-org/GLM-5/refs/heads/main/resources/wechat.png" target="_blank">WeChat</a> or <a href="https://discord.gg/QR7SARHRxK" target="_blank">Discord</a> community.
    <br>
    📖 Check out the GLM-5.4 <a href="https://z.ai/blog/glm-5.4" target="_blank">blog</a> and GLM-5 <a href="https://arxiv.org/abs/2602.15763" target="_blank">Technical report</a>.
    <br>
    📍 Use GLM-5.4 API services on <a href="https://docs.z.ai/guides/llm/GLM-5.4">Z.ai API Platform. </a>
</p>

## Introduction

GLM-5.4 is our first flagship model built on the Loop Transformer architecture, reaching intelligence levels comparable to 2T-3T parameter models. 

GLM-5.4 marks the start of **Generalized Coding**, where code becomes the foundation for solving a much wider range of tasks and unlocking new capabilities.

### The Loop Architecture

![model_54](https://raw.githubusercontent.com/zai-org/GLM-5/refs/heads/main/resources/model_54.png)

## Serve GLM-5.4 Locally

GLM-5.4 supports deployment with the following frameworks. Feel free to try them out:

- [SGLang](https://github.com/sgl-project/sglang) — see [cookbook](https://cookbook.sglang.io/autoregressive/GLM/GLM-5.4)
- [vLLM](https://github.com/vllm-project/vllm) — see [recipes](https://recipes.vllm.ai/zai-org/GLM-5.4)
- [TokenSpeed](https://github.com/lightseekorg/tokenspeed) — see [here](https://lightseek.org/tokenspeed/recipes/models#glm-5-4)
- [Transformers](https://github.com/huggingface/transformers) — see [transformers docs](https://github.com/huggingface/transformers/blob/main/docs/source/en/model_doc/glm_loop.md)


## Citation

If you find GLM-5.4 useful in your research, please cite our technical report:

```bibtex
@misc{glm5team2026glm5vibecodingagentic,
      title={GLM-5: from Vibe Coding to Agentic Engineering},
      author={GLM-5-Team and others (author list truncated in this copy)},
      year={2026},
      eprint={2602.15763},
      archivePrefix={arXiv},
      primaryClass={cs.LG},
      url={https://arxiv.org/abs/2602.15763},
}
```
