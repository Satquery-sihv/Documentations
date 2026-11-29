# SatQuery: Capstone Research Analysis & Review

**Project:** SatQuery - Natural Language Querying of Satellite Imagery  
**Date:** 2026-11-03  
**Author:** Research Analysis  
**Status:** Research Gap Analysis & Opportunity Mapping

---

## 1. INTRODUCTION & MOTIVATION

### Project Context
SatQuery is a capstone project focused on enabling natural language queries over satellite imagery (specifically Sentinel-2 data). The project aims to bridge the gap between complex remote sensing analysis and accessible natural language interfaces.

### Research Foundation
This analysis examines two seminal papers in remote sensing vision-language models:
- **Paper [4]:** RSVQa - Visual Question Answering for Remote Sensing (2020)
- **Paper [10]:** RSGPT - A Remote Sensing Vision Language Model and Benchmark (2024)

---

## 2. PAPER SUMMARIES & CONTRIBUTIONS

### 2.1 Paper [4]: RSVQa - Visual Question Answering for Remote Sensing

#### Overview
- **Authors:** S. Lobry, D. Marcos, J. Murray, D. Tuia
- **Year:** 2020
- **Venue:** IEEE Transactions on Geoscience and Remote Sensing, vol. 58, pp. 8555-8566

#### Key Contributions
1. **Dataset Introduction:** RSVQA Low Resolution dataset with ~450K question-answer pairs
2. **Task Formalization:** Defined VQA task for remote sensing with structured question types
3. **Baseline Methods:** CNN+LSTM+Attention architecture for image-question reasoning
4. **Benchmark Establishment:** Metrics and evaluation protocols for RS-VQA task

#### Technical Approach
- **Visual Encoder:** CNN features (VGG/ResNet) + spatial attention
- **Question Encoder:** LSTM over tokenized questions
- **Fusion:** Bilinear pooling for image-question alignment
- **Question Types:** Color, Count, Presence, Comparison
- **Data:** Sentinel-2 imagery (13 bands) with synthetic question generation

#### Strengths
✅ First large-scale RS-VQA dataset  
✅ Established benchmark for community  
✅ Attention mechanisms for interpretability  
✅ Multi-band satellite data utilization  

#### Limitations
❌ **Synthetic Questions:** Auto-generated questions lack semantic diversity  
❌ **Single Timestamp:** No temporal analysis; static image snapshots only  
❌ **Limited Architecture:** CNN+LSTM outdated vs. modern transformers  
❌ **Coarse Spatial Reasoning:** Attention on pooled features, not pixel-level  
❌ **Band Handling:** 13 bands treated uniformly; no spectral hierarchy  

---

### 2.2 Paper [10]: RSGPT - A Remote Sensing Vision Language Model

#### Overview
- **Authors:** Y. He, L. Yuan, C. Wen, X. Liu, Y. Liu
- **Year:** 2024
- **Venue:** ISPRS Journal of Photogrammetry and Remote Sensing, vol. 232, pp. 276-289

#### Key Contributions
1. **Unified Framework:** Single model for VQA, captioning, classification, retrieval
2. **Modern Architecture:** ViT-based encoder + LLM decoder (instruction-tuned)
3. **Benchmark Dataset:** Comprehensive RSGPT benchmark across multiple RS tasks
4. **Transfer Learning:** Strong zero-shot and few-shot performance on diverse domains

#### Technical Approach
- **Visual Encoder:** Pretrained Vision Transformer (ViT-B/16 or larger)
- **Alignment:** Linear projection or Q-Former bridging vision-language spaces
- **Language Decoder:** Large Language Model (GPT-style autoregressive generation)
- **Training:** Instruction-tuning on mixed RS tasks
- **Inference:** Token generation for open-ended answers (captions, descriptions)

#### Strengths
✅ Task-agnostic architecture  
✅ Leverages massive pretraining  
✅ Open-ended generation capabilities  
✅ Strong generalization across domains  
✅ SOTA performance on established benchmarks  

#### Limitations
❌ **Hallucination Issues:** LLM generates plausible-sounding false spatial/spectral facts  
❌ **Coarse Spatial Grounding:** ViT patches (~16x16 pixels) lose fine detail  
❌ **RGB-Centric Pretraining:** Struggles with multispectral (>3 bands) data  
❌ **No Temporal Modeling:** Cannot handle time-series or change detection  
❌ **Limited Domain Adaptation:** Weak on data-scarce domains (SAR, thermal, hyperspectral)  
❌ **Categorical Focus:** Evaluations mostly for discrete outputs; poor on numerical/regression tasks  
❌ **No Uncertainty Quantification:** No confidence scores or "unknown" responses  

