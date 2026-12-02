# Manuel utilisateur complet — Gourbedit V059.1.4

> Guide d’utilisation des quatre parties de la fiche d’étude : **1. En-tête et introduction**, **2. Tableau récapitulatif**, **3. Sections chronologiques, variantes et photos**, **4. Pied de page et date de mise à jour**.
>
> Manuel rédigé à partir de l’interface et des fonctions visibles dans `gourbedit_V059.1.4.html`. Les schémas d’écran ci-dessous sont des **maquettes explicatives**, et non des captures d’écran réelles.

## Sommaire

1. [À quoi sert Gourbedit ?](#1-à-quoi-sert-gourbedit-)
2. [Première ouverture et chargement d’une fiche](#2-première-ouverture-et-chargement-dune-fiche)
3. [Repères dans l’interface](#3-repères-dans-linterface)
4. [Partie 1 — Titre, sous-titre et introduction](#4-partie-1--titre-sous-titre-et-introduction)
5. [Partie 2 — Tableau récapitulatif des variantes](#5-partie-2--tableau-récapitulatif-des-variantes)
6. [Partie 3 — Sections chronologiques, variantes et photos](#6-partie-3--sections-chronologiques-variantes-et-photos)
7. [Partie 4 — Pied de page et date de mise à jour](#7-partie-4--pied-de-page-et-date-de-mise-à-jour)
8. [Aperçu, enregistrement et export](#8-aperçu-enregistrement-et-export)
9. [Scénario de travail conseillé](#9-scénario-de-travail-conseillé)
10. [Dépannage et précautions](#10-dépannage-et-précautions)
11. [Aide-mémoire des commandes](#11-aide-mémoire-des-commandes)

---

## 1. À quoi sert Gourbedit ?

Gourbedit V059.1.4 est un éditeur visuel de fiches d’étude Solido au format HTML. Il lit une fiche existante, en présente les principaux contenus dans des formulaires spécialisés, puis permet de produire une fiche HTML mise à jour.

L’éditeur sépare le contenu en quatre rubriques principales. Le menu latéral permet de faire défiler la zone d’édition jusqu’à la rubrique voulue.

```mermaid
flowchart LR
    A[Ouvrir ou créer une fiche HTML] --> B[1. En-tête et introduction]
    B --> C[2. Tableau des variantes]
    C --> D[3. Chronologie, variantes et photos]
    D --> E[4. Pied de page]
    E --> F[Aperçu réel]
    F --> G[Enregistrer, télécharger ou publier]
    C -. Références ID .-> D
```

L’éditeur et la fiche produite sont deux vues différentes :

- **Édition** : les champs et outils servent à modifier la fiche.
- **Aperçu** : l’iframe montre le rendu de la fiche destinée au lecteur.

Les changements doivent être enregistrés ou exportés pour devenir une nouvelle version du fichier HTML. L’aperçu sert à contrôler le résultat, pas à remplacer l’enregistrement.

## 2. Première ouverture et chargement d’une fiche

### 2.1 Écran d’accueil

Au démarrage, l’éditeur affiche un écran d’accueil et indique qu’aucun fichier n’est chargé. Chargez une fiche de l’une des façons suivantes :

1. **Glisser-déposer** : déposez un fichier `.html` ou `.htm` dans la fenêtre de Gourbedit.
2. **Menu `Fichier` → `Ouvrir un .html`** : choisissez un fichier sur l’ordinateur.
3. **Menu `Fichier` → `Ouvrir un fichier GitHub`** : saisissez ou sélectionnez une fiche publiée dans le dépôt configuré.
4. **Menu `Fichier` → `Nouvelle fiche`** : démarrez une fiche vierge au lieu de charger une fiche existante.

Le dépôt d’un fichier affiche un voile de glisser-déposer et l’éditeur annonce qu’il chargera les données et photos. Les fichiers d’entrée acceptés par le sélecteur sont `.html` et `.htm`.

```text
┌───────────────────────────────────────────────────────────────┐
│ Fichier ▼       [ Édition ] [ Aperçu ]                       │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│                   Bienvenue dans l’Éditeur Solido             │
│                                                               │
│      Déposez un fichier .html ici, ou utilisez Fichier.       │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

### 2.2 Vérifier le chargement

Après l’ouverture, vérifiez le nom du fichier affiché dans l’en-tête de l’application. Parcourez les quatre rubriques : si le document source contient une partie absente ou une structure atypique, l’éditeur peut présenter un avertissement ou des champs vides. Ne concluez pas qu’une donnée a été supprimée avant d’avoir vérifié l’aperçu et le fichier exporté.

### 2.3 Navigation entre les rubriques

Le menu latéral de l’éditeur propose les raccourcis suivants :

1. **En-tête & Intro** → partie 1.
2. **Tableau récapitulatif** → partie 2.
3. **Section(s) & Galerie(s)** → partie 3.
4. **Bas de page & Forum** → partie 4.

Les liens de sections chronologiques sont également construits dans le panneau latéral lorsque des sections existent. Sur ordinateur, le bouton de réduction permet de gagner de la place ; les libellés disparaissent alors, mais les icônes de navigation restent accessibles. Sur petit écran, la barre latérale s’adapte à la largeur disponible.

## 3. Repères dans l’interface

```text
┌──────────────────────────────────────────────────────────────────────────┐
│ Fichier ▼   [Édition] [Aperçu]       Éditeur Visuel    nom-du-fichier    │
├──────────────────┬───────────────────────────────────────────────────────┤
│ RUBRIQUES        │  Zone d’édition défilante                             │
│                  │                                                       │
│ 1 En-tête/Intro  │  ┌─────────────────────────────────────────────────┐  │
│ 2 Tableau        │  │ 1. Titre, Sous-titre & Introduction              │  │
│ 3 Sections       │  │ Formulaires et contrôles de la rubrique active    │  │
│ 4 Pied de page   │  └─────────────────────────────────────────────────┘  │
│                  │                                                       │
│ Sections créées  │  ┌─────────────────────────────────────────────────┐  │
│                  │  │ 2. Tableau récapitulatif                         │  │
│                  │  │ Outils de colonnes, tri, insertion et édition    │  │
│                  │  └─────────────────────────────────────────────────┘  │
└──────────────────┴───────────────────────────────────────────────────────┘
```

La fenêtre principale conserve un bandeau supérieur avec le menu **Fichier** et le sélecteur de mode **Édition / Aperçu**. En édition, le contenu est une longue page défilante ; les quatre boutons latéraux servent à atteindre rapidement chaque partie.

Les infobulles natives de nombreux boutons apparaissent au survol. Elles sont aussi généralement consultables en donnant le focus au contrôle avec la touche `Tab`.

## 4. Partie 1 — Titre, sous-titre et introduction

### 4.1 Rôle de la partie

Cette rubrique édite les éléments d’ouverture de la fiche : le titre d’onglet du navigateur, le sous-titre affiché sous le titre, le titre principal de l’étude et les paragraphes d’introduction.

### 4.2 Maquette de l’écran

```text
┌─────────────────────────────────────────────────────────────────┐
│ 1. Titre, Sous-titre & Introduction                             │
├─────────────────────────────────────────────────────────────────┤
│ Titre de l’onglet navigateur     Sous-titre (bandeau beige)      │
│ [Étude Réf. 46 …              ] [Étude chronologique …        ] │
│                                                                 │
│ Titre principal de l’étude (H1)                                 │
│ [Étude Réf. 46 Rolls Royce Phantom III cabriolet fermé        ] │
│                                                                 │
│ Paragraphes d’introduction     [+ Source B. AZEMA] [+ Paragraphe]│
│ 1. [Texte éditable........................................] [×] │
│ 2. [Texte éditable........................................] [×] │
└─────────────────────────────────────────────────────────────────┘
```

### 4.3 Champs du titre

- **Titre de l’onglet navigateur** : texte affiché dans l’onglet du navigateur et utilisé comme titre HTML du document exporté. Il peut inclure la référence et le modèle.
- **Sous-titre (bandeau beige)** : courte ligne de contexte sous le titre principal. Exemple : « Étude chronologique des conditionnements ».
- **Titre principal de l’étude (H1)** : titre visible en tête de la fiche publiée. Il identifie l’étude pour le lecteur.

Le titre d’onglet et le H1 sont distincts : modifier l’un ne remplace pas l’autre. Renseignez les deux pour éviter un onglet générique et une page sans titre.

### 4.4 Paragraphes d’introduction

Chaque paragraphe dispose de sa propre zone de texte. Le contenu peut être saisi ou modifié indépendamment des autres paragraphes.

- **`+ Ajouter un paragraphe`** crée une zone de texte vide.
- **`+ Insérer Source B. AZEMA`** ajoute une mention préremplie : `Source : 'Les jouets Solido 1957-1991' B. AZEMA`, avec le titre de l’ouvrage en italique dans le HTML généré.
- **Bouton de suppression** à droite du paragraphe : retire ce paragraphe de l’introduction.
- L’ordre affiché dans la liste est l’ordre de lecture dans la fiche produite.

Le champ de paragraphe accepte du HTML selon l’indication de l’interface. Par exemple, `<i>texte</i>` permet l’italique et `<strong>texte</strong>` le gras. Gardez les balises simples et équilibrées ; en cas de doute, contrôlez toujours le résultat dans **Aperçu**.

### 4.5 Procédure de rédaction

1. Remplissez le titre d’onglet.
2. Saisissez le sous-titre.
3. Rédigez le H1 de la fiche.
4. Ajoutez les paragraphes dans l’ordre souhaité.
5. Insérez la mention de source avec le bouton prévu, puis vérifiez son libellé.
6. Passez en aperçu pour vérifier les retours à la ligne, les accents et le formatage.

**Conseil éditorial :** placez dans l’introduction le contexte général de l’étude et ses sources. Réservez les détails propres à une variante pour les colonnes du tableau et les blocs de la partie 3.

## 5. Partie 2 — Tableau récapitulatif des variantes

### 5.1 Rôle et structure

Le tableau synthétise les variantes. Dans l’éditeur, ses cellules sont modifiables directement et les cellules fusionnées sur plusieurs lignes sont représentées par des contrôles dédiés. La structure de colonnes dépend du document chargé ; la fenêtre de standardisation, elle, compare le tableau au modèle standard de 29 colonnes.

```text
┌───────────────────────────────────────────────────────────────────────────┐
│ 2. Tableau récapitulatif des variantes                                    │
├───────────────────────────────────────────────────────────────────────────┤
│ [Colonnes (x/y)] [Trier par Réf. ID]  ▲ Insérer à position 3 sur 12 ▼ [▶]│
│ ┌────────┬───────────┬──────────────┬──────────┬──────────┬───────────┐  │
│ │Actions │ Réf.      │ Réf. ID      │ Condition│ Véhicule │ Remarques │  │
│ ├────────┼───────────┼──────────────┼──────────┼──────────┼───────────┤  │
│ │ 📋 ↑ ↓ │ 46        │ 46-01A       │ BAOT-IVa │ Rolls…   │ …         │  │
│ │ 📋 ↑ ↓ │ ↳ fusion  │ 46-01B       │ ↳ fusion │ ↳ fusion │ …         │  │
│ └────────┴───────────┴──────────────┴──────────┴──────────┴───────────┘  │
└───────────────────────────────────────────────────────────────────────────┘
```

Le schéma est simplifié : les intitulés réels des colonnes et le nombre de colonnes dépendent du fichier chargé. Faites défiler horizontalement si toutes les colonnes ne tiennent pas dans la fenêtre.

### 5.2 Modifier le contenu d’une cellule

Cliquez dans une cellule et éditez son contenu. Les champs longs — par exemple conditionnement, véhicule, remarques ou contenu multiligne — peuvent être présentés sous forme de zones de texte. Les autres cellules utilisent un champ plus compact. Les modifications portent sur le tableau de la fiche actuellement chargée.

La colonne **Réf. ID** sert de repère central pour identifier une variante et la relier aux chapitres chronologiques. Veillez à garder les mêmes références dans le tableau et dans les sections de la partie 3, surtout si les liens vers les chapitres sont activés.

### 5.3 Colonnes : affichage et organisation

Le bouton **Colonnes (x/y)** ouvre le panneau de visibilité des colonnes.

- Chaque colonne peut être affichée ou masquée via la liste de cases à cocher.
- **Masquer les colonnes vides** masque celles dont toutes les cellules sont vides.
- **Tout afficher** réaffiche toutes les colonnes.
- **Fermer** replie le panneau.
- Le compteur indique le nombre de colonnes affichées parmi le total.

Une colonne masquée est conservée dans les données du fichier, mais elle n’apparaît pas dans le tableau visible. Avant l’export, vérifiez ce choix : une colonne que vous souhaitez voir dans la fiche finale doit être réaffichée.

Les en-têtes de colonne sont éditables. Dans l’interface, des commandes associées à l’en-tête peuvent aussi servir à gérer ou réorganiser les colonnes. Une suppression de colonne est une opération destructive sur son contenu : vérifiez la confirmation avant de la valider.

### 5.4 Trier les lignes

**Trier par Réf. ID croissant** remet les lignes en ordre croissant d’après leur référence ID. Vérifiez le résultat après le tri, notamment si l’ordre initial racontait une chronologie particulière. Un tri par identifiant n’est pas nécessairement un tri par date de production.

### 5.5 Ajouter et insérer une ligne

La barre d’insertion comprend :

- les boutons **▲ / ▼** qui déplacent la position d’insertion ;
- le compteur **Insérer à la position N sur M** ;
- le bouton d’action qui ajoute une ligne vide à cette position, ou colle une ligne copiée si le presse-papiers de ligne est actif ;
- un indicateur rouge dans le tableau, déplaçable à la souris ou au pavé tactile, qui matérialise la position.

Le numéro de position correspond à un point d’insertion entre des lignes : une position au début insère avant la première ligne ; la position en fin ajoute après la dernière. Après insertion, l’éditeur place le curseur dans la cellule de référence ID lorsque possible.

Pour insérer : choisissez le point d’insertion, vérifiez l’indicateur rouge, puis cliquez sur **Insérer**. Renseignez toutes les colonnes nécessaires avant d’ajouter des fusions.

### 5.6 Copier, coller, déplacer et supprimer une ligne

Les commandes d’action d’une ligne permettent, selon la ligne et l’état du presse-papiers :

- **📋 Copier** : mémoriser les données de la ligne afin de les coller à une position choisie ;
- **Coller** : insérer la ligne copiée à la position d’insertion ;
- **↑ / ↓** : déplacer la ligne vers le haut ou vers le bas ;
- **✕** : supprimer la ligne.

Après un déplacement ou une suppression, contrôlez les fusions et les associations de références. L’insertion et la réorganisation peuvent modifier le contexte des lignes fusionnées.

### 5.7 Cellules fusionnées (rowspan)

Les colonnes communes à plusieurs variantes peuvent être fusionnées, par exemple une référence générale, un conditionnement ou un véhicule identique. Le bouton de fusion associé à la cellule active ou inactive cette continuité.

Une fusion affiche une valeur commune pour plusieurs lignes dans la fiche générée. Après une insertion, un déplacement ou une suppression dans le groupe, inspectez la fusion : il faut vérifier que la cellule commune couvre toujours les bonnes variantes et que le début du groupe n’est pas fusionné par erreur.

### 5.8 Standardiser le tableau au modèle

L’éditeur comporte une modale de standardisation par rapport à `MODELE_ETUDE_VIERGE.html`. Elle sert à comparer la structure du tableau ouvert au modèle de 29 colonnes et à associer les colonnes existantes aux colonnes attendues.

La modale propose notamment :

- un contrôle spécifique des **7 éléments de construction du Réf. ID** ;
- un résumé des différences entre le tableau actuel et le modèle ;
- un tableau de correspondance : colonne standard, état actuel et colonne source à associer ;
- un champ facultatif de code **FABRICANT** (exemple `SOL`) ;
- un champ facultatif de code **SÉRIE** (exemple `100`) ;
- l’option d’extraire **ID**, **Rang** et **Sous rang** depuis une Réf. ID existante ;
- l’option de masquer les nouvelles colonnes techniques restées vides ;
- une commande de réinitialisation du mapping automatique.

**Procédure prudente :**

1. Lisez le résumé des différences.
2. Vérifiez chaque correspondance ; ne vous fiez pas uniquement au mapping automatique.
3. Complétez les codes fabricant et série uniquement si leur valeur est connue.
4. Choisissez si les segments ID/rang/sous-rang doivent être extraits.
5. Examinez les alertes, en particulier celles qui évoquent le Réf. ID ou GOURBIGEST.
6. Lancez la standardisation uniquement si le résultat prévu est compris.
7. Contrôlez le tableau et l’aperçu après migration.

Annuler la standardisation laisse le tableau tel quel ; un rappel de conformité peut réapparaître au moment d’une sauvegarde. Dans ce cas, les choix proposés permettent d’annuler l’opération, de standardiser ou de poursuivre sans standardiser, selon les boutons affichés.

## 6. Partie 3 — Sections chronologiques, variantes et photos

### 6.1 Hiérarchie des contenus

La partie 3 transforme les références du tableau en contenu éditorial organisé. Une section correspond généralement à une période ou à un type de boîte ; elle contient un ou plusieurs blocs ; chaque bloc contient des variantes ; chaque variante peut comporter une ou plusieurs galeries.

```mermaid
flowchart TD
    S[Section chronologique\nTitre + badge de date] --> B[Bloc / conditionnement\nNom + dates + référence de groupe]
    B --> V1[Variante A\nTitre + sous-titre]
    B --> V2[Variante B\nTitre + sous-titre]
    V1 --> G1[Galerie 1\nLégende + photos]
    V1 --> G2[Galerie 2\nDétail optionnel + photos]
    V2 --> G3[Galerie 1\nLégende + photos]
```

```text
┌───────────────────────────────────────────────────────────────────────┐
│ 3. Sections Chronologiques, Variantes & Photos                        │
│ [Chapitres auto] [Récap variantes] [+ Nouvelle Section]               │
├───────────────────────────────────────────────────────────────────────┤
│ SECTION : Réf. 46 — boîte vitrine BAOT-IVa     [dates] [↑ ↓ Supprimer]│
│  ├─ BLOC : BAOT-IVa / période / Réf. ID groupe                        │
│  │   ├─ VARIANTE : Réf. ID : 46-01A / couleur…                        │
│  │   │   └─ Galerie (3 photos) [légende] [+ Ajouter des photos (URL)] │
│  │   └─ VARIANTE : Réf. ID : 46-01B / couleur…                        │
│  └─ [+ Ajouter un bloc] [+ Ajouter une variante]                      │
└───────────────────────────────────────────────────────────────────────┘
```

### 6.2 Créer une section chronologique

Cliquez sur **`+ Nouvelle Section`**. Une nouvelle section est créée avec un premier bloc, une variante et une galerie vide afin de fournir une structure de départ.

Renseignez le titre de la section et, si pertinent, son badge de date. Exemples : `Réf. 46 : boîte vitrine bordeaux BAOT-IVa` et `12-1976 / 08-1978`. Utilisez les commandes de déplacement pour réordonner les sections ; supprimez une section uniquement après avoir vérifié tout son contenu.

Les liens de sections générés dans la navigation latérale permettent ensuite de rejoindre directement un chapitre.

### 6.3 Blocs et conditionnements

Un bloc représente le niveau intermédiaire, souvent un type d’emballage ou un groupe de variantes. Les champs disponibles dans les structures décrites par l’éditeur incluent le nom du bloc, ses dates, une référence de groupe et la date associée au groupe.

- **Ajouter un bloc / sous-boîte** ajoute un nouveau groupe dans la section.
- Les champs de référence de groupe et de période identifient le groupe, par exemple `Réf. ID : 46-01(x)` et `(12-1976 / 08-1978)`.
- **Supprimer le bloc** retire le groupe et ses variantes : contrôlez son contenu avant confirmation.

Selon la structure de la fiche chargée, l’interface peut distinguer un bloc standard d’une présentation simplifiée/à plat. Conservez le type de bloc déjà utilisé si vous modifiez une fiche existante, sauf si vous souhaitez volontairement changer sa présentation.

### 6.4 Variantes

Une variante comprend généralement :

- **Titre**, souvent la référence ID, par exemple `Réf. ID : 46-01A` ;
- **Sous-titre**, pour une précision descriptive, par exemple couleur de carrosserie et de châssis ;
- une ou plusieurs galeries associées.

**Ajouter une variante** crée une variante sœur dans le même bloc, avec une galerie initiale vide. **Supprimer la variante** retire aussi les galeries qui lui appartiennent. Faites correspondre exactement son identifiant au tableau récapitulatif.

### 6.5 Galeries et sous-galeries

Une variante peut contenir plusieurs galeries. Elles servent à séparer les vues principales d’un détail, comme un socle, une boîte ou un élément particulier.

- **Légende de galerie** : sous-titre affiché avant les photos, par exemple `Détail du socle`.
- **`+ Ajouter une galerie` / sous-galerie** : ajoute un groupe distinct d’images.
- **Supprimer la galerie** : retire cette galerie et son contenu.
- La liste montre le nombre de photos contenues dans la galerie.

Une galerie avec une légende descriptive améliore la compréhension, mais ne remplace pas la légende de chaque image dans le diaporama.

### 6.6 Ajouter des photos par URL

Le bouton **`+ Ajouter des photos (URL)`** ouvre une modale. Elle comprend :

1. **Légende commune** : texte prérempli ou saisi pour le diaporama de la série.
2. **Liens d’images** : collez une URL directe par ligne.
3. **Ajouter ces photos** : valide l’ajout à la galerie courante.
4. **Annuler / fermer** : abandonne l’ajout.

Des liens directs vers des fichiers image sont attendus. La modale cite les liens Postimg de la forme `https://i.postimg.cc/...jpg`. Vérifiez qu’une adresse ouvre bien l’image elle-même et qu’elle ne contient ni espace superflu ni texte d’accompagnement.

Après ajout, vérifiez le nombre d’images et la miniature. Une image hébergée sur un site externe nécessite une connexion et peut ne plus être disponible si l’hébergeur change le lien.

### 6.7 Légendes et ordre des photos

Chaque photo peut avoir une légende de diaporama. Les commandes de la vignette permettent, selon l’interface, de modifier cette légende, déplacer la photo dans la galerie ou la retirer. L’ordre visuel de la galerie devient l’ordre du diaporama : placez les vues de manière logique, puis prévisualisez-les.

### 6.8 Chapitres automatiques et récapitulatifs

- **`Chapitres auto (par Réf. ID)`** crée les chapitres correspondant aux Réf. ID présentes dans le tableau et dépourvues de chapitre, puis établit les liens du tableau vers ces chapitres. Il vise à éviter la création manuelle répétitive ; relisez ensuite titres, périodes, blocs et contenu photographique généré.
- **`Récap variantes`** actualise les récapitulatifs de variantes à partir des cellules renseignées du tableau. Utilisez-le après les changements de données du tableau, puis vérifiez que le texte obtenu est exact et lisible.

Ces opérations automatisent une partie de la structure, pas la validation historique : les dates, les couleurs et les légendes restent à contrôler.

## 7. Partie 4 — Pied de page et date de mise à jour

### 7.1 Champs de la partie

Cette rubrique édite trois valeurs :

- **Nom du forum / lien** : nom visible du forum ou de la communauté de référence, par exemple `Le Gourbi Solido`.
- **URL du sujet sur le forum** : adresse vers le fil précis auquel le lecteur peut se référer. Utilisez une URL complète, commençant par `https://`.
- **Mention de mise à jour** : texte affiché en bas à droite, par exemple `(mise à jour le 11/11/2026)`.

```text
┌─────────────────────────────────────────────────────────────────┐
│ 4. Pied de page & Date de mise à jour                           │
├─────────────────────────────────────────────────────────────────┤
│ Nom du forum / lien            URL du sujet sur le forum         │
│ [Le Gourbi Solido           ]  [https://…                      ] │
│                                                                 │
│ Mention de mise à jour (en bas à droite)                        │
│ [(mise à jour le JJ/MM/AAAA)                                  ] │
└─────────────────────────────────────────────────────────────────┘
```

### 7.2 Résultat dans la fiche publiée

L’export HTML place les mentions documentaires dans le pied de page. Si la fiche source contient déjà un paragraphe de note et un lien de forum, les valeurs saisies servent à mettre à jour le libellé et l’adresse du lien. Si aucune URL n’est renseignée, le nom du forum peut être produit comme texte non cliquable. La date de mise à jour est rendue séparément en bas de page.

Avant la publication :

1. cliquez le lien dans l’aperçu pour vérifier sa destination ;
2. vérifiez le nom affiché ;
3. contrôlez la date, son format et sa cohérence avec la mise à jour réelle ;
4. vérifiez que la note documentaire d’origine n’a pas été involontairement remplacée.

## 8. Aperçu, enregistrement et export

### 8.1 Aperçu réel

Cliquez sur **Aperçu** pour afficher le rendu HTML dans l’iframe intégrée. Cet aperçu permet de contrôler le titre, le tableau, les chapitres, les galeries et le pied de page tels qu’ils seront présentés au lecteur. Revenez à **Édition** pour poursuivre.

### 8.2 Menu Fichier

Le menu **Fichier** regroupe les actions de gestion du document :

- **Nouvelle fiche** : initialise une nouvelle fiche vierge ; vérifiez les confirmations si des modifications ne sont pas sauvegardées.
- **Ouvrir un .html** : ouvre un document local.
- **Ouvrir un fichier GitHub** : parcourt ou ouvre un fichier HTML du site configuré.
- **Enregistrer** : commande d’enregistrement dans le fichier d’origine lorsqu’elle est disponible ; le raccourci indiqué est `Ctrl+S`.
- **Télécharger** : exporte la fiche HTML sous un nom choisi et propose l’enregistrement sur l’ordinateur.
- **Sauver sur GitHub** : envoie la fiche au dépôt configuré. Cette action peut demander un jeton GitHub disposant des droits nécessaires.

L’enregistrement direct peut dépendre des permissions du navigateur et de la façon dont le fichier a été ouvert. Le téléchargement est la solution de repli explicite pour conserver une copie locale.

### 8.3 Modale de téléchargement HTML

La modale demande un nom de fichier sans extension, par exemple `46_rolls-royce`, puis ajoute `.html`. Choisissez un nom simple et reconnaissable ; évitez d’écraser la fiche originale tant que la nouvelle version n’a pas été vérifiée.

### 8.4 Publication sur GitHub

La fonction GitHub du code fourni cible le dépôt configuré et peut demander un jeton d’accès personnel (PAT). Un jeton est un secret : ne le partagez pas, ne l’insérez pas dans le manuel ou dans une fiche publique, et limitez ses permissions au strict nécessaire. Vérifiez le dépôt, le nom du fichier et la branche affichés dans la modale avant l’envoi.

Un avertissement de conformité peut apparaître avant l’enregistrement, le téléchargement ou la publication. Il signale les différences de structure avec le modèle standard. Lisez le résumé avant de choisir de standardiser ou de poursuivre sans standardisation.

## 9. Scénario de travail conseillé

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant E as Éditeur V059.1.4
    participant P as Aperçu
    participant F as Fichier exporté
    U->>E: Ouvre la fiche HTML
    U->>E: Corrige titre et introduction (partie 1)
    U->>E: Vérifie colonnes, lignes et Réf. ID (partie 2)
    U->>E: Met à jour chapitres, variantes et galeries (partie 3)
    U->>E: Met à jour forum et date (partie 4)
    U->>P: Contrôle le rendu complet
    P-->>U: Corriger si nécessaire
    U->>E: Télécharger ou enregistrer
    E->>F: Produit la fiche HTML finale
```

**Liste de contrôle avant export :**

- [ ] Le bon fichier source est chargé.
- [ ] Le titre d’onglet, le sous-titre et le H1 sont cohérents.
- [ ] Les paragraphes d’introduction sont complets et dans le bon ordre.
- [ ] Les références ID du tableau sont uniques et correctement écrites.
- [ ] Les fusions correspondent aux groupes réellement communs.
- [ ] Les colonnes nécessaires sont visibles dans le résultat.
- [ ] Les lignes sont dans l’ordre souhaité.
- [ ] Chaque ligne importante du tableau a le chapitre attendu.
- [ ] Les variantes, dates, récapitulatifs et légendes sont relus.
- [ ] Les liens d’images fonctionnent et les photos sont dans le bon ordre.
- [ ] Le lien du forum et la date sont exacts.
- [ ] L’aperçu a été parcouru du début à la fin.
- [ ] Le fichier exporté a un nom distinct si l’original doit être conservé.

## 10. Dépannage et précautions

### Le nom indique « aucun fichier chargé »
Retournez au menu **Fichier** et ouvrez un `.html` / `.htm`, ou faites glisser le fichier dans l’application. L’écran de démarrage n’est pas une fiche vide déjà enregistrée.

### Une partie ne contient pas les données attendues
Vérifiez que le document est bien celui qui devait être ouvert. Les structures HTML inhabituelles peuvent ne pas être interprétées comme prévu. Comparez l’aperçu et le fichier d’origine avant d’enregistrer.

### Le tableau semble incomplet
Faites défiler horizontalement et vérifiez le panneau **Colonnes** : une colonne peut être masquée. **Tout afficher** permet de restaurer la visibilité générale.

### Le tableau n’est plus dans son ordre initial
Le bouton de tri réorganise par Réf. ID, et les contrôles de déplacement changent l’ordre manuel. Réordonnez ou rechargez le fichier original si nécessaire ; vérifiez les périodes ensuite.

### Une fusion a l’air incorrecte
Contrôlez le début et la fin du groupe après chaque insertion, suppression ou déplacement de ligne. Les fusions de lignes sont gérées automatiquement, mais leur pertinence éditoriale dépend des données.

### Un chapitre manque
Vérifiez la Réf. ID dans le tableau, puis utilisez **Chapitres auto** pour créer les chapitres manquants. Inspectez les liens et le contenu généré avant l’export.

### Une photo n’apparaît pas
Vérifiez l’URL, l’accès à Internet et le fait que l’adresse pointe directement vers une image. Une URL d’hébergement périmée ne peut pas être réparée par l’éditeur ; remplacez-la par un lien valide.

### Je ne trouve pas les changements après fermeture
Les données éditées doivent être enregistrées ou exportées. Utilisez **Télécharger** pour obtenir une copie HTML locale, ou **Enregistrer** si l’enregistrement direct est disponible. La publication GitHub constitue une action distincte.

### Prudence avec les actions destructives
Supprimer une ligne, une colonne, une variante, une galerie, un bloc ou une section peut retirer une quantité importante de contenu. Exportez une copie avant les modifications structurelles importantes.

## 11. Aide-mémoire des commandes

| Commande | Effet | Vérification recommandée |
|---|---|---|
| `Fichier → Ouvrir un .html` | Charge un fichier local | Nom de fichier affiché dans l’en-tête |
| `Fichier → Nouvelle fiche` | Démarre une nouvelle étude | Contrôler qu’aucune modification utile n’est perdue |
| Navigation 1–4 | Défile vers une rubrique | Vérifier le titre de rubrique atteint |
| `+ Ajouter un paragraphe` | Ajoute un texte introductif vide | Ordre et mise en forme dans l’aperçu |
| `+ Insérer Source B. AZEMA` | Ajoute la mention de source préremplie | Orthographe et référence bibliographique |
| `Colonnes` | Ouvre les options de visibilité | Colonnes attendues visibles à l’export |
| `Masquer les colonnes vides` | Cache les colonnes sans contenu | Contrôler que rien d’utile n’a été masqué |
| `Tout afficher` | Réaffiche les colonnes | Revoir la largeur du tableau |
| `Trier par Réf. ID croissant` | Trie les lignes par identifiant | Vérifier que l’ordre chronologique n’était pas nécessaire |
| `Insérer` | Ajoute une ligne au point sélectionné | Réf. ID, fusions et valeurs du nouveau groupe |
| `Chapitres auto` | Crée/relie les chapitres manquants par Réf. ID | Relire chaque chapitre créé |
| `Récap variantes` | Actualise les récapitulatifs depuis le tableau | Relire les formulations générées |
| `+ Nouvelle Section` | Ajoute une section et une structure initiale | Titre, dates, variantes et galeries |
| `+ Ajouter des photos (URL)` | Ajoute une ou plusieurs images à une galerie | URL, légende, nombre et ordre |
| `Édition / Aperçu` | Bascule entre formulaires et rendu final | Comparer chaque partie au contenu voulu |
| `Fichier → Enregistrer` | Enregistrement direct si disponible | Vérifier l’état du fichier source |
| `Fichier → Télécharger` | Télécharge le HTML exporté | Ouvrir le fichier téléchargé dans un navigateur |
| `Fichier → Sauver sur GitHub` | Publie dans le dépôt configuré | Confirmer dépôt, chemin et branche |

---

**Référence de l’interface :** `gourbedit_V059.1.4.html`, dépôt `gourbi-solido/gourbedit`.

**Note sur les captures :** ce manuel utilise des schémas vectoriels et des maquettes textuelles redessinées à partir de la structure HTML de l’éditeur ; il ne prétend pas contenir des captures d’écran pixel par pixel.
