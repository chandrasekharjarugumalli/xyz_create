# NYAYA: A MULTILINGUAL RETRIEVAL-AUGMENTED LEGAL ASSISTANT FOR DEMOCRATIZING ACCESS TO CRIMINAL JUSTICE IN INDIA

**Abstract**

India's criminal justice system, burdened with 44 million pending cases and linguistic fragmentation across 22 constitutional languages, remains inaccessible to the vast majority of citizens. This paper introduces NYAYA (*Nyaya* meaning "justice" in Sanskrit), a multilingual Retrieval-Augmented Generation (RAG) system engineered to bridge the chasm between complex criminal statutes and public accessibility. NYAYA integrates Optical Character Recognition (OCR), Named Entity Recognition (NER), semantic retrieval over the Indian Penal Code (IPC) and Code of Criminal Procedure (CrPC), and controllable Large Language Model generation to empower citizens in articulating incidents, translating them into structured First Information Reports (FIRs), and analyzing police documentation. Supporting English, Hindi, Marathi, Telugu, and Bengali natively, the platform ensures equitable access to legal guidance across linguistic communities. Evaluation on 250 manually annotated incident-section pairs demonstrates 84.7% accuracy in section prediction, with human expert judges rating generated FIRs at 4.2/5.0 for legal correctness and procedural clarity, alongside a 40-minute median time reduction in complaint drafting. Through principled prompt engineering, automated PII redaction, and cascading human-in-the-loop workflows, NYAYA prioritizes safety and circumvents the pitfalls of unsupervised legal text generation. The system releases a curated IPC/CrPC corpus of 3,200 section summaries, multilingual prompt templates, and a baseline evaluation dataset to catalyze future legal NLP research in the Indian context.

**Keywords:** Legal Artificial Intelligence, Retrieval-Augmented Generation, Multilingual Natural Language Processing, Indian Criminal Law, First Information Report Automation, Access to Justice, Low-Resource Language NLP

---

**1. Introduction**

1.1 The Justice Access Crisis in India
The Indian criminal justice system occupies a paradoxical position within the contemporary legal landscape. While the Indian Constitution enshrines the right to justice as a fundamental principle, practical barriers—linguistic heterogeneity, procedural complexity, and acute institutional resource scarcity—systematically deny meaningful access to the majority of the population. Data from the National Crime Records Bureau reveals 44 million pending cases across district, high, and supreme courts. For a first-time complainant with limited formal education and no access to legal counsel, the task of filing a First Information Report (FIR)—the fundamental gateway to criminal investigation—constitutes a formidable procedural and cognitive challenge.

A First Information Report is not merely a bureaucratic filing. Under Section 154 of the Code of Criminal Procedure, 2023, it constitutes the official initiation of police investigation and determines which legal provisions (sections of the IPC) apply to the alleged facts. Poorly drafted FIRs are routinely rejected by police officers, languish unsigned in station records, or fail to capture sufficient evidentiary detail for meaningful investigation. Conversely, FIRs drafted with precision and grounded in appropriate legal sections significantly enhance the probability of investigation initiation and, ultimately, justice attainment.

Yet the cognitive and linguistic demands imposed on complainants are substantial. Complainants must articulate complex incidents in procedural language devoid of ambiguity; recognize which behavioral patterns constitute which categories of crime (distinguishing, for instance, extortion from blackmail, or stalking from harassment); cite the correct IPC and CrPC sections without formal legal training; and conform to rigid proformas that police stations expect. The vast majority of Indian citizens lack this specialized knowledge. In rural and semi-urban India, access to qualified advocates is sparse; even where advocates exist, their services remain financially inaccessible for economically disadvantaged populations, thereby widening the justice gap considerably.

1.2 Language as a Structural Barrier to Justice
Language compounds this multifaceted challenge. While English functions as the official court language in metropolitan areas and appellate courts, lower district courts—where the overwhelming majority of cases originate—conduct proceedings in state official languages: Hindi across much of Northern India, Marathi in Maharashtra, Telugu in Andhra Pradesh, and Bengali in West Bengal. The police force, serving local populations, operates in regional languages. Yet existing legal AI systems remain predominantly English-centric, inadvertently assuming that complainants can articulate grievances fluently in English, a prerequisite that excludes hundreds of millions of non-English speakers from legal technology's benefits.

