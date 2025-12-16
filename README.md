# MiniPython 🐍


![MiniPython Logo](assets/images/logo.png)

## 📝 Description

MiniPython est un mini-langage de programmation éducatif développé dans le cadre du TP de Compilation à l'Université Abou Bekr Belkaid - Tlemcen. Ce langage simplifié offre les fonctionnalités de base de la programmation.

## ✨ Caractéristiques

- **Types de données** : int, float, bool, string, tableaux 1D et 2D
- **Opérations arithmétiques** : +, -, *, /
- **Opérations booléennes** : &&, ||, !
- **Comparaisons** : <, >, ==, !=
- **Structures de contrôle** : if/else, while
- **Procédures** : définition et appel de procédures
- **Affichage** : instruction print()
- **Commentaires** : /* ... */

## 🔧 Installation

### Prérequis

- Python 3.8 ou version supérieure
- pip (gestionnaire de paquets Python)

### Étapes d'installation

```bash
# 1. Cloner le dépôt
git clone https://github.com/Onnyxe/minipython.git

# 2. Accéder au répertoire du projet
cd minipython

# 3. Installer les dépendances (si nécessaire)
pip install -r requirements.txt
```

## 🚀 Utilisation

### Exécuter un programme MiniPython

```bash
python src/main.py votre_fichier.mp
```

### Exemple

```bash
python src/main.py exemples/hello.mp
```

## 📖 Syntaxe du Langage

### Déclaration de variables

```python
int x;
float a;
bool b;
string s;
int T[10];
float M[2][3];
```

### Affectation

```python
x = 5;
a = 3.14;
b = true;
s = "Hello";
```

### Expressions arithmétiques

```python
x = (10 + 5) * 2 - 3;
y = a / 2;
```

### Expressions booléennes

```python
b = (x > 5) && (y < 10);
c = !b || (x == 0);
```

### Structure conditionnelle

```python
if (x > 0) {
    print("Positif");
} else {
    print("Négatif ou nul");
}
```

### Boucle while

```python
int i;
i = 0;
while (i < 10) {
    print(i);
    i = i + 1;
}
```

### Procédures

```python
def procedure afficherMessage(string msg) {
    print(msg);
    return;
}
```

### Affichage

```python
print(x);
print("Bonjour le monde!");
```

### Commentaires

```python
/* Ceci est un commentaire */
/* 
   Commentaire
   sur plusieurs lignes
*/
```

## 📁 Structure du Projet

```
minipython/
│
├── assets/
│   └── images/
│       └── logo.png          # Logo du projet
│
├── src/
│   ├── lexer.py             # Analyseur lexical
│   ├── parser.py            # Analyseur syntaxique
│   ├── semantic.py          # Analyseur sémantique (optionnel)
│   └── main.py              # Point d'entrée du compilateur
│
├── exemples/
│   ├── hello.mp             # Exemple simple
│   ├── boucle.mp            # Exemple avec boucles
│   └── procedure.mp         # Exemple avec procédures
│
├── tests/                    # Tests unitaires (optionnel)
│
├── README.md                # Ce fichier
├── LICENSE                  # Licence du projet
└── requirements.txt         # Dépendances Python
```

## 👥 Contributeurs

- **[VOTRE NOM COMPLET]** - Étudiant(e) en 4ème année Génie Logiciel
- **Université** : Abou Bekr Belkaid - Tlemcen
- **Département** : Informatique
- **Matière** : Compilation 2
- **Année** : 2024-2025

## 📄 Licence

Ce projet est sous licence MIT.

### Copyright

Copyright (c) 2024 [VOTRE NOM]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 📧 Contact

Pour toute question ou suggestion concernant ce projet :

