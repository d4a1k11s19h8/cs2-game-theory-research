# CS2 Market Bubbles: A War of Attrition Model

**Author:** Daksh Rathore  
**Student ID:** BT23CSE039  
**Program:** B.Tech Computer Science and Engineering, Visvesvaraya National Institute of Technology (VNIT)  

## 📌 Abstract
This repository contains the methodology and statistical analysis scripts for an academic research project investigating virtual asset economies. Specifically, it applies the **War of Attrition** game theory model to speculative price bubbles within the Counter-Strike 2 (CS2) Steam Market. The project aims to observe how community sentiment and public discussion momentum correlate with the theoretical decision to "hold" or "fold" (sell) an asset during a market bubble.

## 🔬 Academic Context & Methodology
In evolutionary biology and economics, the War of Attrition models a standoff where the victor is determined by the participant willing to endure the highest cost. In the context of CS2 virtual skins, a price bubble represents a similar standoff among digital asset holders.

This project examines whether shifts in community sentiment—measured through public discourse—can act as proxy indicators for the "cost" or "endurance" thresholds in this game theory model. 

**The research pipeline involves:**
1. **Data Observation:** Utilizing the Reddit API (PRAW) to access publicly available text from CS2 trading and discussion communities (e.g., r/GlobalOffensive, r/csgomarketforum).
2. **Transient Sentiment Scoring:** Calculating basic positive/negative keyword frequencies and statistical sentiment scores in memory. 
3. **Theoretical Mapping:** Overlaying these sentiment statistics against historical CS2 pricing data to evaluate the presence of War of Attrition dynamics.

## ⚙️ Tech Stack
* **Language:** Python
* **Data Access:** PRAW (Python Reddit API Wrapper)
* **Data Manipulation & Statistics:** Pandas, NumPy, NLTK/VADER (for basic lexicon-based sentiment scoring)
* **Visualization:** Matplotlib / Seaborn

## ⚠️ Important Data & Usage Disclaimer
This project is strictly a **read-only academic exercise**. 

* **No Commercial Use:** This script does not contain predictive machine learning models, financial forecasting, or commercial trading algorithms.
* **Data Privacy:** Data is processed transiently in memory. No raw text, usernames, or Reddit user datasets are permanently stored, saved, or distributed.
* **Platform Integrity:** The application does not perform any automated posting, commenting, voting, or interaction with users. It operates strictly within established rate limits.
