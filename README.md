# Projet C++ : Objets graphiques (TPoint, TRectangle, TObjetGraphique)

Exercice de programmation orientée objet en **C++** réalisé à l'**ENSA Oujda**, filière Génie Informatique.

## Objectif

Mettre en pratique les classes, les constructeurs, l'allocation dynamique et la composition d'objets en C++ :

- **TPoint** : un point du plan [coordonnées x et y]
- **TObjetGraphique** : un objet graphique de base [attributs, ex. couleur allouée dynamiquement]
- **TRectangle** : un rectangle construit à partir de `TPoint` [description]

## Structure du projet

```
.
├── Makefile
├── src/
│   ├── main.cpp
│   ├── TPoint.cpp
│   ├── TObjetGraphique.cpp
│   ├── TRectangle.cpp
│   └── include/
│       ├── TPoint.h
│       ├── TObjetGraphique.h
│       └── TRectangle.h
└── obj/            (fichiers objets générés à la compilation)
```

## Prérequis

- Compilateur **g++** (MinGW sous Windows)
- **make** (`mingw32-make` sous Windows)

## Compilation et exécution

Depuis la racine du projet :

```bash
mkdir obj
make
./myapp
```

Sous Windows (PowerShell) :

```powershell
mkdir obj
mingw32-make
.\myapp.exe
```

Pour nettoyer les fichiers générés :

```bash
make clean      # Linux / macOS
make cleanw     # Windows
```

## Options de compilation

`g++ -std=c++11 -Wall` (défini dans le Makefile).

## Auteure

**Hiba Ouadih**
Élève ingénieure en génie informatique, ENSA Oujda
