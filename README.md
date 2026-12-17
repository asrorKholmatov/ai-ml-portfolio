# AI/ML Engineer Portfolio

Hi, I'm Asror — an AI/ML engineer and Machine Learning instructor based in Tashkent, Uzbekistan.

This repository collects my machine learning and AI engineering projects: from
building transformer models from scratch and fine-tuning large language models,
to developing AI agents that use tools and automate real tasks, and NLP tools
for the Uzbek language.

**Focus areas:** AI Agents · LLMs · Deep Learning · NLP · Fine-tuning (LoRA) · Applied AI
**Stack:** Python · PyTorch · Hugging Face · LangChain / LangGraph · Google Colab

## Projects

### 🚗 [Avto Narx — Used Car Price Prediction for Uzbekistan](https://github.com/asrorKholmatov/avto-narx)

End-to-end ML project on **62,784 car listings** scraped from OLX.uz: data collection → cleaning → EDA →
feature engineering → model comparison → REST API → research paper → live web app.

🌐 **Live demo:** https://avto-narx.netlify.app

- Compared **HistGradientBoosting (scikit-learn)**, **XGBoost** and a **PyTorch entity-embedding neural network**
  under the same leakage-free train / validation / test protocol
- Best model (XGBoost) on the held-out test set: **MAE $2,104 · median error 13.1% · R² 0.922**
- Error analysis by price segment and brand, permutation feature importance
- **FastAPI** service with price ranges (80% / 50%), input validation, batch endpoint, web form, pytest suite and **Docker**
- Static web app on **Netlify**: the XGBoost pipeline is exported to JSON and runs in the browser (JavaScript), matching the Python model to the dollar
- 📄 [Paper (PDF)](https://github.com/asrorKholmatov/avto-narx/blob/main/paper/paper.pdf)

**Stack:** pandas · scikit-learn · XGBoost · PyTorch · FastAPI · Docker
