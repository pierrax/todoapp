# Todo App — Projet de démo

Projet de démonstration pour la **Vidéo 7 de la formation Claude Code** : *Ta première vraie tâche*.

## Stack

- React 18
- Vite
- CSS vanilla (pas de framework UI)

## Installation

```bash
npm install
<npm run dev>
```

L'app se lance sur `http://localhost:5173`.

## Structure

```
todo-app/
├── src/
│   ├── App.jsx              # Composant racine, gère l'état des todos
│   ├── components/
│   │   ├── TodoList.jsx     # Liste des tâches
│   │   ├── TodoItem.jsx     # Une tâche individuelle
│   │   └── AddTodo.jsx      # Formulaire d'ajout
│   ├── index.css            # Styles globaux
│   └── main.jsx             # Point d'entrée React
├── index.html
├── package.json
└── vite.config.js
```

## Démo de la vidéo

L'objectif de la vidéo est de demander à Claude Code d'ajouter un **compteur de tâches restantes** sous la liste. Le prompt utilisé :

> Ajoute un compteur en bas de la liste qui affiche le nombre de tâches non-terminées.
> Format : "Il te reste X tâche(s) à faire" (accord singulier/pluriel)
> Style : discret, gris clair, sous la liste.
# todoapp
