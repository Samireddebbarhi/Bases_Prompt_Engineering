# TP1 - Bases du Prompt Engineering

Notebook de démonstration pour découvrir les bases du prompt engineering avec Python et LangChain, en combinant:
- tokenisation,
- appels texte à des LLM,
- génération d'image,
- compréhension d'image (vision).

Le projet contient une version brute et une version restructurée/présentable du notebook.

## Table des matières

- [Objectifs](#objectifs)
- [Contenu du projet](#contenu-du-projet)
- [Prérequis](#prérequis)
- [Installation](#installation)
- [Configuration](#configuration)
- [Exécution](#exécution)
- [Bonnes pratiques](#bonnes-pratiques)
- [Dépannage](#dépannage)

## Objectifs

Ce TP permet de:
- comprendre le découpage d'un prompt en tokens avec `tiktoken`,
- interroger un modèle OpenAI via `langchain-openai`,
- interroger un modèle Ollama via `langchain-ollama`,
- utiliser un modèle multimodal pour générer et analyser des images.

## Contenu du projet

- `sma.ipynb`: notebook principal.
- `rag.png`: image d'exemple pour la partie vision.
- `main.py`: script minimal Python.
- `pyproject.toml`: dépendances et métadonnées du projet.

## Prérequis

- Python `>= 3.13`
- [uv](https://docs.astral.sh/uv/) recommandé pour gérer l'environnement
- Une clé API OpenAI (pour les sections OpenAI)
- Ollama installé localement (optionnel, pour la section Ollama)

## Installation

Depuis la racine du projet:

```bash
uv sync
```

Si vous voulez exécuter les notebooks dans un environnement propre, installez aussi:

```bash
uv add jupyter ipykernel
```

## Configuration

Créez un fichier `.env` à la racine du projet:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

Notes:
- Le notebook appelle `load_dotenv(override=True)`, donc les variables de `.env` sont chargées automatiquement.
- Pour Ollama, assurez-vous que le service est démarré et que le modèle est disponible (exemple: `llama3.2`).

## Exécution

### 1) Lancer le notebook

```bash
uv run jupyter lab
```

Ouvrez ensuite:
- `sma.ipynb` pour la version principale,

### 2) Ordre recommandé d'exécution

1. Cellule d'imports et chargement `.env`
2. Tokenisation (`tiktoken`)
3. Appel texte OpenAI
4. Appel texte Ollama
5. Génération d'image
6. Compréhension d'image

## Bonnes pratiques

- Exécuter les cellules dans l'ordre pour éviter les erreurs d'état.
- Utiliser des variables explicites pour les prompts, réponses et modèles.
- Séparer les blocs par objectif (tokenisation, texte, vision).
- Ajouter des commentaires courts et ciblés dans les cellules Python.
- Ne jamais committer de clé API dans Git.

## Dépannage

- Erreur d'API OpenAI:
	Vérifiez la variable `OPENAI_API_KEY` dans `.env`.

- Erreur Ollama (`model not found` ou connexion refusée):
	Vérifiez qu'Ollama est lancé et que le modèle est téléchargé.

- Erreur de package manquant:
	Relancez `uv sync` puis redémarrez le kernel Jupyter.

- Image non affichée:
	Vérifiez la présence du fichier `rag.png` à la racine du projet.

---

Projet académique - TP Prompt Engineering.
