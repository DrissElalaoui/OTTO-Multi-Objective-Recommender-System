# 🚀 OTTO — Hybrid Recommendation System

A hybrid recommendation system developed for the **OTTO – Multi-Objective Recommender System** Kaggle competition.

The objective is to predict the next items a user is likely to interact with, using three interaction types:

- **Clicks**
- **Carts**
- **Orders**

Our approach combines session history, item co-occurrence, and item popularity to generate personalized Top-20 recommendations.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["📂 OTTO Input Data<br/>train.jsonl / test.jsonl"] --> B["⚙️ Data Preprocessing<br/>Polars + JSONL"]

    B --> C["🧠 Recommendation Signals"]

    C --> D["1️⃣ Session History"]
    C --> E["2️⃣ Item Co-occurrence"]
    C --> F["3️⃣ Item Popularity"]

    D --> D1["Recent User Interactions<br/>Click = 1 · Cart = 3 · Order = 5"]
    E --> E1["Same-session Item Transitions<br/>1-step and 2-step Co-occurrence<br/>24-hour Window"]
    F --> F1["Most Popular Items<br/>Top-500 Candidates"]

    D1 --> G["🔀 Hybrid Score Fusion"]
    E1 --> G
    F1 --> G

    G --> H["📊 Candidate Scoring & Ranking"]

    H --> I["🎯 Top-20 Recommendations"]

    I --> J["🖱️ Click Predictions"]
    I --> K["🛒 Cart Predictions"]
    I --> L["📦 Order Predictions"]

    J --> M["⚡ Batched Inference"]
    K --> M
    L --> M

    M --> N["📄 submission.csv"]
    N --> O["🏁 Kaggle Submission"]
```

---

## 🔍 Main Components

### 1. Data Preprocessing
- Load JSONL files.
- Process session events using Polars.
- Keep recent interactions.
- Use compact data types to reduce memory consumption.
- Cache intermediate results in Parquet format.

### 2. Session History
Uses the user's recent interactions to generate recommendations.

Interaction weights:

| Interaction | Weight |
|---|---:|
| Click | 1 |
| Cart | 3 |
| Order | 5 |

### 3. Item Co-occurrence
Identifies items frequently interacted with in the same session.

- Uses nearby item transitions.
- Considers 1-step and 2-step offsets.
- Applies a 24-hour time window.
- Retrieves relevant neighboring items.

### 4. Item Popularity
Uses the most popular items as additional recommendation candidates.

- Computes popularity for each interaction type.
- Selects the Top-500 popular candidates.

### 5. Hybrid Score Fusion
Combines the three recommendation signals:

- Session History
- Item Co-occurrence
- Item Popularity

The candidates are scored and ranked to produce the final recommendations.

### 6. Inference
- Processes test sessions in batches.
- Generates separate predictions for clicks, carts, and orders.
- Selects the Top-20 items for each task.
- Exports the final `submission.csv` file.

---

## ⚡ Performance & Optimization

To manage memory and processing time, we applied several optimizations:

- Polars for efficient data processing.
- Lazy loading of JSONL data.
- Compact data types.
- Parquet caching.
- Recent-event filtering.
- Batched inference.

Development configuration:
- Training subset: 300,000 sessions.
- Maximum history: 30 recent events per session.
- Batch-based prediction.

---

## 📈 Results

**Reported Kaggle score: 0.487**

The system combines multiple recommendation strategies to improve the relevance of predictions across clicks, carts, and orders.

---

## 🛠️ Technologies

- Python
- Polars
- Pandas
- NumPy
- Kaggle

---

## 👨‍💻 Project Objective

The main objective is to build an efficient hybrid recommendation system that combines behavioral signals, item relationships, and popularity to predict users' next interactions.
