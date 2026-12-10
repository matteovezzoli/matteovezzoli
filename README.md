# Hi, I'm Matteo 👋

Football Data Scientist based in Milan, Italy. I turn event, tracking and body pose data into tactical insights and scouting tools, with one recurring question: **how much of a player's output is his own, and how much comes from his team?**

M.Sc. in Statistics (110/110 cum laude) · Postgraduate in Sports Analytics at Barça Innovation Hub (9.8/10) · Co-author of a paper on [arXiv](https://arxiv.org/abs/2612.07826)

---

### 🏆 Competitions

**[More than a Hack 2027](https://github.com/SAM-Analytics-2027/more-than-a-hack-2027)** · Barça Innovation Hub & Metrica Sports
Team of three: **16th of 759 teams** in the first challenge, now in the second phase.
- Frame-by-frame possession labelling of a full match from automatic tactical tracking alone, with the ball missing in 41% of frames and anonymous, broken player tracks
- Gradient-boosted trees (LightGBM, HistGradientBoosting) and temporal convolutional networks (PyTorch), trained on 30 open matches **degraded on purpose** to reproduce the defects of the competition tracking
- Explicit-duration **Viterbi decoder** to turn frame probabilities into possession spells (nested CV spell-F1 0.745); the submission is reproduced bit for bit in under a minute

**[bodystates](https://github.com/matteovezzoli/bodystates)** · PySport × SkillCorner Analytics Cup 2.0 · [3D viewer](https://matteovezzoli.github.io/bodystates/viewer/)
Open Python package that reads every player's body from SkillCorner pose data (29 joints, 25 frames per second): how he moves, where his chest points and where he looks.
- Case study on 541 defensive duels: a defender who **delays** instead of running back concedes the same ground, but gets about **10 points more support** from his teammates
- Result checked across 1,215 threshold choices, placebo tests and match by match
- Tested on Python 3.9–3.15 with **GitHub Actions**; one script rebuilds data, figures and viewer

---

### ⚽ Football Analytics Projects

**[Contextual Football Scouting](https://github.com/ArMat-Analytics/Contextual-Football-Scouting)** · [Web app](https://contextual-football-scouting.vercel.app/) · *Postgraduate final project*
Scouting platform covering 272 players from UEFA Euro 2024, built on StatsBomb 360° data to measure the value a player creates independently of his team's context.
- Defensive block modeled as a **Convex Hull**; progression weighted by **Expected Possession Value (EPV)** rather than passing volume
- **Decision Quality Index**: each passing choice scored against the alternatives actually available in the frame
- **Uncapitalized Run Score (URS/90)**: off-ball runs offered but not used by teammates
- Within-role similarity model (11 playing-style metrics), cross-referenced with Transfermarkt values to find low-cost alternatives

**[Serie A Observatory](https://github.com/matteovezzoli/serie-a-observatory)** · [Live dashboard](https://serie-a-observatory.streamlit.app/)
Serie A analytics dashboard built end-to-end from the official Lega Serie A Match Report PDFs.
- **Custom PDF parser** (pdfplumber, word coordinates) for tables where zero values are not printed; validated on 50 matches with no unassigned values
- Player analysis focused on team context: **per-90 rates, share of team output, league percentiles, cosine-similarity search** and a scouting tool for players carrying weak teams
- Team analysis: playing-style and efficiency maps, home/away splits, standings over time
- 12-page Streamlit app, every chart explained, updated matchday by matchday

**[Serie A CB Scouting Engine](https://github.com/matteovezzoli/SerieA-DefensiveScouting-Engine)** · [Dashboard](https://seriea-defensive-engine.streamlit.app/)
Scouting system for Serie A centre-backs (2025/26): **PCA + K-Means** clustering on 77 players to identify similar profiles, in an interactive Streamlit dashboard.

**[Girona FC Technical Test](https://github.com/matteovezzoli/girona-turnover-analysis)** · *recruitment process, Girona FC analytics department*
Spatial analysis of FC Barcelona's unforced turnovers in their own half that led to an opponent shot in the same possession (StatsBomb data, La Liga 2020/21 against Real Madrid and Atlético Madrid).

**[Expected Goals (xG) Pipeline](https://github.com/matteovezzoli/football-shot-analysis)**
End-to-end development and calibration of xG models with Logistic Regression, Random Forest and XGBoost.

---

### 🎓 Education

- **Postgraduate Degree in Sports Analytics** · *Universitat Central de Catalunya & Barça Innovation Hub* (Jan – Jul 2026) · **9.8/10**
  Event, tracking and open data in Python; final project: Contextual Football Scouting.
- **M.Sc. Statistics, Economics and Business – Business Analytics** · *University of Bologna* (2023 – 2025) · **110/110 cum laude**
  Thesis: comparative analysis of multivariate time-series forecasting methods (VAR, Random Forest, XGBoost, LightGBM, CatBoost, SVM, LSTM).
- **B.Sc. Statistics and Economic Sciences** · *University of Milano-Bicocca* (2020 – 2023)
  Thesis project: predictive model for NBA player salaries.

---

### 💼 Experience

- **Research Collaboration** · *University of Bologna* (Oct 2025 – Jan 2026) · [arXiv](https://arxiv.org/abs/2612.07826)
  Co-author of a scientific paper based on my Master's thesis, with full ownership of the data pipeline: curation, ML modeling, software and visualization.
- **Market & Data Analyst (Internship)** · *Nomisma* (Feb – Apr 2025)
  Predictive model in R presented by the company at Vinitaly 2025; database management and strategic reports.

---

### 🛠️ Tech Stack

- **Languages:** Python (pandas, NumPy, scikit-learn, XGBoost, LightGBM, PyTorch), R, SQL, SAS, MongoDB
- **Analytics:** Machine Learning (regression, classification, clustering), deep learning for sequences, Time Series Forecasting, Web Scraping
- **Football data:** StatsBomb event & 360° data, SkillCorner tracking & body pose, Metrica tracking, PDF/document data extraction
- **Visualization & apps:** Streamlit, Plotly, Power BI, Excel
- **Tools & deployment:** Git/GitHub, GitHub Actions (CI), Supabase, Vercel

🌍 Italian (native) · English (B2)

---

### 📫 Contact

[LinkedIn](https://linkedin.com/in/matteo-vezzoli83) · matt.vezzoli@gmail.com

