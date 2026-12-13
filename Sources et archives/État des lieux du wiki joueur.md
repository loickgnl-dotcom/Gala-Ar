# Gala’Ar — Premier état des lieux et architecture Obsidian MJ

Audit du 12 novembre 2026. Archive examinée : `gala-ar-wiki-main.zip`.

## 1. Périmètre et méthode

Lecture de l’archive directement, sans extraction ni modification de son contenu. Inventaire exhaustif des chemins et tailles, analyse automatique des wikiliens de toutes les notes Markdown et lecture ciblée des index, sources, modèles, documents de référence et résumés récents. Ce premier audit ne constitue pas une comparaison phrase par phrase de toutes les versions ni une validation du lore par le MJ. Les trois PDF ont été inventoriés, mais leur contenu et leur rendu visuel n’ont pas été examinés. Aucun enregistrement audio ou vidéo n’est présent pour vérifier les comptes rendus.

Le fichier `inventaire.json` joint fournit les chemins, tailles, cibles de liens à examiner et l’empreinte SHA-256 de l’archive. Les anomalies de liens sont des résultats d’analyse statique ; elles n’ont pas été reproduites dans une instance Obsidian ouverte. Les commentaires et exemples des modèles sont inclus dans le comptage brut.

## 2. Vue d’ensemble

Le coffre est déjà une bonne base documentaire : les comptes rendus nourrissent des fiches thématiques, les sources sont identifiées et les matériaux du MJ sont distingués des observations en séance. Son principal besoin est une consolidation éditoriale et une couche de préparation MJ.

L’archive comporte **289 fichiers**, répartis dans 21 entrées de dossier, soit 310 entrées ZIP. Elle pèse 27 137 185 octets ; les fichiers représentent 29 586 260 octets décompressés.

| Type | Nombre |
|---|---:|
| Notes Markdown | 267 |
| Textes bruts TXT | 8 |
| PDF | 3 |
| Configuration JSON | 8 |
| JavaScript / CSS du module Obsidian Git | 2 |
| `.gitignore` | 1 |

Aucune paire de fichiers strictement identiques octet pour octet n’a été trouvée. Cela n’exclut pas les recouvrements de contenu.

## 3. Structure et inventaire

| Ensemble | Notes MD | Contenu et observations |
|---|---:|---|
| Racine | 6 | `00 Index`, `00 Sources`, `Documents`, `Handouts`, `Sessions`, `Start Message` |
| People | 48 | 39 PNJ, 8 notes dans PCs et un index ; les 8 notes PJ couvrent cinq personnages, dont quatre notes consacrées à 23-B |
| Places | 38 | Un index et 37 fiches ; 12 fiches sous Alençon, dont la ville elle-même ; nations, villes et lieux locaux cohabitent |
| Organizations | 39 | Un index et 38 fiches ; maisons nobles, Brigade, réseaux clandestins et institutions magiques |
| Lore | 34 | Un index, 9 événements historiques et 24 autres notes : magie, cosmologie, religions, matériaux, protocoles |
| Sessions | 36 | 17 comptes rendus longs, 17 résumés, un compte rendu 15.5 par écrit, un journal psionique de séance 16 |
| Documents | 11 | Documents diégétiques annotés : lettres, livres de comptes, carnet de prières, dossier d’unité |
| Handouts | 47 | 20 textes français sur les institutions, leurs 20 traductions anglaises, 7 autres notes ; également 8 TXT et 3 PDF |
| Templates | 8 | 7 modèles et un guide : PNJ, PJ, lieu, organisation, document, concept, événement historique |

Les trois PDF sont `Campaign Pitch.pdf`, `23 B.pdf` et `Whisperframe 23-B.pdf`. Ce dernier représente à lui seul environ 27,5 Mo décompressés. Il n’y a pas d’image autonome ni de carte sous forme de fichier image dans l’archive ; des illustrations peuvent toutefois se trouver dans les PDF.

La configuration indique un seul module communautaire : **Obsidian Git**. Le code de ce module est fourni. Il n’a pas été exécuté pour cet audit. Les notes n’ont pas de propriétés YAML en tête de fichier : la classification repose sur les dossiers, les index et le texte. La mise à jour automatique des liens est activée dans la configuration exportée.

## 4. Ce que le wiki documente déjà

Le centre de gravité est l’escouade 7 de la Brigade civile, d’abord autour de Corcefine et de la mine, puis dans la ville basse d’Alençon. Le fonds couvre les cinq PJ, les autorités de la Brigade, les maisons marchandes, les circuits de contrebande et l’enquête sur les cristaux.

Les sources permettent notamment de suivre :

