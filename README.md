# # Awesome MedKG-RAG: Knowledge Graph Retrieval-Augmented Generation in Medicine

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Read Our Survey](https://img.shields.io/badge/Read%20Our%20Survey-Information%20Fusion%202026-blue?logo=readthedocs)](https://doi.org/10.1016/j.inffus.2026.105017)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-green)
[![Last Commit](https://img.shields.io/github/last-commit/amrhZ77/Awesome-MedKG-RAG)](https://github.com/amrhZ77/Awesome-MedKG-RAG/commits)
[![Star on GitHub](https://img.shields.io/github/stars/amrhZ77/Awesome-MedKG-RAG?style=social)](https://github.com/amrhZ77/Awesome-MedKG-RAG)


This repository is a curated, actively maintained list of research papers, knowledge graphs, datasets, benchmarks, and open-source tools on **knowledge graph retrieval-augmented generation (KG-RAG) in medicine and healthcare**. It accompanies our survey paper *[From Triples to Treatments: A Comprehensive Survey and Taxonomy of Knowledge Graph Retrieval-Augmented Generation in Medicine](https://doi.org/10.1016/j.inffus.2026.105017)*, published in **Information Fusion** (2026).

This repo is an actively updated list of papers, projects, datasets, and resources from our paper [From Triples to Treatments: A Comprehensive Survey and Taxonomy of Knowledge Graph Retrieval-Augmented Generation in Medicine](YOUR_PAPER_LINK_HERE) in medicine and healthcare


> [!TIP]
> If you like our project, please give us a star ⭐ on GitHub for the latest update.

> 📣 We will continuously update both the paper and this repository list. If you find any errors or any missing papers/projects, please don't hesitate to open issues or pull requests.

## 📑 List of Contents
- [What is This Survey About?](#what-is-this-survey-about)
- [Abstract](#abstract)
- [Taxonomy of Recent Advances in MedKG-RAG](#taxonomy-of-recent-advances-in-medkg-rag)
- [Latest Papers](#latest-papers)
- [Year 2026](#year-2026)
- [Year 2025](#year-2025)
- [Papers by Category](#papers-by-category)
- [Knowledge Graph Characteristics in the Medical Domain](#knowledge-graph-characteristics-in-the-medical-domain)
  - [Source of the Medical KG](#source-of-the-medical-kg)
    - [Existing Medical Ontologies](#existing-medical-ontologies)
    - [Constructed from Medical Literature](#constructed-from-medical-literature)
    - [Built from Electronic Health Records (EHRs)](#built-from-electronic-health-records-ehrs)
    - [Hybrid KGs](#hybrid-kgs)
- [KG Scope](#kg-scope)
  - [Focused-Domain KGs](#focused-domain-kgs)
  - [Broad-Domain KGs](#broad-domain-kgs)
- [KG Structure](#kg-structure)
  - [Ontology-Based Hierarchical Structures](#ontology-based-hierarchical-structures)
  - [Heterogeneous Multi-Modal Structures](#heterogeneous-multi-modal-structures)
  - [Rule-Based Schema-Driven Structures](#rule-based-schema-driven-structures)
  - [Learned Embedding-Enhanced Structures](#learned-embedding-enhanced-structures)
- [KG Dynamics](#kg-dynamics)
  - [Static KGs](#static-kgs)
  - [Dynamically Updated KGs](#dynamically-updated-kgs)
- [Retrieval Strategies in MedKG-RAG Systems](#retrieval-strategies-in-medkg-rag-systems)
  - [Retrieval Granularity](#retrieval-granularity)
    - [Node-Centric Level](#node-centric-level)
    - [Triple-Based Factual Level](#triple-based-factual-level)
    - [Path-Based Retrieval for Relational Level](#path-based-retrieval-for-relational-level)
    - [Subgraph Retrieval for Holistic Contextualization](#subgraph-retrieval-for-holistic-contextualization)
  - [Retrieval Techniques](#retrieval-techniques)
    - [Semantic Similarity on Graph Embeddings](#semantic-similarity-on-graph-embeddings)
    - [Graph Traversal Algorithms](#graph-traversal-algorithms)
    - [Adaptive Retrieval](#adaptive-retrieval)
  - [Query Formulation](#query-formulation)
    - [Direct Query Translation](#direct-query-translation)
    - [LLM-Assisted Query Formulation](#llm-assisted-query-formulation)
- [Generation Paradigms in MedKG-RAG](#generation-paradigms-in-medkg-rag)
  - [Inference-Time Prompt Augmentation](#inference-time-prompt-augmentation)
    - [Direct Serialization and Contextual Injection](#direct-serialization-and-contextual-injection)
    - [Structured and Semantic Prompting](#structured-and-semantic-prompting)
    - [Pre-Generation Evidence Ranking and Filtering](#pre-generation-evidence-ranking-and-filtering)
  - [Knowledge-Aligned Fine-Tuning](#knowledge-aligned-fine-tuning)
    - [Graph-Verbalized Instruction Tuning](#graph-verbalized-instruction-tuning)
    - [Topology-Aware Fine-Tuning](#topology-aware-fine-tuning)
  - [Agentic Reasoning Architectures](#agentic-reasoning-architectures)
    - [Iterative Decomposed Reasoning](#iterative-decomposed-reasoning)
    - [Post-hoc Verification and Self-Correction](#post-hoc-verification-and-self-correction)
    - [Multi-Agent Collaborative Generation](#multi-agent-collaborative-generation)
- [Taxonomy of Application Domains](#taxonomy-of-application-domains)
- [Clinical Applications of MedKG-RAG Systems](#clinical-applications-of-medkg-rag-systems)
  - [Question Answering and Information Retrieval](#question-answering-and-information-retrieval)
    - [Clinical Question Answering for Decision Support](#clinical-question-answering-for-decision-support)
    - [Evidence-Based Patient Question Answering](#evidence-based-patient-question-answering)
    - [Literature Synthesis and Knowledge Discovery](#literature-synthesis-and-knowledge-discovery)
  - [Diagnostic and Predictive Capabilities](#diagnostic-and-predictive-capabilities)
    - [Reasoning and Clinical Decision Support](#reasoning-and-clinical-decision-support)
    - [Personalized Risk Prediction and Screening](#personalized-risk-prediction-and-screening)
  - [Content Generation and Clinical Summarization](#content-generation-and-clinical-summarization)
    - [Clinical Workflow Automation and Summarization](#clinical-workflow-automation-and-summarization)
    - [Patient-Centered Educational Content Generation](#patient-centered-educational-content-generation)
    - [Hypothesis Generation for Biological Discovery](#hypothesis-generation-for-biological-discovery)
- [Open Challenges and Future Directions in MedKG-RAG](#open-challenges-and-future-directions-in-medkg-rag)
  - [Knowledge Integration and Reasoning](#knowledge-integration-and-reasoning)
  - [Scalability and Deployment](#scalability-and-deployment)
  - [Evaluation and Trustworthiness](#evaluation-and-trustworthiness)
- [Appendix](#appendix)
  - [Medical Ontologies](#medical-ontologies)
    - [Human Phenotype Ontology (HPO).](#human-phenotype-ontology-hpo)
    - [Mondo Disease Ontology.](#mondo-disease-ontology)
  - [Emerging Directions in Literature-Based KG Construction](#emerging-directions-in-literature-based-kg-construction)
    - [Drug Labels and Prescribing Information.](#drug-labels-and-prescribing-information)
    - [Clinical Guidelines and Textbooks.](#clinical-guidelines-and-textbooks)
  - [Emerging Directions in Literature-Based KG Construction](#emerging-directions-in-literature-based-kg-construction-1)
    - [Cross-Document Extraction.](#cross-document-extraction)
  - [Emerging Directions in EHR-Based KG Construction](#emerging-directions-in-ehr-based-kg-construction)
    - [Multi-center Clinical KGs.](#multi-center-clinical-kgs)
    - [Temporal and Longitudinal KGs.](#temporal-and-longitudinal-kgs)
  - [Emerging Hybrid KG Paradigms](#emerging-hybrid-kg-paradigms)
    - [Multimodal and Precision Medicine Integration.](#multimodal-and-precision-medicine-integration)
    - [Large-Scale and Multi-System Integration.](#large-scale-and-multi-system-integration)
  - [Comparative Analysis of Existing Literature](#comparative-analysis-of-existing-literature)
  - [Evaluation of MedKG-RAG Systems](#evaluation-of-medkg-rag-systems)
    - [Where to Evaluate: Evaluation Settings](#where-to-evaluate-evaluation-settings)
---

## What is This Survey About?
**MedKG-RAG** integrates structured **knowledge graphs (KGs)** with **Retrieval-Augmented Generation (RAG)** pipelines to ground **large language models (LLMs)** in external medical knowledge. This approach mitigates **hallucination**, enables **multi-hop reasoning** over interconnected medical concepts, and improves **interpretability** and semantic controllability — capabilities that are critical in high-stakes **clinical domains**.

![MedKG-RAG Overview](Figures/GeneralDiagram.jpg)

---

## Abstract
Retrieval-augmented generation (RAG) has emerged as a dominant paradigm for grounding large language models (LLMs) in external knowledge to mitigate. More recently, the integration of knowledge graphs (KGs) into RAG pipelines has been proposed to enable multi-hop relational reasoning and traceable inference, which is particularly valuable in high-stakes medical decision-making. Despite rapid methodological advances, the existing literature lacks a unifying framework that systematically characterizes both the architectural landscape and the fundamental limitations impeding real-world clinical deployment. In this survey, we present MedKG-RAG, a structured taxonomy and critical synthesis of KG-augmented RAG systems in healthcare and medicine. We organize the literature along three primary axes: (i) Knowledge Graph Integration and Characteristics, encompassing graph provenance, structural scope, and temporal dynamics; (ii) Retrieval Strategies, covering granularity, query formulation paradigms, and retrieval algorithms; and (iii) Generation Integration, examining prompt-based augmentation, fine-tuning paradigms, and agentic architectures. We also identify and hierarchically map persistent research gaps across Knowledge Integration and Reasoning, Scalability and Performance, and Evaluation and Implementation, delineating forward-looking directions toward scalable, faithful, secure, and clinically deployable MedKG-RAG systems.

---

## Taxonomy of Recent Advances in MedKG-RAG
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
18. ![](https://img.shields.io/badge/date-2026.10-red) [EMNLP 2026] **Medical Bilingualism: Cross-Ontology Graph Retrieval for Incommensurable Knowledge Bases** [[paper]](https://doi.org/10.18653/2026.emnlp-main.201)
19. ![](https://img.shields.io/badge/date-2026.07-red) [ACL 2026] **MED-COPILOT: A Medical Assistant Powered by GraphRAG and Similar Patient Case Retrieval** [[paper]](https://doi.org/10.18653/v1/2026.acl-demo.49)
20. ![](https://img.shields.io/badge/date-2026.10-red) [FINDINGS 2026] **UniD^{3}: Open Knowledge Graphs and QA Benchmarks for Drug–Disease Discovery and Reasoning** [[paper]](https://doi.org/10.18653/2026.findings-emnlp.588)
21. ![](https://img.shields.io/badge/date-2026.10-red) [EMNLP 2026] **ToToFilter: Topic- and Topology-Aware Noise Filtering Framework over Medical KGs for Evidence-Based Medical Q&A** [[paper]](https://doi.org/10.18653/2026.emnlp-main.1349)
22. ![](https://img.shields.io/badge/date-2026.10-red) [EMNLP 2026] **TRACE: Deployable Tree-Relational Structure Enhancement for Oncology LLMs** [[paper]](https://doi.org/10.18653/2026.emnlp-industry.230)
23. ![](https://img.shields.io/badge/date-2026.10-red) [EMNLP 2026] **RAGU: A Multi-Step GraphRAG Engine with a Compact Domain-Adapted LLM** [[paper]](https://doi.org/10.18653/2026.emnlp-demos.83)
24. ![](https://img.shields.io/badge/date-2026.10-red) [DOCINSIGHTS 2026] **Graph Retrieval in Multimodal RAG for Biomedical Documents: A Pharmacokinetics and Pharmacodynamics Case Study** [[paper]](https://doi.org/10.18653/2026.docinsights-1.14)
25. ![](https://img.shields.io/badge/date-2026.10-red) [EMNLP 2026] **DentalVoice: EMR Grounded Synthetic Dental Speech Dialogues for AI Scribes** [[paper]](https://doi.org/10.18653/2026.emnlp-main.2248)
26. ![](https://img.shields.io/badge/date-2026.10-red) [FINDINGS 2026] **CliQ-RRG: Clinical-Knowledge Guided Disease-aware Visual–Textual Alignment for QA-Style Radiology Report Generation** [[paper]](https://doi.org/10.18653/2026.findings-emnlp.2333)
27. ![](https://img.shields.io/badge/date-2026.07-red) [ACL 2026] **Think Parallax: Solving Multi-Hop Problems via Multi-View Knowledge-Graph-Based Retrieval-Augmented Generation** [[paper]](https://doi.org/10.18653/v1/2026.acl-long.1226)
28. ![](https://img.shields.io/badge/date-2026.07-red) [FINDINGS 2026] **RiTeK: A Dataset for Large Language Models Complex Reasoning over Textual Knowledge Graphs in Medicine** [[paper]](https://doi.org/10.18653/v1/2026.findings-acl.1793)
29. ![](https://img.shields.io/badge/date-2026.07-red) [ACL 2026] **LogosKG: Hardware-Optimized Scalable and Interpretable Knowledge Graph Retrieval** [[paper]](https://doi.org/10.18653/v1/2026.acl-long.1966) [[Github]](https://github.com/LARK-NLP-Lab/LogosKG)
30. ![](https://img.shields.io/badge/date-2026.07-red) [FINDINGS 2026] **Iterative Knowledge Graph Refinement and Integration for Medical Question Answering** [[paper]](https://doi.org/10.18653/v1/2026.findings-acl.408)
31. ![](https://img.shields.io/badge/date-2026.07-red) [ACL 2026] **CAMEC: Complexity-Aware Multi-Expert Collaboration for Reliable Chinese Medical Question Answering** [[paper]](https://doi.org/10.18653/v1/2026.acl-long.1781)
32. ![](https://img.shields.io/badge/date-2026.07-red) [ACL 2026] **Biomedical Question Answering via Multi-Level Summarization on a Local Knowledge Graph** [[paper]](https://doi.org/10.18653/v1/2026.acl-long.743)
33. ![](https://img.shields.io/badge/date-2026.07-red) [SMM4H 2026] **Beyond Lexical Similarity: Evaluating Faithfulness in LLM-Based Medical Question Reformulation** [[paper]](https://doi.org/10.18653/v1/2026.smm4h-1.16)
34. ![](https://img.shields.io/badge/date-2026.05-red) [LREC 2026] **Injecting Structured Biomedical Knowledge into Language Models:Continual Pretraining vs. GraphRAG** [[paper]](https://doi.org/10.63317/35ddm5i6bjyd)


## **Year 2025**
1. ![](https://img.shields.io/badge/date-2025.12-red) [ACL 2025] **Medical Graph RAG: Towards Safe Medical Large Language Model via Graph Retrieval-Augmented Generation** [[paper]](https://aclanthology.org/2025.acl-long.1381/) [[Github]](https://github.com/ImprintLab/Medical-Graph-RAG)

2. ![](https://img.shields.io/badge/date-2025.11-red) [Findings of EMNLP 2025] **Agentic Medical Knowledge Graphs Enhance Medical Question Answering** [[paper]](https://aclanthology.org/2025.findings-emnlp.679/)

3. ![](https://img.shields.io/badge/date-2025.11-red) [medRxiv 2025] **Development and validation of Retrieval Augmented Generation (RAG) and GraphRAG for complex clinical cases** [[paper]](https://www.medrxiv.org/content/10.1101/2025.11.25.25341010v1)

4. ![](https://img.shields.io/badge/date-2025.08-red) [arXiv 2025] **mKG-RAG: Multimodal Knowledge Graph-Enhanced RAG for Visual Question Answering** [[paper]](https://arxiv.org/abs/2508.05318)[[Github]](https://github.com/xandery-geek/mKG-RAG)

5. ![](https://img.shields.io/badge/date-2025.06-red) [The Web Conference (WWW) 2025] **MedRAG: Enhancing Retrieval-augmented Generation with Knowledge Graph-Elicited Reasoning for Healthcare Copilot** [[paper]](https://dl.acm.org/doi/10.1145/3696410.3714782)

6. ![](https://img.shields.io/badge/date-2025.02-red) [NAACL 2025] **Knowledge Graph-Guided Retrieval Augmented Generation** [[paper]](https://arxiv.org/abs/2502.06864)

7. ![](https://img.shields.io/badge/date-2025.02-red) [arXiv 2025] **Agentic Medical Knowledge Graphs Enhance Medical Question Answering: Bridging the Gap Between LLMs and Evolving Medical Knowledge** [[paper]](https://doi.org/10.18653/v1/2025.findings-emnlp.679) [[Github]](https://github.com/MrRezaeiUofT/AMG-RAG)

8. ![](https://img.shields.io/badge/date-2025.01-red) [Artificial Intelligence in Medicine] **Graph retrieval augmented large language models for rare genetic disease diagnosis** [[paper]](https://www.nature.com/articles/s41746-025-01955-x)

9. ![](https://img.shields.io/badge/date-2025-red) [ICML 2025 Workshop] **OrthoGraphRAG: Enhancing Clinical Decision Making with Multi-Level Knowledge Graphs** [[paper]](https://icml.cc/virtual/2025/51234)

10. ![](https://img.shields.io/badge/date-2025-red) [Artificial Intelligence in Medicine / Computers in Biology and Medicine] **MedSumGraph: enhancing GraphRAG for medical QA with summarization and optimized prompts** [[paper]](https://www.sciencedirect.com/science/article/pii/S0933365725002465)

11. ![](https://img.shields.io/badge/date-2025.12-red)[PMC / Hepatology Journal 2025] **A self-correcting Agentic Graph RAG for clinical decision support in hepatology** [[paper]](https://pmc.ncbi.nlm.nih.gov/articles/PMC12748213/)

12. ![](https://img.shields.io/badge/date-2025.11-red)[Findings of EMNLP 2025] **Agentic Medical Knowledge Graphs Enhance Medical Question Answering: Bridging the Gap Between LLMs and Evolving Medical Knowledge** [[paper]](https://aclanthology.org/2025.findings-emnlp.679/) [[Github]](https://github.com/MrRezaeiUofT/AMG-RAG)

13. ![](https://img.shields.io/badge/date-2025.11-red)[medRxiv 2025] **Development and validation of Retrieval Augmented Generation (RAG) and GraphRAG for complex clinical cases** [[paper]](https://www.medrxiv.org/content/10.1101/2025.11.25.25341010v1)

14. ![](https://img.shields.io/badge/date-2025.09-red)[arXiv 2025] **Explainable Knowledge Graph Retrieval-Augmented Generation (KG-RAG) with KG-SMILE** [[paper]](https://arxiv.org/abs/2509.03626)

15. ![](https://img.shields.io/badge/date-2025.09-red)[arXiv 2025] **ZhiFangDanTai: Fine-tuning Graph-based Retrieval-Augmented Generation Model for Traditional Chinese Medicine Formula** [[paper]](https://arxiv.org/abs/2509.05867)

16. ![](https://img.shields.io/badge/date-2025.08-red)[Frontiers in Public Health 2025] **MEGA-RAG: a retrieval-augmented generation framework enhanced by medical knowledge graphs for healthcare applications** [[paper]](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2025.1635381/full)

17. ![](https://img.shields.io/badge/date-2025.07-red)[arXiv 2025] **mKG-RAG: Multimodal Knowledge Graph-Enhanced RAG for Visual Question Answering** [[paper]](https://arxiv.org/abs/2508.05318)[[Github]](https://github.com/xandery-geek/mKG-RAG)

18. ![](https://img.shields.io/badge/date-2025.06-red)[The Web Conference (WWW) 2025] **MedRAG: Enhancing Retrieval-augmented Generation with Knowledge Graph-Elicited Reasoning for Healthcare Copilot** [[paper]](https://dl.acm.org/doi/10.1145/3696410.3714782)

19. ![](https://img.shields.io/badge/date-2025.05-red)[BIBM 2025] **NaviPath: A Novel Knowledge Graph-Based RAG Framework for Medical QA** [[paper]](https://ieeexplore.ieee.org/abstract/document/11356958)

20. ![](https://img.shields.io/badge/date-2025.04-red)[arXiv / MICAD 2025] **Multi-modal KG-RAG for medical diagnosis** (publication link pending verification) [[Github]](https://github.com/safishamsi/mycetoma-kg-rag)  <!-- exact arXiv may vary; check conference proceedings -->

21. ![](https://img.shields.io/badge/date-2025.02-red)[arXiv 2025] **Agentic Medical Knowledge Graphs Enhance Medical Question Answering** [[paper]](https://arxiv.org/abs/2502.13010)

22. ![](https://img.shields.io/badge/date-2025.01-red)[Artificial Intelligence in Medicine 2025] **Graph retrieval augmented large language models for rare genetic disease diagnosis** [[paper]](https://www.nature.com/articles/s41746-025-01955-x)

23. ![](https://img.shields.io/badge/date-2025-red)[ICML 2025 Workshop] **OrthoGraphRAG: Enhancing Clinical Decision Making with Multi-Level Knowledge Graphs** [[paper]](https://icml.cc/virtual/2025/51234)

24. ![](https://img.shields.io/badge/date-2025-red)[ICLR 2025] **KARE: Reasoning-Enhanced Healthcare Predictions with Knowledge Graph Community Retrieval** [[paper]](https://iclr.cc/virtual/2025/poster/30752) [[Project]](https://github.com/pat-jj/KARE)

25. ![](https://img.shields.io/badge/date-2025-red)[Artificial Intelligence in Medicine / Computers in Biology and Medicine 2025] **MedSumGraph: enhancing GraphRAG for medical QA with summarization and optimized prompts** [[paper]](https://www.sciencedirect.com/science/article/pii/S0933365725002465)

26. ![](https://img.shields.io/badge/date-2025-red)[Neurocomputing 2025] **MKGF: A multi-modal knowledge graph based RAG framework to enhance LVLMs for Medical visual question answering** [[paper]](https://www.sciencedirect.com/science/article/abs/pii/S092523122500671X)[[Github]](https://github.com/ehnal/MKGF)

27. ![](https://img.shields.io/badge/date-2025-red)[Health Information Science and Systems 2025] **Structured reflective reasoning for precise medical knowledge graph retrieval augmented generation (SRR-RAG)** [[paper]](https://doi.org/10.1007/s13755-025-00390-2)

---

## Papers by Category

## Knowledge Graph Characteristics in the Medical Domain
---

### Source of the Medical KG
<img width="712" height="382" alt="image" src="Figures/KG-Construction.jpg" />


#### Existing Medical Ontologies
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
| CMeKG, CPubMed-KG, Disease-KG | Open KGs for Chinese medical QA and IE | Chinese Medical KGs | [[Link 1](https://ir.pku.edu.cn/handle/20.500.11897/557890), [Link 2](https://aclanthology.org/2025.acl-long.558/), [Link 3](https://aclanthology.org/2025.acl-long.580/)] |
| HPO (Human Phenotype Ontology) | Standardized phenotype vocabulary; used in rare disease | Biomedical Databases | [[Link 1](https://doi.org/10.1016/j.ajhg.2008.09.017), [Link 2](https://doi.org/10.1038/s41746-025-01955-x), [Link 3](https://arxiv.org/abs/2504.19667)] |
| CKG (Clinical Knowledge Graph) | Graph supports drug repurposing and discovery | Biomedical Databases | [[Link](https://www.semanticscholar.org/paper/2a95812e6e564769cf1352ee1bc1bb9d2b9419b9)] |
| SPOKE | 160M edges; broad biomedical scope | Multi-domain Property Graph | [[Link](https://doi.org/10.1093/bioinformatics/btad080)] |
| Wikidata | Used for schema alignment tasks | General/Open KG | [[Link](https://doi.org/10.1145/2629489)] |
| Hetionet | Drug-disease modeling; heterogeneous types | Biomedical Relationships | [[Link 1](https://doi.org/10.7554/elife.26726), [Link 2](https://arxiv.org/abs/2407.14030), [Link 3](https://arxiv.org/abs/2404.07103)] |
| DrMo | Focused on dental restorative material ontology | Dental Ontology | [[Link 1](https://doi.org/10.1177/15705838241296446), [Link 2](https://doi.org/10.3233/faia231135), [Link 3](https://doi.org/10.1186/s13326-020-00222-0), [Link 4](https://doi.org/10.1045/december2000-weibel), [Link 5](https://www.semanticscholar.org/paper/e5d477e668240a857db6da024288618c267baef0)] |
| DrugCentral + CTD + UMLS | Used to benchmark biomedical RAG pipelines | Drug Disease Data | [[Link 1](https://doi.org/10.1093/nar/gkh061), [Link 2](https://doi.org/10.1093/nar/gkw993)] |
| ICD-9/10-CM RDF Ontology | Government-sourced ICD ontology via RDF | Government Standards | [[Link](https://arxiv.org/abs/2502.18992)] |
| Mondo Disease Ontology | Harmonizes 25,000+ disease entities | Unified Disease Ontology | [[Link 1](https://doi.org/10.1093/genetics/iyaf215), [Link 2](https://doi.org/10.1093/nar/gki033), [Link 3](https://pubmed.ncbi.nlm.nih.gov/18389888/), [Link 4](https://pubmed.ncbi.nlm.nih.gov/17095826/)] |

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| The unified medical language system (UMLS): integrating biomedical terminology | Nucleic acids research | 2004 |  |  |
| Document-level Clinical Entity and Relation extraction via Knowledge Base-Guided Generation | Proceedings of the 23rd Workshop on Biomedical Natural Language Processing | 2024 | [Paper](https://doi.org/10.18653/v1/2024.bionlp-1.24) |  |
| Assessing automated fact-checking for medical LLM responses with knowledge graphs | Proceedings of the Fortieth AAAI Conference on Artificial Intelligence and Thirty-Eighth Conference on Innovative Applications of Artificial Intelligence and Sixteenth Symposium on Educational Advances in Artificial Intelligence | 2026 | [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/41317) | [Github](https://github.com/COLA-Laboratory/FAITH) |
| Towards Omni-RAG: Comprehensive Retrieval-Augmented Generation for Large Language Models in Medical Applications | Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers) | 2025 | [Paper](https://doi.org/10.18653/v1/2025.acl-long.742) | [Github](https://github.com/Jack-ZC8/Omni-RAG-Medical) |
| Assessing biomedical knowledge robustness in large language models by query-efficient sampling attacks | arXiv preprint arXiv:2402.10527 | 2024 | [Paper](https://arxiv.org/pdf/2402.10527) | [Github](https://github.com/RealPolitiX/qstab) |
| Progress in medical information management: Systematized Nomenclature of Medicine (SNOMED) | Jama | 1980 | [Paper](https://jamanetwork.com/journals/jama/article-abstract/368815) |  |
| SNOMED-CT: The advanced terminology and coding system for eHealth | Studies in health technology and informatics | 2006 | [Paper](https://www.semanticscholar.org/paper/SNOMED-CT%3A-The-advanced-terminology-and-coding-for-Donnelly/3bfb0f5a463240c945f4a9ebf952d1eb42a79408) |  |
| MedCT: A Clinical Terminology Graph for Generative AI Applications in Healthcare | arXiv preprint arXiv:2501.06465 | 2025 | [Paper](https://arxiv.org/abs/2501.06465) |  |
| SNOMED CT-powered Knowledge Graphs for Structured Clinical Data and Diagnostic Reasoning | arXiv preprint arXiv:2510.16899 | 2025 |  |  |
| BioKGrapher: Initial evaluation of automated knowledge graph construction from biomedical literature | Computational and Structural Biotechnology Journal | 2024 |  |  |
| Freebase: a collaboratively created graph database for structuring human knowledge | Proceedings of the 2008 ACM SIGMOD international conference on Management of data | 2008 |  |  |
| Reasoning on Efficient Knowledge Paths:Knowledge Graph Guides Large Language Model for Domain Question Answering | arXiv preprint arXiv:2404.10384 | 2024 | [Paper](https://arxiv.org/abs/2404.10384) |  |
| RARoK:Retrieval-Augmented Reasoning on Knowledge for Medical Question Answering | 2024 IEEE International Conference on Bioinformatics and Biomedicine (BIBM) | 2024 |  |  |
| Building a knowledge graph to enable precision medicine | Scientific Data | 2023 | [Paper](https://doi.org/10.1038/s41597-023-01960-3) |  |
| REALM: RAG-Driven Enhancement of Multimodal Electronic Health Records Analysis via Large Language Models | arXiv preprint arXiv:2402.07016 | 2024 | [Paper](https://arxiv.org/abs/2402.07016) |  |
| KGARevion: An AI Agent for Knowledge-Intensive Biomedical QA | arXiv preprint arXiv:2410.04660 | 2025 | [Paper](https://arxiv.org/abs/2410.04660) |  |
| Combining LLMs and Knowledge Graphs to Reduce Hallucinations in Question Answering | arXiv preprint arXiv:2409.04181 | 2024 | [Paper](https://arxiv.org/abs/2409.04181) |  |
| KELLM: Knowledge-Enhanced Label-Wise Large Language Model for Safe and Interpretable Drug Recommendation | Electronics | 2025 | [Paper](https://www.mdpi.com/2079-9292/14/1/154) |  |
| Preliminary study on the construction of Chinese medical knowledge graph | Journal of Chinese Information Processing | 2019 | [Paper](https://ir.pku.edu.cn/handle/20.500.11897/557890) |  |
| TC--RAG: Turing--Complete RAG′s Case study on Medical LLM Systems | Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers) | 2025 | [Paper](https://doi.org/10.18653/v1/2025.acl-long.558)| [Github](https://github.com/Artessay/TC-RAG) |
| HyKGE: A Hypothesis Knowledge Graph Enhanced RAG Framework for Accurate and Reliable Medical LLMs Responses | Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers) | 2025 | [Paper](https://doi.org/10.18653/v1/2025.acl-long.580) | [Github](https://github.com/Artessay/HyKGE) |
| A knowledge graph to interpret clinical proteomics data | Nature biotechnology | 2022 |  |  |
| The scalable precision medicine open knowledge engine (SPOKE): a massive knowledge graph of biomedical information | Bioinformatics | 2023 | [Paper](https://academic.oup.com/bioinformatics/article/39/2/btad080/7033465) |  |
| Wikidata: a free collaborative knowledgebase | Communications of the ACM | 2014 |  |  |
| Systematic integration of biomedical knowledge prioritizes drugs for repurposing | elife | 2017 |  |  |
| HeCiX: Integrating Knowledge Graphs and Large Language Models for Biomedical Research | arXiv preprint arXiv:2407.14030 | 2024 | [Paper](https://arxiv.org/abs/2407.14030) |  |
| Graph Chain-of-Thought: Augmenting Large Language Models by Reasoning on Graphs | Findings of the Association for Computational Linguistics: ACL 2024 | 2024 | [Paper](https://doi.org/10.18653/v1/2024.findings-acl.11) | [Github](https://github.com/PeterGriffinJin/Graph-CoT) |
| Integrating Ontologies and Large Language Models to Implement Retrieval Augmented Generation | Applied Ontology | 2024 |  |  |
| Dental restorative material ontology (DrMO) | Formal Ontology in Information Systems | 2023 |  |  |
| Structuring, reuse and analysis of electronic dental data using the Oral Health and Disease Ontology | Journal of Biomedical Semantics | 2020 |  |  |
| The Dublin core metadata initiative | D-lib magazine | 2000 |  |  |
| Git2PROV: Exposing Version Control System Content as W3C PROV. | ISWC (Posters & Demos) | 2013 |  |  |
| OntologyRAG: Better and Faster Biomedical Code Mapping with Retrieval-Augmented Generation (RAG) Leveraging Ontology Knowledge Graphs and Large Language Models | arXiv preprint arXiv:2502.18992 | 2025 |  |  |

---

#### Constructed from Medical Literature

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

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Radgraph: Extracting clinical entities and relations from radiology reports | arXiv preprint arXiv:2106.14463 | 2021 |  |  |
| Uncovering Knowledge Gaps in Radiology Report Generation Models through Knowledge Graphs | arXiv preprint arXiv:2408.14397 | 2024 | [Paper](https://arxiv.org/abs/2408.14397) |  |
| LLaVA Needs More Knowledge: Retrieval Augmented Natural Language Generation with Knowledge Graph for Explaining Thoracic Pathologies | arXiv preprint arXiv:2410.04749 | 2024 | [Paper](https://arxiv.org/abs/2410.04749) |  |
|Error Correction in Radiology Reports: A Knowledge Distillation-Based Multi-Stage Framework |Vol. 40 No. 46: AAAI-26 Special Track AI for Social Impact II and Senior Member Presentations|2026|[Paper](https://ojs.aaai.org/index.php/AAAI/article/view/41295)||
| Integrating Knowledge Retrieval and Large Language Models for Clinical Report Correction | arXiv preprint arXiv:2406.15045 | 2024 |  |  |
| Radgraph-xl: A large-scale expert-annotated dataset for entity and relation extraction from radiology reports | Findings of the Association for Computational Linguistics: ACL 2024 | 2024 | [Paper](https://doi.org/10.18653/v1/2024.findings-acl.765) |  |
| NetMe 2.0: a web-based platform for extracting and modeling knowledge from biomedical literature as a labeled graph | Bioinformatics | 2024 |  |  |
| Graph-Based Retriever Captures the Long Tail of Biomedical Knowledge | arXiv preprint arXiv:2402.12352 | 2024 | [Paper](https://arxiv.org/abs/2402.12352) |  |
| Biomedical NER for the enterprise with distillated BERN2 and the kazu framework | Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing: Industry Track | 2022 | [Paper](https://doi.org/10.18653/v1/2022.emnlp-industry.63) |  |
| Domain-specific language model pretraining for biomedical natural language processing | ACM Transactions on Computing for Healthcare (HEALTH) | 2021 |  |  |
| Using LLMs and ontologies to extract causal relationships from medical abstracts | Procedia Computer Science | 2024 | [Paper](https://www.sciencedirect.com/science/article/pii/S1877050924030205) |  |
| Improving TCM Question Answering through Tree-Organized Self-Reflective Retrieval with LLMs | arXiv preprint arXiv:2502.09156 | 2025 | [Paper](https://arxiv.org/abs/2502.09156) |  |
| Detecting emergencies in patient portal messages using large language models and knowledge graph-based retrieval-augmented generation | Journal of the American Medical Informatics Association | 2025 |  |  |
| Enhancing LLM Generation with Knowledge Hypergraph for Evidence-Based Medicine | arXiv preprint arXiv:2503.16530 | 2025 | [Paper](https://arxiv.org/abs/2503.16530) |  |



---

#### Built from Electronic Health Records (EHRs)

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
| REALM | Integrates clinical notes, laboratory data, and imaging | Multimodal EHRs | [[Link](https://arxiv.org/abs/2402.07016)] |
| Sepsis Multi-center KG | GPT-4 extraction over multi-center data | Multi-center Sepsis Database (MSD) | [[Link](https://doi.org/10.2196/65537)] |
| Breast Cancer Personal Health KG (PHKG) | Harmonizes diagnosis, pathology, treatment, and follow-up EHRs | Multi-center Oncology EHRs | [[Link](https://europepmc.org/article/ppr/ppr1153021)] |
| Temporal KG (TKG) | Time-stamped events and patient trajectories | Longitudinal EHRs | [[Link](https://ceur-ws.org/Vol-3833/paper6.pdf)] |
| CTKGR (Pneumonia TKG) | Temporal KG with GCN+RNN+attention for in-hospital event prediction | Longitudinal Pneumonia EHRs | [[Link](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5395811)] |

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Electronic health record--oriented knowledge graph system for collaborative clinical decision support using multicenter fragmented medical data: design and application study | Journal of Medical Internet Research | 2024 |  |  |
| Leveraging Multi-Agent Systems and Large Language Models for Diabetes Knowledge Graphs | 2024 IEEE International Conference on Big Data (BigData) | 2024 | [Paper](https://doi.org/10.1109/BigData62323.2024.10825608) |  |
| Large Language Models for Biomedical Knowledge Graph Construction: Information extraction from EMR notes | Proceedings of the 23rd Workshop on Biomedical Natural Language Processing | 2024 | [Paper](https://doi.org/10.18653/v1/2024.bionlp-1.23) |  |
| Tree-based RAG-Agent Recommendation System: A Case Study in Medical Test Data | arXiv preprint arXiv:2501.02727 | 2025 | [Paper](https://arxiv.org/abs/2501.02727) |  |
| Semantic grounding of LLMs using knowledge graphs for query reformulation in medical information retrieval | 2024 IEEE International Conference on Big Data (BigData) | 2024 | [Paper](https://doi.org/10.1109/BigData62323.2024.10826117) |  |
| MedRAG: Enhancing Retrieval-augmented Generation with Knowledge Graph-Elicited Reasoning for Healthcare Copilot | arXiv preprint arXiv:2502.04413 | 2025 | [Paper](https://arxiv.org/abs/2502.04413) |  |
| REALM: RAG-Driven Enhancement of Multimodal Electronic Health Records Analysis via Large Language Models | arXiv preprint arXiv:2402.07016 | 2024 | [Paper](https://arxiv.org/abs/2402.07016) |  |


---
#### Hybrid KGs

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
| KRAGEN | Converts multiple KGs into hybrid vector-graph | Heterogeneous Biomedical KGs | [[Link](https://doi.org/10.1093/bioinformatics/btae353)] |

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| ClinicalRAG: enhancing clinical decision support through heterogeneous knowledge retrieval | Proceedings of the 1st Workshop on Towards Knowledgeable Language Models (KnowLLM 2024) | 2024 | [Paper](https://doi.org/10.18653/v1/2024.knowllm-1.6) |  |
| LLM-KGMQA: large language model-augmented multi-hop question-answering system based on knowledge graph in medical field | Knowledge and Information Systems | 2025 | [Paper](https://doi.org/10.1007/s10115-025-02399-1) |  |
| Agentic Medical Knowledge Graphs Enhance Medical Question Answering: Bridging the Gap Between LLMs and Evolving Medical Knowledge | Findings of the Association for Computational Linguistics: EMNLP 2025 | 2025 | [Paper](https://doi.org/10.18653/v1/2025.findings-emnlp.679) | [Github](https://github.com/MrRezaeiUofT/AMG-RAG) |
| To Enhance Graph-Based Retrieval-Augmented Generation (RAG) with Robust Retrieval Techniques | 2024 18th International Conference on Open Source Systems and Technologies (ICOSST) | 2024 |  |  |


---

### KG Scope

#### Focused-Domain KGs
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
|   Enhancing rag with domain-specific knowledge graphs for accurate medical data retrieval       | IEEE International Conference on Information Reuse and In- tegration and Data Science | 2025 | [Paper](https://ieeexplore.ieee.org/document/11153201)                                             | -- |
| ChatASD: A dialogue framework for LLMs enhanced by autism knowledge graph retrieval | Proceedings of the 15th ACM International Conference on Bioinformatics, Computational Biology and Health Informatics | 2024 | [Paper](https://dl.acm.org/doi/abs/10.1145/3698587.3701538) | -- |
|  Knowledge graph for traditional Chinese medicine diagnosis and treatment of diabetic retinopathy: design, construction, and applications  | International Journal of Ophthalmology | 2025  |[Paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC12554528/)  | --  |
| Research on a traditional Chinese medicine case-based question-answering system integrating large language models and knowledge graphs | Frontiers in Medicine | 2025 | [Paper](https://www.frontiersin.org/journals/medicine/articles/10.3389/fmed.2024.1512329/full)  | [Github](https://github.com/Icheo/TCM-KG-LLM-QASystem) |
|  Using LLMs and ontologies to extract causal relationships from medical abstracts  |  Procedia Computer Science | 2024  | [Paper](https://www.sciencedirect.com/science/article/pii/S1877050924030205)  | --  |
|  Domain-Specific Retrieval-Augmented Generation Using Vector Stores, Knowledge Graphs, and Tensor Factorization  | International Conference on Machine Learning and Applications (ICMLA)  |  2024 | [Paper](https://ieeexplore.ieee.org/abstract/document/10903241)  | --  |
|  Graph-augmented llms for personalized health insights: A case study in sleep analysis  |   IEEE 20th International Conference on Body Sensor Networks (BSN) |  2024 | [Paper](https://ieeexplore.ieee.org/abstract/document/10780466)  | --  |
|  ReGraM: Region-First Knowledge Graph Reasoning for Medical Question Answering  | arXiv preprint  |  2026 | [Paper](https://arxiv.org/pdf/2601.09280)  | --  |
|  Graph Neural Networks for Quantifying Compatibility Mechanisms in Traditional Chinese Medicine  |arXiv preprint  |  2024 |  | [Github](https://github.com/ZENGJingqi/GraphAI-for-TCM)  |

---
 

#### Broad-Domain KGs
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Petagraph: A large-scale unifying knowledge graph framework for integrating biomolecular and biomedical data  |  Nature | 2024 | [Paper](https://www.nature.com/articles/s41597-024-04070-w) |  [Github](https://github.com/TaylorResearchLab/Petagraph/tree/main) |
| Biomedical knowledge graph-optimized prompt generation for large language models | Oxford Bioinformatics | 2024 | [Paper](https://academic.oup.com/bioinformatics/article-abstract/40/9/btae560/7759620) | [Github](https://github.com/BaranziniLab/KG_RAG) |
| The scalable precision medicine open knowledge engine (SPOKE): a massive knowledge graph of biomedical information  |  Oxford Bioinformatics | 2023 | [Paper](https://academic.oup.com/bioinformatics/article/39/2/btad080/7033465) | -- |
| Preliminary study on the construction of chinese medical knowledge graph  | Journal of Chinese Information Processing | 2019 | [Paper](https://ir.pku.edu.cn/handle/20.500.11897/557890) | -- |
|  CARE-MI: Chinese Benchmark for Misinformation Evaluation in Maternity and Infant Care | NeurIPS  | 2023 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/file/84062fe53d23e0791c6dbb456783e4a9-Paper-Datasets_and_Benchmarks.pdf) | [Github](https://github.com/Meetyou-AI-Lab/CARE-MI) |
| HyKGE: A hypothesis knowledge graph enhanced RAG framework for accurate and reliable medical LLMs responses | Association for Computational Linguistics | 2025 | [Paper](https://aclanthology.org/2025.acl-long.580/) | [Github](https://github.com/Artessay/HyKGE) |
|  MedSumGraph: enhancing GraphRAG for medical QA with summarization and optimized prompts | Artificial Intelligence in Medicine  | 2026 | [Paper](https://www.sciencedirect.com/science/article/pii/S0933365725002465) | -- |
|  Bailicai: A Domain-Optimized Retrieval-Augmented Generation Framework for Medical Applications |  arXiv preprint | 2024 | [Paper](https://arxiv.org/abs/2407.21055) | -- |
| HSE NLP team at MEDIQA-CORR 2024 task: In-prompt ensemble with entities and knowledge graph for medical error correction  | Proceedings of the 6th Clinical Natural Language Processing Workshop  | 2024 | [Paper](https://aclanthology.org/2024.clinicalnlp-1.47/) | -- |

---


### KG Structure

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Structured reflective reasoning for precise medical knowledge graph retrieval augmented generation | Health Information Science and Systems | 2025 | [Paper](https://doi.org/10.1007/s13755-025-00390-2) |  |


#### Ontology-Based Hierarchical Structures
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| OG-RAG: ontology-grounded retrieval-augmented generation for large language models | Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing | 2025 | [Paper](https://aclanthology.org/2025.emnlp-main.1674/) | [Github](https://github.com/microsoft/ograg2) |
| Automated Construction of Medical Indicator Knowledge Graphs Using Retrieval Augmented Large Language Models | arXiv preprint arXiv:2511.13526 | 2025 | [Paper](https://arxiv.org/abs/2511.13526) | -- |
| Ontological Reasoning Mechanism for Medical Knowledge | Proceedings of the 2025 2nd International Conferen | 2025 | [Paper](https://dl.acm.org/doi/full/10.1145/3788112.3788136) | -- |
| Leveraging Graph-RAG for Enhanced Diagnostic and Treatment Strategies in Dentistry |International Conference on Information Technology (InCIT)   | 2024 | [Paper](https://ieeexplore.ieee.org/abstract/document/10810521) | -- |

---

#### Heterogeneous Multi-Modal Structures
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| MKGF: A multi-modal knowledge graph based RAG framework to enhance LVLMs for Medical visual question answering | Neurocomputing | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S092523122500671X) | [Github](https://github.com/ehnal/MKGF) |
| BioMedKG: multimodal contrastive representation learning in augmented BioMedical knowledge graphs | Frontiers in Systems Biology | 2025 | [Paper](https://www.frontiersin.org/journals/systems-biology/articles/10.3389/fsysb.2025.1651930/full) | [Github](https://github.com/HySonLab/BioMedKG) |
| mKG-RAG: Multimodal Knowledge Graph-Enhanced RAG for Visual Question Answering | arXiv preprint arXiv:2508.05318 | 2025 | [Paper](https://arxiv.org/abs/2508.05318) |  [Github](https://github.com/xandery-geek/mKG-RAG)|
| Graph retrieval augmented large language models for facial phenotype associated rare genetic disease | NPJ digital medicine | 2025 | [Paper](https://www.nature.com/articles/s41746-025-01955-x) | [Github](https://github.com/zhelishisongjie/Facial-Phenotype-RAG) |
| Graph-Enhanced LLM Analysis of Multimodal Health Communities: A Computational Framework for Patient Discourse Understanding on TikTok | Proceedings of the 1st Workshop on Linguistic Anal | 2026 | [Paper](https://aclanthology.org/2026.healing-1.9/) | -- |
| Building a knowledge graph to enable precision medicine | Scientific Data | 2023 | [Paper](https://doi.org/10.1038/s41597-023-01960-3) |  |
| GraphRAG-Rad: Concept-Aware Radiology Report Generation via Latent Visual-Semantic Retrieval | Proceedings of the 19th Conference of the European Chapter of the Association for Computational Linguistics (Volume 4: Student Research Workshop) | 2026 | [Paper](https://doi.org/10.18653/v1/2026.eacl-srw.34) |  |
| Path-RAG: Knowledge-Guided Key Region Retrieval for Open-ended Pathology Visual Question Answering | arXiv preprint arXiv:2411.17073 | 2024 | [Paper](https://arxiv.org/abs/2411.17073) |  |
| REALM: RAG-Driven Enhancement of Multimodal Electronic Health Records Analysis via Large Language Models | arXiv preprint arXiv:2402.07016 | 2024 | [Paper](https://arxiv.org/abs/2402.07016) |  |


---

#### Rule-Based Schema-Driven Structures
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| DR-RAG: Domain-Rule-based Retrieval-Augmented Generation for aviation digital model design | Advanced Engineering Informatics | 2025 | [Paper](https://www.sciencedirect.com/science/article/abs/pii/S1474034625005816) | -- |
| Kgrag-ex: Explainable retrieval-augmented generation with knowledge graph-based perturbations | arXiv e-prints | 2025 | [Paper](https://link.springer.com/chapter/10.1007/978-981-95-5009-8_3) | [Github](https://github.com/george-balanos/KGRAG-Ex) |
| Agentic Medical Knowledge Graphs Enhance Medical Question Answering: Bridging the Gap Between LLMs and Evolving Medical Knowledge | Findings of the Association for Computational Linguistics: EMNLP 2025 | 2025 | [Paper](https://doi.org/10.18653/v1/2025.findings-emnlp.679) | [Github](https://github.com/MrRezaeiUofT/AMG-RAG) |
| A self-correcting Agentic Graph RAG for clinical decision support in hepatology | Frontiers in medicine | 2025 | [Paper](https://www.frontiersin.org/journals/medicine/articles/10.3389/fmed.2025.1716327/full) | -- |
| Automated Construction of Medical Indicator Knowledge Graphs Using Retrieval Augmented Large Language Models | arXiv preprint arXiv:2511.13526 | 2025 | [Paper](https://arxiv.org/abs/2511.13526) | -- |

---

#### Learned Embedding-Enhanced Structures
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| GFM-RAG: graph foundation model for retrieval augmented generation | arXiv preprint arXiv:2502.01113 | 2025 | [Paper](https://arxiv.org/abs/2502.01113) | [Github](https://rmanluo.github.io/gfm-rag/latest/) |
| RAG-GNN: Integrating Retrieved Knowledge with Graph Neural Networks for Precision Medicine | arXiv preprint arXiv:2602.00586 | 2026 | [Paper](https://arxiv.org/abs/2602.00586) | [Github](https://github.com/HasiHays/RAG-GNN) |
| HyperGraphRAG: Retrieval-Augmented Generation via Hypergraph-Structured Knowledge Representation | arXiv preprint arXiv:2503.21322 | 2025 | [Paper](https://arxiv.org/abs/2503.21322) | [Github](https://github.com/LHRLAB/HyperGraphRAG) |
| Construction of intelligent decision support systems through integration of retrieval-augmented generation and knowledge graphs | Scientific Reports | 2025 | [Paper](https://www.nature.com/articles/s41598-025-19257-3) | -- |
| FuseLinker: Leveraging LLM’s pre-trained text embeddings and domain knowledge to enhance GNN-based link prediction on biomedical knowledge graphs | Journal of biomedical informatics | 2024 | [Paper](https://www.sciencedirect.com/science/article/pii/S1532046424001485) | [Github](https://github.com/YKXia0/FuseLinker) |



### KG Dynamics

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| DUAL-KG: Dynamic & Static Knowledge Graph Fusion for Biomedical QA | Submitted to ACL Rolling Review - January 2026 | 2026 | [Paper](https://openreview.net/forum?id=qxOhkyUfrV) |  |
| Clinical Knowledge Graph Construction and Evaluation with Multi-LLMs via Retrieval-Augmented Generation | arXiv preprint arXiv:2601.01844 | 2026 | [Paper](https://arxiv.org/abs/2601.01844) |  |
| MedKGent: A Large Language Model Agent Framework for Constructing Temporally Evolving Medical Knowledge Graph | arXiv preprint arXiv:2508.12393 | 2025 | [Paper](https://arxiv.org/abs/2508.12393) |  |

#### Static KGs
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
#### Dynamically Updated KGs
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Towards Using Automatically Enhanced Knowledge Graphs to Aid Temporal Relation Extraction | Proceedings of the First Workshop on Patient-Oriented | 2024 | [Paper](https://aclanthology.org/2024.cl4health-1.16/) | -- |
| RSA-KG: A Graph-Based Rag Enhanced AI Knowledge Graph for Recurrent Spontaneous Abortions Diagnosis and Clinical Decision Support | Med Research | 2025 | [Paper](https://onlinelibrary.wiley.com/doi/full/10.1002/mdr2.70039) | [Github](https://github.com/tongshiyuan/RSA-KG) |
| Agentic Medical Knowledge Graphs Enhance Medical Question Answering: Bridging the Gap Between LLMs and Evolving Medical Knowledge | Findings of the Association for Computational Linguistics: EMNLP 2025 | 2025 | [Paper](https://doi.org/10.18653/v1/2025.findings-emnlp.679) | [Github](https://github.com/MrRezaeiUofT/AMG-RAG) |
| Developing a GraphRAG-enabled local-LLM for Gestational Diabetes Mellitus | medRxiv | 2025 | [Paper](https://www.medrxiv.org/content/10.1101/2025.04.28.25326568v1) | -- |
| Dkg-llm: A framework for medical diagnosis and personalized treatment recommendations via dynamic knowledge graph and large language model integration | arXiv preprint arXiv:2508.06186 | 2025 | [Paper](https://arxiv.org/abs/2508.06186) | -- |


---

## Retrieval Strategies in MedKG-RAG Systems
---
### Retrieval Granularity

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| SG-RAG MOT: SubGraph Retrieval Augmented Generation with Merging and Ordering Triplets for Knowledge Graph Multi-Hop Question Answering | Machine Learning and Knowledge Extraction | 2025 |  |  |
| SimGRAG: Leveraging similar subgraphs for knowledge graphs driven retrieval-augmented generation | Findings of the Association for Computational Linguistics: ACL 2025 | 2025 | [Paper](https://doi.org/10.18653/v1/2025.findings-acl.163) | [Github](https://github.com/YZ-Cai/SimGRAG) |


---

#### Node-Centric Level
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Graph retrieval augmented large language models for facial phenotype associated rare genetic disease | NPJ digital medicine | 2025 | [Paper](https://www.nature.com/articles/s41746-025-01955-x) | [Github](https://github.com/zhelishisongjie/Facial-Phenotype-RAG) |
| A retrieval-augmented knowledge mining method with deep thinking LLMs for biomedical research and clinical support | GigaScience | 2025 | [Paper](https://doi.org/10.1093/gigascience/giaf109) | [Github](https://github.com/yichun10/BioCDQA) |
| Clinical entity augmented retrieval for clinical information extraction | npj Digital Medicine | 2025 | [Paper](https://doi.org/10.1038/s41746-024-01377-1) |  |
| Agentic Medical Knowledge Graphs Enhance Medical Question Answering: Bridging the Gap Between LLMs and Evolving Medical Knowledge | Findings of the Association for Computational Linguistics: EMNLP 2025 | 2025 | [Paper](https://doi.org/10.18653/v1/2025.findings-emnlp.679) | [Github](https://github.com/MrRezaeiUofT/AMG-RAG) |
| Enhancing LLM Generation with Knowledge Hypergraph for Evidence-Based Medicine | arXiv preprint arXiv:2503.16530 | 2025 | [Paper](https://arxiv.org/abs/2503.16530) |  |
| medIKAL: Integrating Knowledge Graphs as Assistants of LLMs for Enhanced Clinical Diagnosis on EMRs | Proceedings of the 31st International Conference on | 2025 | [Paper](https://aclanthology.org/2025.coling-main.624/) |  |
| BioRAG: A RAG-LLM Framework for Biological Question Reasoning | arXiv preprint arXiv:2408.01107 | 2024 | [Paper](https://arxiv.org/abs/2408.01107) |  |
| Tree-based RAG-Agent Recommendation System: A Case Study in Medical Test Data | arXiv preprint arXiv:2501.02727 | 2025 | [Paper](https://arxiv.org/abs/2501.02727) |  |
| BioKGBench: A Knowledge Graph Checking Benchmark of AI Agent for Biomedical Science | arXiv preprint arXiv:2407.00466 | 2024 | [Paper](https://arxiv.org/abs/2407.00466) |  |
| Preliminary analysis of the impact of lab results on large language model generated differential diagnoses | npj Digital Medicine | 2025 |  |  |
| LAB-KG: A Retrieval-Augmented Generation Method with Knowledge Graphs for Medical Lab Test Interpretation | Proceedings of Bridging Neurons and Symbols for Natural Language Processing and Knowledge Graphs Reasoning @ COLING 2025 | 2025 | [Paper](https://aclanthology.org/2025.neusymbridge-1.5/) |  |

---

#### Triple-Based Factual Level
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Biomedical knowledge graph-optimized prompt generation for large language models | arXiv preprint arXiv:2311.17330 | 2024 | [Paper](https://academic.oup.com/bioinformatics/article-abstract/40/9/btae560/7759620) | [Github](https://github.com/BaranziniLab/KG_RAG) |
| Exploring the Role of Knowledge Graph-Based RAG in Japanese Medical Question Answering with Small-Scale LLMs | arXiv preprint arXiv:2504.10982 | 2025 | [Paper](https://arxiv.org/abs/2504.10982) |  |
| TCM MLKG-RAG: Traditional Chinese Medicine Intelligent Diagnosis Based on Multi-Layer Knowledge Graph Retrieval-Augmented Generation | Unknown | 2024 | [Paper](https://doi.org/10.1109/EIECC64539.2024.10929529) |  |
| LLaVA Needs More Knowledge: Retrieval Augmented Natural Language Generation with Knowledge Graph for Explaining Thoracic Pathologies | arXiv preprint arXiv:2410.04749 | 2024 | [Paper](https://arxiv.org/abs/2410.04749) |  |
| Improving TCM Question Answering through Tree-Organized Self-Reflective Retrieval with LLMs | arXiv preprint arXiv:2502.09156 | 2025 | [Paper](https://arxiv.org/abs/2502.09156) |  |
| KGARevion: An AI Agent for Knowledge-Intensive Biomedical QA | arXiv preprint arXiv:2410.04660 | 2025 | [Paper](https://arxiv.org/abs/2410.04660) |  |
| MedEx: Enhancing Medical Question-Answering with First-Order Logic based Reasoning and Knowledge Injection | Proceedings of the 31st International Conference on | 2025 | [Paper](https://aclanthology.org/2025.coling-main.649/) |  |
| Graphusion: A RAG Framework for Knowledge Graph Construction with a Global Perspective | arXiv preprint arXiv:2410.17600 | 2025 | [Paper](https://arxiv.org/abs/2410.17600) |  |
| Medical graph RAG: evidence-based medical large language model via graph retrieval-augmented generation | Proceedings of the 63rd Annual Meeting of the Ass... | 2025 | [Paper](https://doi.org/10.18653/v1/2025.acl-long.1381) | [Github](https://github.com/ImprintLab/Medical-Graph-RAG) |
| Using LLMs and ontologies to extract causal relationships from medical abstracts | Procedia Computer Science | 2024 | [Paper](https://www.sciencedirect.com/science/article/pii/S1877050924030205) |  |
---

#### Path-Based Retrieval for Relational Level
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Transforming personal health AI: Integrating knowledge and causal graphs with large language models | Proceedings of the ISCAP Conference | 2024 |  |  |
| ChatASD: A Dialogue Framework for LLMs Enhanced by Autism Knowledge Graph Retrieval | Proceedings of the 15th ACM International Conference | 2024 | [Paper](https://doi.org/10.1145/3698587.3701538) |  |
| Brittleness and Promise: Knowledge Graph Based Reward Modeling for Diagnostic Reasoning | arXiv preprint arXiv:2509.18316 | 2025 | [Paper](https://arxiv.org/abs/2509.18316) |  |
| Causal Graphs Meet Thoughts: Enhancing Complex Reasoning in Graph-Augmented LLMs | arXiv preprint arXiv:2501.14892 | 2025 | [Paper](https://arxiv.org/abs/2501.14892) |  |
| Knowledge Graph-based Thought: a knowledge graph enhanced LLMs framework for pan-cancer question answering | bioRxiv | 2024 | [Paper](https://www.biorxiv.org/content/early/2024/04/20/2024.04.17.589873) |  |
| HyKGE: A Hypothesis Knowledge Graph Enhanced RAG Framework for Accurate and Reliable Medical LLMs Responses | Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics | 2025 | [Paper](https://aclanthology.org/2025.acl-long.580/) | [Github](https://github.com/Artessay/HyKGE) |
| GIVE: Structured Reasoning of Large Language Models with Knowledge Graph Inspired Veracity Extrapolation | arXiv preprint arXiv:2410.08475 | 2025 | [Paper](https://arxiv.org/abs/2410.08475) |  |
| LLM-KGMQA: large language model-augmented multi-hop question-answering system based on knowledge graph in medical field | Knowledge and Information Systems | 2025 | [Paper](https://doi.org/10.1007/s10115-025-02399-1) |  |
| Path Pooling: Training-Free Structure Enhancement for Efficient Knowledge Graph Retrieval-Augmented Generation | arXiv preprint arXiv:2503.05203 | 2025 | [Paper](https://arxiv.org/abs/2503.05203) |  |
| Weighted pagerank algorithm | Proceedings. Second Annual Conference on Communic... | 2004 |  |  |
| RARoK:Retrieval-Augmented Reasoning on Knowledge for Medical Question Answering | 2024 IEEE International Conference on Bioinformatics and Biomedicine (BIBM) | 2024 |  |  |

---

#### Subgraph Retrieval for Holistic Contextualization
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Graph Chain-of-Thought: Augmenting Large Language Models by Reasoning on Graphs | Findings of the Association for Computational Linguistics: ACL 2024 | 2024 | [Paper](https://doi.org/10.18653/v1/2024.findings-acl.11) | [Github](https://github.com/PeterGriffinJin/Graph-CoT) |
| Detecting emergencies in patient portal messages using large language models and knowledge graph-based retrieval-augmented generation | Journal of the American Medical Informatics Association | 2025 |  |  |
| Mix-of-Granularity: Optimize the Chunking Granularity for Retrieval-Augmented Generation | Proceedings of the 31st International Conference on Computational Linguistics | 2025 | [Paper](https://aclanthology.org/2025.coling-main.384/) |  |
| KoSEL: Knowledge subgraph enhanced large language model for medical question answering | Knowledge-Based Systems | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S0950705124014710) |  |
| DrKGC: Dynamic Subgraph Retrieval-Augmented LLMs for Knowledge Graph Completion across General and Biomedical Domains | Findings of the Association for Computational Linguistics: EMNLP 2025 | 2025 | [Paper](https://doi.org/10.18653/v1/2025.findings-emnlp.892) |  |
| Mindful-RAG: A Study of Points of Failure in Retrieval Augmented Generation | arXiv preprint arXiv:2407.12216 | 2024 | [Paper](https://arxiv.org/abs/2407.12216) |  |
| Knowledge Graph-based Thought: a knowledge graph enhanced LLMs framework for pan-cancer question answering | bioRxiv | 2024 | [Paper](https://www.biorxiv.org/content/early/2024/04/20/2024.04.17.589873) |  |
| Gnn-rag: Graph neural retrieval for large language model reasoning | arXiv preprint arXiv:2405.20139 | 2024 | [Paper](https://arxiv.org/abs/2405.20139) |  |
| Knowledge Graph Retrieval-Augmented Generation via GNN-Guided Prompting | Second Conference on Language Modeling | 2025 |  |  |
| Leveraging LLM-GNN Integration for Open-World Question Answering over Knowledge Graphs | Proceedings of the 19th Conference of the Europea... | 2026 | [Paper](https://doi.org/10.18653/v1/2026.eacl-long.26) |  |
| LLM-based domain-specific knowledge graph construction and hybrid retrieval-augmented generation | Journal of Manufacturing Systems | 2026 |  |  |

---

### Retrieval Techniques

---
<img width="712" height="382" alt="image" src="Figures/Retrieval.jpg" />

#### Semantic Similarity on Graph Embeddings
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| REALM: RAG-Driven Enhancement of Multimodal Electronic Health Records Analysis via Large Language Models | arXiv preprint arXiv:2402.07016 | 2024 | [Paper](https://arxiv.org/abs/2402.07016) |  |
| A RAG-based Medical Assistant Especially for Infectious Diseases | 2024 International Conference on Inventive Computa | 2024 | [Paper](https://doi.org/10.1109/ICICT60155.2024.10544639) |  |
| Explainable Biomedical Hypothesis Generation via Retrieval Augmented Generation enabled Large Language Models | arXiv preprint arXiv:2407.12888 | 2024 | [Paper](https://arxiv.org/abs/2407.12888) |  |
| Medical graph RAG: evidence-based medical large language model via graph retrieval-augmented generation | Proceedings of the 63rd Annual Meeting of the Association | 2025 | [Paper](https://doi.org/10.18653/v1/2025.acl-long.1381) | [Github](https://github.com/ImprintLab/Medical-Graph-RAG) |
| Leveraging Retrieval-Augmented Large Language Models for Dietary Recommendations With Traditional Chinese Medicine’s Medicine Food Homology: Algorithm Development and Validation | JMIR Medical Informatics | 2025 |  |  |
| Bge m3-embedding: Multi-lingual, multi-functionality, multi-granularity text embeddings through self-knowledge distillation | arXiv preprint arXiv:2402.03216 | 2024 | [Paper](https://arxiv.org/abs/2402.03216) |  |
| Document-level Clinical Entity and Relation extraction via Knowledge Base-Guided Generation | Proceedings of the 23rd Workshop on Biomedical Nat | 2024 | [Paper](https://aclanthology.org/2024.bionlp-1.24/) |  |
| Improving Retrieval Augmented Generation for Health Care by Fine-Tuning Clinical Embedding Models: Development and Evaluation Study | Journal of Medical Internet Research | 2026 |  |  |
| BART: Denoising sequence-to-sequence pre-training for natural language generation, translation, and comprehension | Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics | 2020 | [Paper](https://doi.org/10.18653/v1/2020.acl-main.703) |  |
| GraphRAG-Rad: Concept-Aware Radiology Report Generation via Latent Visual-Semantic Retrieval | Proceedings of the 19th Conference of the Europea... | 2026 | [Paper](https://doi.org/10.18653/v1/2026.eacl-srw.34) |  |
| KGLMQA: enhancing medical visual question answering with knowledge graphs and LLMs | PeerJ Computer Science | 2026 |  |  |


---
#### Graph Traversal Algorithms
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Graph-Based Retriever Captures the Long Tail of Biomedical Knowledge | arXiv preprint arXiv:2402.12352 | 2024 | [Paper](https://arxiv.org/abs/2402.12352) |  |
| ChatASD: A Dialogue Framework for LLMs Enhanced by Autism Knowledge Graph Retrieval | Proceedings of the 15th ACM International Conference | 2024 | [Paper](https://doi.org/10.1145/3698587.3701538) |  |
| Knowledge Graph-based Thought: a knowledge graph enhanced LLMs framework for pan-cancer question answering | bioRxiv | 2024 | [Paper](https://www.biorxiv.org/content/early/2024/04/20/2024.04.17.589873) |  |
| LLM-KGMQA: large language model-augmented multi-hop question-answering system based on knowledge graph in medical field | Knowledge and Information Systems | 2025 | [Paper](https://doi.org/10.1007/s10115-025-02399-1) |  |
| S-Path-RAG: Semantic-Aware Shortest-Path Retrieval Augmented Generation for Multi-Hop Knowledge Graph Question Answering | Proceedings of the ACM Web Conference 2026 | 2026 |  |  |
| SG-RAG MOT: SubGraph Retrieval Augmented Generation with Merging and Ordering Triplets for Knowledge Graph Multi-Hop Question Answering | Machine Learning and Knowledge Extraction | 2025 |  |  |

---

#### Adaptive Retrieval
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| GIVE: Structured Reasoning of Large Language Models with Knowledge Graph Inspired Veracity Extrapolation | arXiv preprint arXiv:2410.08475 | 2025 | [Paper](https://arxiv.org/abs/2410.08475) |  |
| Reasoning on Efficient Knowledge Paths: Knowledge Graph Guides Large Language Model for Domain Question Answering | arXiv preprint arXiv:2404.10384 | 2024 | [Paper](https://arxiv.org/abs/2404.10384) |  |
| Semantic grounding of LLMs using knowledge graphs for query reformulation in medical information retrieval | 2024 IEEE International Conference on Big Data (Bi | 2024 | [Paper](https://doi.org/10.1109/BigData62323.2024.10826117) |  |
| Graph Chain-of-Thought: Augmenting Large Language Models by Reasoning on Graphs | Findings of the Association for Computational Linguistics: ACL 2024 | 2024 | [Paper](https://doi.org/10.18653/v1/2024.findings-acl.11) | [Github](https://github.com/PeterGriffinJin/Graph-CoT) |
| Path-RAG: Knowledge-Guided Key Region Retrieval for Open-ended Pathology Visual Question Answering | arXiv preprint arXiv:2411.17073 | 2024 | [Paper](https://arxiv.org/abs/2411.17073) |  |
| Improving retrieval-augmented generation in medicine with iterative follow-up questions | Biocomputing 2025: Proceedings of the Pacific Sym... | 2024 |  |  |


---

### Query Formulation
---
#### Direct Query Translation
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Enhancing LLM Generation with Knowledge Hypergraph for Evidence-Based Medicine | arXiv preprint arXiv:2503.16530 | 2025 | [Paper](https://arxiv.org/abs/2503.16530) |  |
| Enhancing the Accuracy of Large Language Models in Biomedical Research through Knowledge Graph Integration: GenoQueryAI | Unknown | 2024 |  |  |
| Combining LLMs and Knowledge Graphs to Reduce Hallucinations in Question Answering | arXiv preprint arXiv:2409.04181 | 2024 | [Paper](https://arxiv.org/abs/2409.04181) |  |
| Natural language querying of biological databases with large language models | Drug Discovery Today | 2026 |  |  |
| Real-time clinical analytics at scale: a platform built on large language models-powered knowledge graphs | JAMIA open | 2026 | [Paper](https://academic.oup.com/jamiaopen/article/9/1/ooaf167/8415655?guestAccessKey=) |  |
| SPIDER: Contextualizing Biomedical Knowledge for Evidence-Grounded Scientific Reasoning | bioRxiv | 2026 |  |  |
| Clinical entity augmented retrieval for clinical information extraction | npj Digital Medicine | 2025 | [Paper](https://doi.org/10.1038/s41746-024-01377-1) |  |
| To Enhance Graph-Based Retrieval-Augmented Generation (RAG) with Robust Retrieval Techniques | 2024 18th International Conference on Open Source Systems and Technologies (ICOSST) | 2024 |  |  |

---

#### LLM-Assisted Query Formulation
| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| medIKAL: Integrating Knowledge Graphs as Assistants of LLMs for Enhanced Clinical Diagnosis on EMRs | Proceedings of the 31st International Conference on | 2025 | [Paper](https://aclanthology.org/2025.coling-main.624/) |  |
| LLM-augmented multi-agent cooperative framework for medical case retrieval in cardiology | Journal of King Saud University Computer and Infor | 2025 |  |  |
| A retrieval-augmented knowledge mining method with deep thinking LLMs for biomedical research and clinical support | GigaScience | 2025 | [Paper](https://doi.org/10.1093/gigascience/giaf109) | [Github](https://github.com/yichun10/BioCDQA) |
| Biomedical knowledge graph-optimized prompt generation for large language models | arXiv preprint arXiv:2311.17330 | 2024 | [Paper](https://academic.oup.com/bioinformatics/article-abstract/40/9/btae560/7759620) | [Github](https://github.com/BaranziniLab/KG_RAG) |
| Learning to Plan for Retrieval-Augmented Large Language Models from Knowledge Graphs | Findings of the Association for Computational Ling | 2024 | [Paper](https://aclanthology.org/2024.findings-emnlp.459/) |  |
| GraphSearch: An Agentic Deep Searching Workflow for Graph Retrieval-Augmented Generation | arXiv preprint arXiv:2509.22009 | 2025 | [Paper](https://arxiv.org/abs/2509.22009) |  |
| DO-RAG: A Domain-Specific QA Framework Using Knowledge Graph-Enhanced Retrieval-Augmented Generation | arXiv preprint arXiv:2505.17058 | 2025 | [Paper](https://arxiv.org/abs/2505.17058) |  |
| Right Answer at the Right Time-Temporal Retrieval-Augmented Generation via Graph Summarization | arXiv preprint arXiv:2510.16715 | 2025 | [Paper](https://arxiv.org/abs/2510.16715) |  |
| Beyond Chunks and Graphs: Retrieval-Augmented Generation through Triplet-Driven Thinking | Findings of the Association for Computational Linguistics: ACL 2026 | 2026 | [Paper](https://doi.org/10.18653/v1/2026.findings-acl.1310) |  |
| KGARevion: An AI Agent for Knowledge-Intensive Biomedical QA | arXiv preprint arXiv:2410.04660 | 2025 | [Paper](https://arxiv.org/abs/2410.04660) |  |
| TriMediQ: A Triplet-Structured Approach for Interactive Medical Question Answering | arXiv preprint arXiv:2510.03536 | 2025 | [Paper](https://arxiv.org/abs/2510.03536) |  |
| MedKGEval: A Knowledge Graph-Based Multi-Turn Evaluation Framework for Open-Ended Patient Interactions with Clinical LLMs | arXiv preprint arXiv:2510.12224 | 2025 | [Paper](https://arxiv.org/abs/2510.12224) |  |
| Reasoning-Enhanced Healthcare Predictions with Knowledge Graph Community Retrieval | arXiv preprint arXiv:2410.04585 | 2025 | [Paper](https://arxiv.org/abs/2410.04585) |  |
| MedCoT-RAG: Causal Chain-of-Thought RAG for Medical Question Answering | arXiv preprint arXiv:2508.15849 | 2025 | [Paper](https://arxiv.org/abs/2508.15849) |  |
| Ontology-Guided Query Expansion for Biomedical Document Retrieval using Large Language Models | arXiv preprint arXiv:2508.11784 | 2025 | [Paper](https://arxiv.org/abs/2508.11784) |  |
| An Empirical Evaluation of Prompting Strategies for Large Language Models in Zero-Shot Clinical Natural Language Processing | arXiv preprint arXiv:2309.08008 | 2023 | [Paper](https://arxiv.org/abs/2309.08008) |  |
| KGSRAG: Retrieval-Augmented Generation System for Biomedical Information Retrieval and Reasoning Based on Knowledge Graphs and Statements | TechRxiv | 2025 |  |  |
| M$^3$KG-RAG: Multi-hop Multimodal Knowledge Graph-enhanced Retrieval-Augmented Generation | N/A | 2026 | [Paper](https://arxiv.org/abs/2512.20136) |  |
| Towards Omni-RAG: Comprehensive Retrieval-Augmented Generation for Large Language Models in Medical Applications | Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers) | 2025 | [Paper](https://doi.org/10.18653/v1/2025.acl-long.742) | [Github](https://github.com/Jack-ZC8/Omni-RAG-Medical) |
| Investigations on using Evidence-Based GraphRag Pipeline using LLM Tailored for USMLE Style Questions | medRxiv | 2025 |  |  |
| Improving large language model applications in the medical and nursing domains with retrieval-augmented generation: Scoping review | Journal of Medical Internet Research | 2025 |  |  |
| Kgrag-ex: Explainable retrieval-augmented generation with knowledge graph-based perturbations | International Joint Conference on Knowledge Graphs | 2025 | [Paper](https://link.springer.com/chapter/10.1007/978-981-95-5009-8_3) | [Github](https://github.com/george-balanos/KGRAG-Ex) |


---

## Generation Paradigms in MedKG-RAG
---

<img width="712" height="382" alt="image" src="Figures/Generation.jpg" />

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Towards Reliable Medical Question Answering: Techniques and Challenges in Mitigating Hallucinations in Language Models | arXiv preprint arXiv:2408.13808 | 2024 |  |  |
| Combining LLMs and Knowledge Graphs to Reduce Hallucinations in Question Answering | arXiv preprint arXiv:2409.04181 | 2024 | [Paper](https://arxiv.org/abs/2409.04181) |  |
| MedCT: A Clinical Terminology Graph for Generative AI Applications in Healthcare | arXiv preprint arXiv:2501.06465 | 2025 | [Paper](https://arxiv.org/abs/2501.06465) |  |


### Inference-Time Prompt Augmentation

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Explainable Knowledge Graph Retrieval-Augmented Generation (KG-RAG) with KG-SMILE | arXiv preprint arXiv:2509.03626 | 2025 | [Paper](https://arxiv.org/abs/2509.03626) |  |

#### Direct Serialization and Contextual Injection

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Benchmarking Retrieval-Augmented Generation for Medicine | Findings of the Association for Computational Linguistics: ACL 2024 | 2024 | [Paper](https://doi.org/10.18653/v1/2024.findings-acl.372) |  |
| SearchRAG: Can Search Engines Be Helpful for LLM-based Medical Question Answering? | arXiv preprint arXiv:2502.13233 | 2025 | [Paper](https://arxiv.org/abs/2502.13233) |  |
| REALM: RAG-Driven Enhancement of Multimodal Electronic Health Records Analysis via Large Language Models | arXiv preprint arXiv:2402.07016 | 2024 | [Paper](https://arxiv.org/abs/2402.07016) |  |
| HeCiX: Integrating Knowledge Graphs and Large Language Models for Biomedical Research | arXiv preprint arXiv:2407.14030 | 2024 | [Paper](https://arxiv.org/abs/2407.14030) |  |
| LLM-KGMQA: large language model-augmented multi-hop question-answering system based on knowledge graph in medical field | Knowledge and Information Systems | 2025 | [Paper](https://doi.org/10.1007/s10115-025-02399-1) |  |
| TCM MLKG-RAG: Traditional Chinese Medicine Intelligent Diagnosis Based on Multi-Layer Knowledge Graph Retrieval-Augmented Generation | N/A | 2024 | [Paper](https://doi.org/10.1109/EIECC64539.2024.10929529) |  |
| Leveraging Medical Knowledge Graphs Into Large Language Models for Diagnosis Prediction: Design and Application Study | JMIR AI | 2025 | [Paper](http://dx.doi.org/10.2196/58670) |  |
| MedRAG: Enhancing Retrieval-augmented Generation with Knowledge Graph-Elicited Reasoning for Healthcare Copilot | arXiv preprint arXiv:2502.04413 | 2025 | [Paper](https://arxiv.org/abs/2502.04413) |  |
| TC--RAG: Turing--Complete RAG's Case study on Medical LLM Systems | Proceedings of the 63rd Annual Meeting of the Ass... | 2025 | [Paper](https://aclanthology.org/2025.acl-long.558/) | [Github](https://github.com/Artessay/TC-RAG) |
| SelfRewardRAG: Enhancing Medical Reasoning with Retrieval-Augmented Generation and Self-Evaluation in Large Language Models | 2024 International Conference on Intelligent Syst... | 2024 | [Paper](https://doi.org/10.1109/ISCV60512.2024.10620139) |  |


#### Structured and Semantic Prompting

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| MedSumGraph: enhancing GraphRAG for medical QA with summarization and optimized prompts | Artificial Intelligence in Medicine | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S0933365725002465) |  |
| Agentic Medical Knowledge Graphs Enhance Medical Question Answering: Bridging the Gap Between LLMs and Evolving Medical Knowledge | Findings of the Association for Computational Linguistics: EMNLP 2025 | 2025 | [Paper](https://doi.org/10.18653/v1/2025.findings-emnlp.679) | [Github](https://github.com/MrRezaeiUofT/AMG-RAG) |
| Hierarchical planning for complex tasks with knowledge graph-RAG and symbolic verification | arXiv preprint arXiv:2504.04578 | 2025 | [Paper](https://arxiv.org/abs/2504.04578) |  |
| KRAGEN: a knowledge graph-enhanced RAG framework for biomedical problem solving using large language models | Bioinformatics | 2024 | [Paper](https://doi.org/10.1093/bioinformatics/btae353) |  |
| ESCARGOT: an AI agent leveraging large language models, dynamic graph of thoughts, and biomedical knowledge graphs for enhanced reasoning | Bioinformatics | 2025 | [Paper](https://doi.org/10.1093/bioinformatics/btaf031) |  |
| REALM: RAG-Driven Enhancement of Multimodal Electronic Health Records Analysis via Large Language Models | arXiv preprint arXiv:2402.07016 | 2024 | [Paper](https://arxiv.org/abs/2402.07016) |  |
| Large Language Models for Biomedical Knowledge Graph Construction: Information extraction from EMR notes | Proceedings of the 23rd Workshop on Biomedical Na... | 2024 | [Paper](http://dx.doi.org/10.18653/v1/2024.bionlp-1.23) |  |
| Leveraging Medical Knowledge Graphs Into Large Language Models for Diagnosis Prediction: Design and Application Study | JMIR AI | 2025 | [Paper](http://dx.doi.org/10.2196/58670) |  |
| Research on a traditional Chinese medicine case-based question-answering system integrating large language models and knowledge graphs | Frontiers in Medicine | 2025 | [Paper](https://www.frontiersin.org/journals/medicine/articles/10.3389/fmed.2024.1512329) | [Github](https://github.com/Icheo/TCM-KG-LLM-QASystem) |
| Combining LLMs and Knowledge Graphs to Reduce Hallucinations in Question Answering | arXiv preprint arXiv:2409.04181 | 2024 | [Paper](https://arxiv.org/abs/2409.04181) |  |
| LLM-KGMQA: large language model-augmented multi-hop question-answering system based on knowledge graph in medical field | Knowledge and Information Systems | 2025 | [Paper](https://doi.org/10.1007/s10115-025-02399-1) |  |



#### Pre-Generation Evidence Ranking and Filtering

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Leveraging Medical Knowledge Graphs Into Large Language Models for Diagnosis Prediction: Design and Application Study | JMIR AI | 2025 | [Paper](http://dx.doi.org/10.2196/58670) |  |
| MedRAG: Enhancing Retrieval-augmented Generation with Knowledge Graph-Elicited Reasoning for Healthcare Copilot | arXiv preprint arXiv:2502.04413 | 2025 | [Paper](https://arxiv.org/abs/2502.04413) |  |
| Causal Graphs Meet Thoughts: Enhancing Complex Reasoning in Graph-Augmented LLMs | arXiv preprint arXiv:2501.14892 | 2025 | [Paper](https://arxiv.org/abs/2501.14892) |  |
| MKGF: A multi-modal knowledge graph based RAG framework to enhance LVLMs for Medical visual question answering | Neurocomputing | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S092523122500671X) | [Github](https://github.com/ehnal/MKGF) |
| Advanced RAG Models with Graph Structures: Optimizing Complex Knowledge Reasoning and Text Generation | arXiv preprint arXiv:2411.03572 | 2024 | [Paper](https://arxiv.org/abs/2411.03572) |  |
| Enhancing Large Language Model Reliability: Minimizing Hallucinations with Dual Retrieval-Augmented Generation Based on the Latest Diabetes Guidelines | Journal of Personalized Medicine | 2024 | [Paper](https://www.mdpi.com/2075-4426/14/12/1131) |  |
| Clinical entity augmented retrieval for clinical information extraction | npj Digital Medicine | 2025 | [Paper](https://doi.org/10.1038/s41746-024-01377-1) |  |
| Reasoning on Efficient Knowledge Paths: Knowledge Graph Guides Large Language Model for Domain Question Answering | arXiv preprint arXiv:2404.10384 | 2024 | [Paper](https://arxiv.org/abs/2404.10384) |  |
| Rationale-Guided Retrieval Augmented Generation for Medical Question Answering | Proceedings of the 2025 Conference of the Nations... | 2025 | [Paper](https://aclanthology.org/2025.naacl-long.635/) | [Github](https://github.com/dmis-lab/RAG2) |
| JMLR: Joint Medical LLM and Retrieval Training for Enhancing Reasoning and Professional Question Answering Capability | arXiv preprint arXiv:2402.17887 | 2024 | [Paper](https://arxiv.org/abs/2402.17887) |  |
| Mindful-RAG: A Study of Points of Failure in Retrieval Augmented Generation | arXiv preprint arXiv:2407.12216 | 2024 | [Paper](https://arxiv.org/abs/2407.12216) |  |
| KoSEL: Knowledge subgraph enhanced large language model for medical question answering | Knowledge-Based Systems | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S0950705124014710) |  |
| LAB-KG: A Retrieval-Augmented Generation Method with Knowledge Graphs for Medical Lab Test Interpretation | Proceedings of Bridging Neurons and Symbols for Natural Language Processing and Knowledge Graphs Reasoning @ COLING 2025 | 2025 | [Paper](https://aclanthology.org/2025.neusymbridge-1.5/) |  |
| RARoK:Retrieval-Augmented Reasoning on Knowledge for Medical Question Answering | 2024 IEEE International Conference on Bioinformatics and Biomedicine (BIBM) | 2024 |  |  |


### Knowledge-Aligned Fine-Tuning

#### Graph-Verbalized Instruction Tuning

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| ZhiFangDanTai: Fine-tuning Graph-based Retrieval-Augmented Generation Model for Traditional Chinese Medicine Formula | arXiv preprint arXiv:2509.05867 | 2025 | [Paper](https://arxiv.org/abs/2509.05867) |  |
| KELLM: Knowledge-Enhanced Label-Wise Large Language Model for Safe and Interpretable Drug Recommendation | Electronics | 2025 | [Paper](https://www.mdpi.com/2079-9292/14/1/154) |  |
| MedSumGraph: enhancing GraphRAG for medical QA with summarization and optimized prompts | Artificial Intelligence in Medicine | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S0933365725002465) |  |
| Improving retrieval-augmented generation in medicine with iterative follow-up questions | Biocomputing 2025: Proceedings of the Pacific Sym... | 2024 |  |  |
| Raft: Adapting language model to domain specific rag | arXiv preprint arXiv:2403.10131 | 2024 | [Paper](https://arxiv.org/abs/2403.10131) |  |
| MedCT: A Clinical Terminology Graph for Generative AI Applications in Healthcare | arXiv preprint arXiv:2501.06465 | 2025 | [Paper](https://arxiv.org/abs/2501.06465) |  |


#### Topology-Aware Fine-Tuning

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| DrKGC: Dynamic Subgraph Retrieval-Augmented LLMs for Knowledge Graph Completion across General and Biomedical Domains | Findings of the Association for Computational Linguistics: EMNLP 2025 | 2025 | [Paper](https://doi.org/10.18653/v1/2025.findings-emnlp.892) |  |
| Efficient knowledge infusion via KG-LLM alignment | Findings of the Association for Computational Lin... | 2024 | [Paper](https://doi.org/10.18653/v1/2024.findings-acl.176) |  |
| Knowledge graph based agent for complex, knowledge-intensive qa in medicine | arXiv e-prints | 2024 |  |  |
| Kg-fit: Knowledge graph fine-tuning upon open-world knowledge | Advances in Neural Information Processing Systems | 2024 |  |  |
| KGARevion: An AI Agent for Knowledge-Intensive Biomedical QA | arXiv preprint arXiv:2410.04660 | 2025 | [Paper](https://arxiv.org/abs/2410.04660) |  |
| Translating embeddings for modeling multi-relational data | Advances in neural information processing systems | 2013 |  |  |
| PharmKG: a dedicated knowledge graph benchmark for biomedical data mining | Briefings in bioinformatics | 2021 |  |  |
| Building a knowledge graph to enable precision medicine | Scientific Data | 2023 | [Paper](https://doi.org/10.1038/s41597-023-01960-3) |  |
| Rotate: Knowledge graph embedding by relational rotation in complex space | arXiv preprint arXiv:1902.10197 | 2019 | [Paper](https://arxiv.org/abs/1902.10197) |  |


### Agentic Reasoning Architectures

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| AMANDA: Agentic Medical Knowledge Augmentation for Data-Efficient Medical Visual Question Answering | Findings of the Association for Computational Linguistics: EMNLP 2025 | 2025 | [Paper](https://doi.org/10.18653/v1/2025.findings-emnlp.1350) | [Github](https://github.com/REAL-Lab-NU/AMANDA) |
| RAG-KG-IL: A Multi-Agent Hybrid Framework for Reducing Hallucinations and Enhancing LLM Reasoning through RAG and Incremental Knowledge Graph Learning Integration | arXiv preprint arXiv:2503.13514 | 2025 | [Paper](https://arxiv.org/abs/2503.13514) |  |

#### Iterative Decomposed Reasoning

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| KRAGEN: a knowledge graph-enhanced RAG framework for biomedical problem solving using large language models | Bioinformatics | 2024 | [Paper](https://doi.org/10.1093/bioinformatics/btae353) |  |
| ESCARGOT: an AI agent leveraging large language models, dynamic graph of thoughts, and biomedical knowledge graphs for enhanced reasoning | Bioinformatics | 2025 | [Paper](https://doi.org/10.1093/bioinformatics/btaf031) |  |
| TC--RAG: Turing--Complete RAG's Case study on Medical LLM Systems | Proceedings of the 63rd Annual Meeting of the Ass... | 2025 | [Paper](https://aclanthology.org/2025.acl-long.558/) | [Github](https://github.com/Artessay/TC-RAG) |
| BioRAG: A RAG-LLM Framework for Biological Question Reasoning | arXiv preprint arXiv:2408.01107 | 2024 | [Paper](https://arxiv.org/abs/2408.01107) |  |
| Structured reflective reasoning for precise medical knowledge graph retrieval augmented generation | Health Information Science and Systems | 2025 | [Paper](https://doi.org/10.1007/s13755-025-00390-2) |  |
| HyKGE: A Hypothesis Knowledge Graph Enhanced RAG Framework for Accurate and Reliable Medical LLMs Responses | Proceedings of the 63rd Annual Meeting of the Ass... | 2025 | [Paper](https://aclanthology.org/2025.acl-long.580/) | [Github](https://github.com/Artessay/HyKGE) |
| Tree-based RAG-Agent Recommendation System: A Case Study in Medical Test Data | arXiv preprint arXiv:2501.02727 | 2025 | [Paper](https://arxiv.org/abs/2501.02727) |  |
| Medical graph RAG: evidence-based medical large language model via graph retrieval-augmented generation | Proceedings of the 63rd Annual Meeting of the Ass... | 2025 | [Paper](https://doi.org/10.18653/v1/2025.acl-long.1381) | [Github](https://github.com/ImprintLab/Medical-Graph-RAG) |
| RARoK:Retrieval-Augmented Reasoning on Knowledge for Medical Question Answering | 2024 IEEE International Conference on Bioinformatics and Biomedicine (BIBM) | 2024 |  |  |

#### Post-hoc Verification and Self-Correction

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| MedTrust-RAG: Evidence Verification and Trust Alignment for Biomedical Question Answering | arXiv preprint arXiv:2510.14400 | 2025 | [Paper](https://arxiv.org/abs/2510.14400) |  |
| M-Eval: A Heterogeneity-Based Framework for Multi-evidence Validation in Medical RAG Systems | arXiv preprint arXiv:2510.23995 | 2025 | [Paper](https://arxiv.org/abs/2510.23995) |  |
| Contradictions in Context: Challenges for Retrieval-Augmented Generation in Healthcare| ECIR 2026 | 2026 | [Paper](https://link.springer.com/chapter/10.1007/978-3-032-21289-4_3) | |
| REALM: RAG-Driven Enhancement of Multimodal Electronic Health Records Analysis via Large Language Models | arXiv preprint arXiv:2402.07016 | 2024 | [Paper](https://arxiv.org/abs/2402.07016) |  |
| SelfRewardRAG: Enhancing Medical Reasoning with Retrieval-Augmented Generation and Self-Evaluation in Large Language Models | 2024 International Conference on Intelligent Syst... | 2024 | [Paper](https://doi.org/10.1109/ISCV60512.2024.10620139) |  |
| medIKAL: Integrating Knowledge Graphs as Assistants of LLMs for Enhanced Clinical Diagnosis on EMRs | Proceedings of the 31st International Conference... | 2025 | [Paper](https://aclanthology.org/2025.coling-main.624/) |  |
| BioKGBench: A Knowledge Graph Checking Benchmark of AI Agent for Biomedical Science | arXiv preprint arXiv:2407.00466 | 2024 | [Paper](https://arxiv.org/abs/2407.00466) |  |


#### Multi-Agent Collaborative Generation

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| RAG-KG-IL: A Multi-Agent Hybrid Framework for Reducing Hallucinations and Enhancing LLM Reasoning through RAG and Incremental Knowledge Graph Learning Integration | arXiv preprint arXiv:2503.13514 | 2025 | [Paper](https://arxiv.org/abs/2503.13514) |  |
| Explainable Biomedical Hypothesis Generation via Retrieval-Augmented Generation-enabled Large Language Models | arXiv preprint arXiv:2407.12888 | 2024 | [Paper](https://arxiv.org/abs/2407.12888) |  |
| A self-correcting Agentic Graph RAG for clinical decision support in hepatology | Frontiers in medicine | 2025 | [Paper](https://www.frontiersin.org/journals/medicine/articles/10.3389/fmed.2025.1716327/full) |  |
| MEGA-RAG: a retrieval-augmented generation framework with multi-evidence guided answer refinement for mitigating hallucinations of LLMs in public health | Frontiers in Public Health | 2025 |  |  |
| KG4Diagnosis: A Hierarchical Multi-Agent LLM Framework with Knowledge Graph Enhancement for Medical Diagnosis | arXiv preprint arXiv:2412.16833 | 2025 | [Paper](https://arxiv.org/abs/2412.16833) |  |
| Leveraging Multi-Agent Systems and Large Language Models for Diabetes Knowledge Graphs | 2024 IEEE International Conference on Big Data (B... | 2024 | [Paper](https://doi.org/10.1109/BigData62323.2024.10825608) |  |
| Clinical Knowledge Graph Construction and Evaluation with Multi-LLMs via Retrieval-Augmented Generation | arXiv preprint arXiv:2601.01844 | 2026 | [Paper](https://arxiv.org/abs/2601.01844) |  |

---
## Taxonomy of Application Domains
<img width="830" height="317" alt="image" src="https://github.com/user-attachments/assets/f5bae4ca-b158-458b-9722-55b37f5a22ee" />


---
## Clinical Applications of MedKG-RAG Systems
---

### Question Answering and Information Retrieval
#### Clinical Question Answering for Decision Support

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| ClinicalRAG: enhancing clinical decision support through heterogeneous knowledge retrieval | Proceedings of the 1st Workshop on Towards Knowledgeable Language Models (KnowLLM 2024) | 2024 | [Paper](https://doi.org/10.18653/v1/2024.knowllm-1.6) |  |
| Medical graph RAG: evidence-based medical large language model via graph retrieval-augmented generation | Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers) | 2025 | [Paper](https://doi.org/10.18653/v1/2025.acl-long.1381) | [Github](https://github.com/ImprintLab/Medical-Graph-RAG) |
| Mkrag: Medical knowledge retrieval augmented generation for medical question answering | AMIA Annual Symposium Proceedings | 2025 |  |  |
| RSA-KG: A Graph-Based Rag Enhanced AI Knowledge Graph for Recurrent Spontaneous Abortions Diagnosis and Clinical Decision Support | Med Research | 2025 | [Paper](https://onlinelibrary.wiley.com/doi/full/10.1002/mdr2.70039) | [Github](https://github.com/tongshiyuan/RSA-KG) |
| Research on the construction and application of retrieval enhanced generation (RAG) model based on knowledge graph | Scientific Reports | 2025 | [Paper](https://www.nature.com/articles/s41598-025-21222-z) |  |

#### Evidence-Based Patient Question Answering

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| CMedRAGBot: A Chinese Medical Chatbot Based on Graph RAG and Large Language Models | Interdisciplinary Sciences: Computational Life Sciences | 2025 |  |  |
| Talk2Doc: A Patient Q&A system using Retrieval-Augmented Generation with Weighted Knowledge Graphs and LLMs | Proceedings of the 21st International Conference on Intelligent Computing (ICIC 2025) | 2025 |  |  |
| RAGMed: A RAG-Based Medical AI Assistant for Improving Healthcare Delivery | AI | 2025 |  |  |


#### Literature Synthesis and Knowledge Discovery

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| fastbmRAG: A Fast Graph-Based RAG Framework for Efficient Processing of Large-Scale Biomedical Literature | arXiv preprint arXiv:2511.10014 | 2025 |  |  |
| A retrieval-augmented knowledge mining method with deep thinking LLMs for biomedical research and clinical support | GigaScience | 2025 | [Paper](https://doi.org/10.1093/gigascience/giaf109) | [Github](https://github.com/yichun10/BioCDQA) |
| Investigations on using Evidence-Based GraphRag Pipeline using LLM Tailored for USMLE Style Questions | medRxiv | 2025 |  |  |
| Domain-Specific Knowledge Graphs in RAG-Enhanced Healthcare LLMs | arXiv preprint arXiv:2601.15429 | 2026 |  |  |
| SPIDER: Contextualizing Biomedical Knowledge for Evidence-Grounded Scientific Reasoning | bioRxiv | 2026 |  |  |

### Diagnostic and Predictive Capabilities

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Leveraging Medical Knowledge Graphs Into Large Language Models for Diagnosis Prediction: Design and Application Study | JMIR AI | 2025 | [Paper](http://dx.doi.org/10.2196/58670) |  |

####  Reasoning and Clinical Decision Support

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| MedRAG: Enhancing Retrieval-augmented Generation with Knowledge Graph-Elicited Reasoning for Healthcare Copilot | arXiv preprint arXiv:2502.04413 | 2025 | [Paper](https://arxiv.org/abs/2502.04413) |  |
| Reasoning-Enhanced Healthcare Predictions with Knowledge Graph Community Retrieval | arXiv preprint arXiv:2410.04585 | 2025 | [Paper](https://arxiv.org/abs/2410.04585) |  |
| Retrieval-Augmented Large Language Model for Clinical Decision Support with a Medical Knowledge Graph | Electronics | 2026 | [Paper](https://doi.org/10.3390/electronics15030555) |  |
| Scaling biomedical knowledge graph retrieval for interpretable reasoning: applications to clinical diagnosis prediction | medRxiv | 2026 |  |  |

#### Personalized Risk Prediction and Screening

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Integrating LLMs and Knowledge Graphs for Medical AI: Advances, Challenges, and Future Directions | IEEE Journal of Biomedical and Health Informatics | 2025 |  |  |
| Reasoning-Enhanced Healthcare Predictions with Knowledge Graph Community Retrieval | arXiv preprint arXiv:2410.04585 | 2025 | [Paper](https://arxiv.org/abs/2410.04585) |  |
| Graphcare: Enhancing healthcare predictions with personalized knowledge graphs | International Conference on Learning Representations | 2024 |  |  |
| Improving Hospital Risk Prediction with Knowledge-Augmented Multimodal EHR Modeling | arXiv preprint arXiv:2508.01970 | 2025 |  |  |
| Building a knowledge graph to enable precision medicine | Scientific Data | 2023 | [Paper](https://doi.org/10.1038/s41597-023-01960-3) |  |
| Knowledge Graph Augmented Large Language Models for Disease Prediction | arXiv preprint arXiv:2512.01210 | 2025 |  |  |

### Content Generation and Clinical Summarization 

#### Clinical Workflow Automation and Summarization

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Integrating Fine-Tuning and Retrieval-Augmented Generation for Healthcare AI Systems: A Scoping Review | Bioengineering | 2026 |  |  |
| Contextual: Improving clinical text summarization in llms with context-preserving token filtering and knowledge graphs | arXiv preprint arXiv:2504.16394 | 2025 |  |  |
| MedSumGraph: enhancing GraphRAG for medical QA with summarization and optimized prompts | Artificial Intelligence in Medicine | 2025 | [Paper](https://www.sciencedirect.com/science/article/pii/S0933365725002465) |  |
| EagleCare: Augmenting ICU Monitoring with LLMs and Knowledge Graph Reasoning | 2025 IEEE International Conference on Knowledge Graph (ICKG) | 2025 |  |  |

#### Patient-Centered Educational Content Generation

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Development and Evaluation of a Retrieval-Augmented Generation Chatbot for Orthopedic and Trauma Surgery Patient Education: Mixed-Methods Study | JMIR AI | 2025 |  |  |
| Knowledge grounded medical dialogue generation using augmented graphs | Scientific Reports | 2023 |  |  |
| MedTutor: A Retrieval-Augmented LLM System for Case-Based Medical Education | Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing: System Demonstrations | 2025 | [Paper](https://doi.org/10.18653/v1/2025.emnlp-demos.24) |  |

#### Hypothesis Generation for Biological Discovery

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| RAG-GNN: Integrating Retrieved Knowledge with Graph Neural Networks for Precision Medicine | arXiv preprint arXiv:2602.00586 | 2026 | [Paper](https://arxiv.org/abs/2602.00586) | [Github](https://github.com/HasiHays/RAG-GNN) |
| Biomedical Hypothesis Explainability with Graph-Based Context Retrieval | arXiv preprint arXiv:2511.05498 | 2025 |  |  |
| GALAX: Graph-Augmented Language Model for Explainable Reinforcement-Guided Subgraph Reasoning in Precision Medicine | arXiv preprint arXiv:2509.20935 | 2025 |  |  |
| Research hypothesis generation over scientific knowledge graphs | Knowledge-Based Systems | 2025 |  |  |
| GraPPI: a retrieve-divide-solve GraphRAG framework for large-scale protein-protein interaction exploration | Findings of the Association for Computational Linguistics: NAACL 2025 | 2025 | [Paper](https://doi.org/10.18653/v1/2025.findings-naacl.201) |  |
| DrugRAG: Enhancing Pharmacy LLM Performance Through A Novel Retrieval-Augmented Generation Pipeline | arXiv preprint arXiv:2512.14896 | 2025 |  |  |

---
## Open Challenges and Future Directions in MedKG-RAG
---

### Knowledge Integration and Reasoning

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| SNOMED-CT: The advanced terminology and coding system for eHealth | Studies in health technology and informatics | 2006 | [Paper](https://www.semanticscholar.org/paper/SNOMED-CT%3A-The-advanced-terminology-and-coding-for-Donnelly/3bfb0f5a463240c945f4a9ebf952d1eb42a79408) |  |
| Graph RAG for Healthcare Question Answering | 2025 International Conference on Recent Advances in Mathematics and Informatics (ICRAMI) | 2025 |  |  |
| HyKGE: A Hypothesis Knowledge Graph Enhanced RAG Framework for Accurate and Reliable Medical LLMs Responses | Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers) | 2025 | [Paper](https://doi.org/10.18653/v1/2025.acl-long.580) | [Github](https://github.com/Artessay/HyKGE) |
| DrugBank: a comprehensive resource for in silico drug discovery and exploration | Nucleic acids research | 2006 | [Paper](https://doi.org/10.1093/nar/gkj067) |  |
| Leveraging Medical Knowledge Graphs Into Large Language Models for Diagnosis Prediction: Design and Application Study | JMIR AI | 2025 | [Paper](http://dx.doi.org/10.2196/58670) |  |
| Graph-Augmented Retrieval for Digital Evidence-Based Medical Synthesis: A Proof-of-Concept Study on Topology-Aware Mechanistic Narrative Generation | medRxiv | 2026 |  |  |
| Co-MedGraphRAG: A Collaborative Large--Small Model Medical Question-Answering Framework Enhanced by Knowledge Graph Reasoning | Information | 2026 | [Paper](https://doi.org/10.3390/info17030247) |  |

### Scalability and Deployment

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| The scalable precision medicine open knowledge engine (SPOKE): a massive knowledge graph of biomedical information | Bioinformatics | 2023 | [Paper](https://academic.oup.com/bioinformatics/article/39/2/btad080/7033465) |  |
| Building a knowledge graph to enable precision medicine | Scientific Data | 2023 | [Paper](https://doi.org/10.1038/s41597-023-01960-3) |  |
| Biomedical knowledge graph-optimized prompt generation for large language models | arXiv preprint arXiv:2311.17330 | 2024 | [Paper](https://academic.oup.com/bioinformatics/article-abstract/40/9/btae560/7759620) | [Github](https://github.com/BaranziniLab/KG_RAG) |

### Evaluation and Trustworthiness

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Medical graph RAG: evidence-based medical large language model via graph retrieval-augmented generation | Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers) | 2025 | [Paper](https://doi.org/10.18653/v1/2025.acl-long.1381)   | [Github](https://github.com/ImprintLab/Medical-Graph-RAG) |
| Exposing Privacy Risks in Graph Retrieval-Augmented Generation | Findings of the Association for Computational Linguistics: ACL 2026 | 2026 | [Paper](https://doi.org/10.18653/v1/2026.findings-acl.899) |  |
| The future of digital health with federated learning | NPJ digital medicine | 2020 |  |  |
| Privacy protection in RAG: A novel method and evaluation framework | Information Processing & Management | 2026 |  |  |
| FUTURE-AI: international consensus guideline for trustworthy and deployable artificial intelligence in healthcare | bmj | 2025 |  |  |

---
## Appendix
---
### Medical Ontologies
#### Human Phenotype Ontology (HPO).

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| The Human Phenotype Ontology: a tool for annotating and analyzing human hereditary disease | The American Journal of Human Genetics | 2008 | [Paper](https://doi.org/10.1016/j.ajhg.2008.09.017) |  |
| Graph retrieval augmented large language models for facial phenotype associated rare genetic disease | NPJ Digital Medicine | 2025 | [Paper](https://www.nature.com/articles/s41746-025-01955-x) | [Github](https://github.com/zhelishisongjie/Facial-Phenotype-RAG) |
| Tripartite-GraphRAG via Plugin Ontologies | arXiv preprint arXiv:2504.19667 | 2025 |  |  |

#### Mondo Disease Ontology.

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Mondo: Integrating disease terminology across communities | Genetics | 2025 | [Paper](https://doi.org/10.1093/genetics/iyaf215) |  |
| Online Mendelian Inheritance in Man (OMIM), a knowledgebase of human genes and genetic disorders | Nucleic acids research | 2005 |  |  |
| Orphanet: a European database for rare diseases | Nederlands tijdschrift voor geneeskunde | 2008 |  |  |
| SNOMED-CT: The advanced terminology and coding system for eHealth | Studies in health technology and informatics | 2006 | [Paper](https://www.semanticscholar.org/paper/SNOMED-CT%3A-The-advanced-terminology-and-coding-for-Donnelly/3bfb0f5a463240c945f4a9ebf952d1eb42a79408) |  |

### Emerging Directions in Literature-Based KG Construction

#### Drug Labels and Prescribing Information.

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| medicX-KG: a knowledge graph for pharmacists’ drug information needs | Journal of Biomedical Semantics | 2025 |  |  |
| Real-time clinical analytics at scale: a platform built on large language models-powered knowledge graphs | JAMIA open | 2026 | [Paper](https://academic.oup.com/jamiaopen/article/9/1/ooaf167/8415655?guestAccessKey=) |  |
| MEDAKA: Construction of Biomedical Knowledge Graphs Using Large Language Models | arXiv preprint arXiv:2509.26128 | 2025 | [Paper](https://arxiv.org/abs/2509.26128) |  |

#### Clinical Guidelines and Textbooks.

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Medical graph RAG: evidence-based medical large language model via graph retrieval-augmented generation | Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers) | 2025 | [Paper](https://doi.org/10.18653/v1/2025.acl-long.1381) | |
| Retrieval-Augmented Large Language Model for Clinical Decision Support with a Medical Knowledge Graph | Electronics | 2026 | [Paper](https://doi.org/10.3390/electronics15030555) |  |
| Clinical Knowledge Graph Construction and Evaluation with Multi-LLMs via Retrieval-Augmented Generation | arXiv preprint arXiv:2601.01844 | 2026 | [Paper](https://arxiv.org/abs/2601.01844) |  |

### Emerging Directions in Literature-Based KG Construction
#### Cross-Document Extraction.

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| From patient consultations to graphs: leveraging LLMs for patient journey knowledge graph construction | 2025 IEEE Conference on Artificial Intelligence (CAI) | 2025 |  |  |
| CLINES: Clinical LLM-based Information Extraction and Structuring Agent | medRxiv | 2025 |  |  |
| Leveraging Knowledge Graph-Enhanced LLMs for Context-Aware Medical Consultation | Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing | 2025 | [Paper](https://doi.org/10.18653/v1/2025.emnlp-main.1549) |  |
| SPIDER: Contextualizing Biomedical Knowledge for Evidence-Grounded Scientific Reasoning | bioRxiv | 2026 |  |  |
| LLM-Integrated Representative Path Selection for Context-Aware Drug Repurposing on Biomedical Knowledge Graphs | NeurIPS 2025 2nd Workshop on Multi-modal Foundation Models and Large Language Models for Life Sciences |  |  |  |
| A retrieval-augmented knowledge mining method with deep thinking LLMs for biomedical research and clinical support | GigaScience | 2025 | [Paper](https://doi.org/10.1093/gigascience/giaf109) | [Github](https://github.com/yichun10/BioCDQA) |
| BioMedKG: multimodal contrastive representation learning in augmented BioMedical knowledge graphs | Frontiers in Systems Biology | 2025 | [Paper](https://www.frontiersin.org/journals/systems-biology/articles/10.3389/fsysb.2025.1651930/full) | [Github](https://github.com/HySonLab/BioMedKG) |

### Emerging Directions in EHR-Based KG Construction

#### Multi-center Clinical KGs.

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Large language model--driven knowledge graph construction in sepsis care using multicenter clinical databases: Development and Usability Study | Journal of Medical Internet Research | 2025 | [Paper](https://doi.org/10.2196/65537) |  |
| Construction of Personal Health Knowledge Graphs for Clinical Data Harmonization in Breast Cancer |  | 2026 | [Paper](https://www.nature.com/articles/s41523-026-01068-y) |  |

#### Temporal and Longitudinal KGs.

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Building a Temporal Knowledge Graph for Electronic Health Records | CEUR Workshop Proceedings | 2024 | [Paper](https://ceur-ws.org/Vol-3833/paper6.pdf) |  |
| Synergizing Multimodal Temporal Knowledge Graphs and Large Language Models for Social Relation Recognition | Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing | 2025 | [Paper](https://doi.org/10.18653/v1/2025.emnlp-main.224) |  |
| CTKGR: temporal knowledge graph enhanced prediction of in-hospital events for pneumonia patients using electronic health records | Journal of Biomedical Informatics | 2026 | [Paper](https://doi.org/10.1016/j.jbi.2026.105007) |  |

### Emerging Hybrid KG Paradigms

#### Multimodal and Precision Medicine Integration.

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Reasoning-Enhanced Healthcare Predictions with Knowledge Graph Community Retrieval | arXiv preprint arXiv:2410.04585 | 2025 | [Paper](https://arxiv.org/abs/2410.04585) |  |
| OncoRAG: Graph-Based Retrieval Enabling Clinical Phenotyping from Oncology Notes Using Local Mid-Size Language Models | medRxiv | 2026 | [Paper](https://doi.org/10.64898/2026.03.05.26347717) |  |

#### Large-Scale and Multi-System Integration.

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| MedRAG: Enhancing Retrieval-augmented Generation with Knowledge Graph-Elicited Reasoning for Healthcare Copilot | arXiv preprint arXiv:2502.04413 | 2025 | [Paper](https://arxiv.org/abs/2502.04413) |  |
| Medical graph RAG: evidence-based medical large language model via graph retrieval-augmented generation | Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers) | 2025 | [Paper](https://doi.org/10.18653/v1/2025.acl-long.1381)  | [Github](https://github.com/ImprintLab/Medical-Graph-RAG) |
| Co-MedGraphRAG: A Collaborative Large--Small Model Medical Question-Answering Framework Enhanced by Knowledge Graph Reasoning | Information | 2026 | [Paper](https://doi.org/10.3390/info17030247) |  |
| KRAGEN: a knowledge graph-enhanced RAG framework for biomedical problem solving using large language models | Bioinformatics | 2024 | [Paper](https://doi.org/10.1093/bioinformatics/btae353) |  |

### Comparative Analysis of Existing Literature

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Medical Reasoning with Large Language Models: A Survey and MR-Bench |  | 2026 |  |  |
| A Survey on Medical Large Language Models: Technology, Application, Trustworthiness, and Future Directions |  | 2024 |  |  |
| Retrieval augmented generation for large language models in healthcare: A systematic review | PLOS Digital Health | 2025 |  |  |
| Retrieval-Augmented Generation in Biomedicine: A Survey of Technologies, Datasets, and Clinical Applications | arXiv preprint arXiv:2505.01146 | 2025 |  |  |
| A review on knowledge graphs for healthcare: Resources, applications, and promises | Journal of Biomedical Informatics | 2025 |  |  |
| Retrieval-augmented generation (rag) in healthcare: A comprehensive review | AI | 2025 |  |  |

### Evaluation of MedKG-RAG Systems

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Benchmarking Retrieval-Augmented Generation for Medicine | Findings of the Association for Computational Linguistics: ACL 2024 | 2024 | [Paper](https://doi.org/10.18653/v1/2024.findings-acl.372) |  |
| The Geometry of Queries: Query-Based Innovations in Retrieval-Augmented Generation for Healthcare QA | Proceedings of the 10th Machine Learning for Healthcare Conference | 2025 | [Paper](https://proceedings.mlr.press/v298/yang25a.html) |  |
| Evaluation Methods for Inference-Time Retrieval-Augmented and Graph Retrieval-Augmented Large Language Models in Health Care: Scoping Review | J Med Internet Res | 2026 |  |  |
| Assessing automated fact-checking for medical LLM responses with knowledge graphs | Proceedings of the Fortieth AAAI Conference on Artificial Intelligence and Thirty-Eighth Conference on Innovative Applications of Artificial Intelligence and Sixteenth Symposium on Educational Advances in Artificial Intelligence | 2026 | [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/41317) | [Github](https://github.com/COLA-Laboratory/FAITH) |

#### Where to Evaluate: Evaluation Settings

| Title | Venue | Year | Paper Link | GitHub Project |
| :--- | :--- | :--- | :--- | :--- |
| Evaluation Methods for Inference-Time Retrieval-Augmented and Graph Retrieval-Augmented Large Language Models in Health Care: Scoping Review | J Med Internet Res | 2026 |  |  |

If you find our paper and repository helpful, please cite:

```bibtex
@article{your2025medkgrag,
  title={From Triples to Treatments: A Comprehensive Survey and Taxonomy of Knowledge Graph Retrieval-Augmented Generation in Medicine},
  author={A. Zobeiri & E. Moutabi et al.},
  journal={Information Fusion},
  year={2026}
}
```
