# Capstone Project (2026): Ottawa, Canada

This repositories contains the data and the results of the study of the Capstone Project 2026 for the city Ottawa in Canada. The project looks at how Large Language Models (LLMs) depict the city from 16 distinct viewpoints, and how that differs from human data.

# Folder structure
data/
├── llm/                        LLM-generated texts
│   ├── descriptions/           All generated descriptions (.xlsx, one sheet per model)
│   ├── place_names/            Extracted and geocoded place names per model
│   └── named_entities/         Extracted named entities (all models)
├── human/                      Human-written reference texts
│   ├── descriptions/           Raw texts (.txt)
│   ├── place_names/            Extracted and geocoded place names per source
│   └── named_entities/         Extracted named entities per source
└── results/
    └── spatial_signature/
        ├── human/              KDE maps per human source
        └── llm/                KDE maps per model, configuration, and perspective
    ├── semantic_signature/
    │   ├── human/              Jaccard between human sources
    │   ├── human_human/        Cosine similarity between human sources
    │   ├── llm/                Similarity within the LLM outputs
    │   └── llm_human/          Similarity of LLM outputs to the human sources

# Data
## LLM
