# MedKG-RAG: A Comprehensive Survey of Knowledge Graph Retrieval-Augmented Generation in Medicine [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![arXiv](https://img.shields.io/badge/arXiv-YourPaperID-B31B1B.svg?style=flat)](https://arxiv.org/abs/YourPaperID)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-green)
[![Read Our Survey](https://img.shields.io/badge/Read%20Our%20Survey-Paper-blue?logo=readthedocs)](PAPER_LINK_HERE)
[![Star on GitHub](https://img.shields.io/github/stars/YOUR_USERNAME/Awesome-MedKG-RAG?style=social)](https://github.com/USERNAME/Awesome-MedKG-RAG)

This repo is an actively updated list of papers, projects, datasets, and resources from our paper [MedKG-RAG: Knowledge Graph Retrieval-Augmented Generation in Medicine — A Comprehensive Survey and Taxonomy](YOUR_PAPER_LINK_HERE) in medicine and healthcare


> [!TIP]
> If you like our project, please give us a star ⭐ on GitHub for the latest update.

> 📣 We will continuously update both the paper and this repository list. If you find any errors or any missing papers/projects, please don't hesitate to open issues or pull requests.

## 📑 List of Contents
- [🤔 What is This Survey About?](#-what-is-this-survey-about)
- [📝 Abstract](#-Abstract)
- [🌿 Taxonomy of Recent Advances and Enhancements](#-Taxonomy-of-Recent-Advances-and-Enhancements)
- [⚙ Taxonomy of Application Domains](#-Taxonomy-of-application-domains)
- [**Latest Papers**](#latest-papers)
  - [Year 2026](#year-2026)
  - [Year 2025](#year-2025)
  - [Year 2024](#year-2024)
- [**Papers by Category**](#papers-by-category)
  - [🧠 Knowledge Graph Characteristics in the Medical Domain](#-knowledge-graph-characteristics-in-the-medical-domain)
    - [🗂 Source of the Medical KG](#-source-of-the-medical-kg)
      - [📚 Existing Medical Ontologies](#-existing-medical-ontologies)
      - [📰 Constructed from Medical Literature](#-constructed-from-medical-literature)
      - [🏥 Built from Electronic Health Records (EHRs)](#-built-from-electronic-health-records-ehrs)
      - [🔀 Hybrid KGs](#-hybrid-kgs)
    - [🔭 KG Scope](#-kg-scope)
      - [🎯 Focused-Domain KGs](#-focused-domain-kgs)
      - [🌐 Broad-Domain KGs](#-broad-domain-kgs)
    - [🏗 KG Structure](#-kg-structure)
      - [🌳 Ontology-Based Hierarchical Structures](#-ontology-based-hierarchical-structures)
      - [🔬 Heterogeneous Multi-Modal Structures](#-heterogeneous-multi-modal-structures)
      - [📐 Rule-Based Schema-Driven Structures](#-rule-based-schema-driven-structures)
      - [💡 Learned Embedding-Enhanced Structures](#-learned-embedding-enhanced-structures)
    - [⏱ KG Dynamics](#-kg-dynamics)
      - [🗿 Static KG](#-static-kg)
      - [🔄 Dynamically Updated KG](#-dynamically-updated-kg)
  - [🔍 Retrieval Strategies for Medical Knowledge Graphs](#-retrieval-strategies-for-medical-knowledge-graphs)
    - [🔬 Granularity](#-granularity)
      - [🔵 Node-Centric Level](#-node-centric-level)
      - [📌 Triple-Based Factual Level](#-triple-based-factual-level)
      - [🛤 Path-Based Retrieval for Relational and Causal Reasoning](#-path-based-retrieval-for-relational-and-causal-reasoning)
      - [🕸 Subgraph Retrieval for Holistic Contextualization](#-subgraph-retrieval-for-holistic-contextualization)
    - [⚙ Techniques](#-techniques)
      - [🧮 Semantic Similarity on Graph Embeddings](#-semantic-similarity-on-graph-embeddings)
      - [🎡 Adaptive Retrieval](#-adaptive-retrieval)
      - [🔀 Hybrid Retrieval](#-hybrid-retrieval)
    - [✍ Query Formulation](#-query-formulation)
      - [➡ Direct Query Translation](#-direct-query-translation)
      - [🤖 LLM-Assisted Query Formulation](#-llm-assisted-query-formulation)
      - [🧩 Hybrid Query Approaches](#-hybrid-query-approaches)
- [🔗 Citations](#-citations)
- [📧 Contact](#-contact)
---
## 🤔 What is This Survey About?
**MedKG-RAG** integrates structured **🕸️ knowledge graphs (KGs)** with **🔍 Retrieval-Augmented Generation (RAG)** pipelines to ground **🤖 large language models (LLMs)** in external medical knowledge. This approach mitigates **⛅ hallucination**, enables **🔄 multi-hop reasoning** over interconnected medical concepts, and improves **👁️interpretability** and semantic controllability — capabilities that are critical in high-stakes **🩺 clinical domains**. 
<img width="1300" height="580" alt="image" src="https://github.com/user-attachments/assets/7a1104a4-d62c-4303-a63b-5c3c068d4ee7" />

---

## 📝 Abstract
Retrieval-augmented generation (RAG) has emerged as a dominant paradigm for grounding large language models (LLMs) in external knowledge to mitigate hal-
lucination and improve the traceability of generated outputs. More recently, the integration of knowledge graphs (KGs) into RAG pipelines has been proposed to
enable structured retrieval, multi-hop reasoning, and improved semantic controllability over interconnected concepts. These capabilities are particularly valuable in
high-stakes domains such as healthcare and medicine, where interpretability and semantic consistency are essential. Despite rapid methodological advances, the
existing literature lacks a principled, hierarchical synthesis of the systemic limitations that constrain the reliability, scalability, and deployability of KG-augmented
RAG systems. In this paper, we conduct a survey of KG-based RAG applications in healthcare and medicine

---

## 🌿 Taxonomy of Recent Advances and Enhancements
<img width="628" height="499" alt="image" src="https://github.com/user-attachments/assets/dc8f418a-8aac-4fab-936b-95bb894138f2" />

---

## ⚙ Taxonomy of Application Domains
<img width="830" height="317" alt="image" src="https://github.com/user-attachments/assets/f5bae4ca-b158-458b-9722-55b37f5a22ee" />

---

## Latest Papers

## Year 2026 

1. ![](https://img.shields.io/badge/date-2026.03-red) [Scientific Reports 2026] **RAG-based architectures for drug side effect retrieval using compact LLMs** [[paper]](https://www.nature.com/articles/s41598-026-41495-2) [[Github]](https://github.com/apicurius/RAG-based-Architectures-for-Drug-Side-Effect-Retrieval-using-compact-LLMs)
2. ![](https://img.shields.io/badge/date-2026.03-red) [arxiv 2026] **From Evidence-Based Medicine to Knowledge Graph: Retrieval-Augmented Generation for Sports Rehabilitation and a Domain Benchmark** [[paper]](https://arxiv.org/abs/2601.00216)
3. ![](https://img.shields.io/badge/date-2026.02-red) [Information MDPI 2026] **Co-MedGraphRAG: A Collaborative Large–Small Model Medical Question-Answering Framework Enhanced by Knowledge Graph Reasoning** [[paper]](https://www.mdpi.com/2078-2489/17/3/247)
4. ![](https://img.shields.io/badge/date-2026.01-red) [arxiv 2026] **Clinical Knowledge Graph Construction and Evaluation with Multi-LLMs via Retrieval-Augmented Generation** [[paper]](https://arxiv.org/abs/2601.01844)
5. ![](https://img.shields.io/badge/date-2026.01-red) [arxiv 2026] **Domain-Specific Knowledge Graphs in RAG-Enhanced Healthcare LLMs** [[paper]](https://arxiv.org/abs/2601.15429)
6. ![](https://img.shields.io/badge/date-2026.03-red) [arXiv, 2026] **Linking Knowledge to Care: Knowledge Graph-Augmented Medical Follow-Up Question Generation (KG-Followup)** [[paper]](https://arxiv.org/abs/2603.01252)
7. ![](https://img.shields.io/badge/date-2026.01-red) [PReMI 2025 (Published 2026)] **MED-KG-LLM: A Modular Pipeline for Knowledge Graph–Augmented Medical Question Answering on Clinical Data** [[paper]](https://link.springer.com/chapter/10.1007/978-3-032-18480-1_44)
8. ![](https://img.shields.io/badge/date-2026.01-red) [JMIR 2026] **GraphRAG-Enabled Local Large Language Model for Gestational Diabetes Mellitus: Development of a Proof-of-Concept** [[Paper]](https://diabetes.jmir.org/2026/1/e76454)
9. ![](https://img.shields.io/badge/date-2026.01-red) [medRxiv 2026] **Scaling Biomedical Knowledge Graph Retrieval for Interpretable Reasoning: Applications to Clinical Diagnosis Prediction** [[Paper]](https://www.medrxiv.org/content/10.64898/2026.01.12.26343957.full)
10. ![](https://img.shields.io/badge/date-2026.03-red) [PeerJ Computer Science 2026] **KGLMQA: Enhancing Medical Visual Question Answering with Knowledge Graphs and LLMs** [[Paper]](https://peerj.com/articles/cs-3679/)
11. ![](https://img.shields.io/badge/date-2026.01-red)  [Frontiers in Public Health 2026] **Application of Knowledge Graphs in Rare Disease Research** [[Paper]](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2026.1757612/full)
12. ![](https://img.shields.io/badge/date-2026.01-red) [ICLR 2026] **Enhancing Medical KG Retrieval Based on Semantic Consistency and Information Bottleneck** [[Paper]](https://openreview.net/forum?id=0XP33CRtQF)


## **Year 2025**
1. ![](https://img.shields.io/badge/date-2025.12-red) [ACL 2025] **Medical Graph RAG: Towards Safe Medical Large Language Model via Graph Retrieval-Augmented Generation** [[paper]](https://aclanthology.org/2025.acl-long.1381/) [[Github]](https://github.com/ImprintLab/Medical-Graph-RAG)

2. ![](https://img.shields.io/badge/date-2025.11-red) [Findings of EMNLP 2025] **Agentic Medical Knowledge Graphs Enhance Medical Question Answering** [[paper]](https://aclanthology.org/2025.findings-emnlp.679/)

3. ![](https://img.shields.io/badge/date-2025.11-red) [medRxiv 2025] **Development and validation of Retrieval Augmented Generation (RAG) and GraphRAG for complex clinical cases** [[paper]](https://www.medrxiv.org/content/10.1101/2025.11.25.25341010v1)

4. ![](https://img.shields.io/badge/date-2025.08-red) [arXiv 2025] **mKG-RAG: Multimodal Knowledge Graph-Enhanced RAG for Visual Question Answering** [[paper]](https://arxiv.org/abs/2508.05318)

5. ![](https://img.shields.io/badge/date-2025.06-red) [The Web Conference (WWW) 2025] **MedRAG: Enhancing Retrieval-augmented Generation with Knowledge Graph-Elicited Reasoning for Healthcare Copilot** [[paper]](https://arxiv.org/abs/2502.04413) [[paper (ACM)]](https://dl.acm.org/doi/10.1145/3696410.3714782)

6. ![](https://img.shields.io/badge/date-2025.02-red) [NAACL 2025] **Knowledge Graph-Guided Retrieval Augmented Generation** [[paper]](https://arxiv.org/abs/2502.06864)

7. ![](https://img.shields.io/badge/date-2025.02-red) [arXiv 2025] **Agentic Medical Knowledge Graphs Enhance Medical Question Answering: Bridging the Gap Between LLMs and Evolving Medical Knowledge** [[paper]](https://arxiv.org/abs/2502.13010)

8. ![](https://img.shields.io/badge/date-2025.01-red) [Artificial Intelligence in Medicine] **Graph retrieval augmented large language models for rare genetic disease diagnosis** [[paper]](https://www.nature.com/articles/s41746-025-01955-x)

9. ![](https://img.shields.io/badge/date-2025.-red) [ICML 2025 Workshop] **OrthoGraphRAG: Enhancing Clinical Decision Making with Multi-Level Knowledge Graphs** [[paper]](https://icml.cc/virtual/2025/51234)

10. ![](https://img.shields.io/badge/date-2025.-red) [Artificial Intelligence in Medicine / Computers in Biology and Medicine] **MedSumGraph: enhancing GraphRAG for medical QA with summarization and optimized prompts** [[paper]](https://www.sciencedirect.com/science/article/pii/S0933365725002465)

11. ![](https://img.shields.io/badge/date-2025.12-red)[PMC / Hepatology Journal 2025] **A self-correcting Agentic Graph RAG for clinical decision support in hepatology** [[paper]](https://pmc.ncbi.nlm.nih.gov/articles/PMC12748213/)

12. ![](https://img.shields.io/badge/date-2025.11-red)[Findings of EMNLP 2025] **Agentic Medical Knowledge Graphs Enhance Medical Question Answering: Bridging the Gap Between LLMs and Evolving Medical Knowledge** [[paper]](https://aclanthology.org/2025.findings-emnlp.679/) [[Github]](https://github.com/MrRezaeiUofT/AMG-RAG)

13. ![](https://img.shields.io/badge/date-2025.11-red)[medRxiv 2025] **Development and validation of Retrieval Augmented Generation (RAG) and GraphRAG for complex clinical cases** [[paper]](https://www.medrxiv.org/content/10.1101/2025.11.25.25341010v1)

14. ![](https://img.shields.io/badge/date-2025.09-red)[arXiv 2025] **Explainable Knowledge Graph Retrieval-Augmented Generation (KG-RAG) with KG-SMILE** [[paper]](https://arxiv.org/abs/2509.03626)

15. ![](https://img.shields.io/badge/date-2025.09-red)[arXiv 2025] **ZhiFangDanTai: Fine-tuning Graph-based Retrieval-Augmented Generation Model for Traditional Chinese Medicine Formula** [[paper]](https://arxiv.org/abs/2509.05867)

16. ![](https://img.shields.io/badge/date-2025.08-red)[Frontiers in Public Health 2025] **MEGA-RAG: a retrieval-augmented generation framework enhanced by medical knowledge graphs for healthcare applications** [[paper]](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2025.1635381/full)

17. ![](https://img.shields.io/badge/date-2025.07-red)[arXiv 2025] **mKG-RAG: Multimodal Knowledge Graph-Enhanced RAG for Visual Question Answering** [[paper]](https://arxiv.org/abs/2508.05318)

18. ![](https://img.shields.io/badge/date-2025.06-red)[The Web Conference (WWW) 2025] **MedRAG: Enhancing Retrieval-augmented Generation with Knowledge Graph-Elicited Reasoning for Healthcare Copilot** [[paper]](https://arxiv.org/abs/2502.04413) [[ACM]](https://dl.acm.org/doi/10.1145/3696410.3714782)

19. ![](https://img.shields.io/badge/date-2025.05-red)[BIBM 2025] **NaviPath: A Novel Knowledge Graph-Based RAG Framework for Medical QA** [[paper]](https://www.computer.org/csdl/proceedings-article/bibm/2025/11356958/2dHmx2ETIv6)

20. ![](https://img.shields.io/badge/date-2025.04-red)[arXiv / MICAD 2025] **Multi-modal KG-RAG for medical diagnosis** [[paper]](https://arxiv.org/abs/2504.xxxxx) [[Github]](https://github.com/safishamsi/mycetoma-kg-rag)  <!-- exact arXiv may vary; check conference proceedings -->

21. ![](https://img.shields.io/badge/date-2025.02-red)[arXiv 2025] **Agentic Medical Knowledge Graphs Enhance Medical Question Answering** [[paper]](https://arxiv.org/abs/2502.13010)

22. ![](https://img.shields.io/badge/date-2025.01-red)[Artificial Intelligence in Medicine 2025] **Graph retrieval augmented large language models for rare genetic disease diagnosis** [[paper]](https://www.nature.com/articles/s41746-025-01955-x)

23. ![](https://img.shields.io/badge/date-2025.-red)[ICML 2025 Workshop] **OrthoGraphRAG: Enhancing Clinical Decision Making with Multi-Level Knowledge Graphs** [[paper]](https://icml.cc/virtual/2025/51234)

24. ![](https://img.shields.io/badge/date-2025.-red)[ICLR 2025] **KARE: Reasoning-Enhanced Healthcare Predictions with Knowledge Graph Community Retrieval** [[paper]](https://iclr.cc/virtual/2025/poster/30752) [[Project]](https://github.com/pat-jj/KARE)

25. ![](https://img.shields.io/badge/date-2025.-red)[Artificial Intelligence in Medicine / Computers in Biology and Medicine 2025] **MedSumGraph: enhancing GraphRAG for medical QA with summarization and optimized prompts** [[paper]](https://www.sciencedirect.com/science/article/pii/S0933365725002465)

26. ![](https://img.shields.io/badge/date-2025.-red)[Neurocomputing 2025] **MKGF: A multi-modal knowledge graph based RAG framework to enhance LVLMs for Medical visual question answering** [[paper]](https://www.sciencedirect.com/science/article/abs/pii/S092523122500671X)

27. ![](https://img.shields.io/badge/date-2025.-red)[Health Information Science and Systems 2025] **Structured reflective reasoning for precise medical knowledge graph retrieval augmented generation (SRR-RAG)** [[paper]](https://doi.org/10.1007/s13755-025-00390-2)

---

## Papers by Category

## Source of the Medical Kg
<img width="712" height="382" alt="image" src="https://github.com/user-attachments/assets/0c73fb51-e675-44d1-8814-0ccc55f23d65" />


### 📚 Existing Medical Ontologies
| **Name** | **Statistics and Description** | **Data Source Type** | **Link** |
|---|---|---|---|
| UMLS + QuickUMLS | Maps text to standard UMLS concepts with semantic typing | Biomedical Ontology | [[Link 1](https://doi.org/10.1093/nar/gkh061), [Link 2](http://medir2016.imag.fr/data/MEDIR_2016_paper_16.pdf)]|
| UMLS API + GPT | Few-shot learning in clinical IE tasks | Biomedical Ontology | [[Link 1](https://aclanthology.org/2024.bionlp-1.24/), [Link 2](https://arxiv.org/abs/2511.12817)] |
| UMLS + DrugBank | Offline KG for efficient entity lookups | Biomedical + Drug Databases | [[Link 1](https://doi.org/10.1093/nar/gkj067), [Link 2](https://aclanthology.org/2025.acl-long.742/)] |
| UMLS + MeSH Hierarchy | Supports semantic augmentation in QA | Ontology (MeSH) | [[Link 1](https://arxiv.org/abs/2402.10527), [Link 2](https://doi.org/10.20517/ais.2025.44)] |
| UMLS for Japanese QA | Enables translation-based KG access | Multilingual Biomedical | [[Link 1](https://arxiv.org/abs/2504.10982), [Link 2](https://doi.org/10.3233/978-1-60750-949-3-406)] |
| SNOMED CT | Refined with clinical annotations from a hospital | Clinical Terminology | [[Link 1](https://arxiv.org/abs/2501.06465), [Link 2](https://www.semanticscholar.org/paper/04de28c5866b2f6984d8b1ba582d01d866756151), [Link 3](https://pubmed.ncbi.nlm.nih.gov/17095826/)] |
| UMLS CUIs + SNOMED CT | Designed for diagnosis prediction with concept linking | Clinical Terminology | [[Link 1](https://arxiv.org/abs/2510.16899), [Link 2](http://dx.doi.org/10.2196/58670), [Link 3](https://doi.org/10.1016/j.csbj.2024.10.017)] |
| Freebase / FB15k-237 | Supports multi-hop reasoning in QA | General Knowledge Base | [[Link 1](https://dl.acm.org/doi/10.1145/1376616.1376746), [Link 2](https://arxiv.org/abs/2404.10384), [Link 3](https://doi.org/10.1109/BIBM62325.2024.10822341)] |
| PrimeKG | Disease-centric, high-quality integrated KG | 20 Biomedical Databases | [[Link 1](https://doi.org/10.1101/2022.05.01.489928), [Link 2](https://arxiv.org/abs/2402.07016), [Link 3](https://arxiv.org/abs/2410.04660), [Link 4](https://arxiv.org/abs/2409.04181), [Link 5](https://www.mdpi.com/2079-9292/14/1/154)] |
| CMeKG, CPubMed-KG, Disease-KG | Open KGs for Chinese medical QA and IE | Chinese Medical KGs | [[Link 1], [Link 2](https://aclanthology.org/2025.acl-long.558/), [Link 3](https://aclanthology.org/2025.acl-long.580/)] |
| HPO (Human Phenotype Ontology) | Standardized phenotype vocabulary; used in rare disease | Biomedical Databases | [[Link 1](https://doi.org/10.1016/j.ajhg.2008.09.017), [Link 2](https://doi.org/10.1038/s41746-025-01955-x), [Link 3](https://arxiv.org/abs/2504.19667)] |
| CKG (Clinical Knowledge Graph) | Graph supports drug repurposing and discovery | Biomedical Databases | [[Link 1](https://www.semanticscholar.org/paper/2a95812e6e564769cf1352ee1bc1bb9d2b9419b9)] |
| SPOKE | 160M edges; broad biomedical scope | Multi-domain Property Graph | [[Link 1](https://doi.org/10.1093/bioinformatics/btad080)] |
| Wikidata | Used for schema alignment tasks | General/Open KG | [[Link 1](https://doi.org/10.1016/j.jbi.2019.103292)] |
| Hetionet | Drug-disease modeling; heterogeneous types | Biomedical Relationships | [[Link 1](https://doi.org/10.7554/elife.26726), [Link 2](https://arxiv.org/abs/2407.14030), [Link 3](https://arxiv.org/abs/2404.07103)] |
| DrMo | Focused on dental restorative material ontology | Dental Ontology | [[Link 1](https://doi.org/10.1177/15705838241296446), [Link 2](https://doi.org/10.3233/faia231135), [Link 3](https://doi.org/10.1186/s13326-020-00222-0), [Link 4](https://doi.org/10.1045/december2000-weibel), [Link 5](https://www.semanticscholar.org/paper/e5d477e668240a857db6da024288618c267baef0)] |
| DrugCentral + CTD + UMLS | Used to benchmark biomedical RAG pipelines | Drug Disease Data | [[Link 1](https://doi.org/10.1093/nar/gkh061), [Link 2](https://doi.org/10.1093/nar/gkw993)] |
| ICD-9/10-CM RDF Ontology | Government-sourced ICD ontology via RDF | Government Standards | [[Link 1](https://arxiv.org/abs/2502.18992)] |
| Mondo Disease Ontology | Harmonizes 25,000+ disease entities | Unified Disease Ontology | [[Link 1](https://doi.org/10.1093/genetics/iyaf215), [Link 2](https://doi.org/10.1093/nar/gki033), [Link 3](https://pubmed.ncbi.nlm.nih.gov/18389888/), [Link 4](https://pubmed.ncbi.nlm.nih.gov/17095826/)] |

---

### 📰 Constructed from Medical Literature
| **Name**         | **Statistics and Description**                                                                                  | **Modalities**   | **Link**                                                                                             |
|------------------|------------------------------------------------------------------------------------------------------------------|------------------|-----------------------------------------------------------------------------------------------------|
| BDD-X           | 77 hours of driving videos with expert textual explanations; for explainable driving behavior.                  | Video, Text      | [BDD-X](https://github.com/JinkyuKimUCB/BDD-X-dataset)                                              |
| YouCook2        | 2,000 cooking videos with aligned descriptions; focused on video–text tasks.                                   | Video, Text      | [YouCook2](https://youcook2.eecs.umich.edu/)                                                        |
| ActivityNet     | 20,000 videos with multiple captions; used for video understanding and captioning.                              | Video, Text      | [ActivityNet](http://activity-net.org/)                                                             |
| SoccerNet       | Videos and metadata for 550 soccer games; includes transcribed commentary and key event annotations.            | Video, Text      | [SoccerNet](https://www.soccer-net.org/)                                                            |
| MSR-VTT         | 10,000 videos with 20 captions each; a large video description dataset.                                         | Video, Text      | [MSR-VTT](https://ms-multimedia-challenge.com/2016/dataset)                                         |
| MSVD            | 1,970 videos with approximately 40 captions per video.                                                         | Video, Text      | [MSVD](https://www.cs.utexas.edu/~ml/clamp/videoDescription/)                                       |
| LSMDC           | 118,081 video–text pairs from 202 movies; a movie description dataset.                                         | Video, Text      | [LSMDC](https://sites.google.com/site/describingmovies/)                                            |
| DiDemo          | 10,000 videos with four concatenated captions per video; with temporal localization of events.                  | Video, Text      | [DiDemo](https://github.com/LisaAnne/TemporalLanguageRelease)                                       |
| Breakfast            | 1,712 videos of breakfast preparation; one of the largest fully annotated video datasets.                       | Video, Text      | [Breakfast](https://serre-lab.clps.brown.edu/resource/breakfast-actions-dataset/)                   |
| COIN                 | 11,827 instructional YouTube videos across 180 tasks; for comprehensive instructional video analysis.            | Video, Text      | [COIN](https://coin-dataset.github.io/)                                                             |
| MSRVTT-QA            | Video question answering benchmark.                                                                             | Video, Text      | [MSRVTT-QA](https://github.com/xudejing/video-question-answering)                                   |
| MSVD-QA              | 1,970 video clips with approximately 50.5K QA pairs; video QA dataset.                                          | Video, Text      | [MSVD-QA](https://github.com/xudejing/video-question-answering)                                     |
| ActivityNet-QA       | 58,000 human–annotated QA pairs on 5,800 videos; benchmark for video QA models.                                 | Video, Text      | [ActivityNet-QA](https://github.com/MILVLG/activitynet-qa)                                          |
| EpicKitchens-100     | 700 videos (100 hours of cooking activities) for online action prediction; egocentric vision dataset.           | Video, Text      | [EPIC-KITCHENS-100](https://epic-kitchens.github.io/2021/)                                         |
| Ego4D                | 4.3M video–text pairs for egocentric videos; massive-scale egocentric video dataset.                            | Video, Text      | [Ego4D](https://ego4d-data.org/)                                                                    |
| HowTo100M            | 136M video clips with captions from 1.2M YouTube videos; for learning text–video embeddings.                    | Video, Text      | [HowTo100M](https://www.di.ens.fr/willow/research/howto100m/)                                       |
| CharadesEgo          | 68,536 activity instances from ego–exo videos; used for evaluation.                                             | Video, Text      | [Charades-Ego](https://prior.allenai.org/projects/charades-ego)                                     |
| ActivityNet Captions | 20K videos with 3.7 temporally localized sentences per video; dense-captioning events in videos.                 | Video, Text      | [ActivityNet Captions](https://cs.stanford.edu/people/ranjaykrishna/densevid/)                      |
| VATEX                | 34,991 videos, each with multiple captions; a multilingual video-and-language dataset.                          | Video, Text      | [VATEX](https://eric-xw.github.io/vatex-website/)                                                   |
| Charades             | 9,848 video clips with textual descriptions; a multimodal research dataset.                                     | Video, Text      | [Charades](https://allenai.org/plato/charades/)                                                     |
| WebVid               | 10M video–text pairs (refined to WebVid-Refined-1M).                                                            | Video, Text      | [WebVid](https://github.com/m-bain/webvid)                                                          |
| Youku-mPLUG          | Chinese dataset with 10M video–text pairs (refined to Youku-Refined-1M).                                        | Video, Text      | [Youku-mPLUG](https://github.com/X-PLUG/Youku-mPLUG)   

---

### 🏥 Built from Electronic Health Records (EHRs)
| **Name**         | **Statistics and Description**                                                                                  | **Modalities**   | **Link**                                                                                             |
|------------------|------------------------------------------------------------------------------------------------------------------|------------------|-----------------------------------------------------------------------------------------------------|
| LibriSpeech     | 1,000 hours of read English speech with corresponding text; ASR corpus based on audiobooks.                     | Audio, Text      | [LibriSpeech](https://www.openslr.org/12)                                                           |
| SpeechBrown     | 55K paired speech-text samples; 15 categories covering diverse topics from religion to fiction.                 | Audio, Text      | [SpeechBrown](https://huggingface.co/datasets/llm-lab/SpeechBrown)                                   |
| AudioCap        | 46K audio clips paired with human-written text captions.                                                       | Audio, Text      | [AudioCaps](https://audiocaps.github.io/)                                                           |
| AudioSet        | 2M human-labeled sound clips from YouTube across diverse audio event classes (e.g., music or environmental).     | Audio            | [AudioSet](https://research.google.com/audioset/)                                                   |

---
### 🔀 Hybrid KGs
| **Name**         | **Statistics and Description**                                                                                  | **Modalities**   | **Link**                                                                                             |
|------------------|------------------------------------------------------------------------------------------------------------------|------------------|-----------------------------------------------------------------------------------------------------|
| MIMIC-CXR       | 125,417 labeled chest X-rays with reports; widely used for medical imaging research.                            | Image, Text      | [MIMIC-CXR](https://physionet.org/content/mimic-cxr/2.0.0/)                                         |
| CheXpert        | 224,316 chest radiographs of 65,240 patients; focused on medical analysis.                                      | Image, Text      | [CheXpert](https://stanfordmlgroup.github.io/competitions/chexpert/)                               |
| MIMIC-III       | Health-related data from over 40K patients; includes clinical notes and structured data.                        | Text             | [MIMIC-III](https://mimic.physionet.org/)                                                           |
| IU-Xray         | 7,470 pairs of chest X-rays and corresponding diagnostic reports.                                               | Image, Text      | [IU-Xray](https://www.kaggle.com/datasets/raddar/chest-xrays-indiana-university)                   |
| PubLayNet       | 100,000 training samples and 2,160 test samples built from PubLayNet for document layout analysis.              | Image, Text      | [PubLayNet](https://github.com/ibm-aur-nlp/PubLayNet)                                               |

---


### 🎯 Focused-Domain KGs
| **Name**         | **Statistics and Description**                                                                                  | **Modalities**   | **Link**                                                                                             |
|------------------|------------------------------------------------------------------------------------------------------------------|------------------|-----------------------------------------------------------------------------------------------------|
| Fashion-IQ       | 77,684 images across three categories; evaluated with Recall@10 and Recall@50 metrics.                         | Image, Text      | [Fashion-IQ](https://github.com/XiaoxiaoGuo/fashion-iq)                                             |
| FashionGen       | 260.5K image–text pairs of fashion images and item descriptions.                                               | Image, Text      | [FashionGen](https://www.elementai.com/datasets/fashiongen)                                         |
| VITON-HD         | 83K images for virtual try-on; high-resolution clothing items dataset.                                         | Image, Text      | [VITON-HD](https://github.com/shadow2496/VITON-HD)                                                  |
| Fashionpedia     | 48,000 fashion images annotated with segmentation masks and fine-grained attributes.                           | Image, Text      | [Fashionpedia](https://fashionpedia.ai/)                                                            |
| DeepFashion      | Approximately 800K diverse fashion images for pseudo triplet generation.                                       | Image, Text      | [DeepFashion](https://github.com/zalandoresearch/fashion-mnist)                                     |

---


### 🌐 Broad-Domain KGs
| **Name**         | **Statistics and Description**                                                                                  | **Modalities**   | **Link**                                                                                             |
|------------------|------------------------------------------------------------------------------------------------------------------|------------------|-----------------------------------------------------------------------------------------------------|
| VQA              | 400K QA pairs with images for visual question-answering tasks.                                                 | Image, Text      | [VQA](https://visualqa.org/)                                                                        |
| PAQ              | 65M text-based QA pairs; a large-scale dataset for open-domain QA tasks.                                       | Text             | [PAQ](https://github.com/facebookresearch/PAQ)                                                      |
| ELI5             | 270K complex questions augmented with web pages and images; designed for long-form QA tasks.                   | Text             | [ELI5](https://facebookresearch.github.io/ELI5/)                                                    |
| OK-VQA           | 14K questions requiring external knowledge for visual question answering tasks.                                | Image, Text      | [OK-VQA](https://okvqa.allenai.org/)                                                                |
| WebQA            | 46K queries requiring reasoning across text and images; multimodal QA dataset.                                 | Text, Image      | [WebQA](https://webqna.github.io/)                                                                  |
| Infoseek         | Fine-grained visual knowledge retrieval using a Wikipedia-based knowledge base (~6M passages).                 | Image, Text      | [Infoseek](https://open-vision-language.github.io/infoseek/)                                        |
| ClueWeb22        | 10 billion web pages organized into subsets; a large-scale web corpus for retrieval tasks.                     | Text             | [ClueWeb22](https://lemurproject.org/clueweb22/)                                                    |
| MOCHEG           | 15,601 claims annotated with truthfulness labels and accompanied by textual and image evidence.                | Text, Image      | [MOCHEG](https://github.com/VT-NLP/Mocheg)                                                          |
| VQA v2           | 1.1M questions (augmented with VG-QA questions) for fine-tuning VQA models.                                    | Image, Text      | [VQA v2](https://visualqa.org/)                                                                     |    
| A-OKVQA          | Benchmark for visual question answering using world knowledge; around 25K questions.                          | Image, Text      | [A-OKVQA](https://github.com/allenai/aokvqa)                                                               |
| XL-HeadTags      | 415K news headline-article pairs spanning 20 languages across six diverse language families.                    | Text             | [XL-HeadTags](https://huggingface.co/datasets/faisaltareque/XL-HeadTags)                            |
| SEED-Bench       | 19K multiple-choice questions with accurate human annotations across 12 evaluation dimensions.                 | Text             | [SEED-Bench](https://github.com/AILab-CVC/SEED-Bench)                                               |

---


## 🏗 KG Structure


---

## 🔍 Retrieval Strategies for Medical Knowledge Graphs
### 🔬 Granularity
| Title                                                                                                                    | Venue                                      | Date    | Paper Link                                                            | Project Page                                                                                                                                                                         |
| :----------------------------------------------------------------------------------------------------------------------- | :----------------------------------------- | :------ | :-------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **EviAgent: Evidence-Driven Agent for Radiology Report Generation** | arXiv | 2026.03 | [Paper](https://arxiv.org/abs/2603.13956) | Not Available |
| **Agentic Automation of BT-RADS Scoring: End-to-End Multi-Agent System for Standardized Brain Tumor Follow-up Assessment** | arXiv | 2026.03 | [Paper](https://arxiv.org/abs/2603.21494) | Not Available |
| **DUCX: Decomposing Unfairness in Tool-Using Chest X-ray Agents** | arXiv | 2026.03 | [Paper](https://arxiv.org/abs/2603.00777) | Not Available |
| **Can Agents Distinguish Visually Hard-to-Separate Diseases in a Zero-Shot Setting?** | arXiv | 2026.02 | [Paper](https://arxiv.org/abs/2602.22959) | ![Star](https://img.shields.io/github/stars/TruhnLab/Contrastive-Agent-Reasoning.svg?style=social&label=Star) <br> [GitHub](https://github.com/TruhnLab/Contrastive-Agent-Reasoning) |
| **Which Tool Response Should I Trust? Tool-Expertise-Aware CXR Agent with Multimodal Agentic Learning** | arXiv | 2026.02 | [Paper](https://arxiv.org/abs/2602.21517) | Not Available |
| **Perfusion Imaging and Single Material Reconstruction in Polychromatic Photon Counting CT** | arXiv | 2026.02 | [Paper](https://arxiv.org/abs/2602.02713) | ![Star](https://img.shields.io/github/stars/voilalab/VI-PRISM.svg?style=social&label=Star) <br> [GitHub](https://github.com/voilalab/VI-PRISM) |
| **Route, Retrieve, Reflect, Repair: Self-Improving Agentic Framework for Visual Detection** | arXiv | 2026.01 | [Paper](https://arxiv.org/abs/2601.08192) | ![Star](https://img.shields.io/github/stars/faiyazabdullah/MultimodalMedAgent.svg?style=social&label=Star) <br> [GitHub](https://github.com/faiyazabdullah/MultimodalMedAgent) |
| **Explainable Agentic AI Framework for Acute Ischemic Stroke Imaging Decisions** | arXiv | 2026.01 | [Paper](https://arxiv.org/abs/2601.01008) | Not Available |
| **LungNoduleAgent: A Collaborative Multi-Agent System for Precision Diagnosis of Lung Nodules** | AAAI | 2026.1 | [Paper](https://arxiv.org/abs/2511.21042) | ![Star](https://img.shields.io/github/stars/ImYangC7/LungNoduleAgent.svg?style=social&label=Star) <br> [GitHub](https://github.com/ImYangC7/LungNoduleAgent) 
| **Bidirectional human-AI collaboration in brain tumour assessments improves both expert human and AI agent performance** | arXiv | 2025.12 | [Paper](https://arxiv.org/abs/2512.19707) | Not Available |
| **INFORM-CT: INtegrating LLMs and VLMs FOR Incidental Findings Management in Abdominal CT** | arXiv | 2025.12 | [Paper](https://arxiv.org/abs/2512.14732) | Not Available |
| **Radiologist Copilot: Agentic AI Assistant for Holistic Radiology Reporting with Quality Control**              | arXiv | 2025.12 | [Paper](https://arxiv.org/abs/2512.02814)                | Not Available                                                                                                                                                   |
| **A Multi-Agent System for Complex Reasoning in Radiology Visual Question Answering**                                    | arXiv                                      | 2025.08 | [Paper](http://arxiv.org/abs/2508.02841v1)                            | Not Available                                                                                                                                                                        |
| **AT-CXR: Uncertainty-Aware Agentic Triage for Chest X-rays**                                                            | arXiv                                      | 2025.08 | [Paper](http://arxiv.org/abs/2508.19322v1)                            | ![Star](https://img.shields.io/github/stars/XLIAaron/uncertainty-aware-cxr-agent.svg?style=social&label=Star) <br> [GitHub](https://github.com/XLIAaron/uncertainty-aware-cxr-agent) |
| **PASS: Probabilistic Agentic Supernet Sampling for Interpretable and Adaptive Chest X-Ray Reasoning**                   | arXiv                                      | 2025.08 | [Paper](http://arxiv.org/abs/2508.10501v1)                            | ![Star](https://img.shields.io/github/stars/ys-feng/PASS-Code.svg?style=social&label=Star) <br> [GitHub](https://github.com/ys-feng/PASS-Code)                                       |
| **RadFabric: Agentic AI System with Reasoning Capability for Radiology**                                                 | arXiv                                      | 2025.06 | [Paper](https://arxiv.org/abs/2506.14142)                             | [Project](https://yidong11.github.io/Towards-Multi-Modal-Agentic-AI-System-for-Chest-X-Ray/)                                                                                         |
| **A Multimodal Multi-Agent Framework for Radiology Report Generation**                                                   | arXiv                                      | 2025.05 | [Paper](http://arxiv.org/abs/2505.09787v1)                            | Not Available                                                                                                                                                                        |
| **CT-Agent: A Multimodal-LLM Agent for 3D CT Radiology Question Answering**                                              | arXiv                                      | 2025.05 | [Paper](http://arxiv.org/abs/2505.16229v1)                            | Not Available                                                                                                                                                                        |
| **MedRAX: Medical reasoning agent for chest x-ray**                                                                      | ICML                                      | 2025.02 | [Paper](http://arxiv.org/abs/2502.02673v2)                            | ![Star](https://img.shields.io/github/stars/bowang-lab/MedRAX.svg?style=social&label=Star) <br> [GitHub](https://github.com/bowang-lab/MedRAX)                                       |

---

### 🔵 Node-Centric Level
| Title                                                                                                             | Venue         | Date    | Paper Link                                                | Project Page                                                                                                                                                               |
| :---------------------------------------------------------------------------------------------------------------- | :------------ | :------ | :-------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Computational Pathology in the Era of Emerging Foundation and Agentic AI -- International Expert Perspectives** | arXiv | 2026.03 | [Paper](https://arxiv.org/abs/2603.05884) | Not Available |
| **LAMMI-Pathology: A Tool-Centric Bottom-Up LVLM-Agent Framework for Molecularly Informed Medical Intelligence** | arXiv | 2026.02 | [Paper](https://arxiv.org/abs/2602.18773) | Not Available |
| **SurvAgent: Hierarchical CoT-Enhanced Case Banking and Dichotomy-Based Multi-Agent System for Multimodal Survival Prediction** | arXiv | 2025.11 | [Paper](https://arxiv.org/abs/2511.16635)                | Not Available |
| **GMAT: Grounded Multi-Agent Clinical Description Generation for Text Encoder in Vision-Language MIL**            | arXiv         | 2025.08 | [Paper](http://arxiv.org/abs/2508.01293v1)                | Not Available                                                                                                                                                              |
| **Patho-AgenticRAG: Towards Multimodal Agentic Retrieval-Augmented Generation for Pathology VLMs**                | arXiv         | 2025.08 | [Paper](http://arxiv.org/abs/2508.02258v1)                | ![Star](https://img.shields.io/github/stars/Wenchuan-Zhang/Patho-AgenticRAG.svg?style=social&label=Star) <br> [GitHub](https://github.com/Wenchuan-Zhang/Patho-AgenticRAG) |
| **Evidence-based diagnostic reasoning with multi-agent copilot for human pathology**                              | arXiv         | 2025.06 | [Paper](http://arxiv.org/abs/2506.20964v1)                | Not Available                                                                                                                                                              |
| **CPathAgent: An Agent-based Foundation Model for Interpretable High-Resolution Pathology Image Analysis**        | NeurIPS        | 2025.05 | [Paper](http://arxiv.org/abs/2505.20510v1)                | Not Available                                                                                                                                                              |
| **PathFinder: A Multi-Modal Multi-Agent System for Medical Diagnostic Decision-Making Applied to Histopathology** | ICCV         | 2025.02 | [Paper](https://arxiv.org/abs/2502.08916)                 | [project](https://pathfinder-dx.github.io/)  ![Star](https://img.shields.io/github/stars/ghezloo/PathFinder.svg?style=social&label=Star) <br> [GitHub](https://github.com/ghezloo/PathFinder)                                                                                                                              |
| **WSI-Agents: A Collaborative Multi-Agent System for Multi-Modal Whole Slide Image Analysis**                     | MICCAI (Oral) | 2025    | [Paper](https://arxiv.org/abs/2507.14680)                 | ![Star](https://img.shields.io/github/stars/XinhengLyu/WSI-Agents.svg?style=social&label=Star) <br> [GitHub](https://github.com/XinhengLyu/WSI-Agents)                     |
| **Path-RAG: Knowledge-Guided Key Region Retrieval for Open-ended Pathology Visual Question Answering**            | MLHS          | 2025    | [Paper](https://proceedings.mlr.press/v259/naeem25a.html) | ![Star](https://img.shields.io/github/stars/embedded-robotics/path-rag.svg?style=social&label=Star) <br> [GitHub](https://github.com/embedded-robotics/path-rag)           |
| **Pathgen-1.6m: 1.6 million pathology image-text pairs generation through multi-agent collaboration**             | ICLR (Oral)   | 2024 | [Paper](https://arxiv.org/abs/2407.00203)                 | ![Star](https://img.shields.io/github/stars/PathFoundation/PathGen-1.6M.svg?style=social&label=Star) <br> [GitHub](https://github.com/PathFoundation/PathGen-1.6M)         |
| **PathAsst: A Generative Foundation AI Assistant towards Artificial General Intelligence of Pathology**             | AAAI   | 2024 | [Paper](https://arxiv.org/abs/2305.15072)                 | ![Star](https://img.shields.io/github/stars/superjamessyx/Generative-Foundation-AI-Assistant-for-Pathology.svg?style=social&label=Star) <br> [GitHub](https://github.com/superjamessyx/Generative-Foundation-AI-Assistant-for-Pathology)         |

---

### 📌 Triple-Based Factual Level

---

### 🛤 Path-Based Retrieval for Relational and Causal Reasoning

---

### 🕸 Subgraph Retrieval for Holistic Contextualization

---

### ⚙ Techniques

---

### 🧮 Semantic Similarity on Graph Embeddings

---

### 🎡 Adaptive Retrieval

---

### 🔀 Hybrid Retrieval

---

### ✍ Query Formulation

---

### ➡ Direct Query Translation

---

### 🤖 LLM-Assisted Query Formulation

---

### 🧩 Hybrid Query Approaches
- [Scaling Beyond Context: A Survey of Multimodal Retrieval-Augmented Generation for Document Understanding](https://arxiv.org/abs/2510.15253) ![](https://img.shields.io/badge/date-2026.01-red)
- [A Comprehensive Survey on Multimodal RAG: All Combinations of Modalities as Input and Output](https://www.techrxiv.org/doi/full/10.36227/techrxiv.176341513.38473003) ![](https://img.shields.io/badge/date-2025.11-red)
- [RAG and RAU: A Survey on Retrieval-Augmented Language Model in Natural Language Processing](https://arxiv.org/abs/2404.19543) ![](https://img.shields.io/badge/date-2025.06-red)
- [Retrieval-Augmented Generation: A Comprehensive Survey of Architectures, Enhancements, and Robustness Frontiers](https://arxiv.org/abs/2506.00054) ![](https://img.shields.io/badge/date-2025.05-red)
- [Retrieval-Augmented Generation for Large Language Models: A Survey](https://arxiv.org/abs/2312.10997) ![](https://img.shields.io/badge/date-2025.03-red)
- [Retrieval-Augmented Generation for Natural Language Processing: A Survey](https://arxiv.org/abs/2407.13193) ![](https://img.shields.io/badge/date-2025.03-red)
- [Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG](https://arxiv.org/abs/2501.09136) ![](https://img.shields.io/badge/date-2025.02-red)
- [Graph Retrieval-Augmented Generation for Large Language Models: A Survey](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4895062) ![](https://img.shields.io/badge/date-2024.12-red)
- [Graph Retrieval-Augmented Generation: A Survey](https://arxiv.org/abs/2408.08921) ![](https://img.shields.io/badge/date-2024.09-red)
- [Retrieval Augmented Generation (RAG) and Beyond: A Comprehensive Survey on How to Make Your LLMs Use External Data More Wisely](https://arxiv.org/abs/2409.14924) ![](https://img.shields.io/badge/date-2024.09-red)
- [Trustworthiness in Retrieval-Augmented Generation Systems: A Survey](https://arxiv.org/abs/2409.10102) ![](https://img.shields.io/badge/date-2024.09-red)
- [A Survey on Retrieval-Augmented Text Generation for Large Language Models](https://arxiv.org/abs/2404.10981) ![](https://img.shields.io/badge/date-2024.08-red) 
- [Searching for Best Practices in Retrieval-Augmented Generation](https://arxiv.org/abs/2407.01219) ![](https://img.shields.io/badge/date-2024.07-red)
- [Old IR Methods Meet RAG](https://dl.acm.org/doi/pdf/10.1145/3626772.3657935) ![](https://img.shields.io/badge/date-2024.07-red)
- [A Survey on RAG Meeting LLMs: Towards Retrieval-Augmented Large Language Models](https://arxiv.org/abs/2405.06211) ![](https://img.shields.io/badge/date-2024.06-red)
- [Benchmarking Large Language Models in Retrieval-Augmented Generation](https://arxiv.org/abs/2309.01431) ![](https://img.shields.io/badge/date-2023.12-red)
- [A Survey on Retrieval-Augmented Text Generation](https://arxiv.org/abs/2202.01110) ![](https://img.shields.io/badge/date-2022.02-red)

---

### 👓 Retrieval Strategies Advances
#### 🔍 Efficient-Search and Similarity Retrieval
##### ❓ Maximum Inner Product Search-MIPS
- [Fact-Aware Multimodal Retrieval Augmentation for Accurate Medical Radiology Report Generation](https://arxiv.org/abs/2407.15268) ![](https://img.shields.io/badge/date-2025.02-red)
- [RetrievalAttention: Accelerating Long-Context LLM Inference via Vector Retrieval](https://arxiv.org/abs/2409.10516) ![](https://img.shields.io/badge/date-2024.12-red)
- [ADQ: Adaptive Dataset Quantization](https://arxiv.org/abs/2412.16895) ![](https://img.shields.io/badge/date-2024.12-red)
- [Efficient and Effective Retrieval of Dense-Sparse Hybrid Vectors using Graph-based Approximate Nearest Neighbor Search](https://arxiv.org/abs/2410.20381) ![](https://img.shields.io/badge/date-2024.10-red)
- [DeeperImpact: Optimizing Sparse Learned Index Structures](https://arxiv.org/abs/2405.17093) ![](https://img.shields.io/badge/date-2024.07-red)
- [MUST: An Effective and Scalable Framework for Multimodal Search of Target Modality](https://arxiv.org/abs/2312.06397) ![](https://img.shields.io/badge/date-2023.12-red)
- [BanditMIPS: Faster Maximum Inner Product Search in High Dimensions](https://openreview.net/forum?id=FKkkdyRdsD) ![](https://img.shields.io/badge/date-2023.09-red)
- [Revisiting Neural Retrieval on Accelerators](https://dl.acm.org/doi/10.1145/3580305.3599897) ![](https://img.shields.io/badge/date-2023.08-red)
- [Query-Aware Quantization for Maximum Inner Product Search](https://ojs.aaai.org/index.php/AAAI/article/view/25613) ![](https://img.shields.io/badge/date-2023.06-red)
- [RA-CM3: Retrieval-Augmented Multimodal Language Modeling](https://proceedings.mlr.press/v202/yasunaga23a.html) ![](https://img.shields.io/badge/date-2023.04-red)
- [FARGO: Fast Maximum Inner Product Search via Global Multi-Probing](https://dl.acm.org/doi/10.14778/3579075.3579084) ![](https://img.shields.io/badge/date-2023.01-red)
- [MuRAG: Multimodal Retrieval-Augmented Generator for Open Question Answering over Images and Text](https://arxiv.org/abs/2210.02928) ![](https://img.shields.io/badge/date-2022.10-red)
- [TPU-KNN: K Nearest Neighbor Search at Peak FLOP/s](https://papers.nips.cc/paper_files/paper/2022/hash/639d992f819c2b40387d4d5170b8ffd7-Abstract-Conference.html) ![](https://img.shields.io/badge/date-2022.06-red)
- [ScaNN: Accelerating large-scale inference with anisotropic vector quantization](https://dl.acm.org/doi/abs/10.5555/3524938.3525302) ![](https://img.shields.io/badge/date-2020.07-red)


##### 💫 Multi-Modal Encoders
- [ReAG: Reasoning-Augmented Generation for Knowledge-based Visual Question Answering](https://arxiv.org/pdf/2511.22715) ![](https://img.shields.io/badge/date-2025.11-red)
- [ReT-2: Recurrence Meets Transformers for Universal Multimodal Retrieval](https://arxiv.org/abs/2509.08897) ![](https://img.shields.io/badge/date-2025.09-red)
- [Mi-RAG: Multi-Level Information Retrieval Augmented Generation for Knowledge-based Visual Question Answering](https://aclanthology.org/2024.emnlp-main.922/) ![](https://img.shields.io/badge/date-2024.11-red)
- [GME: Improving Universal Multimodal Retrieval by Multimodal LLMs](https://arxiv.org/abs/2412.16855) ![](https://img.shields.io/badge/date-2025.04-red)
- [VISTA: Visualized Text Embedding For Universal Multi-Modal Retrieval](https://aclanthology.org/2024.acl-long.175/) ![](https://img.shields.io/badge/date-2024.08-red)
- [MARVEL: Unlocking the Multi-Modal Capability of Dense Retrieval via Visual Module Plugin](https://aclanthology.org/2024.acl-long.783/) ![](https://img.shields.io/badge/date-2024.08-red)
- [Ovis: Structural Embedding Alignment for Multimodal Large Language Model](https://arxiv.org/abs/2405.20797) ![](https://img.shields.io/badge/date-2024.06-red)
- [UniIR: Training and Benchmarking Universal Multimodal Information Retrievers](https://arxiv.org/abs/2311.17136) ![](https://img.shields.io/badge/date-2023.11-red)
- [UniVL-DR: Universal Vision-Language Dense Retrieval: Learning A Unified Representation Space for Multi-Modal Retrieval](https://arxiv.org/abs/2209.00179) ![](https://img.shields.io/badge/date-2023.02-red)
- [InternVideo: General Video Foundation Models via Generative and Discriminative Learning](https://arxiv.org/abs/2212.03191) ![](https://img.shields.io/badge/date-2022.12-red)
- [FLAVA: A Foundational Language And Vision Alignment Model](https://arxiv.org/abs/2112.04482) ![](https://img.shields.io/badge/date-2022.03-red)
- [BLIP: Bootstrapping Language-Image Pre-training for Unified Vision-Language Understanding and Generation](https://arxiv.org/abs/2201.12086) ![](https://img.shields.io/badge/date-2022.02-red)
- [CLIP: Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020) ![](https://img.shields.io/badge/date-2021.03-red)
- [ALIGN: Scaling Up Visual and Vision-Language Representation Learning With Noisy Text Supervision](https://proceedings.mlr.press/v139/jia21b.html) ![](https://img.shields.io/badge/date-2021.02-red)

#### 🎨 Modality-Centric Retrieval
##### 📋 Text-Centric
- [M<sup>2</sup>RAG: Multi-modal Retrieval Augmented Multi-modal Generation: Datasets, Evaluation Metrics and Strong Baselines](https://arxiv.org/abs/2411.16365) ![](https://img.shields.io/badge/date-2025.05-red)
- [OMG-QA: Building Open-Domain Multi-Modal Generative Question Answering Systems](https://aclanthology.org/2024.emnlp-industry.75/) ![](https://img.shields.io/badge/date-2024.11-red)
- [CRAG: Corrective Retrieval Augmented Generation](https://openreview.net/forum?id=JnWJbrnaUE) ![](https://img.shields.io/badge/date-2024.09-red)
- [PreFLMR: Scaling Up Fine-Grained Late-Interaction Multi-modal Retrievers](https://aclanthology.org/2024.acl-long.289/) ![](https://img.shields.io/badge/date-2024.08-red)
- [XL-HeadTags: Leveraging Multimodal Retrieval Augmentation for the Multilingual Generation of News Headlines and Tags](https://aclanthology.org/2024.findings-acl.771/) ![](https://img.shields.io/badge/date-2024.08-red)
- [RAFT: Adapting Language Model to Domain Specific RAG](https://openreview.net/forum?id=rzQGHXNReU#discussion) ![](https://img.shields.io/badge/date-2024.07-red)
- [BGE M3-Embedding: Multi-Lingual, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation](https://arxiv.org/abs/2402.03216) ![](https://img.shields.io/badge/date-2024.06-red)
- [GTE: Towards General Text Embeddings with Multi-stage Contrastive Learning](https://arxiv.org/abs/2308.03281) ![](https://img.shields.io/badge/date-2023.08-red)
- [Re-Imagen: Retrieval-Augmented Text-to-Image Generator](https://arxiv.org/abs/2209.14491) ![](https://img.shields.io/badge/date-2022.11-red)
- [Contriever: Unsupervised Dense Information Retrieval with Contrastive Learning](https://arxiv.org/abs/2112.09118) ![](https://img.shields.io/badge/date-2022.08-red)


##### 📸 Vision-Centric
- [Enhanced Multimodal RAG-LLM for Accurate Visual Question Answering](https://arxiv.org/abs/2412.20927) ![](https://img.shields.io/badge/date-2024.12-red)
- [VISA: Retrieval Augmented Generation with Visual Source Attribution](https://arxiv.org/abs/2412.14457) ![](https://img.shields.io/badge/date-2024.12-red)
- [eCLIP: Improving Medical Multi-modal Contrastive Learning with Expert Annotations](https://link.springer.com/chapter/10.1007/978-3-031-72661-3_27) ![](https://img.shields.io/badge/date-2024.11-red)
- [EchoSight: Advancing Visual-Language Models with Wiki Knowledge](https://aclanthology.org/2024.findings-emnlp.83/) ![](https://img.shields.io/badge/date-2024.11-red)
- [UniFashion: A Unified Vision-Language Model for Multimodal Fashion Retrieval and Generation](https://aclanthology.org/2024.emnlp-main.89/) ![](https://img.shields.io/badge/date-2024.11-red)
- [XL-HeadTags: Leveraging Multimodal Retrieval Augmentation for the Multilingual Generation of News Headlines and Tags](https://aclanthology.org/2024.findings-acl.771/) ![](https://img.shields.io/badge/date-2024.08-red)
- [Visual Delta Generator with Large Multi-modal Models for Semi-supervised Composed Image Retrieval](https://arxiv.org/abs/2404.15516) ![](https://img.shields.io/badge/date-2024.04-red)
- [VQA4CIR: Boosting Composed Image Retrieval with Visual Question Answering](https://arxiv.org/abs/2312.12273) ![](https://img.shields.io/badge/date-2023.12-red)
- [RAMM: Retrieval-augmented Biomedical Visual Question Answering with Multi-modal Pre-training](https://dl.acm.org/doi/10.1145/3581783.3611830) ![](https://img.shields.io/badge/date-2023.10-red)
- [Pic2Word: Mapping Pictures to Words for Zero-shot Composed Image Retrieval](https://arxiv.org/abs/2302.03084) ![](https://img.shields.io/badge/date-2023.05-red)

##### 🎥 Video-Centric
- [Q2E: Query-to-Event Decomposition for Zero-Shot Multilingual Text-to-Video Retrieval](https://arxiv.org/pdf/2506.10202) ![](https://img.shields.io/badge/date-2025.06-red)
- [MAGMaR Shared Task System Description: Video Retrieval with OmniEmbed](https://www.arxiv.org/pdf/2506.09409) ![](https://img.shields.io/badge/date-2025.06-red)
- [VideoRAG: Retrieval-Augmented Generation over Video Corpus](https://arxiv.org/abs/2501.05874) ![](https://img.shields.io/badge/date-2025.05-red)
- [VideoRAG: Retrieval-Augmented Generation with Extreme Long-Context Videos](https://arxiv.org/abs/2502.01549) ![](https://img.shields.io/badge/date-2025.02-red)
- [Video-RAG: Visually-aligned Retrieval-Augmented Long Video Comprehension](https://arxiv.org/abs/2411.13093) ![](https://img.shields.io/badge/date-2024.12-red)
- [DrVideo: Document Retrieval Based Long Video Understanding](https://arxiv.org/abs/2406.12846) ![](https://img.shields.io/badge/date-2024.11-red)
- [OmAgent: A Multi-modal Agent Framework for Complex Video Understanding with Task Divide-and-Conquer](https://aclanthology.org/2024.emnlp-main.559/) ![](https://img.shields.io/badge/date-2024.11-red)
- [Reversed in Time: A Novel Temporal-Emphasized Benchmark for Cross-Modal Video-Text Retrieval](https://dl.acm.org/doi/10.1145/3664647.3680731) ![](https://img.shields.io/badge/date-2024.10-red)
- [iRAG: Advancing RAG for Videos with an Incremental Approach](https://dl.acm.org/doi/10.1145/3627673.3680088) ![](https://img.shields.io/badge/date-2024.10-red)
- [InternVideo2: Scaling Foundation Models for Multimodal Video Understanding](https://arxiv.org/pdf/2403.15377) ![](https://img.shields.io/badge/date-2024.08-red)
- [CTCH: Contrastive Transformer Cross-Modal Hashing for Video-Text Retrieval](https://www.ijcai.org/proceedings/2024/136) ![](https://img.shields.io/badge/date-2024.08-red)
- [Do You Remember? Dense Video Captioning with Cross-Modal Memory Retrieval](https://arxiv.org/abs/2404.07610) ![](https://img.shields.io/badge/date-2024.04-red)
- [Text Is MASS: Modeling as Stochastic Embedding for Text-Video Retrieval](https://arxiv.org/abs/2403.17998) ![](https://img.shields.io/badge/date-2024.03-red)
- [MV-Adapter: Multimodal Video Transfer Learning for Video Text Retrieval](https://openaccess.thecvf.com/content/CVPR2024/papers/Jin_MV-Adapter_Multimodal_Video_Transfer_Learning_for_Video_Text_Retrieval_CVPR_2024_paper.pdf) ![](https://img.shields.io/badge/date-2023.01-red)

##### 🎶 Audio-Centric
- [RECAST: Retrieval-Augmented Contextual ASR via Decoder-State Keyword Spotting](https://aclanthology.org/2025.findings-emnlp.203/) ![](https://img.shields.io/badge/date-2025.10-red)
- [WavRAG: Audio-Integrated Retrieval Augmented Generation for Spoken Dialogue Models](https://arxiv.org/abs/2502.14727) ![](https://img.shields.io/badge/date-2025.02-red)
- [SpeechRAG: Speech Retrieval-Augmented Generation without Automatic Speech Recognition](https://arxiv.org/abs/2411.13093) ![](https://img.shields.io/badge/date-2025.01-red)
- [SEAL: Speech Embedding Alignment Learning for Speech Large Language Model with Retrieval-Augmented Generation](https://arxiv.org/abs/2502.02603) ![](https://img.shields.io/badge/date-2025.01-red)
- [Contextual asr with retrieval augmented large language model.](https://doi.org/10.1109/ICASSP49660.2025.10890057) ![](https://img.shields.io/badge/date-2025.01-red)
- [RECAP: Retrieval-Augmented Audio Captioning](https://arxiv.org/abs/2309.09836) ![](https://img.shields.io/badge/date-2024.06-red)
- [Audiobox TTA-RAG: Improving Zero-Shot and Few-Shot Text-To-Audio with Retrieval-Augmented Generation](https://arxiv.org/abs/2411.05141) ![](https://img.shields.io/badge/date-2025.01-red)
- [DRCap: Decoding CLAP Latents with Retrieval-Augmented Generation for Zero-shot Audio Captioning](https://arxiv.org/abs/2410.09472) ![](https://img.shields.io/badge/date-2025.01-red)
- [P2PCAP: Enhancing Retrieval-Augmented Audio Captioning with Generation-Assisted Multimodal Querying and Progressive Learning](https://arxiv.org/abs/2410.10913) ![](https://img.shields.io/badge/date-2025.01-red)
- [LA-RAG:Enhancing LLM-based ASR Accuracy with Retrieval-Augmented Generation](https://arxiv.org/abs/2409.08597) ![](https://img.shields.io/badge/date-2024.09-red)
- [CA-CLAP: Retrieval Augmented Generation in Prompt-based Text-to-Speech Synthesis with Context-Aware Contrastive Language-Audio Pretraining](https://arxiv.org/abs/2406.03714) ![](https://img.shields.io/badge/date-2024.06-red)


##### 📰 Document Retrieval and Layout Understanding
- [LILaC: Late Interacting in Layered Component Graph for Open-domain Multimodal Multihop Retrieval](https://aclanthology.org/2025.emnlp-main.1037/) ![](https://img.shields.io/badge/date-2025.10-red) 
- [DREAM: Integrating Hierarchical Multimodal Retrieval with Multi-page Multimodal Language Model for Documents VQA](https://dl.acm.org/doi/abs/10.1145/3746027.3755357) ![](https://img.shields.io/badge/date-2025.10-red)
- [One Pic is All it Takes: Poisoning Visual Document Retrieval Augmented Generation with a Single Image](https://kclpure.kcl.ac.uk/ws/portalfiles/portal/338537349/2504.02132v2.pdf) ![](https://img.shields.io/badge/date-2025.04-red)
- [SV-RAG: LoRA-Contextualizing Adaptation of MLLMs for Long Document Understanding](https://arxiv.org/abs/2411.01106) ![](https://img.shields.io/badge/date-2025.03-red)
- [ColPali: Efficient Document Retrieval with Vision Language Models](https://arxiv.org/abs/2407.01449) ![](https://img.shields.io/badge/date-2025.02-red)
- [VisDoM: Multi-Document QA with Visually Rich Elements Using Multimodal Retrieval-Augmented Generation](https://arxiv.org/abs/2412.10704) ![](https://img.shields.io/badge/date-2025.02-red)
- [DSE: Unifying Multimodal Retrieval via Document Screenshot Embedding](https://arxiv.org/abs/2406.11251) ![](https://img.shields.io/badge/date-2024.12-red)
- [M3DocRAG: Multi-modal Retrieval is What You Need for Multi-page Multi-document Understanding](https://arxiv.org/abs/2411.04952) ![](https://img.shields.io/badge/date-2024.11-red)
- [mPLUG-DocOwl 1.5: Unified Structure Learning for OCR-free Document Understanding](https://aclanthology.org/2024.findings-emnlp.175/) ![](https://img.shields.io/badge/date-2024.11-red)
- [CREAM: Coarse-to-Fine Retrieval and Multi-modal Efficient Tuning for Document VQA](https://dl.acm.org/doi/10.1145/3664647.3680750) ![](https://img.shields.io/badge/date-2024.10-red)
- [ColQwen2: Enhancing Vision-Language Model's Perception of the World at Any Resolution](https://arxiv.org/abs/2409.12191) ![](https://img.shields.io/badge/date-2024.10-red)
- [mPLUG-DocOwl2: High-resolution Compressing for OCR-free Multi-page Document Understanding](https://arxiv.org/abs/2409.03420) ![](https://img.shields.io/badge/date-2024.09-red)
- [DocLLM: A Layout-Aware Generative Language Model for Multimodal Document Understanding](https://aclanthology.org/2024.acl-long.463/) ![](https://img.shields.io/badge/date-2024.08-red)
- [Robust Multi Model RAG Pipeline For Documents Containing Text, Table & Images](https://www.semanticscholar.org/paper/Robust-Multi-Model-RAG-Pipeline-For-Documents-Text%2C-Joshi-Gupta/282d9048c524eb3d87f73a3fe5ef49bc7297e8b4) ![](https://img.shields.io/badge/date-2024.06-red)
- [ViTLP: Visually Guided Generative Text-Layout Pre-training for Document Intelligence](https://aclanthology.org/2024.naacl-long.264/) ![](https://img.shields.io/badge/date-2024.06-red)













If you find our paper and repository helpful, please cite:

```bibtex
@article{your2025medkgrag,
  title={MedKG-RAG: Knowledge Graph Retrieval-Augmented Generation in Medicine — A Comprehensive Survey and Taxonomy},
  author={Your Name and Co-authors},
  journal={Preprint},
  year={2025}
}
