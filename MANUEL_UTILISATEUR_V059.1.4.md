# Manuel utilisateur complet — Gourbedit V059.1.4

> Guide d’utilisation des quatre parties de la fiche d’étude : **1. En-tête et introduction**, **2. Tableau récapitulatif**, **3. Sections chronologiques, variantes et photos**, **4. Pied de page et date de mise à jour**.
>
> Manuel construit à partir de l’interface de `gourbedit_V059.1.4.html`. Les captures réelles des commandes principales sont intégrées aux sections concernées.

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

Gourbedit V059.1.4 est un éditeur visuel de fiches d’étude de miniatures au format HTML. Il lit une fiche existante, présente ses principaux contenus dans des formulaires spécialisés, puis permet de produire une fiche HTML mise à jour.

L’éditeur sépare le contenu en quatre rubriques principales :

1. En-tête et introduction.
2. Tableau récapitulatif des variantes.
3. Sections chronologiques, variantes et galeries photographiques.
4. Pied de page et date de mise à jour.

Le menu latéral permet d’aller directement à chacune d’elles. L’éditeur comprend également un mode **Aperçu** qui permet de visualiser la fiche dans une iframe.

Les changements doivent être enregistrés ou exportés pour devenir une nouvelle version du fichier HTML. L’aperçu sert à contrôler le résultat, pas à remplacer l’enregistrement.

## 2. Première ouverture et chargement d’une fiche

### 2.1 Écran d’accueil

Au démarrage, l’éditeur affiche « **Bienvenue dans l’Éditeur de fiches** » et indique qu’aucun fichier n’est chargé. Chargez une fiche de l’une des façons suivantes :

1. **Glisser-déposer** : déposez un fichier `.html` ou `.htm` dans la fenêtre.
2. **Menu `Fichier` → `Nouvelle fiche`** : démarrez une nouvelle fiche vierge.
3. **Menu `Fichier` → `Ouvrir un .html`** : choisissez un fichier sur l’ordinateur.
4. **Menu `Fichier` → `Ouvrir un fichier GitHub`** : saisissez ou sélectionnez une fiche publiée sur le site configuré.

Lorsqu’un fichier est glissé dans l’application, une zone de dépôt apparaît et annonce que les données et les photos seront chargées automatiquement.

### 2.2 Menu Fichier

Le menu déroulant **Fichier** contient les actions suivantes :

- **Nouvelle fiche** : crée une fiche vierge.
- **Ouvrir un .html** : ouvre un fichier local.
- **Ouvrir un fichier GitHub** : ouvre une fiche depuis le site GitHub configuré.
- **Télécharger** : exporte la fiche HTML sur l’ordinateur.
- **Sauver sur GitHub** : prépare une sauvegarde dans le dépôt configuré. Cette action nécessite une clé protégée.

L’état du chargement apparaît dans la bannière centrale : `Fichier : aucun fichier chargé` avant ouverture, puis le nom du fichier chargé pendant l’utilisation.

### 2.3 Sélection du mode

Les boutons **Édition** et **Aperçu** se trouvent immédiatement à droite du menu **Fichier**.

- **Édition** : affiche les rubriques et les champs de modification.
- **Aperçu** : affiche le rendu final dans une iframe avant sauvegarde.

## 3. Repères dans l’interface

Après ouverture d’un fichier, l’éditeur conserve une zone noire ou sombre en haut de page avec les commandes principales. La partie centrale comprend :

- une barre latérale pour naviguer entre les quatre rubriques ;
- une zone centrale défilante contenant les formulaires ;
- un bloc latéral supplémentaire indiquant les sections chronologiques déjà créées ;
- une barre centrée indiquant le nom du fichier chargé.

Sur ordinateur, le menu latéral peut être réduit grâce au bouton situé près du titre « Rubriques de la fiche ». Sur petit écran, cette navigation devient horizontale ou s’adapte à la largeur disponible.

## 4. Partie 1 — Titre, sous-titre et introduction

### 4.1 Rôle de la partie

La partie 1 édite les éléments d’ouverture de la fiche :

- le titre de l’onglet du navigateur ;
- le sous-titre du bandeau beige ;
- le titre principal visible de l’étude ;
- les paragraphes d’introduction.

### 4.2 Champs principaux

**Titre de l’onglet navigateur**

Ce texte devient le `<title>` de la fiche exportée. Il doit identifier clairement l’étude dans un onglet du navigateur. Exemple : `Étude Réf. 46 Rolls Royce Phantom III`.