- La mort de Bousquet, le rôle d’Aldan et les contraintes imposées à l’escouade.
- La chaîne d’intermédiaires autour de Balar, Makel, du messager et des fragments résonants.
- Le chantage visant le capitaine Renault et les liens supposés ou établis avec Vaurenne et Valmy.
- Les pistes Montferrand, les reliques saisies et les possibilités d’accès à la ville haute.
- Les origines de 23-B, les protocoles, les mots de commande et les informations réservées à son joueur.
- Les institutions magiques, la distinction Elementia/Vitae, l’histoire du Synode et de l’Ordo.

La séance la plus récente présente est la **17, enregistrée le 9 novembre 2026**. Elle documente Dead Man’s Rise, le vieil homme, les Lucioles et Torvald, atteint d’une contamination cristalline ; après sa mort, les pierres subsistent à la crémation. La recherche d’autres cas à l’hôpital et l’origine des cristaux constituent donc des pistes de préparation immédiates. Ce sont des faits rapportés par le wiki, à confirmer avec toi si une interprétation du joueur est en cause.

## 5. Liens et navigation

Le relevé trouve **4 443 occurrences de wikiliens**, y compris les modèles et commentaires. Les liens de source vers des sections sont bien intégrés : `00 Sources` est un véritable registre de provenance, avec des clés de séances et de documents MJ.

### Homonymies

**20 titres de notes existent deux fois**, sous `Handouts/Magical Institutions/` et sous son dossier `translations/`. Exemples : `Maison Aurix`, `Collèges Magiques`, `Synode des Arcanes`. Les liens courts ne précisent pas la version voulue. Obsidian peut résoudre selon le contexte et le chemin ; le problème à traiter est l’absence d’une cible linguistique explicite, plutôt qu’un lien nécessairement cassé.

Ces 40 notes n’ont pas d’entrée unique attribuable par notre analyse des liens courts. Il ne faut donc pas les déclarer toutes « orphelines » : leurs homonymes empêchent simplement de déterminer une destination unique.

### Cibles sans note correspondante

**11 cibles distinctes, 19 occurrences**, dont deux cibles fictives de modèles :

| Cible | Diagnostic / traitement proposé |
|---|---|
| Garennes | 5 occurrences ; correspondance probable avec `Warrens`, à confirmer dans le glossaire |
| Incident de Calybe | 4 occurrences ; rapprochement probable avec `Calybe Incident` |
| Concile de l’Arios | Rapprochement probable avec `Council of Arios` ; conserver la graphie originale comme alias si validé |
| Guerre des Arcanes | Rapprochement probable avec `Arcane War` |
| Crépusculaires | Sens et rapprochement avec `Dusk Years` à vérifier ; ne pas fusionner automatiquement |
| Arshīf al-Zilāl | Entité mentionnée sans fiche dédiée ; à qualifier avec le MJ |
| Bag of Holding | Objet mentionné en séance 15 sans fiche ; création utile si son suivi importe |
| Kyron / Thomas | Liens abrégés de la séance 15.5 ; devraient viser les fiches complètes |
| name / concept | Exemples du modèle Document ; pas des lacunes de lore |

Les sept ancres non reconnues par le contrôle des titres sont des clés d’exemple dans les modèles (`S?`, `GM-?`). Aucune autre anomalie d’ancre n’a été détectée par cette méthode. Les liens avec `\|` dans les tableaux sont des séparateurs échappés normaux ; ils ne doivent pas être signalés comme cassés. Les points de `Dr. Ihsan Marruq` et de `Session 15.5 Recap` ne constituent pas non plus des erreurs de lien.

## 6. Langues et terminologie

Le wiki de travail est majoritairement anglais : index, récits de séance, fiches d’entités et modèles. Un bloc français clairement identifié existe déjà : **20 notes d’institutions magiques**. Le dossier nommé `translations` contient leurs traductions anglaises, malgré des noms de fichiers français. Les fiches anglaises de `Organizations` ajoutent une troisième représentation de plusieurs de ces mêmes institutions.

Il faut préserver les textes français comme références, puis traduire les fiches de synthèse en s’appuyant sur eux. Exemples de correspondances à inscrire dans un glossaire : Maisons du Savoir / Houses of Knowledge ; Synode des Arcanes / Synod of Arcanes ; Garennes / Warrens. Les noms de lieux et d’établissements tels que Little Fingers ou The Quiet Quill restent à trancher : conserver le nom ou adopter une traduction MJ, puis garder l’ancien titre comme alias.

Attention aux variations typographiques : apostrophes droites et courbes, accents, Ordo Arcae / Ordo Arcæ et noms translittérés. Le texte de l’archive conserve bien les accents ; les caractères dégradés apparus dans une première sortie de terminal relevaient de l’affichage, pas d’une corruption établie des fichiers.

## 7. Redondances et informations périmées

