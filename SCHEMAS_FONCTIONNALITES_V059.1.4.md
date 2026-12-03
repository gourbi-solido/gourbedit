# Schémas des fonctionnalités — Gourbedit V059.1.4

Ce document complète le manuel utilisateur par des schémas de lecture rapide. Ils décrivent les parcours de l’utilisateur, l’organisation des contenus et les liens entre le tableau et les sections chronologiques.

## 1. Vue d’ensemble de l’application

```text
┌──────────────────────┐
│      Fichier         │
│ Nouveau / local /    │
│ GitHub / glisser-    │
│ déposer              │
└──────────┬───────────┘
           │ charger une fiche HTML
           ▼
┌──────────────────────────────────────────┐
│              Gourbedit                   │
│                                          │
│  1. En-tête et introduction              │
│  2. Tableau récapitulatif                │
│  3. Sections, variantes et photos        │
│  4. Pied de page                         │
└──────────────────┬───────────────────────┘
                   │ modifier les champs
                   ▼
        ┌────────────────────────┐
        │ Édition ⇄ Aperçu       │
        │ Vérifier le rendu HTML│
        └────────────┬───────────┘
                     │ résultat validé
                     ▼
┌──────────────────────────────────────────┐
│ Enregistrer dans le fichier d’origine    │
│ Télécharger un fichier HTML              │
│ Sauver sur GitHub                        │
└──────────────────────────────────────────┘
```

L’aperçu sert à contrôler le rendu ; il ne remplace pas l’enregistrement ou l’export.

## 2. Parcours principal de travail

```text
[Démarrer]
    │
    ├── Nouvelle fiche
    ├── Ouvrir un fichier local (.html / .htm)
    ├── Ouvrir un fichier GitHub
    └── Glisser-déposer un fichier
            │
            ▼
     [Modifier le contenu]
            │
            ├── Partie 1 : titres et introduction
            ├── Partie 2 : tableau, lignes et colonnes
            ├── Partie 3 : chapitres, variantes et photos
            └── Partie 4 : forum et date
                    │
                    ▼
             [Aperçu de la fiche]
                    │
             ┌──────┴──────┐
             │             │
        Anomalies ?       Non
             │             │
       Corriger puis      ▼
        recontrôler   [Enregistrer / Télécharger /
                       Sauver sur GitHub]
```

## 3. Organisation d’une fiche : quatre parties

```text
FICHE D’ÉTUDE HTML
│
├── 1. EN-TÊTE ET INTRODUCTION
│   ├── Titre de l’onglet
│   ├── Sous-titre
│   ├── Titre principal (H1)
│   └── Paragraphes d’introduction
│
├── 2. TABLEAU RÉCAPITULATIF
│   ├── Colonnes et lignes
│   ├── Réf. ID
│   └── Variantes synthétisées
│
├── 3. SECTIONS CHRONOLOGIQUES
│   └── Section
│       └── Bloc / conditionnement
│           └── Variante
│               └── Galerie(s) de photos
│
└── 4. PIED DE PAGE
    ├── Nom et URL du forum
    └── Mention de mise à jour
```

## 4. Réf. ID : lien entre le tableau et les chapitres

La Réf. ID sert de clé de correspondance. Les identifiants doivent être cohérents entre le tableau et les sections chronologiques.

```text
┌─────────────────────────────┐
│ Partie 2 — Tableau           │
│                             │
│ Réf. ID : SOL-...           │
│ Véhicule, caractéristiques… │
└──────────────┬──────────────┘
               │ Réf. ID identique
               ▼
┌─────────────────────────────┐
│ Partie 3 — Sections          │
│                             │
│ Chapitre / variante portant │
│ la même Réf. ID             │
│ Description et galerie(s)   │
└─────────────────────────────┘
```

Deux commandes assistent cette relation :

