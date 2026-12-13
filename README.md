<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Adharshan%20N&fontSize=54&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=AI%20Security%20%C2%B7%20LLM%20Evaluation%20%C2%B7%20Backend&descSize=16&descAlignY=56" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3200&pause=900&color=4A9FC4&center=true&vCenter=true&width=820&height=45&lines=I+stress-test+AI+agents+in+English%2C+Tamil+and+Tanglish;and+build+the+monitors+that+catch+them+misbehaving;Open+to+internships%2C+May%E2%80%93July+2027" />

<br>

<a href="https://adharshan98.github.io"><img src="assets/portfolio-button.svg" width="520" alt="View my portfolio: adharshan98.github.io (interactive site, live AI-attack demo, projects, résumé)" /></a>

<sub>adharshan98.github.io</sub>

<br>

<a href="https://www.linkedin.com/in/adharshan-n/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:adharshanimp@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://github.com/Adharshan98?tab=repositories"><img src="https://img.shields.io/badge/Projects-2c5364?style=for-the-badge&logo=github&logoColor=white" /></a>
<img src="https://komarev.com/ghpvc/?username=Adharshan98&style=for-the-badge&color=203a43&label=VIEWS" />

</div>

<br>

## ◆ &nbsp;About

I **break AI agents on purpose**, then build the tools that catch them. &nbsp;→&nbsp; **[See my portfolio](https://adharshan98.github.io)**

AI agents now read emails and web pages and then *act*: they send messages, read contacts, call APIs. One hidden line in that content can hijack them. I test how often that works, in **English, Tamil and Tanglish**, and I build the monitors, evaluations and backends that make agents safe to ship. Every number I report comes from a script you can rerun.

```yaml
education:  B.Tech CSE (AI & ML), VIT Chennai, 3rd year
focus:      [ AI agent security, LLM evaluation, trustworthy AI, backend APIs ]
research:   2 papers under review: brain-age fairness audit · GradeRAG (FIRE 2026)
internship: Research Intern, NIT Tiruchirappalli (May–July 2026)
open_to:    internships, Summer 2027 · anywhere in India or remote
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
<tr><td>

**GradeRAG: A Retrieval-Augmented Generation System with a Persistent Mistake Knowledge Graph for Cross-Question Failure Learning**<br>
<sub>Co-author · NIT Tiruchirappalli research internship · <b>under review, FIRE 2026 (ACM)</b></sub>

A RAG system that remembers its own mistakes: it works out whether each wrong answer came from bad retrieval or bad reasoning, stores the failure in a knowledge graph, and searches differently next time. I owned the Mistral-7B and Qwen3-8B pipelines.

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
<td><b>AI Security</b></td>
<td><code>Prompt-injection testing</code> <code>Agent red-teaming</code> <code>Llama Prompt Guard 2</code> <code>gpt-oss-safeguard</code> <code>LLM-as-judge</code></td>
</tr>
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
<td><code>FastAPI</code> <code>Flask</code> <code>REST</code> <code>WebSockets</code> <code>SQLite</code> <code>Docker</code> <code>GitHub Actions</code></td>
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

### Open to internships, Summer 2027: AI security, LLM evaluation, backend.

<a href="https://adharshan98.github.io"><img src="https://img.shields.io/badge/See_my_portfolio-f4b337?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
<a href="https://www.linkedin.com/in/adharshan-n/"><img src="https://img.shields.io/badge/Start_a_conversation-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:adharshanimp@gmail.com"><img src="https://img.shields.io/badge/adharshanimp@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:2c5364,100:0f2027&height=70&section=footer" />

</div>

