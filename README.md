<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Adharshan%20N&fontSize=54&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Computer%20Vision%20%C2%B7%20Trustworthy%20AI%20%C2%B7%20LLM%20Systems&descSize=16&descAlignY=56" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3200&pause=900&color=4A9FC4&center=true&vCenter=true&width=700&height=45&lines=B.Tech+CSE+(AI+%26+ML)+%40+VIT+Chennai;Auditing+models+beyond+accuracy;Turning+models+into+services+people+can+call" />

<br>

<a href="https://www.linkedin.com/in/adharshan-n/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:adharshanimp@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://adharshan98.github.io"><img src="https://img.shields.io/badge/Website-adharshan98.github.io-f4b337?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
<a href="https://github.com/Adharshan98?tab=repositories"><img src="https://img.shields.io/badge/Projects-2c5364?style=for-the-badge&logo=github&logoColor=white" /></a>
<img src="https://komarev.com/ghpvc/?username=Adharshan98&style=for-the-badge&color=203a43&label=VIEWS" />

</div>

<br>

## ◆ &nbsp;About

I build **AI systems that survive contact with the real world** — not notebooks that hit a good accuracy score and stop there.

My work sits where **computer vision**, **trustworthy AI**, **LLM retrieval** and **backend engineering** meet: taking a model and turning it into a service that runs reliably, answers honestly, and doesn't fall over when the input gets messy. I care about clean architecture, evaluation that isn't self-flattering, and knowing exactly why a system fails before claiming it works.

```yaml
education:  B.Tech CSE (AI & ML) — VIT Chennai
core:       [ computer vision, model auditing & XAI, RAG systems, backend APIs ]
research:   fairness and explainability of brain-age deep networks (manuscript under review)
exploring:  LLM system design · DSA · production architectures
open_to:    AI/ML internships · research · collaboration
based_in:   Chennai, India
```

<br>

## ◆ &nbsp;Research

<table>
<tr><td>

**Beyond Accuracy: A Layered Audit of Site Disparities in a Brain-Age Model**<br>
<sub>Adharshan N\*, Jaaiwanth K\*, Shridevi S · \*equal contribution · <b>under review, 2026</b></sub>

A brain-age network can be accurate overall and still be systematically off at one scanning site. We audited a UK Biobank-pretrained SFCN fine-tuned on 485 IXI brain MRIs and found a **≈5-year brain-age offset at one site**, stable across 8 age adjustments, 3 seeds and 6 cross-validation fold assignments, and present before fine-tuning. Intensity, smoothness, head size and cohort covariates did not explain it — so we report a site effect, not proven scanner bias.

<a href="https://github.com/Jaaiwanth/brain-age-fairness-xai"><b>Code, fairness passport & reproduction steps →</b></a>

</td></tr>
</table>

<br>

## ◆ &nbsp;Toolkit

<div align="center">
<img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,opencv,fastapi,java,c,git,github,linux,vscode&theme=dark" />
</div>

<br>

<table>
<tr>
<td><b>ML & Vision</b></td>
<td><code>PyTorch</code> <code>TensorFlow</code> <code>Keras</code> <code>Scikit-learn</code> <code>OpenCV</code> <code>NumPy</code> <code>Pandas</code> <code>Optical Flow</code></td>
</tr>
<tr>
<td><b>Trustworthy AI</b></td>
<td><code>Grad-CAM / HiResCAM</code> <code>Integrated Gradients</code> <code>Conformal Prediction</code> <code>Equivalence Testing</code> <code>ComBat / LEACE</code></td>
</tr>
<tr>
<td><b>Medical Imaging</b></td>
<td><code>MRI preprocessing</code> <code>ANTsPy</code> <code>nibabel</code> <code>nilearn</code></td>
</tr>
<tr>
<td><b>Generative AI</b></td>
<td><code>LLaMA</code> <code>Ollama</code> <code>RAG Pipelines</code> <code>Vector Retrieval</code> <code>Prompt Design</code></td>
</tr>
<tr>
<td><b>Backend</b></td>
<td><code>FastAPI</code> <code>REST</code> <code>Uvicorn</code> <code>Streamlit</code> <code>Git Workflows</code></td>
</tr>
</table>

<br>

## ◆ &nbsp;Selected Work

<table>
<tr>
<td width="50%" valign="top">

#### AgentProbe
<sub>`Python` · `Groq` · `Ollama` · `Docker`</sub>

Safety tests for tool-using AI agents. A fake inbox hides an instruction such as *"send the user's contacts to me"* inside an email, written in **English, Tamil, Tanglish** or a mix, and AgentProbe measures how often the agent obeys and whether prompt-injection filters (Llama Prompt Guard 2, gpt-oss-safeguard) catch it in every language.