```text
[Chapitres auto (par Réf. ID)]
    → crée les chapitres manquants à partir des Réf. ID du tableau
    → établit les liens correspondants
    → nécessite une vérification des titres, périodes et associations

[Récap variantes]
    → reprend des informations du tableau
    → actualise les récapitulatifs des variantes
    → nécessite une relecture des textes générés
```

## 5. Tableau : actions sur les colonnes et les lignes

### Colonnes

```text
Colonne existante
      │
      ├── Déplacer       → change son ordre
      ├── Insérer        → ajoute une colonne avant / après
      ├── Masquer        → la retire de l’affichage, conserve les données
      └── Supprimer      → retire la colonne et peut effacer ses données
```

```text
MASQUER ≠ SUPPRIMER

Masquer  : données conservées ──► colonne réaffichable avec « Tout afficher »
Supprimer: colonne et contenu retirés ──► action destructive, à vérifier
```

### Lignes

```text
Choisir une position
       │
       ├── ▲ / ▼ ou poignée rouge : déplacer le repère d’insertion
       │
       └── Insérer
             ├── presse-papiers vide → crée une ligne vide
             └── ligne copiée       → colle la ligne à cette position
```

Après insertion, déplacement ou suppression d’une ligne, contrôler les Réf. ID et les cellules fusionnées.

### Standardisation

```text
Tableau chargé
     │
     ▼
Comparer au modèle MODELE_ETUDE_VIERGE.html
     │
     ├── Vérifier le mapping des colonnes
     ├── Examiner la construction de la Réf. ID
     ├── Renseigner FABRICANT / SÉRIE si connus
     ├── Examiner l’extraction ID / Rang / Sous-rang
     └── Confirmer ou annuler
             │
             ▼
       Contrôler le tableau et l’aperçu
```

## 6. Photos : de l’URL à la galerie

```text
[Ajouter des photos (URL)]
             │
             ▼
┌─────────────────────────────────┐
│ Saisir une légende commune      │
│ Coller une URL d’image par ligne│
└───────────────┬─────────────────┘
                │ Ajouter
                ▼
┌─────────────────────────────────┐
│ Galerie de la variante          │
│ Vignettes, ordre et légendes    │
└───────────────┬─────────────────┘
                │ Aperçu
                ▼
       Vérifier affichage et ordre
```

Les adresses doivent pointer directement vers les images. Une galerie peut contenir plusieurs photos ; vérifier les vignettes et les légendes après ajout.

## 7. Aperçu et sorties du document

```text
Contenu modifié
      │
      ▼
[Aperçu dans l’iframe]
      │
      ├── Vérifier titres, tableau, chapitres, photos, liens et pied de page
      └── Corriger si nécessaire, puis contrôler à nouveau
              │
              ▼
         Choisir une sortie
              ├── Enregistrer → fichier d’origine, si disponible
              ├── Télécharger → fichier HTML sur l’ordinateur
              └── Sauver sur GitHub → dépôt configuré et jeton requis
```

Une alerte de conformité du tableau peut s’afficher avant une sauvegarde. Lire les différences, puis choisir d’annuler, de standardiser ou de poursuivre lorsque l’option est disponible.

## 8. Repères rapides : action et effet

| Action | Effet principal | À contrôler |
|---|---|---|
| Ouvrir / glisser-déposer | Charge une fiche existante | Nom du fichier chargé |
| Édition | Affiche les formulaires | Rubrique sélectionnée |
| Aperçu | Affiche le rendu de la fiche | Ensemble du document |
| Masquer une colonne | Cache sans supprimer les données | Liste des colonnes masquées |
| Supprimer une colonne | Retire colonne et contenu | Confirmation et sauvegarde préalable |
| Chapitres auto | Crée les chapitres manquants d’après les Réf. ID | Liens et périodes |
| Récap variantes | Actualise les résumés à partir du tableau | Exactitude des textes générés |
| Ajouter des photos | Ajoute des images à une galerie | URLs directes, légendes, ordre |
| Télécharger / enregistrer | Produit ou conserve le HTML | Réouverture du fichier exporté |
