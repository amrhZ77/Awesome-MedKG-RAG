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
- [📝 Abstract](#-abstract)
- [🌿 Taxonomy of Recent Advances in MedKG-RAG](#-taxonomy-of-recent-advances-in-medkg-rag)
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
**MedKG-RAG** integrates structured **🕸️ knowledge graphs (KGs)** with **🔍 Retrieval-Augmented Generation (RAG)** pipelines to ground **🤖 large language models (LLMs)** in external medical knowledge. This approach mitigates **hallucination ⛅**, enables **multi-hop reasoning 🔄** over interconnected medical concepts, and improves **interpretability 👁️** and semantic controllability — capabilities that are critical in high-stakes **clinical domains 🩺**.

![MedKG-RAG Overview](Figures/medkg-rag-overall.png)

---

## 📝 Abstract
Retrieval-augmented generation (RAG) has emerged as a dominant paradigm for grounding large language models (LLMs) in external knowledge to mitigate hallucination and improve the traceability of generated outputs. More recently, the integration of knowledge graphs (KGs) into RAG pipelines has been proposed to enable multi-hop relational reasoning, semantic controllability, and traceable inference. These capabilities are particularly valuable in high-stakes medical decision-making, where interpretability and semantic consistency are essential. Despite rapid methodological advances, the existing literature lacks a unifying framework that systematically characterizes both the architectural landscape and the fundamental limitations impeding real-world clinical deployment. In this survey, we present MedKG-RAG, the first comprehensive taxonomy and critical synthesis of KG-augmented RAG systems in healthcare and medicine.

---

## 🌿 Taxonomy of Recent Advances in MedKG-RAG
![MedKG-RAG Taxonomy](Figures/taxonomy.png)

---

## Latest Papers

## Year 2026 
1. ![](https://img.shields.io/badge/date-2026.05-red) [arxiv 2026] **GraphRAG on Consumer Hardware: Benchmarking Local LLMs for Healthcare EHR Schema Retrieval** [[paper]](https://arxiv.org/abs/2605.20815)
2. ![](https://img.shields.io/badge/date-2026.04-red) [ACL 2026] **MegaRAG: Multimodal Knowledge Graph-Based Retrieval Augmented Generation** [[paper]](https://arxiv.org/abs/2512.20626) [[Github]](https://github.com/AI-Application-and-Integration-Lab/MegaRAG)
3. ![](https://img.shields.io/badge/date-2026.04-red) [arxiv 2026] **Enhancing LLM Medical Coding with Structured External Knowledge** [[paper]](https://arxiv.org/abs/2605.27377)
4. ![](https://img.shields.io/badge/date-2026.04-red) [arxiv 2026] **EHRAG: Bridging Semantic Gaps in Lightweight GraphRAG via Hybrid Hypergraph Construction and Retrieval** [[paper]](https://arxiv.org/abs/2604.17458)
5. ![](https://img.shields.io/badge/date-2026.03-red) [Scientific Reports 2026] **RAG-based architectures for drug side effect retrieval using compact LLMs** [[paper]](https://www.nature.com/articles/s41598-026-41495-2) [[Github]](https://github.com/apicurius/RAG-based-Architectures-for-Drug-Side-Effect-Retrieval-using-compact-LLMs)
6. ![](https://img.shields.io/badge/date-2026.03-red) [arxiv 2026] **From Evidence-Based Medicine to Knowledge Graph: Retrieval-Augmented Generation for Sports Rehabilitation and a Domain Benchmark** [[paper]](https://arxiv.org/abs/2601.00216)
7. ![](https://img.shields.io/badge/date-2026.02-red) [Information MDPI 2026] **Co-MedGraphRAG: A Collaborative Large–Small Model Medical Question-Answering Framework Enhanced by Knowledge Graph Reasoning** [[paper]](https://www.mdpi.com/2078-2489/17/3/247)
8. ![](https://img.shields.io/badge/date-2026.02-red) [Artificial Intelligence in Medicine 2026] **MedSumGraph: enhancing GraphRAG for medical QA with summarization and optimized prompts** [[paper]](https://www.sciencedirect.com/science/article/pii/S0933365725002465)
9. ![](https://img.shields.io/badge/date-2026.01-red) [arxiv 2026] **Clinical Knowledge Graph Construction and Evaluation with Multi-LLMs via Retrieval-Augmented Generation** [[paper]](https://arxiv.org/abs/2601.01844)
10. ![](https://img.shields.io/badge/date-2026.01-red) [arxiv 2026] **Domain-Specific Knowledge Graphs in RAG-Enhanced Healthcare LLMs** [[paper]](https://arxiv.org/abs/2601.15429)
11. ![](https://img.shields.io/badge/date-2026.03-red) [arXiv, 2026] **Linking Knowledge to Care: Knowledge Graph-Augmented Medical Follow-Up Question Generation (KG-Followup)** [[paper]](https://arxiv.org/abs/2603.01252)
12. ![](https://img.shields.io/badge/date-2026.01-red) [PReMI 2025 (Published 2026)] **MED-KG-LLM: A Modular Pipeline for Knowledge Graph–Augmented Medical Question Answering on Clinical Data** [[paper]](https://link.springer.com/chapter/10.1007/978-3-032-18480-1_44)
13. ![](https://img.shields.io/badge/date-2026.01-red) [JMIR 2026] **GraphRAG-Enabled Local Large Language Model for Gestational Diabetes Mellitus: Development of a Proof-of-Concept** [[Paper]](https://diabetes.jmir.org/2026/1/e76454)
14. ![](https://img.shields.io/badge/date-2026.01-red) [medRxiv 2026] **Scaling Biomedical Knowledge Graph Retrieval for Interpretable Reasoning: Applications to Clinical Diagnosis Prediction** [[Paper]](https://www.medrxiv.org/content/10.64898/2026.01.12.26343957.full)
15. ![](https://img.shields.io/badge/date-2026.03-red) [PeerJ Computer Science 2026] **KGLMQA: Enhancing Medical Visual Question Answering with Knowledge Graphs and LLMs** [[Paper]](https://peerj.com/articles/cs-3679/)
16. ![](https://img.shields.io/badge/date-2026.01-red)  [Frontiers in Public Health 2026] **Application of Knowledge Graphs in Rare Disease Research** [[Paper]](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2026.1757612/full)
17. ![](https://img.shields.io/badge/date-2026.01-red) [ICLR 2026] **Enhancing Medical KG Retrieval Based on Semantic Consistency and Information Bottleneck** [[Paper]](https://openreview.net/forum?id=0XP33CRtQF)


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

## Source of the Medical KG
<img width="712" height="382" alt="image" src="https://github.com/user-attachments/assets/0c73fb51-e675-44d1-8814-0ccc55f23d65" />


### 📚 Existing Medical Ontologies
| **Name** | **Statistics and Description** | **Data Source Type** | **KG Link(s)** |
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
| CKG (Clinical Knowledge Graph) | Graph supports drug repurposing and discovery | Biomedical Databases | [[Link](https://www.semanticscholar.org/paper/2a95812e6e564769cf1352ee1bc1bb9d2b9419b9)] |
| SPOKE | 160M edges; broad biomedical scope | Multi-domain Property Graph | [[Link](https://doi.org/10.1093/bioinformatics/btad080)] |
| Wikidata | Used for schema alignment tasks | General/Open KG | [[Link](https://doi.org/10.1016/j.jbi.2019.103292)] |
| Hetionet | Drug-disease modeling; heterogeneous types | Biomedical Relationships | [[Link 1](https://doi.org/10.7554/elife.26726), [Link 2](https://arxiv.org/abs/2407.14030), [Link 3](https://arxiv.org/abs/2404.07103)] |
| DrMo | Focused on dental restorative material ontology | Dental Ontology | [[Link 1](https://doi.org/10.1177/15705838241296446), [Link 2](https://doi.org/10.3233/faia231135), [Link 3](https://doi.org/10.1186/s13326-020-00222-0), [Link 4](https://doi.org/10.1045/december2000-weibel), [Link 5](https://www.semanticscholar.org/paper/e5d477e668240a857db6da024288618c267baef0)] |
| DrugCentral + CTD + UMLS | Used to benchmark biomedical RAG pipelines | Drug Disease Data | [[Link 1](https://doi.org/10.1093/nar/gkh061), [Link 2](https://doi.org/10.1093/nar/gkw993)] |
| ICD-9/10-CM RDF Ontology | Government-sourced ICD ontology via RDF | Government Standards | [[Link](https://arxiv.org/abs/2502.18992)] |
| Mondo Disease Ontology | Harmonizes 25,000+ disease entities | Unified Disease Ontology | [[Link 1](https://doi.org/10.1093/genetics/iyaf215), [Link 2](https://doi.org/10.1093/nar/gki033), [Link 3](https://pubmed.ncbi.nlm.nih.gov/18389888/), [Link 4](https://pubmed.ncbi.nlm.nih.gov/17095826/)] |

---

### 📰 Constructed from Medical Literature

| **Example KG / System** | **Remarks** | **Data Source Type** | **KG Link(s)** |
| :--- | :--- | :--- | :--- |
| RadGraph | Entity-relation extraction for radiology domains | Radiology Reports | [[Link 1](https://arxiv.org/abs/2106.14463), [Link 2](https://arxiv.org/abs/2408.14397), [Link 3](https://arxiv.org/abs/2410.04749), [Link 4](https://arxiv.org/abs/2406.15045), [Link 5](https://doi.org/10.18653/v1/2024.findings-acl.765)] |
| NetMe 2.0 | NLP pipeline extracts BKGs from PDFs | PubMed Central | [[Link 1](https://doi.org/10.1093/bioinformatics/btae194)] |
| PubMed-KG | Automates entity and relation extraction from abstracts | Biomedical Abstracts | [[Link 1](https://arxiv.org/abs/2402.12352), [Link 2](https://arxiv.org/abs/2212.00223), [Link 3](https://doi.org/10.1145/3458754)] |
| Know2BIO | Dynamically updates from multiple biomedical corpora | 30 Biomedical Data Sources | [[Link](https://arxiv.org/abs/2310.03221)] |
| AMD-KG | GPT-based pipeline for Age-related Macular Degeneration (AMD) | Biomedical Abstracts | [[Link](https://www.sciencedirect.com/science/article/pii/S1877050924030205)] |
| TCM-KG | GPT-assisted subject–predicate–object extraction in traditional Chinese medicine | Chinese Textbooks | [[Link](https://arxiv.org/abs/2502.09156)] |
| Symptom-Condition-Action KG | Reflects decision-making flow in emergency care | Triage Books | [[Link](https://doi.org/10.1093/jamia/ocaf059)] |
| EbmKG | Large hypergraph for evidence-based question answering | Clinical Documents (Bilingual) | [[Link](https://arxiv.org/abs/2503.16530)] |
| Drug Label Entity Graph | Constructs KG from prescribing information and drug leaflets | Drug Leaflets | [[Link 1](https://arxiv.org/abs/2509.26128), [Link 2](https://doi.org/10.1186/s13326-025-00332-7), [Link 3](https://doi.org/10.1093/jamiaopen/ooaf167)] |
| BioStrataKG | Merges entity-level and document-level graphs for multi-hop reasoning | Biomedical Literature | [[Link](https://doi.org/10.1093/gigascience/giaf109)] |
| Cross-Document KG | LLM-based cross-document extraction and fusion | Heterogeneous Biomedical Corpora | [[Link 1](https://doi.org/10.1109/cai64502.2025.00075), [Link 2](https://www.semanticscholar.org/paper/40cf55263745ddb9d3c7ead273a66a923600d2a8), [Link 3](https://doi.org/10.18653/v1/2025.emnlp-main.1549), [Link 4](https://doi.org/10.64898/2026.01.14.699420), [Link 5](https://openreview.net/pdf?id=9FKXvTdAAL)] |

---

### 🏥 Constructed from EHRs (Electronic Health Records)

| **Example KG / System** | **Remarks** | **Data Source Type** | **KG Link(s)** |
| :--- | :--- | :--- | :--- |
| Vanderbilt EHR KG | Large-scale graph constructed from real-world clinical records | Clinical Notes (large-scale) | [[Link](https://pubmed.ncbi.nlm.nih.gov/38968598/)] |
| Diabetes EHR KG | Structured diabetes-specific KG | Clinical Records + Surveys | [[Link](https://doi.org/10.1109/BigData62323.2024.10825608)] |
| Retina Disease KG | 360K notes | EMR from 10,000 Patients | [[Link](http://dx.doi.org/10.18653/v1/2024.bionlp-1.23)] |
| Visit Record KG | Captures cross-departmental diagnostic patterns | 125K Outpatient Visit Records | [[Link](https://arxiv.org/abs/2501.02727)] |
| MIMIC-III Augmented KG | Enriched with textual features (e.g. illness history) | MIMIC-III Admission Records | [[Link](https://doi.org/10.1109/BigData62323.2024.10826117)] |
| RadGraph + MIMIC-CXR KG | Thoracic disease graph | Radiology Reports + CXR EHR Dataset | [[Link](https://doi.org/10.18653/v1/2024.findings-acl.765)] |
| SNOMED CT Refined KG | Real-clinic refinement of clinical terminology | Tertiary Hospital EHR Annotations | [[Link](https://arxiv.org/abs/2501.06465)] |
| Wearable Sensor + Diary Health Graph | Personal health graphs derived from behavioral and longitudinal signals | Sensors + Patient Diaries | [[Link](https://doi.org/10.2196/54263)] |
| ICD-11-based Diagnostic KG | GPT-based reasoning over ICD hierarchy | ICD-11 Hierarchy + EHRs | [[Link](https://arxiv.org/abs/2502.04413)] |
| REALM | Integrates clinical notes, laboratory data, and imaging | Multimodal EHRs | [[Link](https://arxiv.org/abs/2504.10499)] |
| Sepsis Multi-center KG | GPT-4 extraction over multi-center data | Multi-center Sepsis Database (MSD) | [[Link](https://doi.org/10.2196/65537)] |
| Breast Cancer Personal Health KG (PHKG) | Harmonizes diagnosis, pathology, treatment, and follow-up EHRs | Multi-center Oncology EHRs | [[Link](https://europepmc.org/article/ppr/ppr1153021)] |
| Temporal KG (TKG) | Time-stamped events and patient trajectories | Longitudinal EHRs | [[Link](https://ceur-ws.org/Vol-3833/paper6.pdf)] |
| CTKGR (Pneumonia TKG) | Temporal KG with GCN+RNN+attention for in-hospital event prediction | Longitudinal Pneumonia EHRs | [[Link](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5395811)] |

---
### 🌐 Hybrid Knowledge Graphs Integrating Multiple Data Sources

| **Example KG / System** | **Remarks** | **Data Source Type** | **Link** |
| :--- | :--- | :--- | :--- |
| Composite KG (PrimeKG + Others) | Combines human-curated, machine-generated, and public KGs | Mixed Ontologies + LLM Triplets | [[Link](https://www.semanticscholar.org/paper/5cc58bcfb9bf39d4114eab88fca36eb0ce36afd9)] |
| Symbolic AI KG | Clinician-validated symbolic structure with textbook integration | ICD, ATC, DRG + Textbooks | [[Link](https://doi.org/10.1109/ICOSST64562.2024.10871140)] |
| ESCARGOT / KRAGEN (AlzKB) | Alzheimer’s KG deployed with hybrid vector-graph retrieval | Ontologies + Graph Databases | [[Link](https://doi.org/10.1093/bioinformatics/btae353)] |
| UMLS + Genomic Clinical Data | Sensitive data augmentation integrated with UMLS for hybrid reasoning | Ontology + Clinical/Genomic Data | [[Link](https://www.semanticscholar.org/paper/c45b96cea05cf9d760e2e48c8c6441c85aa7dec6)] |
| MedOmniKB | Multigenre, multistructured medical knowledge base | Books + Guidelines + Research + Wiki + Graphs | [[Link](https://aclanthology.org/2025.acl-long.742/)] |
| ChatASD | Autism-specific graph with clinical expert validation | Literature + Clinical Guidelines | [[Link](https://doi.org/10.18653/v1/2024.knowllm-1.6)] |
| HeCiX | Drug–disease exploration via linked biomedical sources | Hetionet + ClinicalTrials.gov | [[Link](https://arxiv.org/abs/2407.14030)] |
| Path-RAG | Graph-guided visual diagnostic reasoning in pathology | Visual Pathology Reports + Graphs | [[Link](https://doi.org/10.18653/v1/2024.findings-acl.765)] |
| RepoGraph | Integrates structured and semi-structured sources in a two-layer hybrid | Textbooks + Ontology Layers (UMLS) | [[Link](https://aclanthology.org/2025.acl-long.742/)] |
| DiseaseKG + Wikipedia + Textbooks | Supports document grounded QA | Structured KG + Open Web Sources | [[Link](https://doi.org/10.18653/v1/2024.knowllm-1.6)] |
| Public Datasets + Chinese Open KGs | Localized hybrid KG construction | Mixed Public + Chinese Medical KGs | [[Link](https://doi.org/10.1007/s10115-025-02399-1)] |
| AMG-RAG | LLM-agent-driven dynamic KG construction | PubMed Passages + Textbooks (Dynamic) | [[Link](https://arxiv.org/abs/2502.13010)] |
| Diabetes Hybrid KG | Integrates reliable online sources with peer-reviewed literature | Trusted Websites + Scientific Literature | [[Link](https://doi.org/10.1109/ICOSST64562.2024.10871140)] |
| TCM Multi-layer KG | Combines multi-layer knowledge from traditional Chinese medicine resources | Web Sources + Authoritative Texts | [[Link](https://arxiv.org/abs/2502.09156)] |
| MedRAG Hierarchical Diagnostic KG | Combines KG-elicited reasoning with literature sources | EHRs + Literature + ICD Hierarchy | [[Link](https://arxiv.org/abs/2502.04413)] |
| MedGraphRAG | Hierarchical Triple Graph for evidence-based medical generation | User Documents + Literature + Vocabularies | [[Link](https://doi.org/10.18653/v1/2025.acl-long.1381)] |
| Co-MedGraphRAG | Collaborative large–small model inference enhanced by KG reasoning | Heterogeneous Sources + Collaborative Models | [[Link](https://doi.org/10.3390/info17030247)] |
| KARE | Community retrieval and LLM reasoning | EHR + Biomedical Databases + Literature | [[Link](https://arxiv.org/abs/2410.04585)] |
| Oncology KG | Multimodal integration for clinical phenotyping and precision oncology | Clinical Notes + Structured EHR Records | [[Link](https://doi.org/10.64898/2026.03.05.26347717)] |
| KRAGEN | Converts multiple KGs into hybrid vector-graph | Heterogeneous Biomedical KGs | [[Link](https://doi.org/10.1093/bioinformatics/btae353)] |         |

---

## KG Scope

### 🎯 Focused-Domain KGs
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
|   Enhancing rag with domain-specific knowledge graphs for accurate medical data retrieval       | IEEE International Conference on Information Reuse and In- tegration and Data Science | 2025 | [Paper](https://ieeexplore.ieee.org/document/11153201)                                             | -- |
|ChatASD: A dialogue framework for LLMs enhanced by autism knowledge graph retrieval  | Proceedings of the 15th ACM International Conference on Bioinformatics, Computational Biology and Health Informatics| 2024 | [Paper](https://dl.acm.org/doi/abs/10.1145/3698587.3701538)                                             | -- |
|  Knowledge graph for traditional Chinese medicine diagnosis and treatment of diabetic retinopathy: design, construction, and applications  | International Journal of Ophthalmology | 2025  |[Paper]( https://pmc.ncbi.nlm.nih.gov/articles/PMC12554528/  )  | --  |
|  Research on a traditional Chinese medicine case-based question-answering system integrating large language models and knowledge graphs  | Frontiers in Medicine  |  2025 | [Paper](  https://www.frontiersin.org/journals/medicine/articles/10.3389/fmed.2024.1512329/full )  | [Github](https://github.com/Icheo/TCM-KG-LLM-QASystem)  |
|  Using LLMs and ontologies to extract causal relationships from medical abstracts  |  Procedia Computer Science | 2024  | [Paper]( https://www.sciencedirect.com/science/article/pii/S1877050924030205  )  | --  |
|  Domain-Specific Retrieval-Augmented Generation Using Vector Stores, Knowledge Graphs, and Tensor Factorization  | International Conference on Machine Learning and Applications (ICMLA)  |  2024 | [Paper](  https://ieeexplore.ieee.org/abstract/document/10903241 )  | --  |
|  Graph-augmented llms for personalized health insights: A case study in sleep analysis  |   IEEE 20th International Conference on Body Sensor Networks (BSN) |  2024 | [Paper]( https://ieeexplore.ieee.org/abstract/document/10780466  )  | --  |
|  ReGraM: Region-First Knowledge Graph Reasoning for Medical Question Answering  | arXiv preprint  |  2026 | [Paper](  https://arxiv.org/pdf/2601.09280 )  | --  |  
|  Graph Neural Networks for Quantifying Compatibility Mechanisms in Traditional Chinese Medicine  |arXiv preprint  |  2024 | [Paper](   )  | [Github](https://github.com/ZENGJingqi/GraphAI-for-TCM)  |  

---
 

### 🌐 Broad-Domain KGs
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Petagraph: A large-scale unifying knowledge graph framework for integrating biomolecular and biomedical data  |  Nature | 2024 | [Paper](https://www.nature.com/articles/s41597-024-04070-w) |  [Github](https://github.com/TaylorResearchLab/Petagraph/tree/main) |
| Biomedical knowledge graph-optimized prompt generation for large language models  | Oxford Bioinformatics  | 2024 | [Paper](https://academic.oup.com/bioinformatics/article-abstract/40/9/btae560/7759620) | [Github](https://github.com/BaranziniLab/KG_RAG) |
| The scalable precision medicine open knowledge engine (SPOKE): a massive knowledge graph of biomedical information  |  Oxford Bioinformatics | 2023 | [Paper](https://academic.oup.com/bioinformatics/article/39/2/btad080/7033465) | -- |
| Preliminary study on the construction of chinese medical knowledge graph  |   | 2020 | [Paper](https://www.mdpi.com/2078-2489/11/4/186) | -- |
|  CARE-MI: Chinese Benchmark for Misinformation Evaluation in Maternity and Infant Care | NeurIPS  | 2023 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/file/84062fe53d23e0791c6dbb456783e4a9-Paper-Datasets_and_Benchmarks.pdf) | [Github](https://github.com/Meetyou-AI-Lab/CARE-MI) |
| HyKGE: A hypothesis knowledge graph enhanced RAG framework for accurate and reliable medical LLMs responses  |  Association for Computational Linguistics | 2025 | [Paper](https://aclanthology.org/2025.acl-long.580/) | [Github](https://github.com/Artessay/HyKGE) |
|  MedSumGraph: enhancing GraphRAG for medical QA with summarization and optimized prompts | Artificial Intelligence in Medicine  | 2026 | [Paper](https://www.sciencedirect.com/science/article/pii/S0933365725002465) | -- |
|  Bailicai: A Domain-Optimized Retrieval-Augmented Generation Framework for Medical Applications |  arXiv preprint | 2024 | [Paper](https://arxiv.org/abs/2407.21055) | -- |
| HSE NLP team at MEDIQA-CORR 2024 task: In-prompt ensemble with entities and knowledge graph for medical error correction  | Proceedings of the 6th Clinical Natural Language Processing Workshop  | 2024 | [Paper](https://aclanthology.org/2024.clinicalnlp-1.47/) | -- |

---


## 🏗 KG Structure

### Ontology-Based Hierarchical
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| OG-RAG: ontology-grounded retrieval-augmented generation for large language models | Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing | 2025 | [Paper](https://aclanthology.org/2025.emnlp-main.1674/) | [Github](https://github.com/microsoft/ograg2) |
| Automated Construction of Medical Indicator Knowledge Graphs Using Retrieval Augmented Large Language Models | arXiv preprint arXiv:2511.13526 | 2025 | [Paper](https://arxiv.org/abs/2511.13526) | -- |
| Ontological Reasoning Mechanism for Medical Knowledge | Proceedings of the 2025 2nd International Conferen | 2025 | [Paper](https://dl.acm.org/doi/full/10.1145/3788112.3788136) | -- |
| Leveraging Graph-RAG for Enhanced Diagnostic and Treatment Strategies in Dentistry |International Conference on Information Technology (InCIT)   | 2024 | [Paper](https://ieeexplore.ieee.org/abstract/document/10810521) | -- |
---

### Heterogeneous Multi-Modal
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| MKGF: A multi-modal knowledge graph based RAG framework to enhance LVLMs for Medical visual question answering | Neurocomputing | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S092523122500671X) | [Github](https://github.com/ehnal/MKGF) |
| BioMedKG: multimodal contrastive representation learning in augmented BioMedical knowledge graphs | Frontiers in Systems Biology | 2025 | [Paper](https://www.frontiersin.org/journals/systems-biology/articles/10.3389/fsysb.2025.1651930/full) | [Github](https://github.com/HySonLab/BioMedKG) |
| mKG-RAG: Multimodal Knowledge Graph-Enhanced RAG for Visual Question Answering | arXiv preprint arXiv:2508.05318 | 2025 | [Paper](https://arxiv.org/abs/2508.05318) |  [Github](https://github.com/xandery-geek/mKG-RAG)|
| Medical graph RAG: evidence-based medical large language model via graph retrieval-augmented generation | Proceedings of the 63rd Annual Meeting of the Association | 2025 | [Paper](https://aclanthology.org/2025.acl-long.1381/) | [Github](https://github.com/ImprintLab/Medical-Graph-RAG) |
| Graph retrieval augmented large language models for facial phenotype associated rare genetic disease | NPJ digital medicine | 2025 | [Paper](https://www.nature.com/articles/s41746-025-01955-x) | [Github](https://github.com/zhelishisongjie/Facial-Phenotype-RAG) |
| Graph-Enhanced LLM Analysis of Multimodal Health Communities: A Computational Framework for Patient Discourse Understanding on TikTok | Proceedings of the 1st Workshop on Linguistic Anal | 2026 | [Paper](https://aclanthology.org/2026.healing-1.9/) | -- |

---

### Rule-Based Schema-Driven
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| DR-RAG: Domain-Rule-based Retrieval-Augmented Generation for aviation digital model design | Advanced Engineering Informatics | 2025 | [Paper](https://www.sciencedirect.com/science/article/abs/pii/S1474034625005816) | -- |
| Kgrag-ex: Explainable retrieval-augmented generation with knowledge graph-based perturbations | arXiv e-prints | 2025 | [Paper](https://link.springer.com/chapter/10.1007/978-981-95-5009-8_3) | [Github](https://github.com/george-balanos/KGRAG-Ex) |
| Adaptive Knowledge Graphs Enhance Medical Question Answering: Bridging the Gap Between LLMs and Evolving Medical Knowledge | arXiv e-prints | 2025 | [Paper](https://arxiv.org/abs/2502.13010v1) | -- |
| A self-correcting Agentic Graph RAG for clinical decision support in hepatology | Frontiers in medicine | 2025 | [Paper](https://www.frontiersin.org/journals/medicine/articles/10.3389/fmed.2025.1716327/full) | -- |
| Automated Construction of Medical Indicator Knowledge Graphs Using Retrieval Augmented Large Language Models | arXiv preprint arXiv:2511.13526 | 2025 | [Paper](https://arxiv.org/abs/2511.13526) | -- |
---

### Learned Embedding-Enhanced
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| GFM-RAG: graph foundation model for retrieval augmented generation | arXiv preprint arXiv:2502.01113 | 2025 | [Paper](https://arxiv.org/abs/2502.01113) | [Github](https://rmanluo.github.io/gfm-rag/latest/) |
| RAG-GNN: Integrating Retrieved Knowledge with Graph Neural Networks for Precision Medicine | arXiv preprint arXiv:2602.00586 | 2026 | [Paper](https://arxiv.org/abs/2602.00586) | [Github](https://github.com/HasiHays/RAG-GNN) |
| HyperGraphRAG: Retrieval-Augmented Generation via Hypergraph-Structured Knowledge Representation | arXiv preprint arXiv:2503.21322 | 2025 | [Paper](https://arxiv.org/abs/2503.21322) | [Github](https://github.com/LHRLAB/HyperGraphRAG) |
| Construction of intelligent decision support systems through integration of retrieval-augmented generation and knowledge graphs | Scientific Reports | 2025 | [Paper](https://www.nature.com/articles/s41598-025-19257-3) | -- |
| FuseLinker: Leveraging LLM’s pre-trained text embeddings and domain knowledge to enhance GNN-based link prediction on biomedical knowledge graphs | Journal of biomedical informatics | 2024 | [Paper](https://www.sciencedirect.com/science/article/pii/S1532046424001485) | [Github](https://github.com/YKXia0/FuseLinker) |
---


## KG Dynamics
### Static KGs
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| KG-Predict: A knowledge graph computational framework for drug repurposing | Journal of biomedical informatics | 2022 | [Paper](https://www.sciencedirect.com/science/article/pii/S1532046422001496) | [Codes](http://nlp.case.edu/public/data/GPKG-Predict/) |
| RAGCare-QA: A Benchmark Dataset for Evaluating Retrieval-Augmented Generation Pipelines in Theoretical Medical Knowledge | medRxiv | 2025 | [Paper](https://doi.org/10.1101/2025.08.15.25333718) | [HuggingFace](https://huggingface.co/datasets/ChatMED-Project/RAGCare-QA) |
| K-paths: Reasoning over graph paths for drug repurposing and drug interaction prediction | Proceedings of the 31st ACM SIGKDD Conference on K | 2025 | [Paper](https://dl.acm.org/doi/10.1145/3711896.3737011) | [Github](https://github.com/rsinghlab/K-Paths) |
| Real-time clinical analytics at scale: a platform built on large language models-powered knowledge graphs | JAMIA open | 2026 | [Paper](https://academic.oup.com/jamiaopen/article/9/1/ooaf167/8415655?guestAccessKey=) | -- |
| RAG-based architectures for drug side effect retrieval using compact LLMs | Scientific Reports | 2026 | [Paper](https://www.nature.com/articles/s41598-026-41495-2) | [Github](https://github.com/apicurius/RAG-based-Architectures-for-Drug-Side-Effect-Retrieval-using-compact-LLMs/tree/main) |
| NaviPath: A Novel Knowledge Graph-Based RAG Framework for Medical QA | 2025 IEEE International Conference on Bioinformat... | 2025 | [Paper](https://ieeexplore.ieee.org/abstract/document/11356958) | -- |
| AI-powered TargetMap: Enabling system-level target discovery through full-path reasoning on a unified knowledge graph | Iscience | 2026 | [Paper](https://www.cell.com/iscience/fulltext/S2589-0042(26)00562-6) | -- |
---
### Dynamically Updated KGs
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Towards Using Automatically Enhanced Knowledge Graphs to Aid Temporal Relation Extraction | Proceedings of the First Workshop on Patient-Oriented | 2024 | [Paper](https://aclanthology.org/2024.cl4health-1.16/) | -- |
| RSA-KG: A Graph-Based Rag Enhanced AI Knowledge Graph for Recurrent Spontaneous Abortions Diagnosis and Clinical Decision Support | Med Research | 2025 | [Paper](https://onlinelibrary.wiley.com/doi/full/10.1002/mdr2.70039) | [Github](https://github.com/tongshiyuan/RSA-KG) |
| Adaptive Knowledge Graphs Enhance Medical Question Answering: Bridging the Gap Between LLMs and Evolving Medical Knowledge | arXiv e-prints | 2025 | [Paper](https://arxiv.org/html/2502.13010v1) | -- |
| Developing a GraphRAG-enabled local-LLM for Gestational Diabetes Mellitus | medRxiv | 2025 | [Paper](https://www.medrxiv.org/content/10.1101/2025.04.28.25326568v1) | -- |
| Dkg-llm: A framework for medical diagnosis and personalized treatment recommendations via dynamic knowledge graph and large language model integration | arXiv preprint arXiv:2508.06186 | 2025 | [Paper](https://arxiv.org/abs/2508.06186) | -- |

---

## 🔍 Retrieval Strategies for Medical Knowledge Graphs
### 🔬 Granularity

---

### 🔵 Node-Centric Level
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Graph retrieval augmented large language models for facial phenotype associated rare genetic disease | NPJ digital medicine | 2025 |  |  |
| A retrieval-augmented knowledge mining method with deep thinking LLMs for biomedical research and clinical support | GigaScience | 2025 |  |  |
| Clinical entity augmented retrieval for clinical information extraction | npj Digital Medicine | 2025 | [Paper](https://doi.org/10.1038/s41746-024-01377-1) |  |
| Agentic Medical Knowledge Graphs Enhance Medical Question Answering: Bridging the Gap Between LLMs and Evolving Medical Knowledge | arXiv preprint arXiv:2502.13010 | 2025 | [Paper](https://arxiv.org/abs/2502.13010) |  |
| Enhancing LLM Generation with Knowledge Hypergraph for Evidence-Based Medicine | arXiv preprint arXiv:2503.16530 | 2025 | [Paper](https://arxiv.org/abs/2503.16530) |  |
| medIKAL: Integrating Knowledge Graphs as Assistants of LLMs for Enhanced Clinical Diagnosis on EMRs | Proceedings of the 31st International Conference on | 2025 | [Paper](https://aclanthology.org/2025.coling-main.624/) |  |
| BioRAG: A RAG-LLM Framework for Biological Question Reasoning | arXiv preprint arXiv:2408.01107 | 2024 | [Paper](https://arxiv.org/abs/2408.01107) |  |
| Tree-based RAG-Agent Recommendation System: A Case Study in Medical Test Data | arXiv preprint arXiv:2501.02727 | 2025 | [Paper](https://arxiv.org/abs/2501.02727) |  |
| BioKGBench: A Knowledge Graph Checking Benchmark of AI Agent for Biomedical Science | arXiv preprint arXiv:2407.00466 | 2024 | [Paper](https://arxiv.org/abs/2407.00466) |  |
| Preliminary analysis of the impact of lab results on large language model generated differential diagnoses | npj Digital Medicine | 2025 |  |  |

---

### 📌 Triple-Based Factual Level
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Biomedical knowledge graph-optimized prompt generation for large language models | arXiv preprint arXiv:2311.17330 | 2024 | [Paper](https://arxiv.org/abs/2311.17330) |  |
| Exploring the Role of Knowledge Graph-Based RAG in Japanese Medical Question Answering with Small-Scale LLMs | arXiv preprint arXiv:2504.10982 | 2025 | [Paper](https://arxiv.org/abs/2504.10982) |  |
| TCM MLKG-RAG: Traditional Chinese Medicine Intelligent Diagnosis Based on Multi-Layer Knowledge Graph Retrieval-Augmented Generation | Unknown | 2024 | [Paper](https://doi.org/10.1109/EIECC64539.2024.10929529) |  |
| LLaVA Needs More Knowledge: Retrieval Augmented Natural Language Generation with Knowledge Graph for Explaining Thoracic Pathologies | arXiv preprint arXiv:2410.04749 | 2024 | [Paper](https://arxiv.org/abs/2410.04749) |  |
| Improving TCM Question Answering through Tree-Organized Self-Reflective Retrieval with LLMs | arXiv preprint arXiv:2502.09156 | 2025 | [Paper](https://arxiv.org/abs/2502.09156) |  |
| KGARevion: An AI Agent for Knowledge-Intensive Biomedical QA | arXiv preprint arXiv:2410.04660 | 2025 | [Paper](https://arxiv.org/abs/2410.04660) |  |
| MedEx: Enhancing Medical Question-Answering with First-Order Logic based Reasoning and Knowledge Injection | Proceedings of the 31st International Conference on | 2025 | [Paper](https://aclanthology.org/2025.coling-main.649/) |  |
| Graphusion: A RAG Framework for Knowledge Graph Construction with a Global Perspective | arXiv preprint arXiv:2410.17600 | 2025 | [Paper](https://arxiv.org/abs/2410.17600) |  |
| Medical graph RAG: evidence-based medical large language model via graph retrieval-augmented generation | Proceedings of the 63rd Annual Meeting of the Ass... | 2025 |  |  |
---

### 🛤 Path-Based Retrieval for Relational and Causal Reasoning
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Transforming personal health AI: Integrating knowledge and causal graphs with large language models | Proceedings of the ISCAP Conference | 2024 |  |  |
| ChatASD: A Dialogue Framework for LLMs Enhanced by Autism Knowledge Graph Retrieval | Proceedings of the 15th ACM International Conference | 2024 | [Paper](https://doi.org/10.1145/3698587.3701538) |  |
| Brittleness and Promise: Knowledge Graph Based Reward Modeling for Diagnostic Reasoning | arXiv preprint arXiv:2509.18316 | 2025 | [Paper](https://arxiv.org/abs/2509.18316) |  |
| Explainable Biomedical Hypothesis Generation via Retrieval Augmented Generation enabled Large Language Models | arXiv preprint arXiv:2407.12888 | 2024 | [Paper](https://arxiv.org/abs/2407.12888) |  |
| Causal Graphs Meet Thoughts: Enhancing Complex Reasoning in Graph-Augmented LLMs | arXiv preprint arXiv:2501.14892 | 2025 | [Paper](https://arxiv.org/abs/2501.14892) |  |
| Knowledge Graph-based Thought: a knowledge graph enhanced LLMs framework for pan-cancer question answering | bioRxiv | 2024 | [Paper](https://www.biorxiv.org/content/early/2024/04/20/2024.04.17.589873) |  |
| HyKGE: A Hypothesis Knowledge Graph Enhanced RAG Framework for Accurate and Reliable Medical LLMs Responses | Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics | 2025 | [Paper](https://aclanthology.org/2025.acl-long.580/) |  |
| GIVE: Structured Reasoning of Large Language Models with Knowledge Graph Inspired Veracity Extrapolation | arXiv preprint arXiv:2410.08475 | 2025 | [Paper](https://arxiv.org/abs/2410.08475) |  |
| LLM-KGMQA: large language model-augmented multi-hop question-answering system based on knowledge graph in medical field | Knowledge and Information Systems | 2025 | [Paper](https://doi.org/10.1007/s10115-025-02399-1) |  |
| Path Pooling: Training-Free Structure Enhancement for Efficient Knowledge Graph Retrieval-Augmented Generation | arXiv preprint arXiv:2503.05203 | 2025 | [Paper](https://arxiv.org/abs/2503.05203) |  |
| Weighted pagerank algorithm | Proceedings. Second Annual Conference on Communic... | 2004 |  |  |

---

### 🕸 Subgraph Retrieval for Holistic Contextualization
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Graph Chain-of-Thought: Augmenting Large Language Models by Reasoning on Graphs | arXiv preprint arXiv:2404.07103 | 2024 | [Paper](https://arxiv.org/abs/2404.07103) |  |
| Detecting emergencies in patient portal messages using large language models and knowledge graph-based retrieval-augmented generation | Journal of the American Medical Informatics Association | 2025 |  |  |
| Mix-of-Granularity: Optimize the Chunking Granularity for Retrieval-Augmented Generation | arXiv preprint arXiv:2406.00456 | 2025 | [Paper](https://arxiv.org/abs/2406.00456) |  |
| KoSEL: Knowledge subgraph enhanced large language model for medical question answering | Knowledge-Based Systems | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S0950705124014710) |  |
| DrKGC: Dynamic Subgraph Retrieval-Augmented LLMs for Knowledge Graph Completion across General and Biomedical Domains | arXiv preprint arXiv:2506.00708 | 2025 | [Paper](https://arxiv.org/abs/2506.00708) |  |
| Mindful-RAG: A Study of Points of Failure in Retrieval Augmented Generation | arXiv preprint arXiv:2407.12216 | 2024 | [Paper](https://arxiv.org/abs/2407.12216) |  |
| Knowledge Graph-based Thought: a knowledge graph enhanced LLMs framework for pan-cancer question answering | bioRxiv | 2024 | [Paper](https://www.biorxiv.org/content/early/2024/04/20/2024.04.17.589873) |  |
| Gnn-rag: Graph neural retrieval for large language model reasoning | arXiv preprint arXiv:2405.20139 | 2024 | [Paper](https://arxiv.org/abs/2405.20139) |  |
| Knowledge Graph Retrieval-Augmented Generation via GNN-Guided Prompting | Second Conference on Language Modeling | 2025 |  |  |
| Leveraging LLM-GNN Integration for Open-World Question Answering over Knowledge Graphs | Proceedings of the 19th Conference of the Europea... | 2026 |  |  |
| LLM-based domain-specific knowledge graph construction and hybrid retrieval-augmented generation | Journal of Manufacturing Systems | 2026 |  |  |

---

### ⚙ Techniques

---

### 🧮 Semantic Similarity on Graph Embeddings
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| REALM: RAG-Driven Enhancement of Multimodal Electronic Health Records Analysis via Large Language Models | arXiv preprint arXiv:2402.07016 | 2024 | [Paper](https://arxiv.org/abs/2402.07016) |  |
| A RAG-based Medical Assistant Especially for Infectious Diseases | 2024 International Conference on Inventive Computa | 2024 | [Paper](https://doi.org/10.1109/ICICT60155.2024.10544639) |  |
| ESCARGOT: an AI agent leveraging large language models, dynamic graph of thoughts, and biomedical knowledge graphs for enhanced reasoning | Bioinformatics | 2025 | [Paper](https://doi.org/10.1093/bioinformatics/btaf031) |  |
| Explainable Biomedical Hypothesis Generation via Retrieval Augmented Generation enabled Large Language Models | arXiv preprint arXiv:2407.12888 | 2024 | [Paper](https://arxiv.org/abs/2407.12888) |  |
| MedCT: A Clinical Terminology Graph for Generative AI Applications in Healthcare | arXiv preprint arXiv:2501.06465 | 2025 | [Paper](https://arxiv.org/abs/2501.06465) |  |
| KoSEL: Knowledge subgraph enhanced large language model for medical question answering | Knowledge-Based Systems | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S0950705124014710) |  |
| Medical graph RAG: evidence-based medical large language model via graph retrieval-augmented generation | Proceedings of the 63rd Annual Meeting of the Association | 2025 |  |  |
| Leveraging Retrieval-Augmented Large Language Models for Dietary Recommendations With Traditional Chinese Medicine’s Medicine Food Homology: Algorithm Development and Validation | JMIR Medical Informatics | 2025 |  |  |
| REALM: RAG-Driven Enhancement of Multimodal Electronic Health Records Analysis via Large Language Models | arXiv preprint arXiv:2402.07016 | 2024 | [Paper](https://arxiv.org/abs/2402.07016) |  |
| Explainable Biomedical Hypothesis Generation via Retrieval Augmented Generation enabled Large Language Models | arXiv preprint arXiv:2407.12888 | 2024 | [Paper](https://arxiv.org/abs/2407.12888) |  |
| A RAG-based Medical Assistant Especially for Infectious Diseases | 2024 International Conference on Inventive Computa | 2024 | [Paper](https://doi.org/10.1109/ICICT60155.2024.10544639) |  |
| Bge m3-embedding: Multi-lingual, multi-functionality, multi-granularity text embeddings through self-knowledge distillation | arXiv preprint arXiv:2402.03216 | 2024 | [Paper](https://arxiv.org/abs/2402.03216) |  |
| Document-level Clinical Entity and Relation extraction via Knowledge Base-Guided Generation | Proceedings of the 23rd Workshop on Biomedical Nat | 2024 | [Paper](https://aclanthology.org/2024.bionlp-1.24/) |  |
| Graph-Based Retriever Captures the Long Tail of Biomedical Knowledge | arXiv preprint arXiv:2402.12352 | 2024 | [Paper](https://arxiv.org/abs/2402.12352) |  |
| Improving Retrieval Augmented Generation for Health Care by Fine-Tuning Clinical Embedding Models: Development and Evaluation Study | Journal of Medical Internet Research | 2026 |  |  |
| BART: Denoising sequence-to-sequence pre-training for natural language generation, translation, and comprehension | arXiv preprint arXiv:1910.13461 | 2019 | [Paper](https://arxiv.org/abs/1910.13461) |  |
| GraphRAG-Rad: Concept-Aware Radiology Report Generation via Latent Visual-Semantic Retrieval | Proceedings of the 19th Conference of the Europea... | 2026 |  |  |
| KGLMQA: enhancing medical visual question answering with knowledge graphs and LLMs | PeerJ Computer Science | 2026 |  |  |

---
### 📖 Graph Traversal Algorithms
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Reasoning on Efficient Knowledge Paths: Knowledge Graph Guides Large Language Model for Domain Question Answering | arXiv preprint arXiv:2404.10384 | 2024 | [Paper](https://arxiv.org/abs/2404.10384) |  |
| KRAGEN: a knowledge graph-enhanced RAG framework for biomedical problem solving using large language models | Bioinformatics | 2024 | [Paper](https://doi.org/10.1093/bioinformatics/btae353) |  |
| MedEx: Enhancing Medical Question-Answering with First-Order Logic based Reasoning and Knowledge Injection | Proceedings of the 31st International Conference on | 2025 | [Paper](https://aclanthology.org/2025.coling-main.649/) |  |
| Graph-Based Retriever Captures the Long Tail of Biomedical Knowledge | arXiv preprint arXiv:2402.12352 | 2024 | [Paper](https://arxiv.org/abs/2402.12352) |  |
| ChatASD: A Dialogue Framework for LLMs Enhanced by Autism Knowledge Graph Retrieval | Proceedings of the 15th ACM International Conference | 2024 | [Paper](https://doi.org/10.1145/3698587.3701538) |  |
| KoSEL: Knowledge subgraph enhanced large language model for medical question answering | Knowledge-Based Systems | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S0950705124014710) |  |
| ESCARGOT: an AI agent leveraging large language models, dynamic graph of thoughts, and biomedical knowledge graphs for enhanced reasoning | Bioinformatics | 2025 | [Paper](https://doi.org/10.1093/bioinformatics/btaf031) |  |
| Knowledge Graph-based Thought: a knowledge graph enhanced LLMs framework for pan-cancer question answering | bioRxiv | 2024 | [Paper](https://www.biorxiv.org/content/early/2024/04/20/2024.04.17.589873) |  |
| ChatASD: A Dialogue Framework for LLMs Enhanced by Autism Knowledge Graph Retrieval | Proceedings of the 15th ACM International Conference | 2024 | [Paper](https://doi.org/10.1145/3698587.3701538) |  |
| LLM-KGMQA: large language model-augmented multi-hop question-answering system based on knowledge graph in medical field | Knowledge and Information Systems | 2025 | [Paper](https://doi.org/10.1007/s10115-025-02399-1) |  |
| Graph-Based Retriever Captures the Long Tail of Biomedical Knowledge | arXiv preprint arXiv:2402.12352 | 2024 | [Paper](https://arxiv.org/abs/2402.12352) |  |
| S-Path-RAG: Semantic-Aware Shortest-Path Retrieval Augmented Generation for Multi-Hop Knowledge Graph Question Answering | Proceedings of the ACM Web Conference 2026 | 2026 |  |  |
| SG-RAG MOT: SubGraph Retrieval Augmented Generation with Merging and Ordering Triplets for Knowledge Graph Multi-Hop Question Answering | Machine Learning and Knowledge Extraction | 2025 |  |  |


---

### 🎡 Adaptive Retrieval
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Enhancing LLM Generation with Knowledge Hypergraph for Evidence-Based Medicine | arXiv preprint arXiv:2503.16530 | 2025 | [Paper](https://arxiv.org/abs/2503.16530) |  |
| Clinical entity augmented retrieval for clinical information extraction | npj Digital Medicine | 2025 | [Paper](https://doi.org/10.1038/s41746-024-01377-1) |  |
| Agentic Medical Knowledge Graphs Enhance Medical Question Answering: Bridging the Gap Between LLMs and Evolving Medical Knowledge | arXiv preprint arXiv:2502.13010 | 2025 | [Paper](https://arxiv.org/abs/2502.13010) |  |
| HyKGE: A Hypothesis Knowledge Graph Enhanced RAG Framework for Accurate and Reliable Medical LLMs Responses | Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics | 2025 | [Paper](https://aclanthology.org/2025.acl-long.580/) |  |
| GIVE: Structured Reasoning of Large Language Models with Knowledge Graph Inspired Veracity Extrapolation | arXiv preprint arXiv:2410.08475 | 2025 | [Paper](https://arxiv.org/abs/2410.08475) |  |
| KoSEL: Knowledge subgraph enhanced large language model for medical question answering | Knowledge-Based Systems | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S0950705124014710) |  |
| ChatASD: A Dialogue Framework for LLMs Enhanced by Autism Knowledge Graph Retrieval | Proceedings of the 15th ACM International Conference | 2024 | [Paper](https://doi.org/10.1145/3698587.3701538) |  |
| MedCT: A Clinical Terminology Graph for Generative AI Applications in Healthcare | arXiv preprint arXiv:2501.06465 | 2025 | [Paper](https://arxiv.org/abs/2501.06465) |  |
| Reasoning on Efficient Knowledge Paths: Knowledge Graph Guides Large Language Model for Domain Question Answering | arXiv preprint arXiv:2404.10384 | 2024 | [Paper](https://arxiv.org/abs/2404.10384) |  |
| Semantic grounding of LLMs using knowledge graphs for query reformulation in medical information retrieval | 2024 IEEE International Conference on Big Data (Bi | 2024 | [Paper](https://doi.org/10.1109/BigData62323.2024.10826117) |  |
| Graph Chain-of-Thought: Augmenting Large Language Models by Reasoning on Graphs | arXiv preprint arXiv:2404.07103 | 2024 | [Paper](https://arxiv.org/abs/2404.07103) |  |
| GIVE: Structured Reasoning of Large Language Models with Knowledge Graph Inspired Veracity Extrapolation | arXiv preprint arXiv:2410.08475 | 2025 | [Paper](https://arxiv.org/abs/2410.08475) |  |
| Path-RAG: Knowledge-Guided Key Region Retrieval for Open-ended Pathology Visual Question Answering | arXiv preprint arXiv:2411.17073 | 2024 | [Paper](https://arxiv.org/abs/2411.17073) |  |
| Graph Chain-of-Thought: Augmenting Large Language Models by Reasoning on Graphs | arXiv preprint arXiv:2404.07103 | 2024 | [Paper](https://arxiv.org/abs/2404.07103) |  |
| Benchmarking Retrieval-Augmented Generation for Medicine | arXiv preprint arXiv:2402.13178 | 2024 | [Paper](https://arxiv.org/abs/2402.13178) |  |
| Semantic grounding of LLMs using knowledge graphs for query reformulation in medical information retrieval | 2024 IEEE International Conference on Big Data (Bi | 2024 | [Paper](https://doi.org/10.1109/BigData62323.2024.10826117) |  |
| Reasoning on Efficient Knowledge Paths: Knowledge Graph Guides Large Language Model for Domain Question Answering | arXiv preprint arXiv:2404.10384 | 2024 | [Paper](https://arxiv.org/abs/2404.10384) |  |
| Path-RAG: Knowledge-Guided Key Region Retrieval for Open-ended Pathology Visual Question Answering | arXiv preprint arXiv:2411.17073 | 2024 | [Paper](https://arxiv.org/abs/2411.17073) |  |
| GIVE: Structured Reasoning of Large Language Models with Knowledge Graph Inspired Veracity Extrapolation | arXiv preprint arXiv:2410.08475 | 2025 | [Paper](https://arxiv.org/abs/2410.08475) |  |
| Improving retrieval-augmented generation in medicine with iterative follow-up questions | Biocomputing 2025: Proceedings of the Pacific Sym... | 2024 |  |  |

---

### 🔀 Hybrid Retrieval
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Improving retrieval-augmented generation in medicine with iterative follow-up questions | Biocomputing 2025: Proceedings of the Pacific Symposium | 2024 |  |  |
| HyKGE: A Hypothesis Knowledge Graph Enhanced RAG Framework for Accurate and Reliable Medical LLMs Responses | Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics | 2025 | [Paper](https://aclanthology.org/2025.acl-long.580/) |  |
| GIVE: Structured Reasoning of Large Language Models with Knowledge Graph Inspired Veracity Extrapolation | arXiv preprint arXiv:2410.08475 | 2025 | [Paper](https://arxiv.org/abs/2410.08475) |  |
| KoSEL: Knowledge subgraph enhanced large language model for medical question answering | Knowledge-Based Systems | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S0950705124014710) |  |
| ChatASD: A Dialogue Framework for LLMs Enhanced by Autism Knowledge Graph Retrieval | Proceedings of the 15th ACM International Conference | 2024 | [Paper](https://doi.org/10.1145/3698587.3701538) |  |
| MedCT: A Clinical Terminology Graph for Generative AI Applications in Healthcare | arXiv preprint arXiv:2501.06465 | 2025 | [Paper](https://arxiv.org/abs/2501.06465) |  |
| Reasoning on Efficient Knowledge Paths: Knowledge Graph Guides Large Language Model for Domain Question Answering | arXiv preprint arXiv:2404.10384 | 2024 | [Paper](https://arxiv.org/abs/2404.10384) |  |
| Semantic grounding of LLMs using knowledge graphs for query reformulation in medical information retrieval | 2024 IEEE International Conference on Big Data (Bi | 2024 | [Paper](https://doi.org/10.1109/BigData62323.2024.10826117) |  |
| Graph Chain-of-Thought: Augmenting Large Language Models by Reasoning on Graphs | arXiv preprint arXiv:2404.07103 | 2024 | [Paper](https://arxiv.org/abs/2404.07103) |  |
| GIVE: Structured Reasoning of Large Language Models with Knowledge Graph Inspired Veracity Extrapolation | arXiv preprint arXiv:2410.08475 | 2025 | [Paper](https://arxiv.org/abs/2410.08475) |  |
| Path-RAG: Knowledge-Guided Key Region Retrieval for Open-ended Pathology Visual Question Answering | arXiv preprint arXiv:2411.17073 | 2024 | [Paper](https://arxiv.org/abs/2411.17073) |  |
| KoSEL: Knowledge subgraph enhanced large language model for medical question answering | Knowledge-Based Systems | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S0950705124014710) |  |
| MedCT: A Clinical Terminology Graph for Generative AI Applications in Healthcare | arXiv preprint arXiv:2501.06465 | 2025 | [Paper](https://arxiv.org/abs/2501.06465) |  |

---

### ✍ Query Formulation

---

### ➡ Direct Query Translation
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Enhancing LLM Generation with Knowledge Hypergraph for Evidence-Based Medicine | arXiv preprint arXiv:2503.16530 | 2025 | [Paper](https://arxiv.org/abs/2503.16530) |  |
| Enhancing the Accuracy of Large Language Models in Biomedical Research through Knowledge Graph Integration: GenoQueryAI | Unknown | 2024 |  |  |
| Combining LLMs and Knowledge Graphs to Reduce Hallucinations in Question Answering | arXiv preprint arXiv:2409.04181 | 2024 | [Paper](https://arxiv.org/abs/2409.04181) |  |
| Natural language querying of biological databases with large language models | Drug Discovery Today | 2026 |  |  |
| Real-time clinical analytics at scale: a platform built on large language models-powered knowledge graphs | JAMIA open | 2026 |  |  |
| Automating the Construction of Contextualized Biomedical Knowledge Graphs for Scientific Inference | bioRxiv | 2026 |  |  |
| Clinical entity augmented retrieval for clinical information extraction | npj Digital Medicine | 2025 | [Paper](https://doi.org/10.1038/s41746-024-01377-1) |  |

---

### 🤖 LLM-Assisted Query Formulation
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Real-time clinical analytics at scale: a platform built on large language models-powered knowledge graphs | JAMIA open | 2026 |  |  |
| Automating the Construction of Contextualized Biomedical Knowledge Graphs for Scientific Inference | bioRxiv | 2026 |  |  |
| Clinical entity augmented retrieval for clinical information extraction | npj Digital Medicine | 2025 | [Paper](https://doi.org/10.1038/s41746-024-01377-1) |  |
| medIKAL: Integrating Knowledge Graphs as Assistants of LLMs for Enhanced Clinical Diagnosis on EMRs | Proceedings of the 31st International Conference on | 2025 | [Paper](https://aclanthology.org/2025.coling-main.624/) |  |
| LLM-augmented multi-agent cooperative framework for medical case retrieval in cardiology | Journal of King Saud University Computer and Infor | 2025 |  |  |
| A retrieval-augmented knowledge mining method with deep thinking LLMs for biomedical research and clinical support | GigaScience | 2025 |  |  |
| Biomedical knowledge graph-optimized prompt generation for large language models | arXiv preprint arXiv:2311.17330 | 2024 | [Paper](https://arxiv.org/abs/2311.17330) |  |
| Assessing biomedical knowledge robustness in large language models by query-efficient sampling attacks | arXiv preprint arXiv:2402.10527 | 2024 | [Paper](https://arxiv.org/abs/2402.10527) |  |
| Learning to Plan for Retrieval-Augmented Large Language Models from Knowledge Graphs | Findings of the Association for Computational Ling | 2024 | [Paper](https://aclanthology.org/2024.findings-emnlp.459/) |  |
| GraphSearch: An Agentic Deep Searching Workflow for Graph Retrieval-Augmented Generation | arXiv preprint arXiv:2509.22009 | 2025 | [Paper](https://arxiv.org/abs/2509.22009) |  |
| DO-RAG: A Domain-Specific QA Framework Using Knowledge Graph-Enhanced Retrieval-Augmented Generation | arXiv preprint arXiv:2505.17058 | 2025 | [Paper](https://arxiv.org/abs/2505.17058) |  |
| Right Answer at the Right Time-Temporal Retrieval-Augmented Generation via Graph Summarization | arXiv preprint arXiv:2510.16715 | 2025 | [Paper](https://arxiv.org/abs/2510.16715) |  |
| Beyond Chunks and Graphs: Retrieval-Augmented Generation through Triplet-Driven Thinking | arXiv preprint arXiv:2508.02435 | 2025 | [Paper](https://arxiv.org/abs/2508.02435) |  |
| KGARevion: An AI Agent for Knowledge-Intensive Biomedical QA | arXiv preprint arXiv:2410.04660 | 2025 | [Paper](https://arxiv.org/abs/2410.04660) |  |
| TriMediQ: A Triplet-Structured Approach for Interactive Medical Question Answering | arXiv preprint arXiv:2510.03536 | 2025 | [Paper](https://arxiv.org/abs/2510.03536) |  |
| MedKGEval: A Knowledge Graph-Based Multi-Turn Evaluation Framework for Open-Ended Patient Interactions with Clinical LLMs | arXiv preprint arXiv:2510.12224 | 2025 | [Paper](https://arxiv.org/abs/2510.12224) |  |
| medIKAL: Integrating Knowledge Graphs as Assistants of LLMs for Enhanced Clinical Diagnosis on EMRs | Proceedings of the 31st International Conference on | 2025 | [Paper](https://aclanthology.org/2025.coling-main.624/) |  |
| LLM-augmented multi-agent cooperative framework for medical case retrieval in cardiology | Journal of King Saud University Computer and Infor | 2025 |  |  |
| A retrieval-augmented knowledge mining method with deep thinking LLMs for biomedical research and clinical support | GigaScience | 2025 |  |  |
| Biomedical knowledge graph-optimized prompt generation for large language models | arXiv preprint arXiv:2311.17330 | 2024 | [Paper](https://arxiv.org/abs/2311.17330) |  |
| Assessing biomedical knowledge robustness in large language models by query-efficient sampling attacks | arXiv preprint arXiv:2402.10527 | 2024 | [Paper](https://arxiv.org/abs/2402.10527) |  |
| Learning to Plan for Retrieval-Augmented Large Language Models from Knowledge Graphs | Findings of the Association for Computational Ling | 2024 | [Paper](https://aclanthology.org/2024.findings-emnlp.459/) |  |
| GraphSearch: An Agentic Deep Searching Workflow for Graph Retrieval-Augmented Generation | arXiv preprint arXiv:2509.22009 | 2025 | [Paper](https://arxiv.org/abs/2509.22009) |  |
| DO-RAG: A Domain-Specific QA Framework Using Knowledge Graph-Enhanced Retrieval-Augmented Generation | arXiv preprint arXiv:2505.17058 | 2025 | [Paper](https://arxiv.org/abs/2505.17058) |  |
| Right Answer at the Right Time-Temporal Retrieval-Augmented Generation via Graph Summarization | arXiv preprint arXiv:2510.16715 | 2025 | [Paper](https://arxiv.org/abs/2510.16715) |  |
| Beyond Chunks and Graphs: Retrieval-Augmented Generation through Triplet-Driven Thinking | arXiv preprint arXiv:2508.02435 | 2025 | [Paper](https://arxiv.org/abs/2508.02435) |  |
| KGARevion: An AI Agent for Knowledge-Intensive Biomedical QA | arXiv preprint arXiv:2410.04660 | 2025 | [Paper](https://arxiv.org/abs/2410.04660) |  |
| TriMediQ: A Triplet-Structured Approach for Interactive Medical Question Answering | arXiv preprint arXiv:2510.03536 | 2025 | [Paper](https://arxiv.org/abs/2510.03536) |  |
| MedKGEval: A Knowledge Graph-Based Multi-Turn Evaluation Framework for Open-Ended Patient Interactions with Clinical LLMs | arXiv preprint arXiv:2510.12224 | 2025 | [Paper](https://arxiv.org/abs/2510.12224) |  |
| Reasoning-Enhanced Healthcare Predictions with Knowledge Graph Community Retrieval | arXiv preprint arXiv:2410.04585 | 2025 | [Paper](https://arxiv.org/abs/2410.04585) |  |
| MedCoT-RAG: Causal Chain-of-Thought RAG for Medical Question Answering | arXiv preprint arXiv:2508.15849 | 2025 | [Paper](https://arxiv.org/abs/2508.15849) |  |
| Ontology-Guided Query Expansion for Biomedical Document Retrieval using Large Language Models | arXiv preprint arXiv:2508.11784 | 2025 | [Paper](https://arxiv.org/abs/2508.11784) |  |
| An Empirical Evaluation of Prompting Strategies for Large Language Models in Zero-Shot Clinical Natural Language Processing | arXiv preprint arXiv:2309.08008 | 2023 | [Paper](https://arxiv.org/abs/2309.08008) |  |
| KGSRAG: Retrieval-Augmented Generation System for Biomedical Information Retrieval and Reasoning Based on Knowledge Graphs and Statements | TechRxiv | 2025 |  |  |
| M$^3$KG-RAG: Multi-hop Multimodal Knowledge Graph-enhanced Retrieval-Augmented Generation | N/A | 2026 | [Paper](https://arxiv.org/abs/2512.20136) |  |

---

## Generation Paradigms in MedKG-RAG

### Inference-Time Prompt Augmentation

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Explainable Knowledge Graph Retrieval-Augmented Generation (KG-RAG) with KG-SMILE | arXiv preprint arXiv:2509.03626 | 2025 | [Paper](https://arxiv.org/abs/2509.03626) |  |

#### Direct Serialization and Contextual Injection

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Detecting emergencies in patient portal messages using large language models and knowledge graph-based retrieval-augmented generation | Journal of the American Medical Informatics Association | 2025 |  |  |
| Knowledge Graph Retrieval-Augmented Generation via GNN-Guided Prompting | Second Conference on Language Modeling | 2025 |  |  |
| Leveraging LLM-GNN Integration for Open-World Question Answering over Knowledge Graphs | Proceedings of the 19th Conference of the European Chapter of the A... | 2026 |  |  |
| Knowledge Graph-based Thought: a knowledge graph enhanced LLMs framework for pan-cancer question answering | bioRxiv | 2024 | [Paper](https://www.biorxiv.org/content/early/2024/04/20/2024.04.17.589873) |  |
| LLM-based domain-specific knowledge graph construction and hybrid retrieval-augmented generation | Journal of Manufacturing Systems | 2026 |  |  |
| Benchmarking Retrieval-Augmented Generation for Medicine | arXiv preprint arXiv:2402.13178 | 2024 | [Paper](https://arxiv.org/abs/2402.13178) |  |
| SearchRAG: Can Search Engines Be Helpful for LLM-based Medical Question Answering? | arXiv preprint arXiv:2502.13233 | 2025 | [Paper](https://arxiv.org/abs/2502.13233) |  |
| REALM: RAG-Driven Enhancement of Multimodal Electronic Health Records Analysis via Large Language Models | arXiv preprint arXiv:2402.07016 | 2024 | [Paper](https://arxiv.org/abs/2402.07016) |  |
| HeCiX: Integrating Knowledge Graphs and Large Language Models for Biomedical Research | arXiv preprint arXiv:2407.14030 | 2024 | [Paper](https://arxiv.org/abs/2407.14030) |  |
| LLM-KGMQA: large language model-augmented multi-hop question-answering system based on knowledge graph in medical field | Knowledge and Information Systems | 2025 | [Paper](https://doi.org/10.1007/s10115-025-02399-1) |  |
| TCM MLKG-RAG: Traditional Chinese Medicine Intelligent Diagnosis Based on Multi-Layer Knowledge Graph Retrieval-Augmented Generation | N/A | 2024 | [Paper](https://doi.org/10.1109/EIECC64539.2024.10929529) |  |
| Leveraging Medical Knowledge Graphs Into Large Language Models for Diagnosis Prediction: Design and Application Study | JMIR AI | 2025 | [Paper](http://dx.doi.org/10.2196/58670) |  |
| MedRAG: Enhancing Retrieval-augmented Generation with Knowledge Graph-Elicited Reasoning for Healthcare Copilot | arXiv preprint arXiv:2502.04413 | 2025 | [Paper](https://arxiv.org/abs/2502.04413) |  |
| TC--RAG: Turing--Complete RAG's Case study on Medical LLM Systems | Proceedings of the 63rd Annual Meeting of the Ass... | 2025 | [Paper](https://aclanthology.org/2025.acl-long.558/) |  |
| SelfRewardRAG: Enhancing Medical Reasoning with Retrieval-Augmented Generation and Self-Evaluation in Large Language Models | 2024 International Conference on Intelligent Syst... | 2024 | [Paper](https://doi.org/10.1109/ISCV60512.2024.10620139) |  |

#### Structured and Semantic Prompting

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| MedSumGraph: enhancing GraphRAG for medical QA with summarization and optimized prompts | Artificial Intelligence in Medicine | 2025 |  |  |
| Adaptive Knowledge Graphs Enhance Medical Question Answering: Bridging the Gap Between LLMs and Evolving Medical Knowledge | arXiv e-prints | 2025 |  |  |
| Hierarchical planning for complex tasks with knowledge graph-RAG and symbolic verification | arXiv preprint arXiv:2504.04578 | 2025 | [Paper](https://arxiv.org/abs/2504.04578) |  |
| KRAGEN: a knowledge graph-enhanced RAG framework for biomedical problem solving using large language models | Bioinformatics | 2024 | [Paper](https://doi.org/10.1093/bioinformatics/btae353) |  |
| ESCARGOT: an AI agent leveraging large language models, dynamic graph of thoughts, and biomedical knowledge graphs for enhanced reasoning | Bioinformatics | 2025 | [Paper](https://doi.org/10.1093/bioinformatics/btaf031) |  |
| REALM: RAG-Driven Enhancement of Multimodal Electronic Health Records Analysis via Large Language Models | arXiv preprint arXiv:2402.07016 | 2024 | [Paper](https://arxiv.org/abs/2402.07016) |  |
| Large Language Models for Biomedical Knowledge Graph Construction: Information extraction from EMR notes | Proceedings of the 23rd Workshop on Biomedical Na... | 2024 | [Paper](http://dx.doi.org/10.18653/v1/2024.bionlp-1.23) |  |
| Leveraging Medical Knowledge Graphs Into Large Language Models for Diagnosis Prediction: Design and Application Study | JMIR AI | 2025 | [Paper](http://dx.doi.org/10.2196/58670) |  |
| Research on a traditional Chinese medicine case-based question-answering system integrating large language models and knowledge graphs | Frontiers in Medicine | 2025 | [Paper](https://www.frontiersin.org/journals/medicine/articles/10.3389/fmed.2024.1512329) |  |
| Combining LLMs and Knowledge Graphs to Reduce Hallucinations in Question Answering | arXiv preprint arXiv:2409.04181 | 2024 | [Paper](https://arxiv.org/abs/2409.04181) |  |
| LLM-KGMQA: large language model-augmented multi-hop question-answering system based on knowledge graph in medical field | Knowledge and Information Systems | 2025 | [Paper](https://doi.org/10.1007/s10115-025-02399-1) |  |

#### Pre-Generation Evidence Ranking and Filtering

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Leveraging Medical Knowledge Graphs Into Large Language Models for Diagnosis Prediction: Design and Application Study | JMIR AI | 2025 | [Paper](http://dx.doi.org/10.2196/58670) |  |
| MedRAG: Enhancing Retrieval-augmented Generation with Knowledge Graph-Elicited Reasoning for Healthcare Copilot | arXiv preprint arXiv:2502.04413 | 2025 | [Paper](https://arxiv.org/abs/2502.04413) |  |
| Causal Graphs Meet Thoughts: Enhancing Complex Reasoning in Graph-Augmented LLMs | arXiv preprint arXiv:2501.14892 | 2025 | [Paper](https://arxiv.org/abs/2501.14892) |  |
| MKGF: A multi-modal knowledge graph based RAG framework to enhance LVLMs for Medical visual question answering | Neurocomputing | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S092523122500671X) |  |
| Advanced RAG Models with Graph Structures: Optimizing Complex Knowledge Reasoning and Text Generation | arXiv preprint arXiv:2411.03572 | 2024 | [Paper](https://arxiv.org/abs/2411.03572) |  |
| Enhancing Large Language Model Reliability: Minimizing Hallucinations with Dual Retrieval-Augmented Generation Based on the Latest Diabetes Guidelines | Journal of Personalized Medicine | 2024 | [Paper](https://www.mdpi.com/2075-4426/14/12/1131) |  |
| Clinical entity augmented retrieval for clinical information extraction | npj Digital Medicine | 2025 | [Paper](https://doi.org/10.1038/s41746-024-01377-1) |  |
| Reasoning on Efficient Knowledge Paths: Knowledge Graph Guides Large Language Model for Domain Question Answering | arXiv preprint arXiv:2404.10384 | 2024 | [Paper](https://arxiv.org/abs/2404.10384) |  |
| Rationale-Guided Retrieval Augmented Generation for Medical Question Answering | Proceedings of the 2025 Conference of the Nations... | 2025 | [Paper](https://aclanthology.org/2025.naacl-long.635/) |  |
| JMLR: Joint Medical LLM and Retrieval Training for Enhancing Reasoning and Professional Question Answering Capability | arXiv preprint arXiv:2402.17887 | 2024 | [Paper](https://arxiv.org/abs/2402.17887) |  |
| Mindful-RAG: A Study of Points of Failure in Retrieval Augmented Generation | arXiv preprint arXiv:2407.12216 | 2024 | [Paper](https://arxiv.org/abs/2407.12216) |  |
| KoSEL: Knowledge subgraph enhanced large language model for medical question answering | Knowledge-Based Systems | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S0950705124014710) |  |

### Knowledge-Aligned Fine-Tuning

#### Graph-Verbalized Instruction Tuning

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| ZhiFangDanTai: Fine-tuning Graph-based Retrieval-Augmented Generation Model for Traditional Chinese Medicine Formula | arXiv preprint arXiv:2509.05867 | 2025 | [Paper](https://arxiv.org/abs/2509.05867) |  |
| KELLM: Knowledge-Enhanced Label-Wise Large Language Model for Safe and Interpretable Drug Recommendation | Electronics | 2025 | [Paper](https://www.mdpi.com/2079-9292/14/1/154) |  |
| MedSumGraph: enhancing GraphRAG for medical QA with summarization and optimized prompts | Artificial Intelligence in Medicine | 2025 |  |  |
| Improving retrieval-augmented generation in medicine with iterative follow-up questions | Biocomputing 2025: Proceedings of the Pacific Sym... | 2024 |  |  |
| Raft: Adapting language model to domain specific rag | arXiv preprint arXiv:2403.10131 | 2024 | [Paper](https://arxiv.org/abs/2403.10131) |  |
| MedCT: A Clinical Terminology Graph for Generative AI Applications in Healthcare | arXiv preprint arXiv:2501.06465 | 2025 | [Paper](https://arxiv.org/abs/2501.06465) |  |

#### Topology-Aware Fine-Tuning

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| DrKGC: Dynamic Subgraph Retrieval-Augmented LLMs for Knowledge Graph Completion across General and Biomedical Domains | arXiv preprint arXiv:2506.00708 | 2025 | [Paper](https://arxiv.org/abs/2506.00708) |  |
| Efficient knowledge infusion via KG-LLM alignment | Findings of the Association for Computational Lin... | 2024 |  |  |
| Knowledge graph based agent for complex, knowledge-intensive qa in medicine | arXiv e-prints | 2024 |  |  |
| Kg-fit: Knowledge graph fine-tuning upon open-world knowledge | Advances in Neural Information Processing Systems | 2024 |  |  |
| KGARevion: An AI Agent for Knowledge-Intensive Biomedical QA | arXiv preprint arXiv:2410.04660 | 2025 | [Paper](https://arxiv.org/abs/2410.04660) |  |
| Translating embeddings for modeling multi-relational data | Advances in neural information processing systems | 2013 |  |  |
| PharmKG: a dedicated knowledge graph benchmark for biomedical data mining | Briefings in bioinformatics | 2021 |  |  |
| Building a knowledge graph to enable precision medicine | Scientific Data | 2023 |  |  |
| Rotate: Knowledge graph embedding by relational rotation in complex space | arXiv preprint arXiv:1902.10197 | 2019 | [Paper](https://arxiv.org/abs/1902.10197) |  |

### Agentic Reasoning Architectures

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| AMANDA: Agentic Medical Knowledge Augmentation for Data-Efficient Medical Visual Question Answering | arXiv preprint arXiv:2510.02328 | 2025 | [Paper](https://arxiv.org/abs/2510.02328) |  |
| RAG-KG-IL: A Multi-Agent Hybrid Framework for Reducing Hallucinations and Enhancing LLM Reasoning through RAG and Incremental Knowledge Graph Learning Integration | arXiv preprint arXiv:2503.13514 | 2025 | [Paper](https://arxiv.org/abs/2503.13514) |  |

#### Iterative Decomposed Reasoning

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| KRAGEN: a knowledge graph-enhanced RAG framework for biomedical problem solving using large language models | Bioinformatics | 2024 | [Paper](https://doi.org/10.1093/bioinformatics/btae353) |  |
| ESCARGOT: an AI agent leveraging large language models, dynamic graph of thoughts, and biomedical knowledge graphs for enhanced reasoning | Bioinformatics | 2025 | [Paper](https://doi.org/10.1093/bioinformatics/btaf031) |  |
| TC--RAG: Turing--Complete RAG's Case study on Medical LLM Systems | Proceedings of the 63rd Annual Meeting of the Ass... | 2025 | [Paper](https://aclanthology.org/2025.acl-long.558/) |  |
| BioRAG: A RAG-LLM Framework for Biological Question Reasoning | arXiv preprint arXiv:2408.01107 | 2024 | [Paper](https://arxiv.org/abs/2408.01107) |  |
| Structured reflective reasoning for precise medical knowledge graph retrieval augmented generation | Health Information Science and Systems | 2025 |  |  |
| HyKGE: A Hypothesis Knowledge Graph Enhanced RAG Framework for Accurate and Reliable Medical LLMs Responses | Proceedings of the 63rd Annual Meeting of the Ass... | 2025 | [Paper](https://aclanthology.org/2025.acl-long.580/) |  |
| Tree-based RAG-Agent Recommendation System: A Case Study in Medical Test Data | arXiv preprint arXiv:2501.02727 | 2025 | [Paper](https://arxiv.org/abs/2501.02727) |  |
| Medical graph RAG: evidence-based medical large language model via graph retrieval-augmented generation | Proceedings of the 63rd Annual Meeting of the Ass... | 2025 |  |  |

#### Post-hoc Verification and Self-Correction

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Benchmarking Retrieval-Augmented Generation for Medicine | arXiv preprint arXiv:2402.13178 | 2024 | [Paper](https://arxiv.org/abs/2402.13178) |  |
| SearchRAG: Can Search Engines Be Helpful for LLM-based Medical Question Answering? | arXiv preprint arXiv:2502.13233 | 2025 | [Paper](https://arxiv.org/abs/2502.13233) |  |
| HeCiX: Integrating Knowledge Graphs and Large Language Models for Biomedical Research | arXiv preprint arXiv:2407.14030 | 2024 | [Paper](https://arxiv.org/abs/2407.14030) |  |
| MedTrust-RAG: Evidence Verification and Trust Alignment for Biomedical Question Answering | arXiv preprint arXiv:2510.14400 | 2025 | [Paper](https://arxiv.org/abs/2510.14400) |  |
| M-Eval: A Heterogeneity-Based Framework for Multi-evidence Validation in Medical RAG Systems | arXiv preprint arXiv:2510.23995 | 2025 | [Paper](https://arxiv.org/abs/2510.23995) |  |
| When Evidence Contradicts: Toward Safer Retrieval-Augmented Generation in Healthcare | arXiv preprint arXiv:2511.06668 | 2025 | [Paper](https://arxiv.org/abs/2511.06668) |  |
| REALM: RAG-Driven Enhancement of Multimodal Electronic Health Records Analysis via Large Language Models | arXiv preprint arXiv:2402.07016 | 2024 | [Paper](https://arxiv.org/abs/2402.07016) |  |
| SelfRewardRAG: Enhancing Medical Reasoning with Retrieval-Augmented Generation and Self-Evaluation in Large Language Models | 2024 International Conference on Intelligent Syst... | 2024 | [Paper](https://doi.org/10.1109/ISCV60512.2024.10620139) |  |
| medIKAL: Integrating Knowledge Graphs as Assistants of LLMs for Enhanced Clinical Diagnosis on EMRs | Proceedings of the 31st International Conference... | 2025 | [Paper](https://aclanthology.org/2025.coling-main.624/) |  |
| BioKGBench: A Knowledge Graph Checking Benchmark of AI Agent for Biomedical Science | arXiv preprint arXiv:2407.00466 | 2024 | [Paper](https://arxiv.org/abs/2407.00466) |  |

#### Multi-Agent Collaborative Generation

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| RAG-KG-IL: A Multi-Agent Hybrid Framework for Reducing Hallucinations and Enhancing LLM Reasoning through RAG and Incremental Knowledge Graph Learning Integration | arXiv preprint arXiv:2503.13514 | 2025 | [Paper](https://arxiv.org/abs/2503.13514) |  |
| Explainable Biomedical Hypothesis Generation via Retrieval-Augmented Generation-enabled Large Language Models | arXiv preprint arXiv:2407.12888 | 2024 | [Paper](https://arxiv.org/abs/2407.12888) |  |
| A self-correcting Agentic Graph RAG for clinical decision support in hepatology | Frontiers in medicine | 2025 |  |  |
| MEGA-RAG: a retrieval-augmented generation framework with multi-evidence guided answer refinement for mitigating hallucinations of LLMs in public health | Frontiers in Public Health | 2025 |  |  |
| KG4Diagnosis: A Hierarchical Multi-Agent LLM Framework with Knowledge Graph Enhancement for Medical Diagnosis | arXiv preprint arXiv:2412.16833 | 2025 | [Paper](https://arxiv.org/abs/2412.16833) |  |
| Leveraging Multi-Agent Systems and Large Language Models for Diabetes Knowledge Graphs | 2024 IEEE International Conference on Big Data (B... | 2024 | [Paper](https://doi.org/10.1109/BigData62323.2024.10825608) |  |
| Clinical Knowledge Graph Construction and Evaluation with Multi-LLMs via Retrieval-Augmented Generation | arXiv preprint arXiv:2601.01844 | 2026 | [Paper](https://arxiv.org/abs/2601.01844) |  |

## ⚙ Taxonomy of Application Domains
<img width="830" height="317" alt="image" src="https://github.com/user-attachments/assets/f5bae4ca-b158-458b-9722-55b37f5a22ee" />


---


If you find our paper and repository helpful, please cite:

```bibtex
@article{your2025medkgrag,
  title={MedKG-RAG: Knowledge Graph Retrieval-Augmented Generation in Medicine — A Comprehensive Survey and Taxonomy},
  author={Your Name and Co-authors},
  journal={Preprint},
  year={2025}
}