**Sous-titre (bandeau beige)**

Ce texte apparaît sous le titre principal dans un bandeau clair. Il peut décrire la nature de l’étude, sa périodicité ou son niveau de mise à jour.

**Titre principal de l’étude (H1)**

Ce titre est affiché en tête de la page produite. Il peut être plus complet que le titre d’onglet. Exemple : `Étude Réf. 46 Rolls Royce Phantom III cabriolet fermé`.

Les trois titres sont indépendants : modifier l’un ne remplace pas automatiquement les autres.

### 4.2.1 Synchronisation automatique des références et noms de véhicules

Lorsque les textes génériques tels que `[RÉFÉRENCE]` ou `[NOM DU VÉHICULE]` sont utilisés dans les champs de la partie 1, ils sont mis à jour automatiquement à partir des cellules correspondantes de la **première ligne du tableau récapitulatif** de la partie 2.

L’enregistrement suit donc cette correspondance :

```text
[Titre principal / sous-titre / onglet]
             │
             ├── [RÉFÉRENCE]       ← cellule « Référence » de la première ligne du tableau
             └── [NOM DU VÉHICULE] ← cellule « Véhicule » de la première ligne du tableau
```

Pour modifier ces valeurs :

1. Ouvrez la partie **2. Tableau récapitulatif des variantes**.
2. Modifiez les cellules correspondantes de la **première ligne du tableau**.
3. Revenez à la partie 1.
4. Vérifiez que les balises `[RÉFÉRENCE]` et `[NOM DU VÉHICULE]` ont été remplacées par les nouvelles valeurs.
5. Utilisez **Aperçu** pour contrôler le titre final de la fiche.

Le texte doit conserver exactement les balises `[RÉFÉRENCE]` et `[NOM DU VÉHICULE]` pour que la substitution automatique soit appliquée. Toute modification directe du texte déjà remplacé est indépendante de la synchronisation : modifiez plutôt la première ligne du tableau pour mettre à jour la source des données.

> Exemple : si la première ligne contient `46` dans la colonne Référence et `Rolls-Royce Phantom III 1939` dans la colonne Véhicule, les occurrences correspondantes peuvent devenir automatiquement `46` et `Rolls-Royce Phantom III 1939`.

### 4.3 Paragraphes d’introduction

Chaque paragraphe possède :

- un numéro dans la liste ;
- une zone de texte de deux lignes ou davantage ;
- un bouton rouge de suppression avec une corbeille.

Les deux boutons d’ajout sont situés au-dessus de la liste :

- **`+ Ajouter un paragraphe`** crée une zone vide.
- **`+ Insérer Source B. AZEMA`** ajoute : `Source : <i>'Les jouets Solido 1957-1991'</i> B. AZEMA`.

Les zones acceptent du HTML limité. `<i>texte</i>` produit de l’italique, `<strong>texte</strong>` du gras et `<br>` un retour forcé. Vérifiez les balises dans l’aperçu.

### 4.4 Procédure recommandée

1. Modifiez le titre d’onglet.
2. Modifiez le sous-titre.
3. Modifiez le H1.
4. Dans la première ligne du tableau, confirmez les valeurs de la Référence et du Véhicule utilisées par `[RÉFÉRENCE]` et `[NOM DU VÉHICULE]`.
5. Ajoutez les paragraphes dans l’ordre voulu.
6. Insérez la source B. AZEMA si elle est appropriée.
7. Supprimez les paragraphes obsolètes.
8. Passez en **Aperçu** pour contrôler l’apparence finale.

## 5. Partie 2 — Tableau récapitulatif des variantes

### 5.1 Rôle de la partie

Le tableau synthétise les variantes. Ses cellules sont modifiables directement. Les colonnes, les lignes, les fusions, l’insertion et la position des cellules dépendent du fichier chargé.

Une Réf. ID est la clé principale de correspondance avec les sections chronologiques de la partie 3. Évitez les différences d’orthographe entre le tableau et les chapitres.

### 5.2 Barre d’outils du tableau

```text
[Colonnes (x/y)] [Trier par Réf. ID croissant]
[▲] Insérer à la position [N] sur [M] [▼] [▶ Insérer]
```

**Colonnes (x/y)**

Ce bouton ouvre ou ferme le gestionnaire des colonnes. Le compteur indique le nombre de colonnes actuellement visibles sur le nombre total.

