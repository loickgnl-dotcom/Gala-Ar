---
type: guide_du_coffre
visibilite: mj
langue: fr
---
# Guide des fiches

## Organisation
- **Accueil MJ**, **Prochaine séance**, **Conventions du coffre** et **Glossaire français-anglais** restent les points d'entrée à la racine.
- **Campagne** : préparation, séances, intrigues, décisions, index et administration du coffre.
- **Personnages/PJ** et **Personnages/PNJ** : fiches des personnages. Les documents de préparation des PJ restent à part.
- **Lieux** : nations, régions, villes, quartiers et sites. Le champ `type` précise l'échelle ou la nature du lieu.
- **Factions** : organisations, maisons, autorités et institutions magiques.
- **Objets** : équipements, matériaux, artefacts et prélèvements, dont les fragments résonants. Rusty reste ici comme compagnon artificiel, sans devenir un PNJ autonome.
- **Documents en jeu** : textes accessibles en jeu, circulation matérielle et interprétations, avec les secrets identifiés.
- **Lore/Religions/Divinités** : représentations des dieux dans les cultes. Les mythes et les tableaux de correspondance restent dans leurs dossiers propres.
- **Lore** : concepts, système magique, cosmologie et histoire, avec une structure libre adaptée au sujet.
- **Sources et archives** : provenance et anciens audits.
- **LegendKeeper - Ancien** et **LegendKeeper - Récent** : archives indépendantes, sans application de ces modèles ni modification des liens.

## Créer une fiche
1. Créer une note portant son nom français dans le dossier approprié.
2. Utiliser la commande **Insérer un modèle** d'Obsidian et choisir le modèle adapté dans **Modèles**.
3. Renseigner les propriétés et les rubriques connues. Une rubrique peut rester vide ; sa présence ne constitue pas un fait de lore.
4. Ajouter les noms anglais et anciennes graphies dans `aliases`, sans créer une autre note.

Les PJ et PNJ possèdent une rubrique **Description physique**, même lorsqu'aucune description n'est connue. Elle reste alors vide pour être remplie ultérieurement.

## Modèles disponibles
- [[Modèles/Fiche Lieu|Lieu]]
- [[Modèles/Fiche PNJ|PNJ]]
- [[Modèles/Fiche PJ|PJ]]
- [[Modèles/Fiche Faction|Faction ou institution]]
- [[Modèles/Fiche Objet|Objet ou matériau]]
- [[Modèles/Fiche Document|Document en jeu]]
- [[Modèles/Fiche Divinité|Divinité]]
- [[Modèles/Fiche Prochaine séance|Prochaine séance — conduite de partie]]

## Propriétés communes
| Propriété | Usage |
|---|---|
| `type` | Nature précise déjà utilisée dans le coffre : quartier, nation, matériau, maison, etc. Elle est conservée. |
| `categorie` | Famille de fiche : lieu, personnage, faction, objet, document ou divinité. |
| `modele` | Structure utilisée : lieu, pnj, pj, faction, objet, document ou divinite. |
| `statut_canon` | Niveau de validation existant ; la mise en forme ne le modifie pas. |
| `visibilite` | Destination éditoriale ; ce champ ne contrôle pas les droits d'accès. |
| `langue` | Langue de rédaction. |
| `aliases` | Noms alternatifs et anciennes graphies. |
| `joueur` | Pour un PJ, nom du joueur s'il est établi. |

## Lecture des fiches
**En bref** sert de point d'entrée ; les rubriques suivantes répartissent les détails par sujet. Les anciens titres sont conservés comme sous-titres lorsque cela permet de garder les distinctions et les liens vers une section.

Les informations inconnues sont indiquées par *Non renseigné.* ou laissées vides. Les textes, chiffres, listes, tableaux et formulations de provenance existants ont été conservés. Une confirmation MJ n'est pas automatiquement un secret. Les propositions, interprétations des PJ et anciennes versions restent identifiées dans leur texte.

Le statut d'une information dépend de sa provenance, pas de sa seule rubrique. Les sections sur les secrets et la connaissance des PJ rassemblent les éléments qui les concernent sans attribuer automatiquement ces connaissances aux personnages.

Les récits, événements, concepts, comptes rendus, index et documents de préparation n'ont pas de modèle obligatoire. Leurs titres et paragraphes restent adaptés à leur usage.

## Entretien
Utiliser une fiche de référence par entité. Lors d'un déplacement, actualiser les liens vers la destination au lieu de créer une fiche de renvoi. Les anciennes copies du wiki joueur ne sont pas recréées.

## Préparer une fiche à dérouler pendant la partie
Créer une note pour la séance à venir et insérer [[Modèles/Fiche Prochaine séance|le modèle Prochaine séance]]. Il est organisé dans l’ordre d’utilisation : point de reprise, ouverture, scènes possibles, références rapides, indices et mouvements du monde, notes pendant la partie, puis clôture. Les cartes de scènes se dupliquent ou se retirent selon les besoins. Les liens en haut de la fiche permettent d’atteindre directement les scènes, les repères ou les notes.

La note [[Prochaine séance|Prochaine séance]] contient toujours les éléments de préparation déjà rassemblés pour la campagne. L’ajout de ce modèle ne fixe pas les réponses des PNJ, les indices à découvrir ou les événements de la prochaine partie.
