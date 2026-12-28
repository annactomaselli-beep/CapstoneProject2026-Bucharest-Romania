# Bucharest Place-Based Perspectives: LLM vs. Human Analysis

## Overview
This repository documents the data sources, preprocessing pipeline, folder structure, and evaluation outputs for a comparative study of **Bucharest** across multiple Large Language Models (LLMs) and human reference sources. Both **spatial signatures** (KDE maps of geocoded locations) and **semantic signatures** (cross-perspective and cross-source similarity matrices) were analyzed.

## Data Sources

### 1. LLM Configurations (18 configurations, 19,700 total tokens)
All LLM runs used the same prompt structure and input token budget constraints.

| LLM | Reasoning Effort | Temperature | Tokens |
| :--- | :--- | :--- | ---: |
| GPT-5.5 | none | 0.00 | 500 |
| GPT-5.5 | none | 0.50 | 500 |
| GPT-5.5 | none | 1.00 | 500 |
| GPT-5.5 | none | 1.50 | 500 |
| GPT-5.5 | low | – | 500 |
| GPT-5.5 | medium | – | 700 |
| Claude Opus 4.8 | low | – | 500 |
| Claude Opus 4.8 | medium | – | 700 |
| Gemini 3.5 Flash | minimal | – | 500 |
| Gemini 3.5 Flash | medium | – | 2,300 |
| Claude Opus 4.8 | xhigh | – | 2,000 |
| Gemini 3.5 Flash | low | – | 1,500 |
| Claude Opus 4.8 | high | – | 1,500 |
| GPT-5.5 | high | – | 1,500 |
| GPT-5.5 | xhigh | – | 2,000 |
| Gemini 3.5 Flash | high | – | 3,000 |
| Mistral Large 3 | – | – | 500 |
| Sonar Reasoning Pro | – | – | 500 |

### 2. Human Reference Sources
- **Reddit – *How's living in Bucharest, Romania***: https://www.reddit.com/r/howislivingthere/comments/1t5wtfv/hows_living_in_bucharest_romania/
- **Reddit – *How is it living in Romania, Bucharest***: https://www.reddit.com/r/howislivingthere/comments/1txfq88/how_is_it_living_in_romania_bucharest/
- **Wikipedia**: https://en.wikipedia.org/wiki/Bucharest
- **Wikivoyage**: https://en.wikivoyage.org/wiki/Bucharest
- **Wikitravel**: https://wikitravel.org/en/Bucharest
- **Family Travel Blog**: https://travelynnfamily.com/bucharest-with-kids/

## Methodology & Notes
- **Entity Extraction (spaCy):** Both **place names** and **named entities** were extracted using `spaCy`, followed by cleaning, normalization, and geocoding.
- **Spatial Signature (KDE Maps):** Kernel Density Estimation (KDE) maps visualize the spatial distribution of extracted and geocoded locations. For the human data KDE maps, **both Reddit sources were combined into a single map** to represent community/forum perspectives jointly.
- **Semantic Signature:** Pairwise comparisons were computed using **Jaccard Index** (set overlap) and **cosine similarity** across perspectives, model configurations, and human sources.

## Repository Structure

```text
.
├── README.md
├── data/
│   ├── llm/
│   │   ├── descriptions/                  # LLM descriptions with extracted place names & named entities
│   │   ├── place_names/                   # Cleaned & normalized place names per iteration, with coordinates
│   │   └── named_entities/                # Cleaned & normalized named entities per iteration
│   └── human/
│       ├── descriptions/                  # Human descriptions with extracted place names & named entities
│       ├── place_names/                   # Cleaned & normalized place names per source, with coordinates
│       └── named_entities/                # Cleaned & normalized named entities per source
└── results/
    ├── spatial_signature/
    │   ├── llm/                           # 112 KDE maps
    │   └── human/                         # n KDE maps (both Reddit threads combined in one map)
    └── semantic_signature/
        ├── llm/
        │   ├── cross_perspective_jaccard_index/        # 18 bar charts (1 per model configuration)
        │   ├── cross_perspective_cosine_similarity/    # 18 heatmaps (16x16, 1 per model configuration)
        │   └── cross_configuration_cosine_similarity/  # 16 heatmaps (18x18, 1 per perspective)
        ├── human/                                      # 2 matrices (place names & named entities)
        ├── llm_human/
        │   ├── jaccard_index/                          # 32 heatmaps
        │   └── cosine_similarity/                      # 16 heatmaps
        └── human_human/                                # 1 heatmap (6 x 6 sources)
