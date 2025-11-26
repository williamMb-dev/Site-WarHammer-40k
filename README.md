# Projet Warhammer – Site Web

## Description

J’ai conçu un site web qui regroupe et présente de manière organisée toutes les informations essentielles sur l’univers Warhammer. Réalisé individuellement, ce projet utilise les technologies **HTML** et **CSS** et a été développé avec **Visual Studio Code**. L’objectif est de proposer un site clair, accessible et agréable pour permettre aux utilisateurs de découvrir ou de mieux comprendre cet univers riche et complexe.

---

## Structure du projet

Voici l’organisation des fichiers et dossiers principaux :

```
Warhammer/
│
├── HTML/                            # Contient toutes les pages HTML du site
│   ├── WarHammer.html               # Page d'accueil principale
│   ├── Histoire/
│   │   └── Faction.html             # Page présentant les différentes factions
│   ├── JeuxVideo/
│   │   └── JeuxVideo.html           # Page dédiée aux jeux vidéo Warhammer
│   └── Apropos/
│       └── A_propos.html            # Page "À propos" du projet
│
├── CSS/                             # Contient les styles CSS du site
│   ├── outils/                      # Styles réutilisables et éléments techniques
│   │   ├── menu_deroulant.css       
│   │   └── video.css                
│   ├── page/                        # Styles spécifiques à chaque page
│   │   ├── acceuil.css              
│   │   ├── apropos.css              
│   │   ├── faction.css              
│   │   └── jeuxvideo.css            
│   └── style.css                    # Feuille de style principale (globale)
│
├── Image/                           # Regroupe toutes les images du site
│   ├── A_propos/                    
│   ├── Faction/                     
│   ├── Illustration/                
│   └── Logo/                        
│
├── Video/                           # Vidéos et GIFs utilisés sur le site
│
└── index.html                       # Page d’accueil secondaire redirigeant vers WarHammer.html
```

---

## Menu de navigation

Le site comporte un menu principal permettant d’accéder aux différentes sections :

* **Accueil**
* **Histoire**

  * [Laure](https://omnis-bibliotheca.com/index.php/Catégorie:Histoire)
  * Faction
* **Jeux de Plateau**

  * [Règles du jeu](https://thimi-games.com/wp-content/uploads/2020/07/warhammer-40000-fr-regle-v9.pdf)
  * [Application](https://app.warhammer40000.com/subscriptions)
  * [Figurine](https://www.games-workshop.com/fr-FR/Warhammer-40-000)
  * [Custom](https://citadelcolour.com)
* **Jeux Vidéo**

  * [Mobile](https://tacticusgame.com/?cn-reloaded=1)
  * [PC / Console](https://www.senscritique.com/top/resultats/les_meilleurs_jeux_warhammer/957767)
* **À propos**

---

## Technologies utilisées

* **HTML** : structure des pages
* **CSS** : mise en forme et design
* **Visual Studio Code** : éditeur de code

---

## Aperçu

Le site propose :

* Une interface claire et intuitive
* Un menu déroulant pour naviguer entre les sections
* Des liens externes vers des ressources officielles Warhammer
* Une présentation des différentes factions, jeux de plateau et jeux vidéo

---

## Lancer le site

1. Cloner le dépôt :

```bash
git clone https://github.com/williamMb-dev/Site-WarHammer-40k.git
```

2. Ouvrir le fichier `index.html` dans un navigateur web.

   * Ce fichier redirige automatiquement vers la page d’accueil `HTML/WarHammer.html`.
    
3. Toutes les pages et ressources (CSS, images) doivent rester dans leurs dossiers respectifs pour que le site fonctionne correctement.

---

## Remarques

* Le projet est réalisé dans un cadre scolaire/individuel.
* Il peut être partagé via GitHub Pages pour un accès en ligne.
* Les images et ressources doivent rester dans leurs dossiers respectifs pour que le site fonctionne correctement.