1. **Recap / Summary : redondance utile.** Le récit détaillé sert de trace ; le résumé sert à reprendre la partie. Ne pas les fusionner sans conserver ces deux usages.
2. **TXT / Documents : source et commentaire.** Les lettres brutes sous Handouts et leurs fiches annotées ont des fonctions différentes. Garder une source immuable, une transcription et l’interprétation clairement séparées.
3. **Institutions : trois niveaux à réconcilier.** Original français, traduction anglaise et fiche de synthèse. Une future fiche canonique française devrait pointer vers ses sources, plutôt que recopier trois textes à entretenir.
4. **Accueil périmé.** `00 Index` annonce « fourteen sessions » et une couverture jusqu’à la séance 14 alors que le coffre va jusqu’à 17. Sa liste de pistes évoque encore le nouveau sergent de l’ouverture de S8 et Aldan comme simple hypothèse pour le meurtre de Bousquet. Sa propre fiche rapporte déjà les aveux de S8.
5. **Modèle PNJ périmé.** Il propose encore Bousquet comme exemple avec une hypothèse de meurtre par Aldan. Une nouvelle fiche créée sur cette base pourrait réintroduire une information ancienne.
6. **Dossier SPECTER explicitement obsolète.** Son avertissement recense des origines, dates et événements remplacés. Le conserver en archive de versions, hors du canon courant.
7. **État temporel des protocoles.** La fiche TFPP signale son inactivation en S16 ; `Handouts/23-B/notes.md` énumère encore d’anciennes directives sans date. Les deux peuvent documenter des états successifs, mais il manque une indication de validité temporelle uniforme.
8. **Connaissance du lecteur et du personnage.** L’accueil connaît la clé ATHENE de la note brûlée ; le résumé S16 rapporte une clé inconnue en jeu. Cela peut être cohérent si les niveaux de connaissance diffèrent : ne pas corriger comme une contradiction avant vérification.
9. **Dates réelles et fictionnelles.** S16 annonce une séance 17 le 22 octobre, tandis que S17 explique le report au 9 novembre. Ce sont des prévisions historiques, pas deux dates effectives concurrentes.

## 8. Lacunes à traiter

### Manques documentaires constatés

- Les fichiers audio, vidéo, transcriptions et les originaux externes annoncés par `Sessions.md` ne figurent pas dans cette archive. On ne peut donc pas contrôler ici la fidélité des récits ni la synchronisation annoncée.
- Aucun espace dédié à la préparation de la prochaine séance, aux fronts actifs ou à un registre central des décisions MJ n’apparaît dans l’arborescence.
- Pas de métadonnées uniformes pour la langue, le statut canonique, la date de mise à jour ou la visibilité.
- Pas de répertoire autonome d’objets et d’indices : ces informations sont réparties entre personnages, documents, récits et lore.
- Certaines fiches de lieux sont explicitement des ébauches, comme Port-Oris. Ce n’est pas nécessairement un défaut : les lieux hors champ peuvent rester courts.

### Lore à reconstruire avec le MJ

Le wiki restitue ce qu’un joueur a reçu ou compris ; il ne suffit pas à établir les intentions secrètes des antagonistes, leurs ressources, leurs plans futurs ou les vérités non révélées. Les soupçons Montferrand, les déclarations d’Aldan et les conclusions médicales des PJ doivent garder leur auteur et leur degré de certitude.

À prioriser : la chronologie fictionnelle et le sens de « 19 M » ; les responsabilités réelles autour des cristaux ; les motivations et moyens des factions ; le devenir de l’hôpital, du navire et de la contamination ; les conséquences différées des morts, incendies et saisies ; ce que chaque PJ sait réellement.

### Cadrage low fantasy à confirmer

Le pitch `GALA’AR` annonce une magie florissante et des utilisateurs fréquents, tandis que le fonds développe des constructions animées et une théorie magique élaborée. Ce n’est pas automatiquement incompatible avec ton intention. Il faut préciser ce que « low fantasy » signifie pour Gala’Ar : quotidien humain, contraintes sociales fortes, magie contrôlée, coût ou danger, rareté éventuelle des manifestations. Le pitch présente aussi les humains comme seuls personnages jouables, alors que 23-B est une exception manifeste à documenter. Aucune réécriture de ton univers n’est nécessaire pour faire ce constat.

## 9. Architecture proposée — coffre privé du MJ

