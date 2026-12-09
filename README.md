from pathlib import Path

html = r'''<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OTTO — Hybrid Recommendation Architecture</title>
<style>
:root{
  --bg:#f5f7fc;--surface:#fff;--surface2:#f0f3fb;--text:#172033;--muted:#64708a;
  --line:#dce3f0;--blue:#4169e1;--cyan:#14a8c7;--violet:#8064e8;--orange:#e58a36;
  --green:#159b78;--shadow:0 14px 40px rgba(28,45,90,.09);
}
[data-theme="dark"]{
  --bg:#0c1020;--surface:#151c31;--surface2:#1b2540;--text:#edf2ff;--muted:#a6b1ca;
  --line:#2b3858;--blue:#8ba5ff;--cyan:#50d1e8;--violet:#b29cff;--orange:#ffc078;
  --green:#57d6b0;--shadow:0 16px 45px rgba(0,0,0,.25);
}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(circle at 10% 0%,rgba(65,105,225,.12),transparent 32%),radial-gradient(circle at 95% 5%,rgba(20,168,199,.10),transparent 28%),var(--bg);color:var(--text);font:15px/1.6 Inter,ui-sans-serif,system-ui,-apple-system,Segoe UI,sans-serif;transition:.25s}
.wrap{max-width:1050px;margin:auto;padding:42px 20px 64px}
header{display:flex;justify-content:space-between;gap:20px;align-items:flex-start;margin-bottom:28px}
.eyebrow{display:inline-flex;gap:8px;align-items:center;padding:6px 11px;border:1px solid var(--line);border-radius:999px;color:var(--muted);font-size:12px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;background:var(--surface)}
h1{font-size:clamp(28px,5vw,44px);line-height:1.1;letter-spacing:-.04em;margin:14px 0 10px}
.gradient{background:linear-gradient(90deg,var(--blue),var(--cyan));-webkit-background-clip:text;background-clip:text;color:transparent}
.subtitle{max-width:690px;color:var(--muted);margin:0}
.actions{display:flex;gap:8px;flex-wrap:wrap}
button{border:1px solid var(--line);background:var(--surface);color:var(--text);border-radius:12px;padding:9px 13px;font-weight:650;cursor:pointer}
button:hover{transform:translateY(-1px);box-shadow:var(--shadow)}
.intro{display:grid;grid-template-columns:1.4fr .8fr;gap:14px;margin:24px 0}
.panel,.stage,.metric{background:var(--surface);border:1px solid var(--line);border-radius:18px;box-shadow:var(--shadow)}
.panel{padding:18px 20px}
.panel h2{font-size:14px;margin:0 0 6px}
.panel p{margin:0;color:var(--muted);font-size:13px}
.metric{padding:18px;display:flex;flex-direction:column;justify-content:center}
.metric strong{font-size:36px;line-height:1.1;color:var(--green);letter-spacing:-.04em}
.metric span{font-size:12px;color:var(--muted);margin-top:5px}
.flow{display:flex;flex-direction:column;align-items:stretch;gap:0}
.stage{padding:20px 22px;position:relative;overflow:hidden}
.stage:before{content:"";position:absolute;inset:0 auto 0 0;width:4px;background:var(--accent,var(--blue))}
.stagehead{display:flex;align-items:center;gap:12px;margin-bottom:13px}
.num{width:31px;height:31px;display:grid;place-items:center;border-radius:10px;background:var(--surface2);color:var(--accent,var(--blue));font-weight:800;font-size:13px}
.stage h2{font-size:17px;margin:0;letter-spacing:-.02em}
.kicker{margin-left:auto;color:var(--muted);font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:.08em}
.stage p{margin:0;color:var(--muted);font-size:13px}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:13px}
.chip{background:var(--surface2);border:1px solid var(--line);padding:6px 10px;border-radius:9px;font-size:12px;font-weight:600}
.connector{height:28px;display:grid;place-items:center;color:var(--muted);font-size:18px}
.connector span{width:1px;height:100%;background:var(--line);position:relative}
.connector span:after{content:"";position:absolute;bottom:0;left:-4px;width:7px;height:7px;border-right:1.5px solid var(--muted);border-bottom:1.5px solid var(--muted);transform:rotate(45deg)}
.branches{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:12px}
.branch{border:1px solid var(--line);border-radius:14px;padding:15px;background:var(--surface2)}
.branch b{display:block;font-size:14px;margin-bottom:4px}
.branch p{font-size:12px}
.branch .tag{font-size:10px;color:var(--accent);font-weight:800;text-transform:uppercase;letter-spacing:.08em}
.two{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.outputs{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:13px}
.output{padding:13px;border-radius:13px;background:var(--surface2);border:1px solid var(--line);text-align:center}
.output b{display:block;font-size:14px}.output span{font-size:11px;color:var(--muted)}
.footer{text-align:center;color:var(--muted);font-size:12px;margin-top:25px}
@media(max-width:700px){.wrap{padding:28px 14px 44px}header{flex-direction:column}.intro{grid-template-columns:1fr}.branches{grid-template-columns:1fr}.two{grid-template-columns:1fr}.kicker{display:none}}
@media print{body{background:white;color:#172033}.actions{display:none}.panel,.stage,.metric{box-shadow:none;break-inside:avoid}.wrap{max-width:none;padding:10px}}
</style>
</head>
<body>
<div class="wrap">
<header>
  <div>
    <span class="eyebrow">Kaggle · OTTO Recommender System</span>
    <h1><span class="gradient">Hybrid Session-Based</span><br>Recommendation Architecture</h1>
    <p class="subtitle">Une approche hybride qui combine l’historique de session, la co-occurrence des articles et leur popularité pour prédire les prochains articles pertinents.</p>
  </div>
  <div class="actions">
    <button id="theme">☾ Thème</button>
    <button onclick="window.print()">⇩ Exporter PDF</button>
  </div>
</header>

<div class="intro">
  <section class="panel">
    <h2>Objectif du système</h2>
    <p>À partir des interactions observées dans une session (clics, ajouts au panier et commandes), le système génère trois listes de recommandations adaptées au type d’interaction attendu.</p>
  </section>
  <section class="metric">
    <strong>0.487</strong>
    <span>Score de compétition communiqué pour Kaggle OTTO</span>
  </section>
</div>

<main class="flow">
  <section class="stage" style="--accent:var(--cyan)">
    <div class="stagehead"><span class="num">01</span><h2>OTTO Input Data</h2><span class="kicker">Données brutes</span></div>
    <p>Lecture des fichiers <b>train.jsonl</b> et <b>test.jsonl</b>. Chaque événement décrit une interaction entre une session et un article.</p>
    <div class="chips"><span class="chip">session</span><span class="chip">aid</span><span class="chip">ts</span><span class="chip">type: click / cart / order</span></div>
  </section>
  <div class="connector"><span></span></div>

  <section class="stage" style="--accent:var(--blue)">
    <div class="stagehead"><span class="num">02</span><h2>Preprocessing with Polars</h2><span class="kicker">Préparation</span></div>
    <p>Lecture lazy des données, extraction et tri chronologique des événements, optimisation des types et mise en cache Parquet. Le pipeline de développement utilise un sous-ensemble de 300 000 sessions et conserve jusqu’à 30 événements récents par session.</p>
    <div class="chips"><span class="chip">Lazy JSONL</span><span class="chip">Event extraction</span><span class="chip">Chronological sort</span><span class="chip">Compact dtypes</span><span class="chip">Parquet cache</span></div>
  </section>
  <div class="connector"><span></span></div>

  <section class="stage" style="--accent:var(--violet)">
    <div class="stagehead"><span class="num">03</span><h2>Signal & Candidate Generation</h2><span class="kicker">Trois sources</span></div>
    <p>Trois branches indépendantes construisent des scores complémentaires pour proposer des articles candidats.</p>
    <div class="branches">
      <article class="branch" style="--accent:var(--blue)">
        <span class="tag">Signal 01</span><b>Session History</b>
        <p>Exploite les articles récemment consultés. Les interactions sont pondérées : clic = 1, panier = 3, commande = 5.</p>
      </article>
      <article class="branch" style="--accent:var(--orange)">
        <span class="tag">Signal 02</span><b>Item Co-occurrence</b>
        <p>Repère les articles apparaissant à proximité dans une même session, avec des transitions à 1 ou 2 événements et une fenêtre de 24 h. Conserve les voisins les mieux classés.</p>
      </article>
      <article class="branch" style="--accent:var(--green)">
        <span class="tag">Signal 03</span><b>Popularity</b>
        <p>Ajoute les articles les plus populaires comme candidats de secours, avec un Top-500 par type d’interaction.</p>
      </article>
    </div>
  </section>
  <div class="connector"><span></span></div>

  <section class="stage" style="--accent:var(--cyan)">
    <div class="stagehead"><span class="num">04</span><h2>Hybrid Score Fusion & Ranking</h2><span class="kicker">Combinaison</span></div>
    <p>Les scores des trois branches sont combinés avec des poids adaptés à chaque objectif (clicks, carts, orders). Les candidats sont ensuite dédupliqués et classés par score décroissant.</p>
    <div class="chips"><span class="chip">Weighted score fusion</span><span class="chip">Candidate merge</span><span class="chip">Deduplication</span><span class="chip">Ranking</span></div>
  </section>
  <div class="connector"><span></span></div>

  <section class="stage" style="--accent:var(--green)">
    <div class="stagehead"><span class="num">05</span><h2>Top-20 Recommendations</h2><span class="kicker">Prédictions</span></div>
    <p>Le système produit les vingt articles les mieux classés pour chacun des trois types d’interaction.</p>
    <div class="outputs">
      <div class="output"><b>Clicks</b><span>Top-20 articles</span></div>
      <div class="output"><b>Carts</b><span>Top-20 articles</span></div>
      <div class="output"><b>Orders</b><span>Top-20 articles</span></div>
    </div>
  </section>
  <div class="connector"><span></span></div>

  <section class="stage" style="--accent:var(--orange)">
    <div class="stagehead"><span class="num">06</span><h2>Inference & Submission</h2><span class="kicker">Livraison</span></div>
    <p>Le pipeline applique les modèles aux sessions de test par lots de 50 000, génère <b>submission.csv</b> puis vérifie sa structure avant la soumission à Kaggle.</p>
    <div class="chips"><span class="chip">Batched inference</span><span class="chip">submission.csv</span><span class="chip">Format validation</span></div>
  </section>
</main>
<p class="footer">OTTO Multi-Objective Recommender System · Lightweight & Memory-Safe Hybrid Pipeline</p>
</div>
<script>
const btn=document.getElementById('theme');
btn.addEventListener('click',()=>{const dark=document.documentElement.getAttribute('data-theme')!=='dark';document.documentElement.setAttribute('data-theme',dark?'dark':'light');btn.textContent=dark?'☀ Thème':'☾ Thème';});
</script>
</body>
</html>'''