**Trier par Réf. ID croissant**

Ce bouton trie les lignes selon la colonne reconnue comme Réf. ID. Utilisez-le après avoir vérifié que les identifiants sont complets.

**Boutons ▲ et ▼**

Ils déplacent la position d’insertion avant ou après une ligne. Le compteur indique où une nouvelle ligne ou une ligne copiée sera placée.

**Bouton Insérer**

L’action dépend de l’état du presse-papiers :

- sans ligne copiée : insère une ligne vide ;
- avec une ligne copiée : colle cette ligne à la position choisie.

#### Vue réelle : barre d’outils

La barre supérieure affiche le nombre de colonnes visibles, le tri par Réf. ID, le compteur de position et le bouton d’insertion.

![Barre d’outils du tableau et ligne d’insertion](gourbedit_v059.1.4-affichage-tableau-fiche-modele_001.png)

Le repère rouge matérialise la position d’insertion. Le survol de la poignée affiche l’aide correspondante.

![Infobulle de la poignée rouge de position](gourbedit_v059.1.4-affichage-tableau-fiche-modele_002.png)

### 5.3 Affichage, masquage et suppression des colonnes

Chaque en-tête contient des commandes permettant de :

- déplacer la colonne vers la gauche ;
- déplacer la colonne vers la droite ;
- masquer la colonne ;
- supprimer la colonne ;
- modifier le libellé de la colonne ;
- gérer une éventuelle fusion ou liaison vers les chapitres.

Ces opérations sont différenciées visuellement :

- l’icône de déplacement est représentée par les flèches bleues ou l’anneau rouge ;
- l’icône masquée ressemble à un œil barré ;
- l’icône supprimée ressemble à une croix rouge ;
- le bouton de la corbeille agit sur la ligne et non sur la colonne.

#### Vue réelle : déplacer une colonne

Les poignées de déplacement des en-têtes servent à réorganiser les colonnes. Les infobulles précisent la direction du déplacement.

![Poignée de déplacement d’une colonne](gourbedit_v059.1.4-affichage-tableau-fiche-modele_003.png)

![Déplacer une colonne vers la gauche](gourbedit_v059.1.4-affichage-tableau-fiche-modele_004.png)

![Déplacer une colonne vers la droite](gourbedit_v059.1.4-affichage-tableau-fiche-modele_005.png)

#### Vue réelle : insérer une colonne

Les commandes d’insertion situées sous les en-têtes permettent de créer une colonne à gauche ou à droite de la colonne repérée.

![Insérer une colonne avant la colonne sélectionnée](gourbedit_v059.1.4-affichage-tableau-fiche-modele_006.png)

![Insérer une colonne après la colonne sélectionnée](gourbedit_v059.1.4-affichage-tableau-fiche-modele_007.png)

Après masquage d’une ou plusieurs colonnes, une barre peut apparaître à côté du bouton **Colonnes** avec un texte comme :

```text
[Colonnes masquées (1): + SÉRIE] [Tout afficher]
```

Le libellé **SÉRIE** indique précisément une colonne masquée. Cette barre permet de retrouver rapidement la colonne masquée et de réafficher toutes les colonnes grâce à **Tout afficher**.

Le masquage ne supprime pas la colonne. Il retire seulement son affichage du tableau visible. Les données restent conservées dans le fichier interne tant qu’elles ne sont pas supprimées.

#### Vue réelle : masquer, réafficher ou supprimer une colonne

L’icône d’œil barré masque la colonne sans supprimer les données. La croix rouge correspond à la suppression de la colonne : contrairement au masquage, cette opération supprimer définitivement la colonne du tableau.

> **À retenir :** masquez une colonne pour la retirer temporairement de l’affichage. Supprimez-la uniquement si vous souhaitez retirer définitivement la colonne et son contenu. Utilisez **Tout afficher** pour rétablir les colonnes masquées.

Pour masquer une colonne :

![Réafficher une colonne masquée ou toutes les colonnes](gourbedit_v059.1.4-affichage-tableau-fiche-modele_008a.png)

![Masquer une colonne sans supprimer ses données](gourbedit_v059.1.4-affichage-tableau-fiche-modele_008b.png)

1. identifiez son en-tête ;
2. cliquez sur l’icône représentée par un œil barré ;
3. vérifiez la barre « Colonnes masquées » ;
4. utilisez **Tout afficher** pour restaurer toutes les colonnes.

