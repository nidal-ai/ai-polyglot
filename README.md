🦉 AI Polyglot - Votre Coach de Langue Personnel & Local

Note du Développeur : Ce projet marque ma première expérience complète en développement Full Stack. Il a été conçu pour explorer l'intégration d'Intelligences Artificielles génératives locales (Ollama) dans une architecture web moderne et conteneurisée.

📖 À propos du projet

AI Polyglot est une application web autonome qui vous propose un programme intensif de 20 jours pour apprendre et pratiquer trois langues avec un coach IA infatigable.

L'objectif est de vous fournir le package professionnel nécessaire pour l'anglais et le français, tout en vous donnant les bases essentielles pour l'espagnol.

La particularité de ce projet est son architecture 100% Locale et Privée. Contrairement aux applications classiques qui envoient vos données dans le cloud, AI Polyglot fait tourner son propre cerveau (le modèle Llama 3) directement sur votre machine via Docker.

🎯 Objectifs Pédagogiques

Créer une interface utilisateur réactive et moderne (Glassmorphism).

Gérer une API backend asynchrone performante.

Orchestrer des conteneurs Docker pour une installation "Zero Config".

Utiliser le "Prompt Engineering" pour adapter le niveau de l'IA.

✨ Fonctionnalités Clés

Langue

Niveau & Objectif

🇬🇧 Anglais

Professionnel & Business (Présentations, Négociation, Storytelling)

🇫🇷 Français

Professionnel & Avancé (Débats, Nuances culturelles, Argumentation)

🇪🇸 Espagnol

Bases Nécessaires (Survie) (Voyage, Salutations, Vocabulaire essentiel)

📅 Planification sur 20 Jours : Un parcours structuré jour par jour pour créer une habitude d'apprentissage solide.

🔄 Répétition Espacée : La structure du programme encourage la révision des concepts utilisés les jours précédents pour renforcer la mémorisation à long terme.

🤖 Correction Intelligente : Soumettez vos écrits ou transcriptions orales, l'IA corrige la grammaire et explique vos erreurs.

🧠 Mémoire Contextuelle : Le système retient les sujets déjà abordés pour générer des leçons inédites chaque jour.

📊 Suivi de Progression : Tableau de bord visuel pour suivre votre avancement jusqu'au 20ème jour.

🛠️ Stack Technique

Ce projet utilise une architecture moderne et découplée :

🎨 Frontend (Interface)

React.js : Pour une interface dynamique et réactive.

Tailwind CSS : Pour le stylisme et le design "Glassmorphism".

Babel (Standalone) : Pour la compilation à la volée (architecture légère).

🧠 Backend & IA

Python (FastAPI) : API rapide et asynchrone pour gérer la logique.

Ollama : Serveur d'inférence local pour faire tourner les LLMs.

Llama 3 : Le modèle de langage utilisé pour générer les cours et les corrections.

🐳 DevOps & Infrastructure

Docker & Docker Compose : Conteneurisation de l'application et de l'IA.

Réseau Docker : Communication sécurisée entre le backend Python et le service Ollama.

🚀 Comment l'utiliser ?

Vous avez deux options : l'installation rapide (pour tester) ou l'installation développeur (pour voir le code).

Option 1 : L'Installation "Magique" (Pour les utilisateurs)

Prérequis : Avoir Docker Desktop installé.

Ouvrez votre terminal et copiez cette commande unique. Elle va télécharger la configuration et lancer l'application automatiquement.

Pour Mac / Linux / Git Bash :

curl -L -o docker-compose.yml [https://gist.githubusercontent.com/nidal-ai/ac68cc32270aa8ef01bc57e8e814f47c/raw/e0b1cd84b116dfd88a49f94f23d6cc162a5b82a9/docker-compose.yml](https://gist.githubusercontent.com/nidal-ai/ac68cc32270aa8ef01bc57e8e814f47c/raw/e0b1cd84b116dfd88a49f94f23d6cc162a5b82a9/docker-compose.yml) && docker-compose up


Pour Windows PowerShell :

curl.exe -L -o docker-compose.yml [https://gist.githubusercontent.com/nidal-ai/ac68cc32270aa8ef01bc57e8e814f47c/raw/e0b1cd84b116dfd88a49f94f23d6cc162a5b82a9/docker-compose.yml](https://gist.githubusercontent.com/nidal-ai/ac68cc32270aa8ef01bc57e8e814f47c/raw/e0b1cd84b116dfd88a49f94f23d6cc162a5b82a9/docker-compose.yml)
docker-compose up


Note : Au premier lancement, l'application téléchargera automatiquement le modèle IA (environ 4 Go). Soyez patient !

Une fois lancé, ouvrez votre navigateur sur : http://localhost:8000/frontend/index.html

Option 2 : Installation Développeur (Accès au code source)

Si vous souhaitez explorer le code, clonez ce dépôt :

Cloner le projet :

git clone [https://github.com/VOTRE_NOM_GITHUB/ai-polyglot.git](https://github.com/VOTRE_NOM_GITHUB/ai-polyglot.git)
cd ai-polyglot


Lancer avec Docker Compose :

docker-compose up --build


📂 Structure du Projet

AI-POLYGLOT/
│
├── backend/             # Le cerveau (Python)
│   ├── server.py        # API FastAPI et logique IA
│   ├── lessons.json     # Base de données des leçons (Jours 1-3 fixes)
│   ├── progress.json    # Sauvegarde des progrès
│   └── requirements.txt # Dépendances Python
│
├── frontend/            # Le visage (React)
│   └── index.html       # Application React Single-File
│
├── Dockerfile           # Recette de construction de l'image
└── docker-compose.yml   # Orchestration des services (App + Ollama)


👨‍💻 Auteur

Conception et développement par Nidal Eyoub.

N'hésitez pas à me contacter ou à ouvrir une "Issue" si vous avez des suggestions pour améliorer ce premier projet !

Fait avec ❤️, du code, et beaucoup de café.# ai-polyglot
