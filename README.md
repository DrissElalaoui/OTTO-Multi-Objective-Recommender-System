# OTTO — Hybrid Recommendation System

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Kaggle-Recommendation%20System-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white](https://img.shields.io/badge/Kaggle-Recommendation%20System-20BEFF?style=for-the-badge\&logo=kaggle\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Polars-Data%20Processing-CD792C?style=for-the-badge&logo=polars&logoColor=white](https://img.shields.io/badge/Polars-Data%20Processing-CD792C?style=for-the-badge\&logo=polars\&logoColor=white)" />
\</p>

\<p align="center">
&#x20; A hybrid recommendation system developed for the \<strong>OTTO – Multi-Objective Recommender System\</strong> Kaggle competition.
\</p>

\<p align="center">
&#x20; Combining behavioral history, item relationships, and popularity to predict users' next interactions.
\</p>

---

## 01. Project Overview

The objective is to predict the next items a user is likely to interact with across three interaction types:

- **Clicks**
- **Carts**
- **Orders**

Our solution combines three complementary recommendation strategies into a single hybrid ranking pipeline.

## 02. System Architecture

```mermaid
flowchart TD
    A["📁 INPUT DATA<br/>train.jsonl · test.jsonl"]
    B["⚙️ DATA PREPROCESSING<br/>Polars · JSONL · Parquet"]

    C["🧠 RECOMMENDATION ENGINE"]

    D["◉ SESSION HISTORY"]
    E["⛓ ITEM CO-OCCURRENCE"]
    F["✦ ITEM POPULARITY"]

    D1["Recent interactions<br/>Click: 1 · Cart: 3 · Order: 5"]
    E1["Same-session transitions<br/>1-step / 2-step · 24h window"]
    F1["Popular candidates<br/>Top-500 items"]

    G["⚖️ HYBRID SCORE FUSION"]
    H["↕ CANDIDATE RANKING"]

    I["🎯 TOP-20 PREDICTIONS"]

    J["◉ CLICKS"]
    K["▣ CARTS"]
    L["◆ ORDERS"]

    M["⚡ BATCHED INFERENCE"]
    N["📄 submission.csv"]
    O["🏁 KAGGLE SUBMISSION"]

    A --> B --> C
    C --> D
    C --> E
    C --> F

    D --> D1 --> G
    E --> E1 --> G
    F --> F1 --> G

    G --> H --> I
    I --> J
    I --> K
    I --> L

    J --> M
    K --> M
    L --> M

    M --> N --> O

    classDef input fill:#172554,stroke:#3B82F6,color:#FFFFFF,stroke-width:2px
    classDef process fill:#312E81,stroke:#818CF8,color:#FFFFFF,stroke-width:2px
    classDef signal fill:#134E4A,stroke:#2DD4BF,color:#FFFFFF,stroke-width:2px
    classDef fusion fill:#713F12,stroke:#FBBF24,color:#FFFFFF,stroke-width:2px
    classDef output fill:#14532D,stroke:#4ADE80,color:#FFFFFF,stroke-width:2px

    class A,N,O input
    class B,C,H,M process
    class D,E,F,D1,E1,F1 signal
    class G fusion
    class I,J,K,L output
```

## 03. Core Recommendation Strategies

### ◉ Session History

Uses recent user interactions to identify relevant items.

| Interaction | Weight |
| ----------- | -----: |
| Click       |      1 |
| Cart        |      3 |
| Order       |      5 |

Recent interactions receive higher importance in the recommendation process.

### ⛓ Item Co-occurrence

Identifies items frequently interacted with in the same session.

- Same-session item transitions.
- 1-step and 2-step offsets.
- 24-hour time window.
- Relevant neighboring items.

### ✦ Item Popularity

Provides additional recommendation candidates based on item popularity.

- Separate popularity signals for each interaction type.
- Top-500 popular candidates.

## 04. Hybrid Ranking

The three recommendation strategies are combined:

1. Session History
2. Item Co-occurrence
3. Item Popularity

The resulting candidates are scored and ranked to generate the final Top-20 recommendations for each interaction type.

## 05. Performance Optimization

Several techniques were used to reduce memory consumption and processing time:

- **Polars:** efficient data processing.
- **Lazy loading:** JSONL data processing.
- **Compact data types:** lower memory usage.
- **Parquet caching:** reuse intermediate results.
- **History filtering:** maximum 30 recent events per session.
- **Batched inference:** process test sessions in batches of 50,000.

### Development Configuration

| Parameter       |            Value |
| --------------- | ---------------: |
| Training subset | 300,000 sessions |
| Maximum history |        30 events |
| Inference batch |  50,000 sessions |

## 06. Results

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Reported%20Kaggle%20Score-0.487-16A34A?style=for-the-badge&logo=kaggle&logoColor=white](https://img.shields.io/badge/Reported%20Kaggle%20Score-0.487-16A34A?style=for-the-badge\&logo=kaggle\&logoColor=white)" />
\</p>

The hybrid approach combines complementary recommendation signals to generate predictions for clicks, carts, and orders.

## 07. Technology Stack

\<p align="center">   \<img src="[https://skillicons.dev/icons?i=python,kaggle,git,github](https://skillicons.dev/icons?i=python,kaggle,git,github)" /> \</p>

- Python
- Polars
- Pandas
- NumPy
- Kaggle

---

## Project Objective

Build an efficient hybrid recommendation system that combines user behavior, item relationships, and popularity to predict the next interactions of users.

\<p align="center">
&#x20; \<strong>OTTO — Hybrid Recommendation System\</strong>\<br/>
&#x20; \<sub>Behavioral Signals · Item Relationships · Hybrid Ranking\</sub>
\</p>
