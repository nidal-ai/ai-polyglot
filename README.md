# 🦉 AI Polyglot - Votre Coach de Langue Personnel & Local

![Version](https://img.shields.io/badge/version-2.0-blue.svg) ![Docker](https://img.shields.io/badge/docker-automated-2496ED.svg) ![AI](https://img.shields.io/badge/AI-Llama3-orange.svg)

> **Note Personnelle :**  Je ne suis pas développeur professionnel. Ce projet est né d'un besoin personnel d'apprentissage et d'une curiosité pour l'intégration des IA génératives dans des applications concrètes. Les niveaux de langues (Anglais/Français Pro et Espagnol Débutant) reflètent mes propres objectifs actuels. J'ai construit cet outil pour m'aider au quotidien, et vu son efficacité, j'ai décidé de le partager. J'espère qu'il vous sera aussi utile qu'à moi, que ce soit pour apprendre ou pour découvrir comment faire tourner une IA en local !

---

## 📖 À propos du projet

**AI Polyglot** est une application web autonome qui vous propose un **programme intensif de 20 jours** pour apprendre et pratiquer trois langues avec un coach IA infatigable.

L'objectif est de vous fournir le **package professionnel nécessaire** pour l'anglais et le français, tout en vous donnant les **bases essentielles** pour l'espagnol.

La particularité de ce projet est son architecture **100% Locale et Privée**. Contrairement aux applications classiques qui envoient vos données dans le cloud, AI Polyglot fait tourner son propre cerveau (le modèle Llama 3) directement sur votre machine via Docker.

---

## ✨ Fonctionnalités Clés

| Langue | Niveau & Objectif |
| :--- | :--- |
| 🇬🇧 **Anglais** | **Professionnel & Business** (Présentations, Négociation, Storytelling) |
| 🇫🇷 **Français** | **Professionnel & Avancé** (Débats, Nuances culturelles, Argumentation) |
| 🇪🇸 **Espagnol** | **Bases Nécessaires (Survie)** (Voyage, Salutations, Vocabulaire essentiel) |

* **📅 Planification sur 20 Jours :** Un parcours structuré jour par jour pour créer une habitude d'apprentissage solide.
* **🔄 Répétition Espacée :** La structure du programme encourage la révision des concepts utilisés les jours précédents pour renforcer la mémorisation à long terme.
* **🤖 Correction Intelligente :** Soumettez vos écrits ou transcriptions orales, l'IA corrige la grammaire et explique vos erreurs.
* **🧠 Mémoire Contextuelle :** Le système retient les sujets déjà abordés pour générer des leçons inédites chaque jour.
* **📊 Suivi de Progression :** Tableau de bord visuel pour suivre votre avancement jusqu'au 20ème jour.


---

## 🚀 Installation "Zero Config"

Vous n'avez pas besoin de cloner le code source entier. Il suffit d'avoir **Docker Desktop** installé.

Choisissez votre système et copiez la commande ci-dessous dans votre terminal.

### 🍎 Option 1 : Mac, Linux & Windows (Git Bash)

Une seule ligne pour tout installer et lancer :

```bash
curl -L -o docker-compose.yml [https://gist.githubusercontent.com/nidal-ai/ac68cc32270aa8ef01bc57e8e814f47c/raw/e0b1cd84b116dfd88a49f94f23d6cc162a5b82a9/docker-compose.yml](https://gist.githubusercontent.com/nidal-ai/ac68cc32270aa8ef01bc57e8e814f47c/raw/e0b1cd84b116dfd88a49f94f23d6cc162a5b82a9/docker-compose.yml) && docker-compose up

```
### 🪟 Option 2 : Windows PowerShell (Recommandé)

Lancez ces deux commandes l'une après l'autre :

**1. Télécharger la configuration :**

```powershell
curl.exe -L -o docker-compose.yml [https://gist.githubusercontent.com/nidal-ai/ac68cc32270aa8ef01bc57e8e814f47c/raw/e0b1cd84b116dfd88a49f94f23d6cc162a5b82a9/docker-compose.yml](https://gist.githubusercontent.com/nidal-ai/ac68cc32270aa8ef01bc57e8e814f47c/raw/e0b1cd84b116dfd88a49f94f23d6cc162a5b82a9/docker-compose.yml)
```
**2. Lancer l'application :**

```powershell
docker-compose up
```
### ⏳ Premier Démarrage (Important)

Lors du tout premier lancement, l'application prépare son cerveau.

> **Note :** Vous verrez ce message : `📥 Modèle Llama3 introuvable. Téléchargement en cours...`

**Patience !** Le téléchargement du modèle (~4 Go) prend quelques minutes selon votre connexion.

Le succès est confirmé quand vous voyez : `🔥 Démarrage de AI Polyglot...`

👉 **Accédez ensuite à l'application ici :** [http://localhost:8000/frontend/index.html](http://localhost:8000/frontend/index.html)

---

### 🛠️ Stack Technique

Ce projet utilise une architecture moderne et découplée :

* **Frontend :** React.js + Tailwind CSS (Glassmorphism UI)
* **Backend :** Python FastAPI (Async)
* **IA Moteur :** Ollama (Llama 3) via réseau Docker
* **DevOps :** Docker Compose & Orchestration Multi-Conteneurs

---

### 👨‍💻 Auteur

**Conception et développement par Nidal Eyoub.**

N'hésitez pas à me contacter ou à ouvrir une "Issue" si vous avez des suggestions pour améliorer ce premier projet !

*Fait avec ❤️, du code, et beaucoup de café.*
