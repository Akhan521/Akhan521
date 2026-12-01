<div>
<img src="https://capsule-render.vercel.app/api?type=waving&color=1a1b27&height=180&section=header&text=Hi%20there,%20I%27m%20Aamir%20Khan%20%F0%9F%91%8B%F0%9F%8F%BC&fontSize=36&fontColor=ffffff&fontAlignY=35&desc=CS%20Master%27s%20Student%20at%20UC%20Riverside&descSize=16&descColor=ffffff&descAlignY=55" width="100%" alt="Aamir Khan, CS Master's student at UC Riverside" />
<p>I work on production AI/ML systems that serve millions of predictions a day. I really enjoy digging into why systems misbehave, and I'd say that my strength lies in my debugging skills. I've been working with AI agents, and making one behave reliably is a problem that really interests me.</p>
</div>

**[Tatari](https://www.tatari.tv/):** AI/ML Software Engineer Intern on the Media Intelligence (MINT) team, behind their TV ad measurement models. I work on the production side of our AI: shipping it, watching it, and testing new models without risking what customers see. A few things I've worked on:
- Found a four-month-old bug that had been quietly returning nothing for ~3.9M data lookups a day, by comparing how the data was being saved against how it was being read, and fixed it before it reached real traffic
- Revived an LLM service that flags TV ads likely to fail network compliance, validated against 84 ads networks had already rejected, by diagnosing why it had never run in production and writing its detection prompts
- Benchmarked a new video processing mode in our Gemini pipeline, advertised at 88% fewer tokens, measured it failing 22% of the time at ~15x the tokens, and recommended against adopting it
- Built a champion/challenger inference routing system that scores 3.4M+ rows against new models nightly, then cut that run from 145 minutes to 80 by running the models concurrently

**[CodePath](https://codepath.org/):** Completed *Foundations of AI Engineering* (run with Anthropic) and the *AI Open Source Capstone*. The capstone was about contributing to unfamiliar codebases with AI in the loop, and it led to my first open source contributions: two merged PRs to [PUDL](https://github.com/catalyst-cooperative/pudl), Catalyst Cooperative's open energy data pipeline ([#5729](https://github.com/catalyst-cooperative/pudl/pull/5729), [#5737](https://github.com/catalyst-cooperative/pudl/pull/5737)).
- **Learned and applied:** building AI agents and LLM-powered apps, agentic development with Claude Code, prompt and context engineering, designing evals and rubrics for AI tools, human-in-the-loop guardrails for agents, AI-assisted debugging in large unfamiliar codebases, and collaborating with open source maintainers
- **Built:** a [Claude Code toolkit](https://github.com/Akhan521/AI301-Coursework) of eval-tested skills, hooks, and a headless agent that supports each step of an open source contribution

**[Handshake AI](https://joinhandshake.com/fellowship-program/):** AI Trainer / ML Specialist, Frontier-Lab AI Fellowship (Oct 2025 to Jun 2026). Evaluated image model outputs and designed adversarial prompt suites that surfaced systematic failure modes.

**[DeepLearning.AI](https://www.deeplearning.ai/):** currently stress-testing pre-release AI products and courses as an AI product tester.

**[Institute of Knowledge](https://instituteofknowledge.com/):** Islamic Studies Instructor (Sept 2023 to Aug 2026). Weekly teaching that kept me fluent at explaining hard ideas simply.

**Seeking AI/ML and software engineering new grad roles for Winter 2027 and beyond.**

<br>

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=linktree&logoColor=white)](https://aamir-khans-portfolio.vercel.app/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aamir-khan-aak521/) [![Resume](https://img.shields.io/badge/Resume-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1MJ38Aper8O_3g31amxiJidd3D1NGlGiU/view?usp=sharing) [![Email](https://img.shields.io/badge/Email-7C3AED?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aamirksfg@gmail.com)

<br>

**Core**<br>
`Python` · `PyTorch` · `LLMs / RAG / Fine-Tuning` · `Prompt Engineering` · `LLM Evaluation` · `AI Agents` · `Claude Code` · `LangChain / LangGraph` · `MCP` · `FastAPI`

**Production & MLOps**<br>
`Databricks` · `Model Serving` · `Shadow Deployment` · `ML Monitoring` · `MLflow` · `Airflow` · `CI/CD` · `Docker` · `Hugging Face`

</div>

---

<h2 align="center">Featured Projects</h2>

| Project | Tech | Description | Demo |
|---------|------|-------------|------|
| **[GPT From Scratch](https://github.com/Akhan521/GPT-From-Scratch)** | PyTorch, Transformers | GPT built by hand. Self-attention, autoregressive decoding, no framework shortcuts. | [Demo](https://colab.research.google.com/drive/1pHiw6OKHFPuaUIHw2aJkLGNz1k-cHXLt?usp=sharing) |
| **[Snaption](https://github.com/Akhan521/Snaption)** | PyTorch, EfficientNet, Transformers | Pip-installable image-captioning package, built from scratch in PyTorch. Generates a caption in ~1s per image on CPU, with reproducible training pipelines and pre-trained model releases. | [Demo](https://github.com/Akhan521/Snaption?tab=readme-ov-file#-demo) |
| **[Pixelate](https://github.com/Akhan521/Pixelate)** | PyQt6, Firebase, OpenAI | Pixel-art editor with accessibility built in. Real-time colorblindness filters and Pixi, an AI assistant for drawing ideas and feedback. | [Demo](https://github.com/Akhan521/Pixelate?tab=readme-ov-file#-pixelate-in-action) |
| **[Claude Code Toolkit](https://github.com/Akhan521/AI301-Coursework)** | Claude Code, Python, LLM Evals | Skills, hooks, and a headless agent that support each step of an open source contribution, from picking an issue to a merged PR. Each skill is tested against a gold-labeled eval set. Used it to land two merged PRs in PUDL. | [Write-up](https://github.com/Akhan521/AI301-Coursework/blob/main/beat-3-portfolio/technical-writeup.md) |
| **[Text2SQL LLaMA Analyst](https://github.com/Akhan521/Text2SQL-LLaMA-Analyst)** | LLaMA-2, LoRA, 4-bit Quantization | Fine-tuned LLaMA-2-7B with LoRA and 4-bit quantization to turn plain English into SQL queries you can actually run. | [Demo](https://colab.research.google.com/drive/1ISQ9jpYCEMQQ6WSKRqF60p3ZIEsJuuFo?usp=sharing) |

