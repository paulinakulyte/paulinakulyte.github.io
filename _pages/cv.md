---
layout: single
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

ML Research Engineer working on generative models for antibody and protein design, scalable distributed training, efficient training and inference, and benchmarking.

Experience
------

**ML Research Engineer, [Absci](https://www.absci.com/)** · Zurich / New York · Aug 2024 – present

- Developed all-atom generative diffusion models for de novo antibody design, core to [Origin-1](/#publications), whose designs were confirmed by cryo-EM at 3.0–3.1 Å (DockQ 0.73–0.83). Implemented AF3-style multi-template featurization, CDR masking and epitope conditioning.
- Architected a search-distillation pipeline for the next-generation design model, replacing iterative search with a crystal-seeded distilled dataset and cutting per-campaign GPU cost.
- Initiated and lead two company-wide evaluation benchmarks (wet-lab binder scoring; generative design across soluble, GPCR and VHH targets) with 14 contributors across three teams. Their results gate which models reach the lab and drove a production co-folding model upgrade.
- Scaled distributed training (DDP, bf16) on multi-node H200 and AMD MI300X clusters and integrated cuEquivariance CUDA kernels to speed up training and inference.

**Software Engineer, [Morgan Stanley](https://www.morganstanley.com/)** · London · Aug 2021 – Jul 2023

- Built an enterprise knowledge graph (ontologies, RDF, SPARQL).
- Developed firmwide data governance tooling (Python, TypeScript).
- Intern (2020): built data analysis systems for flow credit trading.

Education
------

**MPhil in Advanced Computer Science, [University of Cambridge](https://www.cst.cam.ac.uk/)** · 2023 – 2024  
Distinction, full scholarship. Research on diffusion models for antibody design and equivariant neural networks with Prof Pietro Liò and Prof José Miguel Hernández-Lobato.

**BSc in Computer Science, [University of Southampton](https://www.southampton.ac.uk/)** · 2018 – 2021  
First Class Honours, top 3 in Computer Science. Dissertation on stock-price prediction using transformers with Prof Jonathon Hare.

Publications
------

See the [publication list](/#publications) on the homepage or [Google Scholar](https://scholar.google.com/citations?user=izbFB5YAAAAJ&hl=en).

Honors & Awards
------

- **Kitas 100 Scholarship**, State Studies Foundation of Lithuania (2023). Full scholarship for master's studies.
- **MJJ Foundation Knowledge Grant**, MJJ Foundation (2023). Grant for master's studies.
- **Netcraft Prize for Academic Excellence**, University of Southampton (2020). Awarded to the top 10 Computer Science students; ranked 3rd overall.
- **Principal's Award**, Vilniaus Žirmūnų Gimnazija (2017). Highest score (100%) on the national maths exam (top 1%).

Skills
------

- **AI/ML:** generative models (diffusion), transformers, equivariant and graph neural networks, structure prediction and co-folding, protein design, knowledge distillation, model evaluation and benchmark design.
- **Training & inference:** distributed training (DDP, DeepSpeed), mixed precision (bf16), quantization (fp8), CUDA kernels (cuEquivariance, trifast), multi-node H200 / AMD MI300X.
- **Infrastructure & MLOps:** Docker, Kubernetes, SLURM, Argo Workflows, CI/CD, W&B, Hydra, ETL, Claude Code / MCP.
- **Programming:** Python, PyTorch, TypeScript, Java, SQL, Bash, Git.
