---
title: "No Reset: Evaluating and Training Persistent Agents on Task Sequences"
authors:
- admin
- Romain Froger
- Théophile Laurent
- Kavya Kopparapu
- Grégoire Mialon
- Amine Benhalloum
- Djamé Seddah
- Thomas Scialom
date: "2027-01-01T00:00:00Z"
doi: ""

author_notes:
- "Equal contribution"
- "Equal contribution"
- "Equal contribution"

# Schedule page publish date (NOT publication's date).
publishDate: "2017-01-01T00:00:00Z"

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ["1"]

# Publication name and optional abbreviated publication name.
publication: In *International Conference on Learning Representations (ICLR)*
publication_short: In *International Conference on Learning Representations (ICLR)*

abstract: AI agents are typically evaluated one task at a time, yet deployed agents work through task after task in persistent sessions where conversation history, memory, and files carry over. We build sequential versions of GAIA2 and SWE-Bench Pro in which agents solve up to 40 tasks in a single session, with tasks and graders unchanged. Task success then depends on the model&#58; Opus 4.6 and GPT-5.4 stay near their independent baselines, whereas DeepSeek v4 Pro loses 5.9 percentage points on average. Behavior changes for every model, with up to 60% fewer output tokens and less exploration. Agents reuse scripts and knowledge from earlier tasks, but they also carry unchecked assumptions into later ones. We introduce Sequential RL (Seq-RL), which trains agents inside persistent sessions, where the same tasks yield a much stronger training signal than in isolation. Trained only on GAIA2-style data, Seq-RL narrows the sequential gaps on both GAIA2 splits and outperforms single-task RL trained on the same data. On SWE-Bench Pro, a domain and harness it never saw in training, it reduces the gap to 6.0 percentage points, against 21.9 for single-task RL. Managing accumulated experience is a distinct capability from solving isolated tasks, and training without resets directly improves it.
# Summary. An optional shortened abstract.
summary: We build sequential versions of GAIA2 and SWE-Bench Pro in which agents solve up to 40 tasks in a single persistent session, with tasks and graders unchanged. Removing resets splits frontier models apart and changes every model's workflow; we introduce Sequential RL (Seq-RL), which trains agents inside persistent sessions and narrows the sequential gaps, including zero-shot on SWE-Bench Pro.

tags:
- LLM Agents
- Reinforcement Learning
featured: False

links:
- name: Project page
  url: https://romainfrog.github.io/no-reset/
- name: arXiv
  url: https://arxiv.org/abs/2611.41417
- name: Code (GAIA2 Sequential)
  url: https://github.com/facebookresearch/meta-agents-research-environments
- name: Code (SWE-Bench Pro Sequential)
  url: https://github.com/RomainFrog/swebench-pro-sequential
url_pdf:
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder. 
image:
  caption: ''
  placement: 3
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: []

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides: ""
---