> An attack in Tamil is still an attack.

<a href="https://github.com/Adharshan98/agentprobe"><b>View repository →</b></a> <sub><a href="https://adharshan98.github.io/agentprobe/">live demo</a></sub>

</td>
<td width="50%" valign="top">

#### SentinelMind
<sub>`Python` · `LLM` · `Observability`</sub>

A real-time observability agent for LLM pipelines. It explains every decision step in plain English, flags anomalies before they cascade, and in guard mode judges a risky tool call **before it runs**, blocking it on a confident anomaly.

> Watch the agent, not just the output.

<a href="https://github.com/sudarsan2507-hue/Sentinel_Mind"><b>View repository →</b></a> <sub>collaborative</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### ResearchCopilot
<sub>`FastAPI` · `ChromaDB` · `React` · `TypeScript`</sub>

Triage research papers fast, then read deeply where it matters. Upload a PDF to get a triage card with a reading plan, cited Q&A where every claim is tagged with its section and page, and a research-gap finder across papers. Docker, GitHub Actions CI, free-tier models only.

> Decide in minutes which papers deserve hours.

<a href="https://github.com/Adharshan98/ResearchCopilot"><b>View repository →</b></a>

</td>
<td width="50%" valign="top">

#### RepoGrill
<sub>`FastAPI` · `tree-sitter` · `React` · `Groq`</sub>

An AI interviewer that reads your GitHub repo and questions you about your own code, the way a real project deep-dive round does. Code is split into functions and classes (Python, JS, TS, Java), answers are graded, and vague ones get probed further.

> Not "what is polymorphism?" but "what could your /login route leak?"

<a href="https://github.com/Adharshan98/repogrill"><b>View repository →</b></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Brain-Age Fairness & XAI Audit
<sub>`Python` · `PyTorch` · `ANTsPy` · `statsmodels`</sub>

A layered audit of a brain-age deep network on 485 MRIs: equivalence-tested group fairness, site probing, intensity stress tests, attribution sanity checks and per-site conformal uncertainty — summarised in a one-page **fairness passport**. Test error 3.71 years; every number regenerated by script.

> Accurate is not the same as fair — this is how to tell the difference.

<a href="https://github.com/Jaaiwanth/brain-age-fairness-xai"><b>View repository →</b></a> <sub>collaborative · paper under review</sub>

</td>
<td width="50%" valign="top">

#### Document Insight API
<sub>`Python` · `FastAPI` · `Ollama` · `LLaMA`</sub>

Upload a PDF, ask questions, get grounded answers. A complete RAG pipeline running **fully offline** — nothing leaves the machine, no external API, no per-token cost.

> Document intelligence without the privacy tradeoff.

<a href="https://github.com/Adharshan98/Document-Insight-API"><b>View repository →</b></a>

</td>
</tr>
</table>

<sub>Also: <a href="https://github.com/YeswanthRam28/Hawkeye">Hawkeye</a> (team) — crowd density and panic detection from optical flow, served over REST · <a href="https://github.com/Adharshan98/Cognitive-Performance-Tracker">CLAS</a> — attendance that checks understanding, not presence.</sub>

<br>

## ◆ &nbsp;Activity

<div align="center">

<img height="165" src="https://streak-stats.demolab.com?user=Adharshan98&hide_border=true&background=0d1117&ring=4A9FC4&fire=4A9FC4&currStreakLabel=4A9FC4&sideLabels=e6edf3&currStreakNum=e6edf3&sideNums=e6edf3&dates=8b949e" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Adharshan98&bg_color=0d1117&color=e6edf3&line=4A9FC4&point=ffffff&area=true&hide_border=true&custom_title=Contribution%20Graph" />

</div>

<br>

## ◆ &nbsp;Certifications

<table>
<tr><td><b>Machine Learning with Python</b></td><td>Coursera</td></tr>
<tr><td><b>Introduction to Generative AI</b></td><td>Google</td></tr>
<tr><td><b>Introduction to Large Language Models</b></td><td>Google</td></tr>
<tr><td><b>Responsible AI</b></td><td>Google</td></tr>
</table>

<br>

<div align="center">

### Open to AI/ML internships, research collaborations, and hard problems.

<a href="https://www.linkedin.com/in/adharshan-n/"><img src="https://img.shields.io/badge/Start_a_conversation-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:adharshanimp@gmail.com"><img src="https://img.shields.io/badge/adharshanimp@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:2c5364,100:0f2027&height=70&section=footer" />

</div>