---

## 3. COMPARATIVE ANALYSIS

| Aspect | RSVQa (2020) | RSGPT (2024) |
|--------|------------|------------|
| **Architecture** | CNN + LSTM + Attention | ViT + LLM Decoder |
| **Model Scale** | ~10M parameters | Billions (LLM backbone) |
| **Task Coverage** | VQA only | VQA + Captioning + Classification + Retrieval |
| **Temporal Capability** | ❌ None | ❌ None |
| **Spectral Awareness** | Limited | Poor (RGB-biased pretraining) |
| **Spatial Resolution** | Varies (10-60m) | Patch-level tokenization |
| **Hallucination Handling** | N/A (closed-set) | ❌ Not addressed |
| **Explainability** | Soft attention maps | Limited |
| **Zero-Shot Transfer** | N/A | ✅ Strong |
| **Numerical Output Support** | ❌ Minimal | ❌ None |

---

## 4. IDENTIFIED RESEARCH GAPS

### Gap 1: Temporal & Multi-Date Analysis Completely Absent

**Problem:** Both papers analyze single images independently. No architecture for time-series reasoning.

**Missing Capabilities:**
- Change detection queries: "What changed between June and September?"
- Trend analysis: "Is vegetation increasing over this area?"
- Phenological queries: "When did crops ripen?"
- Disaster monitoring: "Has the flood extent changed since yesterday?"

**Impact:** Limits applicability to agriculture, disaster response, urban monitoring (all temporal domains).

---

### Gap 2: Spectral Intelligence Underutilized

**Problem:** Pretrained ViTs assume RGB (3 channels); Sentinel-2 has 13 spectral bands.

**Technical Issues:**
- No band importance weighting or spectral hierarchy learning
- SAR (synthetic aperture radar) and hyperspectral completely unsupported
- Spectral indices (NDVI, NDWI, SWIR) not explicitly incorporated
- Band-specific attention mechanisms absent

**Example:** Query "Show me all vegetated areas" needs NIR band; RGB-only models miss this semantic.

---

### Gap 3: Hallucination & Grounding Problems

**Problem:** RSGPT generates confident false answers without spatial grounding or uncertainty.

**Examples of Failure Modes:**
- Image resolution too coarse for query: "How many trees?" → model guesses "47" instead of "cannot determine"
- Spectral confusion: Identifies water bodies in thermal imagery (spectral incompatibility)
- Object hallucination: Describes features that don't exist in image

**Missing Elements:**
- Confidence scores or uncertainty quantification
- Spatial grounding (pointing to supporting regions in image)
- Resolution-awareness ("This query requires X meter resolution; input is Y meter")
- Fact-checking against image statistics

---

### Gap 4: Fine-Grained Spatial Reasoning Insufficient

**Problem:** ViT patch tokens (~16x16 pixels at Sentinel-2 10m = 160m x 160m) too coarse for small objects.

**Limitations:**
- Small buildings/roads lost in patch aggregation
- No hierarchical reasoning (pixel → object → region → scene)
- Attention heatmaps don't align with query semantics
- Object localization absent (cannot point to "the barn" in image)

**Requirement:** Pixel-level or object-level grounding for precision agriculture, urban planning use cases.

---

### Gap 5: Synthetic vs. Real-World Question Distribution Mismatch

**Problem:** RSVQa uses auto-generated questions; RSGPT unclear on real-world performance.

**Data Issues:**
- Synthetic questions lack natural language diversity
- Missing domain expert query patterns:
  - **Agronomist:** "What's the NDVI trend for field B3?"
  - **Urban Planner:** "Which areas exceed impervious surface threshold?"
  - **Disaster Response:** "Are roads passable in this flood zone?"
- No evaluation on these real-world distributions

---

### Gap 6: Numerical & Continuous Output Support Weak

**Problem:** Both papers focus on discrete answers (counts, classes); miss regression tasks.

**Missing Evaluation:**
- NDVI values (0.0-1.0 continuous)
- Area calculations in km²
- Temperature predictions
- Percentages of land cover types

**Example:** Query "What percentage is water?" requires regression model; VQA models fail.

---

## 5. CRITICAL OBSERVATION: THE TEMPORAL VOID

### Key Insight
**Neither paper addresses temporal analysis—the defining characteristic of satellite data.**

While general vision-language models are improving rapidly, remote sensing has a unique constraint: **time dimension is often more important than spatial resolution for understanding Earth.**

Examples:
- Change detection (flood extent)
- Crop lifecycle monitoring
- Urban sprawl tracking
- Disaster assessment (before/after)