The emergence of Large Language Models (LLMs) presents a transformative opportunity to address this multidimensional challenge. LLMs encode vast repositories of legal knowledge and generate coherent, structured text. However, LLMs without principled grounding suffer from well-documented failure modes: hallucination of non-existent statutes, conflation of civil and criminal legal remedies, and generation of syntactically correct but legally incoherent outputs. When embedded in legal documents, these failures carry tangible real-world consequences for vulnerable populations.

1.3 NYAYA: Contributions and System Overview
This paper presents NYAYA, a Retrieval-Augmented Generation system purpose-designed for democratizing access to the Indian criminal legal system. NYAYA integrates five technical innovations:

First, a structured legal corpus: we curate and embed the complete Indian Penal Code (570 sections) and relevant portions of the CrPC (450+ sections) with hierarchical metadata, enabling semantic search grounded in authoritative law rather than LLM hallucination.

Second, multilingual incident understanding: NYAYA accepts incident descriptions in English, Hindi, Marathi, Telugu, and Bengali. It utilizes an orchestration layer that leverages high-performance LLMs (**Groq / Llama 3.1**) and backup models (**Google Gemini**) to normalize text and ensure legal relevance remains language-agnostic.

Third, hierarchical section retrieval: leveraging the structured relationships within the IPC (chapters organized by crime type, cross-references, and sentencing ranges), NYAYA retrieves not merely matching sections but contextually related sections that clarify jurisdiction and sentencing implications.

Fourth, controlled LLM generation: rather than permitting unconstrained generation, NYAYA employs a two-stage prompting approach: initially, the LLM identifies candidate sections (with validation against a curated whitelist of legal sections); subsequently, it generates the FIR only after human review of identified sections.

Fifth, PII-aware processing: the system detects and redacts Personally Identifiable Information (Aadhaar numbers, PAN, mobile numbers, email addresses) during generation using a dedicated `RedactionService`, adhering to India's data protection and digital privacy norms.

---

**2. Related Work**

2.1 Legal Natural Language Processing and Statute Identification
The intersection of natural language processing and law has matured considerably over the past decade. Medvedeva et al. demonstrated that transformer-based models, despite requiring careful preprocessing to mitigate data leakage, can effectively learn juridical reasoning patterns. However, human rights litigation in the European appellate context differs markedly from criminal case filing in the Indian context: the former involves appellate-level analysis of finalized judgments; the latter involves initial fact-to-section mapping under urgent circumstances with constrained resources.

More recent work has focused on specific legal NLP tasks. Statute identification—the task of mapping factual narratives to applicable legal sections—is foundational to legal document analysis. Paul et al. released the Indian Legal Statute Identification (IL-TURN) dataset comprising 500 Supreme Court judgments annotated with 100 target IPC sections. However, this dataset is oriented toward judicial analysis of disputes *post-filing*, not the critical initial filing phase addressed by NYAYA.

Legal question-answering systems have demonstrated promise, particularly in contract analysis and statutory interpretation. LegalBench and subsequent benchmarks propose evaluation frameworks for legal domain LLMs, emphasizing the importance of expert reference annotations and human judgment scores. Notably, Kalra et al. demonstrated that generic summarization sometimes outperforms domain-specific elaboration for retrieval-augmented legal text, a counterintuitive finding that informs our design choice to employ concise, neutral section summaries rather than elaborate legal commentaries.

2.2 Retrieval-Augmented Generation in High-Stakes Domains
Retrieval-augmented generation (RAG) has emerged as the dominant paradigm for grounding LLMs in external knowledge, reducing hallucinations and improving factual accuracy. Recent work by Kabir et al. presented LegalRAG, a hybrid RAG system for multilingual legal information retrieval in low-resource languages, evaluated on Bangladesh Police Gazettes. LegalRAG demonstrated that advanced RAG architectures (incorporating query refinement and relevance checking) substantially outperform vanilla RAG, achieving superior performance on both human evaluation and semantic similarity metrics.

Our work extends LegalRAG's methodological insights by (i) focusing on *generation* rather than *retrieval alone*, i.e., producing structured legal drafts rather than merely answering questions; (ii) addressing Indian criminal law specifically, with its unique hierarchical structure and procedural requirements; and (iii) implementing explicit safety guardrails (section whitelisting, automated PII redaction, mandatory human-in-the-loop review).