Pour supprimer une colonne :

![Supprimer une colonne](gourbedit_v059.1.4-affichage-tableau-fiche-modele_009.png)

1. cliquez sur la croix rouge ou le bouton de suppression correspondant ;
2. lisez la confirmation éventuelle ;
3. confirmez uniquement si toute la colonne est devenue inutile ;
4. vérifiez l’aperçu et les référentiels utilisant cette colonne.

Une suppression peut effacer son contenu dans toutes les lignes. Elle est plus destructive qu’un simple masquage.

### 5.4 Pavé rouge de position

Le pavé ou anneau rouge placé à l’extrême gauche du tableau représente la ligne ou la position d’insertion. Il peut être déplacé avec la souris ou le pavé tactile.

Pour l’utiliser :

1. pointez sur l’anneau rouge ;
2. maintenez le bouton de la souris ;
3. déplacez la ligne rouge verticalement ;
4. relâchez à la hauteur souhaitée ;
5. cliquez sur **Insérer** ou utilisez l’insertion contextuelle.

À proximité de l’indicateur, une infobulle explique l’action attendue : déplacer la position d’insertion, insérer une nouvelle colonne avant ou après une colonne, ou masquer cette colonne.

### 5.5 Déplacement des colonnes

Les flèches bleues placées sous un titre permettent de déplacer la colonne.

- flèche gauche : déplacer la colonne vers la gauche ;
- flèche droite : déplacer la colonne vers la droite ;
- anneau rouge de déplacement : peut montrer une cible après une opération de glisser-déposer ou une flèche d’insertion.

Avant de déplacer une colonne, vérifiez que les cellules restent cohérentes avec leur nouvel en-tête. Certaines fonctions de correspondance, notamment les références ID, peuvent être liées au rôle reconnu d’une colonne.

### 5.6 Insertion de colonnes

Une colonne peut être insérée avant ou après une autre colonne.

Procédure normale :

1. pointez sur l’anneau rouge affiché près de la colonne cible ;
2. lisez l’infobulle, par exemple « Insérer une nouvelle colonne avant celle-ci » ou « après celle-ci » ;
3. cliquez sur la commande proposée ;
4. saisissez le titre de la nouvelle colonne ;
5. renseignez les cellules correspondantes.

Une colonne ajoutée est vide au départ. Sa suppression ou son masquage ne doit pas être confondu avec sa suppression du contenu de tout le tableau.

### 5.7 Insertion et gestion des lignes

Dans la partie supérieure du tableau :

- les boutons ▲ et ▼ changent la position d’insertion ;
- le nombre après « sur » indique le nombre maximal de positions ;
- **Insérer** crée la ligne ou colle une ligne copiée.

La ligne nouvellement créée est placée avant la ligne dont l’indicateur rouge indique la position. Après l’insertion, le champ Réf. ID peut recevoir automatiquement le focus.

Dans la colonne **Actions**, les commandes peuvent afficher :

- une corbeille pour supprimer une ligne ;
- des flèches pour monter ou descendre ;
- une icône de copie pour copier une ligne ;
- une commande de collage à la position voulue.

Déplacez une ligne avec les flèches seulement après avoir vérifié les fusions du groupe. Vérifiez notamment que les cellules fusionnées continuent de couvrir les bonnes variantes.

### 5.8 Cellules fusionnées

Les colonnes communes à plusieurs lignes peuvent être fusionnées. Dans le tableau, une fusion affiche généralement une valeur grisée sur les lignes suivantes et désactive leur édition directe.

Pour retirer une fusion, utilisez le bouton associé à la colonne ou à la cellule concernée. Après toute insertion ou suppression, contrôlez :

- que la première ligne du groupe conserve sa valeur ;
- que toutes les lignes du groupe sont encore couvertes ;
- qu’une nouvelle ligne ne reste pas hors du groupe ;
- que les références n’ont pas été déplacées avec une valeur fusionnée.

### 5.9 Standardisation du tableau

L’éditeur peut standardiser le tableau selon `MODELE_ETUDE_VIERGE.html`. Cette fonction permet d’associer les colonnes visibles ou existantes aux 29 colonnes du modèle standard.

La modale présente notamment :

