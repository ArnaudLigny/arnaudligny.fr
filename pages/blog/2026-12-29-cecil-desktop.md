---
title: "Cecil Desktop : gérer un site statique sans ouvrir de terminal"
description: "Cecil Desktop est une application Windows et macOS pour écrire, prévisualiser et publier un site Cecil. Présentation du projet, de sa conception et de la version Pro."
date: 2026-12-29
tags: [Cecil, SSG, PHP]
years: [2026]
image: images/2026-12-29-cecil-desktop/sites.png
typora-root-url: ../../assets
typora-copy-images-to: ../../assets/images/${filename}
---
[Cecil](https://cecil.app), mon générateur de site statique, s’utilise en ligne de commande. C’est très bien pour un développeur, beaucoup moins pour la personne qui doit simplement corriger une page ou publier un article.

J’ai donc créé [Cecil Desktop](https://desktop.cecil.app/fr/), une application pour Windows et macOS qui permet d’écrire, de prévisualiser et de publier un site dans une seule fenêtre. Elle est disponible en bêta.

<!-- break -->

## Le principe

PHP et Cecil sont embarqués : on installe l’application, on ouvre le dossier d’un site, et on peut travailler.

![Écran Sites de Cecil Desktop : neuf sites présentés en cartes, avec l’état de leur build et de leur publication](../../assets/images/2026-12-29-cecil-desktop/sites.png "Tous les sites, avec l’état de leur build et de leur publication")

L’application couvre tout le cycle de vie d’un site :

- **créer** un site vide, à partir d’une démo ou d’un thème ;
- **écrire** en Markdown, avec un formulaire pour le front matter et le rendu à côté du texte ;
- **prévisualiser** dans le navigateur, avec rechargement automatique ;
- **générer** le site et consulter les logs, puis diagnostiquer la configuration ou le front matter ;
- **synchroniser** le site avec son dépôt Git, sans installer Git ;
- **publier** sur Netlify, Vercel, GitHub Pages, AWS S3 ou un serveur SFTP, en n’envoyant que les fichiers modifiés.

![Éditeur de Cecil Desktop : arborescence des pages à gauche, texte Markdown au centre, rendu à droite](../../assets/images/2026-12-29-cecil-desktop/content.png "L’éditeur Markdown et le rendu de la page")

L’application travaille directement sur les fichiers du site, sans rien déplacer ni convertir. Le site reste un projet Cecil standard : on peut continuer à utiliser son éditeur de code et la commande `cecil build`, ou se passer de l’application du jour au lendemain.

## Le mode Rédaction

Un rédacteur n’a pas besoin de s'inquiéter de la configuration, du thème ou des logs de build. Le mode Rédaction les retire de l’interface et ne garde que quatre sections : l’accueil, le contenu, les médias et la publication.

![Accueil du mode Rédaction : page à reprendre, pages récentes et bouton de publication](../../assets/images/2026-12-29-cecil-desktop/writing.png "L’accueil du mode Rédaction")

Le responsable du site décrit ce mode dans un fichier `.cecil-desktop.yml`, versionné avec le site. Voici par exemple une version simplifiée de celui de ce blog :

```yaml
mode: writing       # ouvre le site en mode Rédaction
contact: Arnaud     # le responsable, affiché aux rédacteurs
writing:
  sections:         # les sections modifiables
    - blog
    - /
targets:            # les cibles de publication partagées
  - name: Production
    provider: netlify
    site: arnaudligny
```

Ce fichier ne contient aucun jeton : chaque rédacteur publie avec son propre compte chez l’hébergeur.

> Note : le mode Rédaction simplifie l’interface, il ne protège pas le site. Chacun peut revenir en mode Gestion sur son ordinateur.

## Un assistant IA, si vous le voulez

L’éditeur propose un assistant pour corriger, reformuler, raccourcir ou traduire un passage, écrire à partir d’une consigne, ou suggérer une description et un texte alternatif.

![Paragraphe reformulé par l’assistant IA : le texte actuel et la proposition sont comparés, avec les boutons Accepter et Rejeter](../../assets/images/2026-12-29-cecil-desktop/assistant.png "Une proposition de l’assistant, à accepter ou à rejeter")

J’ai posé trois règles :

- **l’auteur a le dernier mot** : chaque proposition s’affiche en comparaison avec le texte, et rien n’est écrit sans accord ;
- **pas d’intermédiaire** : on utilise sa propre clé (Anthropic, OpenAI, Mistral…) et les demandes partent directement chez le fournisseur, ou restent sur l’ordinateur avec un modèle local (Ollama, LM Studio) ;
- **il reste optionnel** : sans compte configuré, rien n’est envoyé, et on peut le désactiver site par site.

Un guide de rédaction, simple fichier Markdown versionné avec le site, lui indique le ton, le vocabulaire et la typographie à respecter.

## Sous le capot

Cecil est écrit en PHP, et je voulais appeler directement son API plutôt que de piloter une commande. [NativePHP](https://nativephp.com) s’est imposé : il empaquette une application Laravel avec Electron et un binaire PHP.

| Rôle                | Outil                                |
| ------------------- | ------------------------------------ |
| Socle desktop       | NativePHP Desktop (Electron)         |
| Application         | Laravel, SQLite                      |
| Interface           | Livewire, Flux, Tailwind CSS         |
| Éditeur             | CodeMirror                           |
| Génération du site  | Cecil, en dépendance Composer        |
| Synchronisation Git | isomorphic-git                       |
| Tests et releases   | PHPUnit, GitHub Actions              |

La principale contrainte vient du serveur PHP interne, qui traite une seule requête à la fois : une tâche longue exécutée dans une requête gèlerait toute la fenêtre. Les builds, les previews et les publications tournent donc dans des processus séparés, qui écrivent leur état en base et leurs logs dans un fichier que l’interface vient lire.

Quant aux jetons des hébergeurs et aux clés d’API, ils sont chiffrés avec le trousseau du système.

## Une réalisation avec Claude Code

Le premier commit date de fin octobre 2026, et la version 0.26.0 du 22 décembre. Je n’aurais pas tenu ce rythme seul : l’essentiel du code a été écrit avec [Claude Code](https://claude.com/claude-code).

Cela ne dispense pas de méthode, au contraire :

1. **un plan** (`PLAN.md`) fixe les objectifs, les décisions d’architecture, les risques et les jalons ;
2. **un prototype technique** a d’abord levé les risques : générer un site avec le PHP embarqué, lancer la preview, produire un installeur ;
3. **une note de cadrage** précède les sujets délicats : besoin, contraintes, options, décision ;
4. **une issue par tâche**, puis une pull request avec ses tests ;
5. **un fichier `AGENTS.md`** rassemble les règles d’architecture et les pièges déjà rencontrés, pour que l’agent ne les redécouvre pas à chaque session.

Mon travail s’est déplacé : moins de code à taper, davantage de cadrage, d’arbitrages et de relecture.

## Gratuit, et une version Pro

La version gratuite n’est pas une démonstration : le nombre de sites est illimité, et l’édition, la preview, la publication (une cible par site), la synchronisation Git et le mode Rédaction sont inclus.

[Cecil Desktop Pro](https://desktop.cecil.app/fr/docs/pro/) s’adresse aux freelances et aux agences qui gèrent les sites de leurs clients. Pour 59 € par an, cinq sites au choix bénéficient :

- du profil de rédaction complet : sections modifiables, droits sur les pages et cibles partagées ;
- des diagnostics SEO et liens ;
- du formulaire du schéma de pages ;
- de l’assistant IA ;
- de plusieurs cibles de publication (production, recette…).

Les rédacteurs, eux, n’ont jamais besoin de licence. Et si l’abonnement s’arrête, ce qui est déjà en place reste utilisable.

**Pendant la bêta, toutes les fonctions sont ouvertes sans licence**, et la version Pro n’est pas encore en vente. Elle contribuera à financer le développement de Cecil, qui reste open source.

## Et la suite ?

La priorité est la signature de l’application. En attendant, Windows et macOS affichent un avertissement à l’installation, sauf avec la version du [Microsoft Store](https://apps.microsoft.com/detail/9NM1GQ85XX94?hl=fr-fr). Les mises à jour automatiques sur macOS en dépendent aussi. Une version Linux est également prévue.

C’est le bon moment pour l’essayer et me dire ce qui manque, ou ce qui coince, depuis le menu **Aide › Envoyer un retour**.

- Télécharger l’application : <https://desktop.cecil.app/fr/>
- Lire la documentation : <https://desktop.cecil.app/fr/docs/>
- Découvrir Cecil : <https://cecil.app>