SatQuery's competitive advantage lies in **temporal-aware vision-language modeling**.

---

## 6. PROPOSED CONTRIBUTIONS FOR SATQUERY

### 6.1 Temporal Vision-Language Architecture

**Innovation:** Extend RSGPT with explicit time-series encoding.

**Design:**
```
Multi-Temporal Encoder:
├── Per-image ViT encoder (for t₁, t₂, ..., tₙ)
├── Temporal Transformer (cross-attention across timestamps)
└── Semantic difference extraction (change detection)

Language Decoder:
└── Condition generation on temporal context
```

**Capabilities:**
- "Between June and September, did vegetation increase?" → Yes/No + confidence + change map
- "Show temporal trend of water extent" → Time-series visualization
- "When will this field be ready for harvest?" → Date prediction

---

### 6.2 Spectral-Aware Vision Encoding

**Innovation:** Custom ViT for multispectral data with band-specific processing.

**Design:**
```
Spectral Processor:
├── Compute spectral indices (NDVI, NDWI, SWIR-based) on-the-fly
├── Learn band importance weights via attention
└── Multi-head attention per spectral domain (visible, NIR, SWIR)

Fused Embedding:
└── Combine patch-level RGB + spectral indices
```

**Capabilities:**
- Effective use of all 13 Sentinel-2 bands
- Support for SAR and thermal imagery via domain adapters
- Spectral-semantic understanding ("Show me healthy vegetation" → NIR-aware)

---

### 6.3 Grounded & Explainable Answers

**Innovation:** Spatial grounding + confidence quantification.

**Design:**
```
Answer Generation:
├── Text answer (from LLM)
├── Spatial attention map (region supporting answer)
└── Confidence score (0-100%) + uncertainty bounds

Grounding Module:
├── Pixel-level or object-level localization
└── Resolution-aware constraints
```

**Capabilities:**
- "There are 3 buildings" → highlighted regions + confidence "87%"
- "Cannot determine; requires sub-10m resolution" → explicit refusal
- Explainability for domain experts and regulators

---

### 6.4 Hierarchical Spatial Reasoning

**Innovation:** Multi-scale processing from pixel to scene level.

**Design:**
```
Multi-Scale Tokens:
├── Patch-level tokens (fine detail)
├── Region-level tokens (medium context)
├── Scene-level token (global context)

Cross-Scale Attention:
└── Question-adaptive aggregation across scales
```

**Capabilities:**
- "Count trees in this forest" → pixel-scale (small objects)
- "Is this region urbanized?" → scene-scale (large patterns)
- Hierarchical reasoning for complex queries

---

### 6.5 Real-World Query Dataset & Evaluation

**Innovation:** Domain-expert-driven evaluation replacing synthetic questions.

**Approach:**
1. Collect queries from agronomists, urban planners, disaster responders
2. Create domain-specific benchmarks with natural distributions
3. Evaluate on continuous metrics (RMSE, correlation) not just accuracy
4. Include "impossible to answer" queries to test refusal capability

**Datasets Needed:**
- **Agriculture:** Crop monitoring queries (phenology, stress detection)
- **Urban:** Land use classification, sprawl quantification
- **Disaster:** Flood extent, building damage assessment

---

### 6.6 Hallucination Mitigation for Remote Sensing

**Innovation:** Domain-specific constraint checking for satellite data.

**Design:**
```
Answer Verification:
├── Extract image statistics (NDVI range, water area %, etc.)
├── Fact-check LLM generation against statistics
├── Reject answers contradicting image properties

Resolution Filter:
└── Evaluate query feasibility at given resolution
    └── "Count buildings" at 100m resolution → refusal
```

**Techniques to Apply:**
- Confidence-based filtering (reject low-confidence answers)
- Spectral feasibility check (thermal query on optical image → reject)
- Scale mismatch detection (fine-grained query on coarse image → refusal)

---

## 7. COMPETITIVE POSITIONING

### How SatQuery Differentiates

| Feature | RSVQa | RSGPT | SatQuery (Proposed) |
|---------|-------|-------|------------------|
| Temporal Support | ❌ | ❌ | ✅ Multi-temporal |
| Spectral Optimization | ⚠️ | ❌ | ✅ 13-band aware |
| Spatial Grounding | ⚠️ | ❌ | ✅ Pixel/object level |
| Hallucination Mitigation | N/A | ❌ | ✅ Domain-aware verification |
| Real-World Queries | ❌ | ❌ | ✅ Domain expert focused |
| Numerical Output | ❌ | ❌ | ✅ Regression support |
| Explainability | ⚠️ | ❌ | ✅ Confidence + attention |

---

