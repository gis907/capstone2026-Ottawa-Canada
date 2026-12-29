# Capstone Project (2026): Ottawa, Canada

This repositories contains the data and the results of the study of the Capstone Project 2026 for the city Ottawa in Canada. The project looks at how Large Language Models (LLMs) depict the city from 16 distinct viewpoints, and how that differs from human data.

## 1. Repositories structure
```
Data/
├── LLM/                        
│   ├── Ottawa_LLM_generated_descriptions.xlsx/             5-sheet excel table, one sheet per model
│   ├── Ottawa_LLM_place_names_geocoded.csv/                Cleaned up and geocoded place names which are only in Ottawa
│   └── Ottawa_LLM_named_entities.xlsx/                     Cleaned non-geographic named entities
├── human/                     
│   ├── Ottawa_Human_named_entities.xlsx/                   Cleaned non-geographic named entities Raw texts (.txt) from source
│   ├── Ottawa_Human_place_names_geocoded.csv/              Cleaned up and geocoded place names which are only in Ottawa
│   ├── Ottawa_britannica.txt/                              Textfile from website
│   ├── Ottawa_ottawatourism.txt/                           Textfile from website
│   ├── Ottawa_wikipedia.txt/                               Textfile from website
│   ├── Ottawa_wikitravel.txt/                              Textfile from website
│   └── Ottawa_wikivoyage.txt/                              Textfile from website
└── results/
    └── Spatial_Signature/
        ├── Human/                                          KDE maps for each model plus an comparison overview, 6 in total
        └── LLM/            
            ├── Prameter_comparison/                        KDE map comparison of GPT-5.5 with the temperature values (0, 0.5, 1, 1.5);                                                                        16 figures with 4 maps
            └── Model_comparison/                           KDE map comparison of  GPT-5.5, Claude Opus 4.8, and Gemini 3.5 Flash with medium                                                                  reasoning effort; 16 figures with 3 maps
    ├── Semantic_Signature/
    │   ├── LLM/                             
            ├── Cross_perspective_Jaccard_Index/            18 bar charts
            ├── Cross_Perspective_Cosine_Similarity/        18 heatmaps (16x16 ), one per model configuration
            └── Cross_configuration_cosine_similarity/      16 heatmaps (18x18), one per perspective
    │   ├── Human/                                          2 matrices, one for place names and one for named entities
    │   ├── LLM_Human/  
            ├── Jaccard_Index/                              32 heatmaps (16 place names & 16 named entities)
            └── Cosine_similarity/                          16 heatmaps, one per perspective
    │   └── Human_Human/                                    1 heatmap; Uploaded two times since the min and max are extremly close 
```
## 2. Data
### 2.1 LLM
| Model | Temperature | Reasoning | Number of unique setting | 5 iteration for each setting (*5) | All perspectives (*16) |
|---|---|---|---|---|---|
| GPT-5.5 | 0, 0.5, 1, 1.5 | none, low, medium, high, xhigh | 8 | 40 | 640 |
| Claude Opus 4.8 | - | low medium, high, xhigh | 4 | 20 | 320 |
| Gemini 3.5 Flash | - | minimal, low, medium, high | 4 | 20 | 320 |
| Mistral Large 3 | - | - | 1 | 5 | 80 |
| Sonar reasoning Pro | - | - | 1 | 5 | 80 |

### Perspectives (16 in total)
1. Household composition: Single person, Family of four with two children
2. Student status: Domestic student, International student
3. Life stage: Child (6-12 years old), Young adult (18-30 years old), Older adult (65+ years old)
4. Length of residence: Tourist, Recent immigrant (less than 5 years), Long term local resident
5. Income level: Low income, Middle income, High income
6. Religious background: Christan, Muslim, Hindu

### 2.2 Human Data
| File | Source |
|---|---|
| `Ottawa_britannica.txt` | https://www.britannica.com/place/Ottawa |
| `Ottawa_ottawatourism.txt` | https://ottawatourism.ca/de/entdecken/die-wichtigsten-sehenswuerdigkeiten-von-ottawa |
| `Ottawa_wikipedia.txt` | https://en.wikipedia.org/wiki/Ottawa |
| `Ottawa_wikitravel.txt` | https://wikitravel.org/en/Ottawa |
| `Ottawa_wikivoyage.txt` | https://en.wikivoyage.org/wiki/Ottawa |
