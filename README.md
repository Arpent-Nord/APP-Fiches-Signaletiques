# Fiches signalétiques — réseau de points de contrôle

Module de la [boîte à outils Arpent-Nord](https://arpent-nord.github.io/) · Arpent-Nord construction et MECATECH Arpentage.

**Ouvrir l'outil :** https://arpent-nord.github.io/APP-Fiches-Signaletiques/

Version 0.9 (2026-12-17) · Réservé aux calculateurs et aux chefs arpenteurs · Ordinateur avec Chrome ou Edge.

## À quoi sert l'outil

Produire et tenir à jour les fiches signalétiques des stations et des repères d'un contrat, et les publier dans la base des stations commune aux deux entités.

- Importe les coordonnées : CSV Emlid, PNEZD / PENZD, tableau de stations en PDF (ex. MTQ) ou liste collée.
- Associe les photos (HEIC accepté), situe chaque point sur une carte et produit sa fiche : système de référence, type, prisme, coordonnées, rattachement, état de la station.
- Classe chaque point : réseau primaire (4 décimales), réseau secondaire (3 décimales), point fourni au contrat (tel que reçu). Indique les points hauts.
- Précise où est la station et comment s'y rendre : milieu (en surface, souterraine, intérieur d'un bâtiment, sur toiture), station non visible ou masquée, accès requis ou visé seulement, note d'accès (personne-ressource, clé, permission) et note de repérage. Une station souterraine ou intérieure est marquée « station totale seulement (pas de GNSS) ».
- Enregistre dans le dossier du contrat un PDF par point, le projet et l'index de la base des stations.
- Traite les signalements du terrain (station détruite, endommagée, introuvable, déplacée) : confirmation ou rejet au bureau, jamais de changement sans confirmation.

## Où vont les fichiers

Dans le dossier du contrat ouvert, selon la norme NDA-001 :

```
<CONTRAT> - <CLIENT> - <SITE>\02_IMPLANTATION\01_STATIONS\FICHES_SIGNALETIQUES\
    FICHES_<CONTRAT>_RESEAU.json      projet (points, système, noms des photos)
    PHOTOS\<MATRICULE>_<n>.jpg        photos des points (depuis la v0.9)
    STATIONS_<CONTRAT>.geojson        index pour la base des stations
    PDF\<CONTRAT>_<MATRICULE>_FICHE_R<REV>.pdf
    SIGNALEMENTS\                     signalements reçus (déposés par Gestion des levés)
    SIGNALEMENTS\TRAITES\             signalements confirmés ou rejetés
```

L'outil n'écrit que dans le dossier du contrat ouvert. Le dossier `02_IMPLANTATION\01_STATIONS` doit déjà exister (créé par l'administration).

## Confidentialité

Les fichiers restent sur l'appareil et dans SharePoint : rien n'est envoyé sur Internet, sauf les tuiles du fond de carte (OpenStreetMap). Ce dépôt est public : il ne contient et ne doit contenir **aucune donnée de mandat** (coordonnées, photos, projets .json, PDF, logos de clients).

## Fichiers du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | L'application (un seul fichier). |
| `README.md` | Ce document. |

## Historique

| Version | Date | Résumé |
|---|---|---|
| 0.9 | 2026-12-17 | Milieu de la station (surface, souterraine, intérieur, toiture), non visible / masquée, accès requis ou visé seulement, notes d'accès et de repérage : formulaire, bandeau sur la fiche, contours sur la carte, base des stations (`milieu`, `non_visible`, `visibilite_note`, `acces_requis`). Type « Clou PK »; « monument » dans la description = piédestal. Constantes par défaut du mini-prisme et du ball prism (Leica +17,5 mm, absolue −16,9 mm). Menu « Modifier les points cochés ». Photos gardées dans `FICHES_SIGNALETIQUES\PHOTOS\` (projet .json allégé). Fond plan imposé sur les fiches. Correctif : photo nommée `ST-1.jpg`. |
| 0.8 | 2026-12-04 | Signalements du terrain : lecture à l'ouverture du contrat, pastilles, Confirmer (état, révision +1, fiche et base republiées) ou Rejeter avec motif, classement dans `SIGNALEMENTS\TRAITES\`, historique de l'état. |
| 0.7 | 2026-12-04 | État de la station (bonne, endommagée, détruite, introuvable, déplacée, à vérifier); index `STATIONS_<CONTRAT>.geojson` et bouton « Publier dans la base des stations ». |
| 0.6 | 2026-12-04 | Lecture des tableaux de stations en PDF (ex. MTQ) et des listes collées; type « Repère / borne ». |
| 0.5 | 2026-11-05 | Classes de points et précision des coordonnées; points fournis au contrat. |
| 0.4 | 2026-11-05 | Point haut séparé du type de prisme; « Ball prism »; remplacement robuste des PDF. |
| 0.3 | 2026-11-05 | Dossier du contrat et un PDF par point. |
| 0.1–0.2 | 2026-11-05 | Première version; lecture tolérante des fichiers de points. |

## À venir

Guide d'utilisation; carte des stations et signalement sur le terrain dans la boîte à outils.

---
Une question sur l'outil : consultez son guide (à venir), puis votre responsable de bureau.