```text
Gala’Ar — MJ/
├── 00 Tableau de bord/
│   ├── Accueil MJ.md
│   ├── Prochaine séance.md
│   ├── Intrigues actives.md
│   └── À confirmer avec le MJ.md
├── 01 Campagne/
│   ├── Cadre et ton.md
│   ├── Chronologie.md
│   ├── Décisions de canon.md
│   ├── Séances/
│   └── Préparations/
├── 02 Personnages/
│   ├── PJ/
│   └── PNJ/
├── 03 Lieux/
│   ├── Alençon/
│   └── Monde/
├── 04 Factions/
├── 05 Intrigues et indices/
│   ├── Intrigues/
│   ├── Indices/
│   └── Objets et reliques/
├── 06 Univers/
│   ├── Histoire/
│   ├── Magie/
│   ├── Religions/
│   └── Société et vie quotidienne/
├── 07 Documents en jeu/
├── 08 Sources et archives/
│   ├── Registre des sources.md
│   ├── Export joueur original/
│   ├── Documents MJ originaux/
│   └── Versions obsolètes/
├── 09 Modèles/
└── 10 Ressources/
    ├── PDF/
    ├── Images/
    └── Cartes/
```

Cette arborescence est une proposition, pas une migration effectuée. Un objet ou une faction doit avoir une seule fiche de référence ; les dossiers donnent une place, les liens relient les usages. Commencer avec peu de sous-dossiers, puis en ajouter quand le volume le justifie.

L’accueil MJ doit montrer : situation à la fin de S17, prochains enjeux, PNJ à jouer, factions en mouvement, échéances et questions à résoudre. Il doit pointer vers les fiches plutôt que recopier de longues listes susceptibles de vieillir.

Chaque préparation de séance tient sur une page : situation initiale, intentions des PNJ, trois scènes possibles, indices accessibles par plusieurs voies, conséquences en cas d’inaction. Ce sont des outils de préparation, pas des événements futurs déclarés canoniques.

## 10. Règles éditoriales proposées

### Séparer vérité, certitude et accès

Ces dimensions doivent rester indépendantes : une rumeur peut être connue de tous ; une vérité canonique peut rester secrète ; un renseignement hors jeu peut être connu d’un joueur et ignoré de son personnage.

Exemple minimal de propriétés pour une future fiche :

```yaml
---
type: pnj
aliases: []
statut_canon: a_valider
visibilite: mj
langue: fr
sources: []
verifie_jusqua: "S17"
---
```

Valeurs proposées pour le canon : `valide`, `a_valider`, `proposition`, `obsolete`. L’information provenant du wiki du joueur n’acquiert pas automatiquement le statut `valide`.

Dans le corps d’une fiche PNJ : **Situation actuelle**, **Vérité MJ**, **Ce que les PJ savent** avec noms et séance de découverte, **Déclarations et rumeurs**, **Motivations**, **Moyens**, **Relations**, **Questions ouvertes**, **Sources**. Pour chaque affirmation sensible, indiquer qui l’affirme et quand ; une seule propriété à l’échelle de la note ne suffit pas si elle mélange plusieurs niveaux de certitude.

Une fiche d’indice doit préciser : contenu observable, provenance, détenteur actuel, personnages informés, interprétations et intrigues liées. Une intrigue doit distinguer faits établis, hypothèses des PJ, vérité MJ à compléter et prochains mouvements possibles.

### Traduction et noms

Conserver les noms propres tant que leur changement n’est pas décidé. Réutiliser la terminologie française déjà fournie par le MJ. Garder les anciens titres anglais en alias des nouvelles fiches. Pour les sources bilingues conservées, employer des chemins explicites ou des titres portant la langue afin d’éviter les homonymies.

### Sources et partage

Préserver les clés S1 à S17 et les clés GM ; les relier aux fichiers effectivement disponibles. Pour un document absent, noter « source citée, original non fourni » plutôt que fabriquer une provenance.

Le coffre MJ peut contenir les secrets, mais une propriété `visibilite: mj` ou un dossier « Secrets » ne restreint pas techniquement l’accès. Pour partager aux joueurs, créer un coffre séparé contenant uniquement les notes et pièces jointes sélectionnées. Les secrets réservés à un seul joueur doivent également être distribués individuellement.

## 11. Ordre conseillé pour la suite

1. Conserver le ZIP et son empreinte comme point de référence ; travailler dans un nouveau coffre.
2. Valider le glossaire FR/EN, puis établir la table ancien chemin → nouvelle fiche.
3. Consolider les index à S17, isoler SPECTER et dater les états successifs des protocoles.
4. Résoudre les 20 homonymies et qualifier les 9 cibles absentes hors modèles.
5. Traduire d’abord l’accueil, les résumés utiles, les PNJ et lieux actifs ; garder les longs récits anglais comme références pendant la transition.
6. Reconstituer avec toi les vérités MJ prioritaires, sans remplir silencieusement les lacunes.
7. Vérifier les liens après migration et préparer la prochaine séance avec les nouvelles fiches.

La priorité n’est pas de traduire immédiatement les 267 notes : c’est d’obtenir un tableau de bord fiable à S17 et de rendre explicite la différence entre événements rapportés, hypothèses des personnages et décisions du MJ.

