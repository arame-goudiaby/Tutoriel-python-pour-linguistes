# Python pour Linguistes : Travailler avec les Données FLEx

**Un Guide Pratique de 2 Heures pour les Linguistes de Terrain**

Ce guide est conçu pour les linguistes qui utilisent FLEx (FieldWorks Language Explorer) et souhaitent apprendre Python pour travailler plus efficacement avec leurs bases de données lexicales et leurs données linguistiques.

---

## Table des Matières

1. [Pour Commencer](#pour-commencer)
2. [Les Bases de Python avec des Données Linguistiques](#les-bases-de-python-avec-des-données-linguistiques)
3. [Travailler avec les Exports FLEx](#travailler-avec-les-exports-flex)
4. [Tâches Pratiques](#tâches-pratiques)
5. [Prochaines Étapes](#prochaines-étapes)

---

## Pour Commencer

### Ce Dont Vous Aurez Besoin

1. **Python** (version 3.8 ou ultérieure)
   - Téléchargez depuis : https://www.python.org/downloads/
   - Pendant l'installation, cochez "Add Python to PATH"

2. **Un Éditeur de Texte**
   - VS Code (recommandé) : https://code.visualstudio.com/
   - Ou utilisez l'éditeur IDLE intégré à Python

3. **Vos Données FLEx**
   - Exportez un échantillon depuis FLEx en format XML ou Texte
   - Fichier → Exporter... → Choisir le format

### Exporter depuis FLEx

Pour ce tutoriel, exportez votre lexique en **XML** ou **Dictionnaire Configuré** :
- XML vous donne un accès complet aux données
- Les exports texte sont plus simples pour commencer

---

## Les Bases de Python avec des Données Linguistiques

### Exécuter Votre Premier Code Python

Créez un nouveau fichier appelé `mon_premier_script.py` et tapez :

```python
print("Documentation de la langue bainounk avec Python !")
```

Exécutez-le en ouvrant un terminal/invite de commandes dans ce dossier et en tapant :
```
python mon_premier_script.py
```

### Variables : Stocker des Informations Linguistiques

```python
# Les variables contiennent des informations
lexème = "kahat"
glose = "maison"
catégorie = "nom"
langue = "Bainounk"

print(lexème)     # Affiche : kahat
print(glose)      # Affiche : maison
```

**Essayez :** Créez des variables pour un mot de votre langue.

### Chaînes de Caractères : Travailler avec du Texte

```python
# Les chaînes sont du texte entre guillemets
mot = "ɲaŋ"
définition = "Le mot signifie 'eau' en bainounk"

# Vous pouvez combiner les chaînes
entrée_complète = mot + " - " + définition
print(entrée_complète)
# Sortie : ɲaŋ - Le mot signifie 'eau' en bainounk

# Opérations utiles sur les chaînes
print(mot.upper())           # ɲAŋ
print(len(mot))              # 3 (longueur)
print("eau" in définition)   # True (vérifier si le texte contient quelque chose)
```

### Listes : Collections d'Éléments

```python
# Une liste contient plusieurs éléments
mots = ["kahat", "ɲaŋ", "buɲin"]
gloses = ["maison", "eau", "enfant"]
catégories = ["nom", "nom", "nom"]

# Accéder aux éléments (le comptage commence à 0 !)
print(mots[0])     # kahat (premier élément)
print(mots[1])     # ɲaŋ (deuxième élément)

# Ajouter des éléments
mots.append("gapal")
print(mots)  # ["kahat", "ɲaŋ", "buɲin", "gapal"]

# Combien d'éléments ?
print(len(mots))  # 4
```

### Dictionnaires : Entrées Lexicales

Les dictionnaires sont parfaits pour les données linguistiques ! Ils stockent des informations connexes ensemble.

```python
# Un dictionnaire stocke des paires clé-valeur
entrée = {
    "lexème": "kahat",
    "glose": "maison",
    "catégorie": "nom",
    "exemple": "Na kahat ba-na",
    "traduction_exemple": "Voici ma maison"
}

# Accéder aux valeurs
print(entrée["lexème"])      # kahat
print(entrée["glose"])       # maison

# Ajouter de nouvelles informations
entrée["pluriel"] = "di-kahat"
entrée["ton"] = "H-B"

# Vérifier si une clé existe
if "pluriel" in entrée:
    print("Forme plurielle :", entrée["pluriel"])
```

**Plusieurs entrées :**

```python
# Une liste de dictionnaires = un mini-lexique !
lexique = [
    {"lexème": "kahat", "glose": "maison", "catégorie": "nom"},
    {"lexème": "ɲaŋ", "glose": "eau", "catégorie": "nom"},
    {"lexème": "buɲin", "glose": "enfant", "catégorie": "nom"},
    {"lexème": "yaw", "glose": "venir", "catégorie": "verbe"}
]

# Accéder à la deuxième entrée
print(lexique[1])  # {"lexème": "ɲaŋ", "glose": "eau", "catégorie": "nom"}
print(lexique[1]["glose"])  # eau
```

### Boucles For : Traiter Plusieurs Éléments

```python
# Traiter chaque mot dans une liste
mots = ["kahat", "ɲaŋ", "buɲin"]

for mot in mots:
    print(mot)

# Sortie :
# kahat
# ɲaŋ
# buɲin

# Plus utile : itérer à travers les entrées lexicales
lexique = [
    {"lexème": "kahat", "glose": "maison", "catégorie": "nom"},
    {"lexème": "yaw", "glose": "venir", "catégorie": "verbe"}
]

for entrée in lexique:
    print(entrée["lexème"], "-", entrée["glose"])

# Sortie :
# kahat - maison
# yaw - venir
```

### Conditions : Prendre des Décisions

```python
catégorie = "verbe"

if catégorie == "nom":
    print("C'est un nominal")
elif catégorie == "verbe":
    print("C'est un verbe")
else:
    print("Autre catégorie")

# Filtrer les entrées par catégorie
lexique = [
    {"lexème": "kahat", "glose": "maison", "catégorie": "nom"},
    {"lexème": "yaw", "glose": "venir", "catégorie": "verbe"},
    {"lexème": "ɲaŋ", "glose": "eau", "catégorie": "nom"}
]

# Afficher uniquement les noms
for entrée in lexique:
    if entrée["catégorie"] == "nom":
        print(entrée["lexème"], "-", entrée["glose"])

# Sortie :
# kahat - maison
# ɲaŋ - eau
```

---

## Travailler avec les Exports FLEx

### Lire un Fichier Texte

D'abord, travaillons avec un export texte simple de FLEx.

**Exemple de fichier de données** (`bainounk_exemple.txt`) :
```
kahat	maison	nom
ɲaŋ	eau	nom
buɲin	enfant	nom
yaw	venir	verbe
gir	aller	verbe
```

**Code Python pour le lire :**

```python
# Lire un fichier ligne par ligne
with open("bainounk_exemple.txt", "r", encoding="utf-8") as fichier:
    for ligne in fichier:
        print(ligne.strip())  # strip() enlève les espaces supplémentaires
```

**Traiter les données :**

```python
# Analyser les données séparées par des tabulations
lexique = []

with open("bainounk_exemple.txt", "r", encoding="utf-8") as fichier:
    for ligne in fichier:
        # Diviser la ligne par tabulations
        parties = ligne.strip().split("\t")
        
        # Créer un dictionnaire pour cette entrée
        entrée = {
            "lexème": parties[0],
            "glose": parties[1],
            "catégorie": parties[2]
        }
        
        # Ajouter à notre lexique
        lexique.append(entrée)

# Maintenant vous pouvez travailler avec les données
for entrée in lexique:
    print(f"{entrée['lexème']} ({entrée['catégorie']}) : {entrée['glose']}")

# Sortie :
# kahat (nom) : maison
# ɲaŋ (nom) : eau
# buɲin (nom) : enfant
# yaw (verbe) : venir
# gir (verbe) : aller
```

### Lire des Fichiers XML depuis FLEx

FLEx exporte souvent en XML. Voici comment travailler avec :

```python
import xml.etree.ElementTree as ET

# Analyser le fichier XML
arbre = ET.parse("lexique_bainounk.xml")
racine = arbre.getroot()

# Exemple : Trouver toutes les entrées lexicales
# (La structure exacte dépend de vos paramètres d'export FLEx)
for entrée in racine.findall(".//LexEntry"):
    # Extraire la forme lexicale
    forme_lexème = entrée.find(".//Form")
    if forme_lexème is not None:
        print(forme_lexème.text)
```

**Note :** La structure XML exacte varie selon vos paramètres d'export FLEx. Vous devrez examiner votre fichier XML exporté pour voir sa structure. Vous pouvez le faire en ouvrant le fichier XML dans un éditeur de texte.

**Meilleure approche pour les débutants :** Exportez d'abord vers un format plus simple (texte délimité par tabulations), puis passez à XML plus tard quand vous serez plus à l'aise.

### Écrire des Données dans des Fichiers

```python
# Créer une simple liste de mots
lexique = [
    {"lexème": "kahat", "glose": "maison"},
    {"lexème": "ɲaŋ", "glose": "eau"},
    {"lexème": "buɲin", "glose": "enfant"}
]

# Écrire dans un fichier texte
with open("liste_mots.txt", "w", encoding="utf-8") as fichier:
    for entrée in lexique:
        fichier.write(f"{entrée['lexème']}\t{entrée['glose']}\n")

print("Liste de mots sauvegardée dans liste_mots.txt")
```

**Créer un fichier CSV (facilement ouvrable dans Excel) :**

```python
import csv

lexique = [
    {"lexème": "kahat", "glose": "maison", "catégorie": "nom"},
    {"lexème": "ɲaŋ", "glose": "eau", "catégorie": "nom"},
    {"lexème": "yaw", "glose": "venir", "catégorie": "verbe"}
]

# Écrire en CSV
with open("lexique.csv", "w", encoding="utf-8", newline="") as fichier:
    # Spécifier les en-têtes de colonnes
    noms_champs = ["lexème", "glose", "catégorie"]
    rédacteur = csv.DictWriter(fichier, fieldnames=noms_champs)
    
    # Écrire la ligne d'en-tête
    rédacteur.writeheader()
    
    # Écrire les données
    for entrée in lexique:
        rédacteur.writerow(entrée)

print("Lexique sauvegardé dans lexique.csv")
```

---

## Tâches Pratiques

### Tâche 1 : Trouver les Gloses Manquantes

Identifier les entrées auxquelles manquent des gloses ou d'autres informations importantes.

```python
# Données d'exemple avec certaines entrées incomplètes
lexique = [
    {"lexème": "kahat", "glose": "maison", "catégorie": "nom"},
    {"lexème": "ɲaŋ", "glose": "", "catégorie": "nom"},  # Glose manquante
    {"lexème": "buɲin", "glose": "enfant", "catégorie": ""},  # Catégorie manquante
    {"lexème": "yaw", "glose": "venir", "catégorie": "verbe"}
]

print("Entrées avec informations manquantes :\n")

for i, entrée in enumerate(lexique, 1):  # enumerate nous donne les numéros de position
    problèmes = []
    
    if not entrée["glose"]:
        problèmes.append("glose manquante")
    
    if not entrée["catégorie"]:
        problèmes.append("catégorie manquante")
    
    if problèmes:
        print(f"Entrée {i} : {entrée['lexème']}")
        print(f"  Problèmes : {', '.join(problèmes)}\n")

# Sortie :
# Entrées avec informations manquantes :
# 
# Entrée 2 : ɲaŋ
#   Problèmes : glose manquante
# 
# Entrée 3 : buɲin
#   Problèmes : catégorie manquante
```

**Sauvegarder le rapport dans un fichier :**

```python
with open("rapport_données_manquantes.txt", "w", encoding="utf-8") as rapport:
    rapport.write("ENTRÉES AVEC INFORMATIONS MANQUANTES\n")
    rapport.write("=" * 40 + "\n\n")
    
    for i, entrée in enumerate(lexique, 1):
        problèmes = []
        
        if not entrée["glose"]:
            problèmes.append("glose manquante")
        if not entrée["catégorie"]:
            problèmes.append("catégorie manquante")
        
        if problèmes:
            rapport.write(f"Entrée {i} : {entrée['lexème']}\n")
            rapport.write(f"  Problèmes : {', '.join(problèmes)}\n\n")

print("Rapport sauvegardé dans rapport_données_manquantes.txt")
```

### Tâche 2 : Compter les Mots par Catégorie

Obtenir des statistiques sur votre lexique.

```python
lexique = [
    {"lexème": "kahat", "glose": "maison", "catégorie": "nom"},
    {"lexème": "ɲaŋ", "glose": "eau", "catégorie": "nom"},
    {"lexème": "buɲin", "glose": "enfant", "catégorie": "nom"},
    {"lexème": "yaw", "glose": "venir", "catégorie": "verbe"},
    {"lexème": "gir", "glose": "aller", "catégorie": "verbe"},
    {"lexème": "bɔɔb", "glose": "grand", "catégorie": "adjectif"}
]

# Compter les occurrences de chaque catégorie
comptes_catégories = {}

for entrée in lexique:
    catégorie = entrée["catégorie"]
    
    if catégorie in comptes_catégories:
        comptes_catégories[catégorie] += 1
    else:
        comptes_catégories[catégorie] = 1

# Afficher les résultats
print("Statistiques du Lexique")
print("=" * 30)
for catégorie, compte in comptes_catégories.items():
    print(f"{catégorie} : {compte} entrées")

print(f"\nTotal des entrées : {len(lexique)}")

# Sortie :
# Statistiques du Lexique
# ==============================
# nom : 3 entrées
# verbe : 2 entrées
# adjectif : 1 entrées
# 
# Total des entrées : 6
```

### Tâche 3 : Trouver les Entrées Dupliquées

Vérifier les doublons potentiels dans votre lexique.

```python
lexique = [
    {"lexème": "kahat", "glose": "maison", "catégorie": "nom"},
    {"lexème": "ɲaŋ", "glose": "eau", "catégorie": "nom"},
    {"lexème": "kahat", "glose": "habitation", "catégorie": "nom"},  # Doublon !
    {"lexème": "yaw", "glose": "venir", "catégorie": "verbe"}
]

# Trouver les doublons par lexème
lexèmes_vus = {}
doublons = []

for entrée in lexique:
    lexème = entrée["lexème"]
    
    if lexème in lexèmes_vus:
        doublons.append({
            "lexème": lexème,
            "première_glose": lexèmes_vus[lexème],
            "deuxième_glose": entrée["glose"]
        })
    else:
        lexèmes_vus[lexème] = entrée["glose"]

# Signaler les doublons
if doublons:
    print("ENTRÉES DUPLIQUÉES TROUVÉES :\n")
    for dbl in doublons:
        print(f"Lexème : {dbl['lexème']}")
        print(f"  Première entrée : {dbl['première_glose']}")
        print(f"  Deuxième entrée : {dbl['deuxième_glose']}")
        print()
else:
    print("Aucun doublon trouvé.")

# Sortie :
# ENTRÉES DUPLIQUÉES TROUVÉES :
# 
# Lexème : kahat
#   Première entrée : maison
#   Deuxième entrée : habitation
```

### Tâche 4 : Créer une Liste de Mots Formatée

Générer un beau document HTML depuis votre lexique.

```python
lexique = [
    {"lexème": "kahat", "glose": "maison", "catégorie": "nom"},
    {"lexème": "ɲaŋ", "glose": "eau", "catégorie": "nom"},
    {"lexème": "yaw", "glose": "venir", "catégorie": "verbe"}
]

# Créer le HTML
html = """<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Lexique Bainounk</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; }
        h1 { color: #333; }
        table { border-collapse: collapse; width: 100%; margin-top: 20px; }
        th, td { border: 1px solid #ddd; padding: 12px; text-align: left; }
        th { background-color: #4CAF50; color: white; }
        tr:nth-child(even) { background-color: #f2f2f2; }
        .categorie { font-style: italic; color: #666; }
    </style>
</head>
<body>
    <h1>Lexique Bainounk</h1>
    <p>Total des entrées : """ + str(len(lexique)) + """</p>
    <table>
        <tr>
            <th>Lexème</th>
            <th>Glose</th>
            <th>Catégorie</th>
        </tr>
"""

# Ajouter chaque entrée comme une ligne de tableau
for entrée in lexique:
    html += f"""        <tr>
            <td>{entrée['lexème']}</td>
            <td>{entrée['glose']}</td>
            <td class="categorie">{entrée['catégorie']}</td>
        </tr>
"""

html += """    </table>
</body>
</html>
"""

# Sauvegarder dans un fichier
with open("lexique.html", "w", encoding="utf-8") as fichier:
    fichier.write(html)

print("Lexique sauvegardé dans lexique.html - ouvrez-le dans un navigateur web !")
```

### Tâche 5 : Extraire les Entrées par Lettre Initiale

Utile pour créer des listes de mots alphabétiques ou vérifier la couverture.

```python
lexique = [
    {"lexème": "kahat", "glose": "maison"},
    {"lexème": "karim", "glose": "homme"},
    {"lexème": "ɲaŋ", "glose": "eau"},
    {"lexème": "buɲin", "glose": "enfant"},
    {"lexème": "bɔɔb", "glose": "grand"}
]

# Obtenir tous les mots commençant par 'k'
mots_k = []
for entrée in lexique:
    if entrée["lexème"].startswith("k"):
        mots_k.append(entrée)

print("Mots commençant par 'k' :")
for entrée in mots_k:
    print(f"  {entrée['lexème']} - {entrée['glose']}")

# Sortie :
# Mots commençant par 'k' :
#   kahat - maison
#   karim - homme

# Ou créer un rapport pour chaque lettre
lettres = {}
for entrée in lexique:
    première_lettre = entrée["lexème"][0]
    
    if première_lettre not in lettres:
        lettres[première_lettre] = []
    
    lettres[première_lettre].append(entrée)

# Afficher les statistiques
print("\nCouverture du lexique par lettre initiale :")
for lettre in sorted(lettres.keys()):
    print(f"  {lettre} : {len(lettres[lettre])} mots")

# Sortie :
# Couverture du lexique par lettre initiale :
#   b : 2 mots
#   k : 2 mots
#   ɲ : 1 mots
```

### Tâche 6 : Rechercher des Motifs Spécifiques

Trouver des entrées contenant des morphèmes, sons ou motifs spécifiques.

```python
lexique = [
    {"lexème": "kahat", "glose": "maison"},
    {"lexème": "di-kahat", "glose": "maisons"},
    {"lexème": "ɲaŋ", "glose": "eau"},
    {"lexème": "di-ɲaŋ", "glose": "eaux"},
    {"lexème": "buɲin", "glose": "enfant"}
]

# Trouver toutes les entrées avec le préfixe pluriel "di-"
entrées_pluriel = []

for entrée in lexique:
    if "di-" in entrée["lexème"]:
        entrées_pluriel.append(entrée)

print("Formes plurielles (avec le préfixe di-) :")
for entrée in entrées_pluriel:
    print(f"  {entrée['lexème']} - {entrée['glose']}")

# Sortie :
# Formes plurielles (avec le préfixe di-) :
#   di-kahat - maisons
#   di-ɲaŋ - eaux

# Trouver les entrées contenant le son "ɲ"
print("\nEntrées avec 'ɲ' :")
for entrée in lexique:
    if "ɲ" in entrée["lexème"]:
        print(f"  {entrée['lexème']} - {entrée['glose']}")

# Sortie :
# Entrées avec 'ɲ' :
#   ɲaŋ - eau
#   di-ɲaŋ - eaux
#   buɲin - enfant
```

### Exemple de Script Complet

Voici un script complet qui combine plusieurs tâches :

```python
"""
Analyseur de Lexique Bainounk
Ce script lit un fichier lexique et effectue plusieurs analyses
"""

import csv

def lire_lexique(nom_fichier):
    """Lire le lexique depuis un fichier délimité par tabulations"""
    lexique = []
    
    with open(nom_fichier, "r", encoding="utf-8") as fichier:
        for ligne in fichier:
            parties = ligne.strip().split("\t")
            if len(parties) >= 3:  # S'assurer que nous avons tous les champs
                entrée = {
                    "lexème": parties[0],
                    "glose": parties[1],
                    "catégorie": parties[2]
                }
                lexique.append(entrée)
    
    return lexique

def trouver_données_manquantes(lexique):
    """Trouver les entrées avec informations manquantes"""
    problèmes = []
    
    for i, entrée in enumerate(lexique, 1):
        questions = []
        
        if not entrée["glose"]:
            questions.append("glose manquante")
        if not entrée["catégorie"]:
            questions.append("catégorie manquante")
        
        if questions:
            problèmes.append({
                "num_entrée": i,
                "lexème": entrée["lexème"],
                "questions": questions
            })
    
    return problèmes

def compter_catégories(lexique):
    """Compter les entrées par catégorie grammaticale"""
    comptes = {}
    
    for entrée in lexique:
        catégorie = entrée["catégorie"]
        comptes[catégorie] = comptes.get(catégorie, 0) + 1
    
    return comptes

def générer_rapport(lexique):
    """Générer un rapport complet"""
    rapport = []
    
    rapport.append("RAPPORT D'ANALYSE DU LEXIQUE BAINOUNK")
    rapport.append("=" * 50)
    rapport.append(f"\nTotal des entrées : {len(lexique)}\n")
    
    # Statistiques par catégorie
    rapport.append("ENTRÉES PAR CATÉGORIE :")
    rapport.append("-" * 50)
    
    comptes = compter_catégories(lexique)
    for catégorie, compte in sorted(comptes.items()):
        pourcentage = (compte / len(lexique)) * 100
        rapport.append(f"  {catégorie} : {compte} ({pourcentage:.1f}%)")
    
    # Données manquantes
    rapport.append("\n\nDONNÉES MANQUANTES :")
    rapport.append("-" * 50)
    
    problèmes = trouver_données_manquantes(lexique)
    if problèmes:
        for problème in problèmes:
            rapport.append(f"\nEntrée {problème['num_entrée']} : {problème['lexème']}")
            rapport.append(f"  Questions : {', '.join(problème['questions'])}")
    else:
        rapport.append("Aucune donnée manquante trouvée !")
    
    return "\n".join(rapport)

# Exécution principale
if __name__ == "__main__":
    # Lire le lexique
    lexique = lire_lexique("bainounk_exemple.txt")
    
    # Générer et sauvegarder le rapport
    rapport = générer_rapport(lexique)
    
    # Afficher à l'écran
    print(rapport)
    
    # Sauvegarder dans un fichier
    with open("rapport_lexique.txt", "w", encoding="utf-8") as fichier:
        fichier.write(rapport)
    
    print("\n" + "=" * 50)
    print("Rapport sauvegardé dans rapport_lexique.txt")
```

---

## Prochaines Étapes

### Parcours d'Apprentissage Recommandé

1. **Pratiquez avec vos propres données**
   - Commencez avec de simples exports texte depuis FLEx
   - Écrivez de petits scripts pour répondre à des questions spécifiques sur votre lexique
   - Progressez graduellement vers des analyses plus complexes

2. **Apprenez plus de Python**
   - Les fonctions (organiser du code réutilisable)
   - Travailler avec les dates et les heures
   - Les expressions régulières (pour la correspondance de motifs)

3. **Bibliothèques Python utiles pour les linguistes**
   - `pandas` - analyse de données puissante (comme Excel mais mieux)
   - `nltk` - Natural Language Toolkit (Boîte à outils de traitement du langage naturel)
   - `epitran` - transcription API
   - `pylexibank` - travailler avec des bases de données lexicales

4. **Ressources**
   - [Python for Linguists](https://www.youtube.com/playlist?list=PL6kqrM2i6BPIpEF5yHPNkYhjHm-FYWh17) - Cours YouTube (en anglais)
   - [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/) - Livre en ligne gratuit (en anglais)
   - [Documentation Python](https://docs.python.org/fr/3/) - Documentation officielle en français

### Tâches Suivantes Courantes

Une fois à l'aise avec les bases, vous pourriez vouloir :

- **Fusionner des données de plusieurs sources**
- **Convertir entre différents formats de fichiers**
- **Générer du texte glosé interlinéaire (IGT) depuis des exemples**
- **Créer des visualisations de vos données** (nuages de mots, graphiques)
- **Automatiser des tâches régulières** (sauvegardes hebdomadaires du lexique, rapports de progrès)
- **Construire des interfaces web simples** pour rechercher dans votre lexique

### Obtenir de l'Aide

- Python a une communauté serviable
- Recherchez "[votre question] python" sur Google
- StackOverflow est excellent pour des problèmes spécifiques
- La documentation Python a des exemples clairs

### Exercice de Pratique

Essayez d'écrire un script qui :
1. Lit votre export FLEx
2. Trouve tous les verbes
3. Compte combien de verbes vous avez
4. Les écrit dans un nouveau fichier appelé `verbes.txt`

Commencez petit, testez souvent, et construisez progressivement !

---

## Référence Rapide

### Lire des Fichiers
```python
with open("fichier.txt", "r", encoding="utf-8") as fichier:
    for ligne in fichier:
        print(ligne.strip())
```

### Écrire des Fichiers
```python
with open("sortie.txt", "w", encoding="utf-8") as fichier:
    fichier.write("Texte à écrire\n")
```

### Travailler avec des Listes
```python
éléments = ["a", "b", "c"]
éléments.append("d")          # Ajouter un élément
print(len(éléments))          # Compter : 4
print(éléments[0])            # Premier élément : "a"
```

### Travailler avec des Dictionnaires
```python
entrée = {"lexème": "kahat", "glose": "maison"}
print(entrée["lexème"])       # Accéder à la valeur
entrée["catégorie"] = "nom"   # Ajouter un nouveau champ
if "glose" in entrée:         # Vérifier si la clé existe
    print(entrée["glose"])
```

### Boucles For
```python
for élément in éléments:
    print(élément)

for i, élément in enumerate(éléments):
    print(f"{i} : {élément}")
```

### Conditions
```python
if condition:
    # faire quelque chose
elif autre_condition:
    # faire autre chose
else:
    # action par défaut
```

---

**Bonne chance dans votre apprentissage de Python ! Rappelez-vous : commencez petit, pratiquez souvent, et concentrez-vous sur la résolution de problèmes réels avec vos données.**