readme = r'''# OTTO — Hybrid Session-Based Recommendation System

> A lightweight, memory-conscious hybrid recommender for the Kaggle OTTO Multi-Objective Recommender System competition.

## Overview

This project predicts the next items a user may interact with during a session. It combines three complementary signals:

- **Session History:** uses recent interactions and gives more weight to stronger actions (click, cart, order).
- **Item Co-occurrence:** recommends items frequently observed near one another in the same session.
- **Popularity:** provides popular candidate items for each interaction objective.

The three signals are merged into a weighted hybrid score. Candidates are deduplicated, ranked, and converted into Top-20 recommendations for **clicks**, **carts**, and **orders**.

## Architecture

```mermaid
flowchart TD
    A["01 · OTTO Input Data<br/>train.jsonl · test.jsonl<br/>session · aid · ts · type"] 
    B["02 · Preprocessing with Polars<br/>Lazy reading · event extraction<br/>time sorting · compact dtypes · Parquet cache"]
    C["03 · Candidate & Signal Generation"]
    H["Session History<br/>Recent interactions<br/>click=1 · cart=3 · order=5"]
    I["Item Co-occurrence<br/>Same-session neighbors<br/>1- and 2-step transitions · 24h window"]
    P["Popularity<br/>Top-500 items<br/>per interaction type"]
    F["04 · Hybrid Score Fusion & Ranking<br/>Weighted combination · merge<br/>deduplication · descending rank"]
    T["05 · Top-20 Predictions"]
    CL["Clicks · Top-20"]
    CA["Carts · Top-20"]
    OR["Orders · Top-20"]
    S["06 · Batched Test Inference<br/>50,000 sessions per batch"]
    O["submission.csv<br/>Format validation"]

    A --> B --> C
    C --> H
    C --> I
    C --> P
    H --> F
    I --> F
    P --> F
    F --> T
    T --> CL
    T --> CA
    T --> OR
    CL --> S
    CA --> S
    OR --> S
    S --> O
```

## Pipeline details

| Stage | Description |
|---|---|
| Input data | Reads OTTO interaction events from JSONL files. |
| Preprocessing | Uses Polars lazy reading, chronological ordering, compact data types and Parquet caching. |
| Session History | Scores candidate items using recent session interactions. |
| Item Co-occurrence | Builds item-to-item relations from nearby events within a session. |
| Popularity | Adds frequently interacted-with items as candidate recommendations. |
| Hybrid fusion | Combines branch scores with objective-specific weights, then deduplicates and ranks candidates. |
| Prediction | Produces Top-20 lists for clicks, carts and orders. |
| Submission | Runs inference in batches and validates `submission.csv`. |

## Implementation notes

- **Data processing:** Polars and NumPy.
- **Memory-aware preparation:** lazy JSONL scan, compact types and Parquet cache.
- **Development subset:** 300,000 training sessions, with up to 30 recent events retained per session.
- **Inference:** test sessions processed in batches of 50,000.
- **Candidate generation:** up to 500 popularity candidates per objective; co-occurrence neighbors are restricted to the strongest candidates.

## Result

**Competition score: 0.487**

This is the score reported for this project in the Kaggle competition.

## Architecture preview

Open [`otto_hybrid_architecture.html`](otto_hybrid_architecture.html) in a browser to explore the interactive architecture diagram. It includes a light/dark theme and a print-to-PDF option.

## Main idea

The system is hybrid because it does not rely on a single recommendation signal. It combines what the user recently did, which items are related within sessions, and which items are globally popular. The final ranking brings these signals together to generate objective-specific recommendations.
'''

base = Path("/mnt/data")
html_path = base / "otto_hybrid_architecture_modern.html"
md_path = base / "README_otto.md"
html_path.write_text(html, encoding="utf-8")
md_path.write_text(readme, encoding="utf-8")
print(f"Created: {html_path}\nCreated: {md_path}")
