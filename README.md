# 🧠 Travaux Pratiques : IA Générative & Modèles de Langage (LLMs)

---

## 📑 Sommaire des TPs

### TP1 — Premiers pas avec la génération de texte
Prise en main de LangChain et des modèles Mistral pour créer vos premiers prompts structurés et comprendre l'interaction de base avec un LLM.

### TP2 — Sorties structurées avec LangChain et Mistral
Fiabilisation des réponses LLM à l'aide de schémas Pydantic et de chaînes orientées extraction d'informations (JSON, objets structurés).

### TP3 — Systèmes RAG et bases vectorielles
Conception d'un pipeline de *Retrieval-Augmented Generation* s'appuyant sur des embeddings et une base vectorielle pour interroger vos propres documents.

### TP5 — Multimodalité et IA générative
Intégration de pipelines texte ↔ audio ↔ image avec les API OpenAI (synthèse vocale, transcription, vision et génération d’images).

---

## 🛠️ Installation et Environnement

### 1. Prérequis
* **Python 3.10+**
* **Clés d'API requises** (à placer dans un fichier `.env`) : `MISTRAL_API_KEY`, `OPENAI_API_KEY`.
* **Bibliothèques clés** : `langchain`, `pydantic`, `faiss-cpu` (ou `chromadb`), `openai`, `mistralai`.

### 2. Installation rapide
```bash
# Création de l'environnement virtuel
python -m venv venv_generatif
source venv_generatif/bin/activate  # Windows: venv_generatif\Scripts\activate

# Installation des dépendances de base (LangChain, Pydantic, environnement)
pip install langchain langchain-community langchain-core python-dotenv jupyter pydantic

# Installation des connecteurs LLMs et de la multimodalité
pip install langchain-openai langchain-mistralai openai mistralai

# Installation pour le TP3 (RAG et base vectorielle)
pip install faiss-cpu sentence-transformers  # Remplacer faiss-cpu par chromadb si désiré