- une vérification des 7 éléments utilisés pour construire la Réf. ID ;
- un résumé des différences ;
- une table de correspondance des colonnes ;
- les champs facultatifs FABRICANT et SÉRIE ;
- les options d’extraction de l’ID, du Rang et du Sous-rang ;
- une option pour masquer les nouvelles colonnes techniques restées vides ;
- une alerte lorsqu’une association peut affecter GOURBIGEST.

Avant confirmation :

1. vérifiez chaque colonne correspondante ;
2. saisissez les codes FABRICANT et SÉRIE uniquement si ils sont connus ;
3. vérifiez l’extraction automatique de l’ID, du Rang et du Sous-rang ;
4. examinez les colonnes techniquement ajoutées ;
5. lancez ou annulez la standardisation selon le résultat attendu ;
6. contrôlez l’aperçu après application.

## 6. Partie 3 — Sections chronologiques, variantes et photos

### 6.1 Hiérarchie des contenus

La partie 3 organise le contenu éditorial autour de quatre niveaux :

1. une section chronologique ;
2. un bloc ou conditionnement ;
3. une variante ;
4. une ou plusieurs galeries photographiques.

### 6.2 Nouvelle section

**`+ Nouvelle Section`** crée une section avec :

- un titre vide ;
- un éventuel badge de date ;
- un bloc initial ;
- une variante initiale ;
- une galerie vide.

Complétez les champs puis vérifiez la section dans l’aperçu.

### 6.3 Section, bloc et variante

Une section comporte :

- un champ de titre ;
- un champ de badge de date ;
- des boutons pour monter ou descendre la section ;
- un bouton de suppression ;
- un ou plusieurs blocs.

Un bloc comporte un nom, une période, une référence de groupe et sa date. Il peut contenir plusieurs variantes.

Une variante contient :

- un titre, souvent une Réf. ID ;
- un sous-titre descriptif ;
- une galerie ou plusieurs sous-galeries.

Les boutons permettent d’ajouter ou supprimer un bloc, une variante ou une galerie.

### 6.4 Chapitres automatiques

**`Chapitres auto (par Réf. ID)`** crée les chapitres correspondant aux références ID du tableau qui n’en ont pas encore. Il établit aussi les liens vers ces chapitres.

Après exécution :

- vérifiez le titre de chaque chapitre ;
- vérifiez sa période ;
- vérifiez la correspondance exacte avec la Réf. ID ;
- complétez les textes descriptifs et les galeries.

**`Récap variantes`** actualise les champs récapitulatifs à partir des informations du tableau. Vérifiez les textes générés : une mise à jour automatique ne vérifie pas l’exactitude historique.

### 6.5 Ajout de photos

**`+ Ajouter des photos (URL)`** ouvre une modale contenant :

- un champ de légende commune ;
- une zone avec une URL d’image par ligne ;
- les boutons Annuler et Ajouter.

Utilisez uniquement des adresses menant directement à une image. Après ajout, vérifiez :

- la vignette ;
- la légende du diaporama ;
- le nombre de photos ;
- l’ordre des vues.

Une photo peut être déplacée ou supprimée depuis sa vignette dans l’éditeur. Une galerie vide ne doit pas être utilisée comme si elle contenait déjà des images.

## 7. Partie 4 — Pied de page et date de mise à jour

### 7.1 Champs

- **Nom du forum / lien** : libellé visible du lien.
- **URL du sujet sur le forum** : URL complète du fil concerné.
- **Mention de mise à jour** : texte situé en bas à droite de la fiche, par exemple `(mise à jour le 11/11/2026)`.

### 7.2 Résultat

Dans la fiche exportée :

- le nom devient le texte du lien, ou reste un nom sans lien si l’URL est absente ;
- l’URL devient la destination du lien ;
- la mention de mise à jour apparaît dans un paragraphe aligné à droite.

Vérifiez dans l’aperçu que le lien ouvre la bonne page et que la date correspond à la dernière modification réelle.

## 8. Aperçu, enregistrement et export

### 8.1 Aperçu

Le bouton **Aperçu** affiche la fiche dans une iframe. Contrôlez :

- le titre ;
- le sous-titre ;
- le tableau ;
- les rubriques chronologiques ;
- les galeries ;
- les liens ;
- le pied de page.

### 8.2 Enregistrement

Le menu **Fichier** propose :

- **Enregistrer** : enregistrer dans le fichier d’origine lorsque cela est disponible ;
- **Télécharger** : choisir le nom du fichier HTML à exporter ;
- **Sauver sur GitHub** : envoyer le résultat dans le dépôt configuré.

