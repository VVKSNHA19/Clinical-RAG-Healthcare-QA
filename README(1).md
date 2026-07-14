# Synthetic Clinical RAG Question-Answering Dataset

**Research topic:** Retrieval-Augmented Generation for Evidence-Based Clinical Question Answering using Medical Guidelines and Synthetic Patient Queries

## Files
- `synthetic_clinical_rag_qa_1000.csv`: 1,000 fully synthetic records.

## Purpose
This dataset is designed for academic experimentation with:
- semantic search and dense retrieval
- vector databases such as FAISS or ChromaDB
- retrieval-augmented generation
- answer faithfulness and retrieval evaluation
- prompt engineering for healthcare question answering

## Important note
The records are artificially generated and do not contain real patient information. Guideline passages and answers are synthetic summaries, not verbatim clinical recommendations. The dataset must not be used for diagnosis, treatment, or real-world clinical decision-making.

## Suggested target variables and evaluation
- Retrieval: Precision@k, Recall@k, MRR, nDCG
- Generation: ROUGE-L, BERTScore, faithfulness, answer relevance
- Safety: red-flag recall and unsupported-claim rate

## Main columns
`query_id`, `patient_age`, `gender`, `medical_specialty`, `clinical_condition`,
`patient_question`, `symptom_keywords`, `query_type`, `guideline_source`,
`guideline_section`, `retrieved_passage`, `gold_answer`, `retrieval_top_k`,
`synthetic_retrieval_score`, `difficulty`, `language`, `safety_label`