- **Email** : votre.email@etudiant.univ-tlemcen.dz
- **GitHub** : [@votre-username](https://github.com/votre-username)

## 🙏 Remerciements

- Professeur de Compilation 2
- Université Abou Bekr Belkaid - Tlemcen
- Département d'Informatique

---

**Note** : Ce projet a été réalisé dans un cadre pédagogique.

## 📝 Description

MiniPython est un mini-langage de programmation éducatif développé dans le cadre du TP de Compilation à l'Université Abou Bekr Belkaid - Tlemcen. Ce langage simplifié offre les fonctionnalités de base de la programmation.

## ✨ Caractéristiques

- **Types de données** : int, float, bool, string, tableaux 1D et 2D
- **Opérations arithmétiques** : +, -, *, /
- **Opérations booléennes** : &&, ||, !
- **Comparaisons** : <, >, ==, !=
- **Structures de contrôle** : if/else, while
- **Procédures** : définition et appel de procédures
- **Affichage** : instruction print()
- **Commentaires** : /* ... */

## 🔧 Installation

### Prérequis

- Python 3.8 ou version supérieure
- pip (gestionnaire de paquets Python)

### Étapes d'installation

```bash
# 1. Cloner le dépôt
git clone https://github.com/Onnyxe/minipython.git

# 2. Accéder au répertoire du projet
cd minipython

# 3. Installer les dépendances (si nécessaire)
pip install -r requirements.txt
```

## 🚀 Utilisation

### Exécuter un programme MiniPython

```bash
python src/main.py votre_fichier.mp
```

### Exemple

```bash
python src/main.py exemples/hello.mp
```

## 📖 Syntaxe du Langage

### Déclaration de variables

```python
int x;
float a;
bool b;
string s;
int T[10];
float M[2][3];
```

### Affectation

```python
x = 5;
a = 3.14;
b = true;
s = "Hello";
```

### Expressions arithmétiques

```python
x = (10 + 5) * 2 - 3;
y = a / 2;
```

### Expressions booléennes

```python
b = (x > 5) && (y < 10);
c = !b || (x == 0);
```

### Structure conditionnelle

```python
if (x > 0) {
    print("Positif");
} else {
    print("Négatif ou nul");
}
```

### Boucle while

```python
int i;
i = 0;
while (i < 10) {
    print(i);
    i = i + 1;
}
```

### Procédures

```python
def procedure afficherMessage(string msg) {
    print(msg);
    return;
}
```

### Affichage

```python
print(x);
print("Bonjour le monde!");
```

### Commentaires

```python
/* Ceci est un commentaire */
/* 
   Commentaire
   sur plusieurs lignes
*/
```

## 📁 Structure du Projet

```
minipython/
│
├── assets/
│   └── images/
│       └── logo.png          # Logo du projet
│
├── src/
│   ├── lexer.py             # Analyseur lexical
│   ├── parser.py            # Analyseur syntaxique
│   ├── semantic.py          # Analyseur sémantique (optionnel)
│   └── main.py              # Point d'entrée du compilateur
│
├── exemples/
│   ├── hello.mp             # Exemple simple
│   ├── boucle.mp            # Exemple avec boucles
│   └── procedure.mp         # Exemple avec procédures
│
├── tests/                    # Tests unitaires (optionnel)
│
├── README.md                # Ce fichier
├── LICENSE                  # Licence du projet
└── requirements.txt         # Dépendances Python
```

## 👥 Contributeurs

- **[VOTRE NOM COMPLET]** - Étudiant(e) en 4ème année Génie Logiciel
- **Université** : Abou Bekr Belkaid - Tlemcen
- **Département** : Informatique
- **Matière** : Compilation 2
- **Année** : 2024-2025

## 📄 Licence

Ce projet est sous licence MIT.

### Copyright

Copyright (c) 2024 [VOTRE NOM]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 📧 Contact

Pour toute question ou suggestion concernant ce projet :

- **Email** : votre.email@etudiant.univ-tlemcen.dz
- **GitHub** : [@votre-username](https://github.com/votre-username)

## 🙏 Remerciements

- Professeur de Compilation 2
- Université Abou Bekr Belkaid - Tlemcen
- Département d'Informatique

---

**Note** : Ce projet a été réalisé dans un cadre pédagogique.
