# Module « Fiches signalétiques » – réseau de points de contrôle (v0.7, 2026-12-04)

But : application de la boîte à outils (accès Bureau → Gestion des contrats), sous la responsabilité des calculateurs / chef arpenteur. Devient la base de données des stations AN + MECATECH (fiche de modifications du projet RODAGE, 2026-12-04, dans les instructions du projet).

## Base des stations et signalements — décisions de René (2026-12-04)
- Ordre accepté : **v0.7** = demandes 6 + 1 à 5 (+7) · **v0.8** = 9 à 11 (signalements) · **guide** = 8.
- Codes d'état sans accents : `bonne`, `endommagee`, `detruite`, `introuvable`, `deplacee`, `a_verifier` (libellés accentués à l'affichage). À utiliser aussi par la boîte à outils.
- Pas de champ `numeroOfficiel` : tant que le point n'est pas localisé, le nom de point sert de matricule (ex. 91KSL24); la carte regroupe par matricule / numeroNDA.
- Projection : toujours celle du contrat (pas de projection par point).
- `fiche` écrit seulement si le PDF de la révision courante existe dans PDF\ (sinon listé « sans PDF »).
- Index : ajouter `pointHaut`, `acces`, `fournisseur`, `etat_note`.
- Guide : créer `guide.html` dans le dépôt (au modèle des autres modules) + date de version au bas de page.
- Nom des signalements : proposer au projet RODAGE d'ajouter l'heure (`SIGNALEMENT_<AAMMJJ-HHMM>_<CONTRAT>_<MATRICULE>.json`) pour éviter les écrasements.

## Livré en v0.7 (2026-12-04)
- **État de la station** (distinct du statut VV/VC/VA) : `etat`, `etat_date`, `etat_par`, `etat_note`, `historique_etat` [{date, etat, par, source: bureau|signalement, signalement}]. Éditeur (section « État de la station », historique affiché), colonne État dans le tableau (vert / orange / rouge), symbole grisé sur les cartes, ligne « État de la station » sur la fiche + bandeau rouge « Station détruite / introuvable / déplacée — ne plus utiliser » (orange « vérifier avant usage » pour endommagée / à vérifier). Changer l'état ne change pas la révision (rappel affiché). Projets anciens migrés à `bonne`.
- **Index `STATIONS_<CONTRAT>.geojson`** (schéma AN-STATIONS-INDEX/1) écrit dans FICHES_SIGNALETIQUES\ à chaque Enregistrer, après Générer les PDF, et par le bouton **« Publier dans la base des stations »** (sans régénérer les PDF). En-tête : contrat, nom_dossier, entite, client, site, maj, version_app, nb_stations, centroide, bbox. Features : points VV seulement, géométrie WGS84 7 décimales, propriétés id, matricule, numeroNDA, type, type_lib, reseau, statut, etat*, revision, date, description, localisation, acces, pointHaut, fournisseur, codeSource, systemeSource, n, e, z, proj, fiche.
- Contrôle Québec (lat 44–63, long −80 à −56) : points hors Québec non écrits; si aucun point dans le Québec, l'index existant n'est pas modifié; si une partie seulement, confirmation demandée.
- Bas de page : « v0.7 (2026-12-04) ».
- Essais faits (OPFS simulé) : index créé avec 10 stations (1 VC exclue), ST205 « détruite » dans l'index et sur la fiche, chemin `fiche` présent pour les 2 PDF générés, projection volontairement fausse (UTM 17) → index conservé.
- Exemple remis : `STATIONS_MA-26-0461_exemple.geojson` (pour le projet RODAGE).

## Import des tableaux de stations (v0.6)
- Exemple : MTQ « 154-22-0582, Sainte-Marie », SCOPQ MTM zone 7, NAD83 / SCRS, CGVD28, F.C. 0.9998975; codes RCS / RAL / RGI, méthodes (GPS-RTK, NIV…), ligne Validation (91KSL24, écarts).
- PDF (pdf.js 3.11.174, pages tournées) ou texte collé; espaces de milliers; propose « points fournis » (MTQ) et la reprise du système si celui du contrat est vide.
- Champs : systemeSource, codeSource, methodePlani, methodeAlti, validation. Type « Repère / borne ».

## Règles de classement et de précision (René, 2026-11-05)
- Primaire 4 décimales · secondaire arrondi à 3 · fourni tel que reçu. Valeur complète conservée dans le .json.

## EN RÉFLEXION — systèmes de coordonnées (ne rien coder avant décision)
- Proposition : systèmes comme objets par contrat (géodésique, projet/client, fourni, local facteur 1 par point d'origine ou station libre, arbitraire 5000/3000/100, calibré GNSS); coordonnées multiples par point; position approximative (GPS cellulaire ou carte) pour situer un réseau local; calibration de site (ex. CAN-NET sur le réseau du REM, secteur DM).

## Publication
- Dépôt `Arpent-Nord/APP-Fiches-Signaletiques`, `index.html` → https://arpent-nord.github.io/APP-Fiches-Signaletiques/ (v0.6 en ligne confirmée le 2026-12-04, identique au fichier remis; v0.7 remise à téléverser).
- Accueil : tuile `#t-fiches` dans `arpent-nord.github.io/index.html`.
- Aucune donnée de mandat dans le code public; .json, .geojson, PDF, photos, signalements restent dans SharePoint.

## Emplacement dans le contrat
- `<CONTRAT> - <CLIENT> - <SITE>\02_IMPLANTATION\01_STATIONS\FICHES_SIGNALETIQUES` : `FICHES_<CONTRAT>_RESEAU.json`, `STATIONS_<CONTRAT>.geojson`, `PDF\<CONTRAT>_<MATRICULE>_FICHE_R<REV>.pdf`, (v0.8) `SIGNALEMENTS\` et `SIGNALEMENTS\TRAITES\`.

## Modèle de données (schéma AN-FICHES-SIGNALETIQUES/1)
Identifiant = contrat + matricule (+ id interne stable). Champs : matricule, numeroNDA, type, reseau (primaire | secondaire | fourni), statut (VV/VC/VA), etat, etat_date, etat_par, etat_note, historique_etat[], fournisseur, refFournie, systemeSource, codeSource, methodePlani, methodeAlti, validation, revision, date, chainage, n/e/z, pointHaut, acces, prisme{…}, refPlani, refAlti, localisation, note, description, verif, photos[], photoMain.

## Types et symboles
Piédestal carré bleu, Équerre triangle bleu, Connecteur Leica --o rouge; Prisme circulaire cercle violet pointé, Ball prism rond magenta, Cible + vert, Mini-prisme étoile bleu-cyan, Repère / borne losange gris foncé, Autre gris. Point haut : badge orange. Station hors service : symbole grisé.

## À venir
- v0.8 : signalements (lecture SIGNALEMENTS\*.json, pastilles, Confirmer → état + révision +1 + PDF + index, Rejeter avec motif, déplacement dans TRAITES\, historique).
- guide.html.
- Recherche par matricule tous contrats, export vers le levé (GNSS), dernier dossier mémorisé, import du système (.txt).