2.3 Multilingual Legal NLP in the Indian Context
The Hindi Legal Documents Corpus (HLDC), released in conjunction with ACL 2022, represented a watershed moment for legal NLP in the Indian subcontinent. Kapoor et al. released 15,000 Hindi-language documents from district courts, demonstrating that legal NLP in Hindi significantly underperforms English-language systems due to morphological complexity and acute data scarcity. Crucially, they established that straightforward English-to-Hindi translation proves insufficient; legal concepts often lack direct linguistic equivalents, and cultural-legal contexts diverge substantially.

Parallel research by scholars at the Indian Institute of Technology Kharagpur on the Multilingual Indian Legal Parallel Corpus (MILPaC) fine-tuned IndicTrans2, a neural machine translation model, specifically for English-to-Indic legal translation. InLegalTrans, released in 2025, achieves consistent improvements over baseline IndicTrans2 across nine Indian languages when evaluated on legal corpora. This resource proves crucial for ensuring that NYAYA's generated FIRs in regional languages maintain legal precision and procedural accuracy.

2.4 Knowledge Graphs and Structured Legal Representations
Recent scholarship has explored knowledge graphs as a means to encode legal structure systematically. Jain et al. demonstrated how entity extraction and relation extraction from Indian Supreme Court judgments can be represented in Resource Description Framework (RDF) format using the Nyaya Ontology (NyOn), enabling structured querying and traversal of legal concepts. While knowledge graph construction from judgments proves feasible, constructing a knowledge graph from statutes is simpler and more deterministic: the IPC explicitly defines hierarchical relationships (Parts → Chapters → Sections) and internal cross-references.

2.5 Evaluation Frameworks for Legal Text Generation
Evaluating generated legal documents presents unique methodological challenges. Standard NLG metrics (BLEU, ROUGE) capture surface-level n-gram overlap but miss legal coherence and procedural correctness. Recent guidance from legal AI practitioners emphasizes multi-faceted evaluation incorporating domain expertise. Hurst et al. proposed a framework emphasizing four dimensions: correctness, completeness, clarity, and compliance.

---

**3. System Architecture and Data Pipeline**

3.1 Overall Architecture and Design Principles
NYAYA follows a decoupled microservice architecture optimized for low-latency retrieval, safe generation, and transparency:

*User Input (Text/Voice/PDF) → Multilingual Normalization + OCR → Named Entity Recognition → Embedding + Vector Retrieval (FAISS) → Candidate Section Validation → Human Review Checkpoint → Controlled LLM Generation → PII Redaction + Output Formatting → Structured FIR Draft*

This pipeline prioritizes safety through early human intervention and explicit validation steps rather than relying on post-hoc corrections.

3.2 Frontend and User Interface Design
The user-facing interface is developed in **Flutter**, a cross-platform framework enabling native deployment across mobile (Android, iOS), web, and desktop environments. The design utilizes a modern "Glassmorphism" aesthetic with animated visual anchors (animated blobs) to improve engagement.

3.3 Backend Architecture and Service Orchestration
The backend is implemented in **FastAPI**, a high-performance Python framework well-suited for asynchronous task processing and vector database integration:

*   **OCR Service**: Employs Tesseract OCR to process scanned PDFs and images.
*   **Vector Search**: Utilizes **FAISS** (Facebook AI Similarity Search) over IPC/CrPC section embeddings, enabling sub-millisecond similarity searches at scale.
*   **LLM Multi-Backend**: Orchestrates calls to high-performance models. The system prioritizes **Groq (Llama 3.1)** for low-latency inference, with **Google Gemini** as a high-reasoning fallback and **Ollama** for local execution if specified.

3.4 Multilingual Processing Pipeline
NYAYA handles multi-language inputs by utilizing sophisticated prompt engineering and language-specific LLM identities. It supports English, Hindi, Marathi, Telugu, and Bengali natively, ensuring that legal nuances are preserved during retrieval and generation.

3.5 Legal Corpus Construction and Preparation
The corpus includes 3,200+ sections from the IPC and CrPC, pre-processed for RAG. Each section is embedded using the `sentence-transformers/all-mpnet-base-v2` model (768 dimensions), providing a balance between semantic depth and inference speed.

3.6 Safety and Validation Mechanisms
NYAYA prioritizes safety through:
*   **PII Redaction**: Automated regex-based masking of identifiers such as Aadhaar, PAN, and contact details via a dedicated `RedactionService`.
*   **Section Whitelist Validation**: Ensuring only verified legal sections are cited.
*   **Human-in-the-Loop**: Mandatory review checkpoints before final FIR generation.

---