Une alerte de conformité peut apparaître avant une sauvegarde si le tableau diffère du modèle standard. Elle permet d’annuler, de standardiser ou parfois de poursuivre selon les choix affichés.

Avant un téléchargement, saisissez un nom sans extension. Le suffixe `.html` est ajouté par l’éditeur.

## 9. Scénario de travail conseillé

1. Ouvrez une fiche existante.
2. Vérifiez les parties 1 à 4.
3. Corrigez les titres et l’introduction.
4. Vérifiez les colonnes, les Réf. ID, les fusions et l’ordre du tableau.
5. Complétez les sections chronologiques.
6. Vérifiez les variantes et les galeries.
7. Renseignez le forum et la date.
8. Ouvrez l’aperçu.
9. Corrigez les anomalies.
10. Téléchargez, enregistrez ou publiez la fiche.

Liste de contrôle :

- [ ] fichier source correct ;
- [ ] titres cohérents ;
- [ ] introduction relue ;
- [ ] Réf. ID cohérentes ;
- [ ] colonnes nécessaires visibles ;
- [ ] fusions vérifiées ;
- [ ] chapitres liés ;
- [ ] photos disponibles ;
- [ ] forum vérifié ;
- [ ] date vérifiée ;
- [ ] fichier exporté contrôlé.

## 10. Dépannage et précautions

### Le tableau semble incomplet

Faites défiler horizontalement et consultez la barre des colonnes masquées. Utilisez **Tout afficher** pour réafficher les colonnes cachées.

### Une colonne semble avoir disparu

Elle n’a peut-être été que masquée. Vérifiez la mention « Colonnes masquées » et la liste de colonnes, puis réactivez-la.

### Une colonne a été supprimée

Une suppression retire son contenu. Rechargez une copie antérieure ou annulez les modifications si l’opération est encore possible.

### Une photo ne s’affiche pas

Vérifiez que l’URL pointe directement vers une image, que l’hébergeur est accessible et que l’adresse ne contient pas d’espace superflu.

### Le nom du fichier reste « aucun fichier chargé »

Retournez au menu **Fichier** et ouvrez une fiche locale ou GitHub.

### Les modifications ne restent pas

Enregistrez, téléchargez ou publiez la fiche avant de fermer l’éditeur. L’ouverture d’une nouvelle fiche peut demander une confirmation si des modifications ne sont pas sauvegardées.

### Prudence

Avant de supprimer une colonne, une ligne, une variante ou une section, exportez une sauvegarde de travail.

## 11. Aide-mémoire des commandes

| Commande | Effet | Vérification recommandée |
|---|---|---|
| `Fichier → Ouvrir un .html` | Charge un fichier local | Nom du fichier dans l’en-tête |
| `Fichier → Nouvelle fiche` | Démarre une nouvelle étude | Aucune modification utile à perdre |
| Navigation 1–4 | Défile vers une rubrique | Rubrique correcte |
| `Ajouter un paragraphe` | Ajoute un texte introductif | Ordre et formatage |
| `Insérer Source B. AZEMA` | Ajoute la mention préremplie | Orthographe et références |
| `Colonnes (x/y)` | Ouvre ou masque le gestionnaire | Nombre de colonnes visibles |
| `Masquer une colonne` | Conserve les données mais cache la colonne | Barre « Colonnes masquées » |
| `Tout afficher` | Réaffiche toutes les colonnes | Présence de toutes les données |
| `Supprimer une colonne` | Supprime la colonne et son contenu | Confirmation puis aperçu |
| `Trier par Réf. ID` | Trie les lignes par identifiant | Ordre prévu |
| `Insérer` | Insère ou colle une ligne | Réf. ID et fusions |
| `Chapitres auto` | Crée les chapitres manquants | Correspondance des Réf. ID |
| `Récap variantes` | Actualise les récapitulatifs | Vérifier les textes générés |
| `Ajouter des photos (URL)` | Ajoute des photos à une galerie | URLs, légendes et ordre |
| `Édition / Aperçu` | Passe de l’édition au rendu | Contrôle complet |
| `Enregistrer / Télécharger` | Conserve le fichier HTML | Fichier exporté relu |
| `Sauver sur GitHub` | Publie dans le dépôt configuré | Dépôt, branche, nom et contenu |

---

**Référence de l’interface :** `gourbedit_V059.1.4.html`, dépôt `gourbi-solido/gourbedit`.