## 8. IMPLEMENTATION ROADMAP

### Phase 1: Foundation (Weeks 1-4)
- [ ] Baseline RSGPT implementation (paper [10] replication)
- [ ] RSVQA benchmark evaluation
- [ ] Identify performance bottlenecks

### Phase 2: Temporal Extension (Weeks 5-8)
- [ ] Implement temporal Transformer encoder
- [ ] Create multi-date training data
- [ ] Evaluate on change detection tasks

### Phase 3: Spectral Optimization (Weeks 9-12)
- [ ] Design spectral-aware ViT
- [ ] Implement band importance weighting
- [ ] Test on Sentinel-2 13-band data

### Phase 4: Grounding & Uncertainty (Weeks 13-16)
- [ ] Add spatial grounding module
- [ ] Implement confidence scoring
- [ ] Hallucination mitigation filters

### Phase 5: Evaluation & Refinement (Weeks 17-20)
- [ ] Domain expert query testing
- [ ] Real-world dataset creation
- [ ] Benchmark against baselines

---

## 9. EXPECTED CONTRIBUTIONS TO FIELD

1. **First temporal VLM for remote sensing:** Addresses time-series reasoning gap
2. **Spectral-aware architecture:** Effective use of multispectral data
3. **Grounded generation with confidence:** Explainability for critical applications
4. **Domain-expert evaluation protocol:** Real-world assessment methodology

---

## 10. RISKS & MITIGATION

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Computational cost (temporal encoding) | High | Use efficient Transformers (Linformer, Performer) |
| Limited temporal training data | High | Synthetic temporal pairs from time-series archives |
| Hallucination at scale | Medium | Start with constrained answers; expand gradually |
| Domain shift (different sensors/regions) | Medium | Multi-domain pretraining + domain adapters |

---

## 11. CONCLUSION

### Summary
RSVQa (2020) established the VQA task for remote sensing but lacks temporal modeling and modern architectures. RSGPT (2024) applies powerful vision-language models but inherits RGB-centric biases and hallucination issues.

### SatQuery's Opportunity
By explicitly addressing temporal analysis, spectral optimization, and hallucination mitigation, SatQuery can define the next generation of remote sensing question-answering systems—one that serves real-world applications in agriculture, urban planning, and disaster response.

### Key Differentiators
✅ **Temporal-aware** (unique in field)  
✅ **Spectral-intelligent** (13-band optimization)  
✅ **Grounded & explainable** (spatial attention + confidence)  
✅ **Real-world focused** (domain expert validation)  
✅ **Hallucination-resilient** (domain-aware verification)  

---

## 12. REFERENCES FOR FURTHER STUDY

### Core Papers
- [4] S. Lobry et al. "RSVQa: Visual Question Answering for Remote Sensing." IEEE TGRS, 2020.
- [10] Y. He et al. "RSGPT: A Remote Sensing Vision Language Model and Benchmark." ISPRS, 2024.

### Related Work (From Reference List)
- [3] P. Lewis et al. "Knowledge-Intensive NLP Tasks"
- [5] R. Xian et al. "Change Detection Meets Visual Question Answering"
- [6] K. Boulanger et al. "Grounding Large Language Models for Remote Sensing"
- [7] P. Liu et al. "Remote-CLIP: Vision-Language Dataset for Remote Sensing"
- [8] Z. Zhou et al. "SkyEyeGPT: Unified Remote Sensing Vision-Language Understanding"
- [12] Y. Lin et al. "Seeing Clearly without Training: Hallucination Mitigation in Multimodal LLMs"
- [13] Z. Zhou et al. "RSdalle: Domain-Inferred Hallucination Mitigation"

---

## APPENDIX: Detailed Gap Analysis Matrix

| Gap ID | Category | Severity | Affected Tasks | SatQuery Solution |
|--------|----------|----------|----------------|------------------|
| G1 | Temporal | **CRITICAL** | Change detection, Monitoring, Forecasting | Temporal Encoder |
| G2 | Spectral | **HIGH** | Agricultural, SAR, Hyperspectral | Spectral-Aware ViT |
| G3 | Hallucination | **HIGH** | All generative tasks | Constraint verification |
| G4 | Spatial | **MEDIUM** | Precision agriculture, Urban | Hierarchical reasoning |
| G5 | Data Distribution | **MEDIUM** | Real-world applicability | Expert query collection |
| G6 | Numerical | **MEDIUM** | Quantitative analysis | Regression support |

---

**Document Version:** 1.0  
**Date:** 2026-11-03  
**Status:** Complete  
**Recommendation:** Proceed with Phase 1 implementation based on this analysis.