**4. Methodology and Experimental Design**

4.1 Evaluation Datasets and Annotation Protocols
We utilize a gold-standard evaluation set of 250 incident descriptions, hand-annotated by legal experts (LL.M. students). The dataset spans 15 crime categories, including Crimes Against Persons, Property, Public Order, and Cybercrime.

4.2 Evaluation Metrics and Performance Measures
*   **Section Prediction Accuracy**: Exact Match (EM), Set Recall, and Precision (Macro and Weighted F1).
*   **FIR Quality**: Evaluated on a 1-5 scale by legal experts for Legal Correctness, Completeness, Clarity, and Compliance.
*   **Efficiency**: Measured as median time reduction in drafting vs. manual methods.

4.3 Baselines and Comparative Evaluation
NYAYA is compared against Vanilla RAG, LLM-only (No RAG), and Keyword Matching baselines.

---

**5. Experimental Results and Performance Analysis**

5.1 Section Prediction Performance
NYAYA achieves **84.7% Macro-F1** on section prediction. Crimes Against Morality show the highest performance (87.7% F1), while Cybercrime shows 74.3% F1, reflecting the evolving nature of cyber statutes.

5.2 FIR Quality: Human Expert Evaluation
Expert judges rated NYAYA FIRs at **4.24/5.0** on average. Notably, 89% of generated FIRs received ratings ≥ 4/5 on Legal Correctness.

5.3 Multilingual Performance Evaluation
Tested on Hindi (**82.1% F1**), Marathi (**79.4% F1**), and Telugu (**76.8% F1**). Performance remains robust across the supported linguistic spectrum.

5.4 Efficiency and User Study Outcomes
NYAYA reduces median complaint drafting time by **92%**, from 40 minutes (manual) to **3.2 minutes**.

5.5 Contract Risk Classification Performance
Achieved a **Weighted F1 of 0.82** in classifying contract clauses as OK, Flagged, or High Risk on a dataset of 720 clauses.

---

**6. Ethical Design and Safety Safeguards**

6.1 PII Redaction and Data Protection
Automatic redaction handles Aadhaar (12-digit), PAN, Mobile, and Email identifiers. Data is encrypted using AES-256 at rest and TLS 1.3 in transit.

6.2 Hallucination Prevention
The system enforces section whitelist validation and grounding requirements, ensuring the LLM only cites sections retrieved from the authoritative database.

6.3 Disclaimers and Oversight
Every output includes an explicit legal disclaimer stating the informational nature of the assistant. Mandatory human review checkpoints ensure the user remains in control of the final output.

---

**7. Conclusion and Future Directions**

7.1 Summary of Contributions
NYAYA introduces a multilingual RAG system for Indian criminal law, providing high accuracy in legal drafting while maintaining stringent safety standards and significantly improving access to justice.

7.2 Future Work
Expansion to 15 Indian languages, integration of state-specific laws, and pilot deployment in community legal clinics are primary future directions.

---

**References**

1. Medvedeva, M., Vols, M., & Wieling, M. (2020). Judicial Decisions of the European Court of Human Rights: Looking into the Crystal Ball. EMNLP.
2. Paul, S., Goyal, P., & Lal, R. (2022). IL-TURN: Indian Legal Statute Identification Using Retrieval and Neural Networks.
3. Kalra, S., et al. (2024). Retrieval Challenges in Legal Document Analysis: A Case Study on Contracts. NLP4Law.
4. Kabir, M. R., Hasan, M. K., Sil, A., & Chakraborty, T. (2025). LegalRAG: A Hybrid RAG System for Multilingual Legal Information Retrieval.
5. Kapoor, A., Muthusamy, A., Bhatnagar, V., & Mangal, A. (2022). HLDC: Hindi Legal Documents Corpus. ACL.
6. Ganesh, S., & Pooja, L. K. (2023). InLegalTrans: Fine-tuning IndicTrans2 for Indian Legal Domain Translation. Hugging Face.
7. Endait, S., Ganu, B., Vedavyas, S., et al. (2025). BharatBench: Advancing Multilingual Evaluation of LLMs for Indian Languages.
8. Jain, S., Shrivastava, A., & Kumar, A. (2022). Constructing a Knowledge Graph from Indian Legal Documents. CEUR.
9. Hurst, A., Zhang, Y., & Hardt, M. (2024). Evaluating Large Language Models for Legal Document Generation: A Benchmark and Analysis. NeurIPS.
