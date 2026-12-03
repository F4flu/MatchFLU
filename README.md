# MatchFLU

**Calculateur des composants d'une boîte d'accord** — par F4FLU

MatchFLU calcule les valeurs des composants d'une boîte de couplage (boîte d'accord) à partir de l'impédance d'une antenne mesurée au VNA. C'est une application web autonome : **un seul fichier HTML/JS, sans dépendance, sans installation, sans serveur**. Il suffit d'ouvrir `matchflu.html` dans un navigateur.



---

## Utilisation rapide

1. **Étape 1 — Charge mesurée** : saisir la fréquence et R ± jX, ou charger un ou plusieurs fichiers Touchstone `.s1p` (NanoVNA, LiteVNA, etc.).
2. **Étape 2 — Câble coaxial** : indiquer où le VNA a été branché (au pied de l'antenne ou au bout du câble), le type et la longueur du câble.
3. Lire le **montage recommandé** (schéma, valeurs, tensions, courants, pertes) et les **montages classés** du plus facile au plus difficile à réaliser avec vos composants.

Tout se recalcule en direct, sans bouton « Calculer ». La roue dentée ouvre les **Réglages** (topologies, plages de composants disponibles, Z source, puissance, Q), le bouton **i** ouvre la page « Comment MatchFLU calcule ».

## Fonctions

### Entrées
- Saisie manuelle (f, R, X) ou import **S1P** (format S, Z ou Y ; RI / MA / DB), lecture tolérante (UTF-8/UTF-16, BOM, virgule décimale, séparateurs variés…).
- Plusieurs fichiers S1P fusionnés et triés (un fichier par bande, par exemple).
- Curseur « Point de mesure » pour parcourir le balayage.

### Topologies
- Réseaux en **L** (jusqu'à 4 solutions)
- **Pi C-L-C**, **T C-L-C**, **T L-C-L**, **Pi L-C-L**
- **Self à prise** (autotransformateur accordé) : antenne en haut de la self ou antenne sur la prise

### Deux modes de calcul
- **Une fréquence** : composants exacts pour un point de mesure.
- **Une ou plusieurs bandes** (160 m à 6 m, plan de bandes français) : plages min–max que chaque CV et chaque self doivent couvrir pour retoucher la boîte à chaque QSY, tableau de réglage par fréquence, tensions et courants au pire cas.

### Résultats
- Schéma du montage (émetteur à gauche, antenne à droite), repères numérotés comme PASAN (1 = côté antenne).
- Pertes dans la boîte (Q propre des selfs et des CV), rendement, tension crête, courant efficace.
- Bilan complet émetteur → boîte → câble → antenne, avec pertes réelles du câble sous ROS.
- Bande passante à ROS < 2.
- **Abaque de Smith** avec trajet d'adaptation, balayage, effet du câble et cercle de ROS maximal réglable (couches affichables / masquables), agrandissable.
- Bouton **Conseil** quand la self à prise n'a pas de solution (causes probables, géométries de self qui conviendraient, autres pistes).

### Outils
- **Calcul de self** : self à air une couche (Nagaoka + Rosa, Q estimé, capacité propre de Medhurst, résonance propre) et tores Amidon T-50 à T-200 (mix 2 et 6).
- Les réglages sont conservés d'une session à l'autre dans le navigateur (`localStorage`), avec retour aux valeurs par défaut.

## Méthodes de calcul

- **Pi et T** : deux réseaux en L dos à dos autour d'une résistance virtuelle (Bowick), balayage du Q en charge et des combinaisons de signes.
- **Self à prise** : modèle de selfs couplées (équivalent en T, mutuelle calculée par Nagaoka + Rosa), recherche du nombre de spires et de la prise.
- **Câble** : ligne à pertes γ = α + jβ, atténuation A(f) = a·√f + b·f dB/100 m (RG-58, RG-8X, RG-213, Aircell 7, H2000 Flex, Ecoflex 10, RG-174 ou personnalisé).
- **Classement** : score combinant valeurs dans les plages disponibles, Q, nombre d'éléments et rendement.

Vérifications : ROS 1,000 après recalcul de chaque solution ; résultats identiques à **PASAN** (11,45 MHz, 67,5 − j153 Ω, Pi Q = 3 : 24,6 pF / 1,99 µH / 126 pF) ; pertes câble conformes à l'**ARRL** (20 m de RG-58, 7,1 MHz, ROS 13 → 3,33 dB) ; self à air conforme à Wheeler.

## Limites connues

- Q propre et résonance des selfs : ordres de grandeur.
- Pertes des câbles : valeurs typiques de constructeur ; A_L des tores : valeurs nominales (±5 %).
- Synthèse sans pertes : ROS résiduel d'environ 1,02 à 1,05 une fois les pertes prises en compte.
- En saisie manuelle (sans balayage), la bande à ROS < 2 est surestimée.
- Mode bandes : optimum local, vérification aux points calculés uniquement.
- Self à prise : self à air une couche seulement, capacité propre et fils de prise non modélisés.
- Pas d'export ni d'impression de fiche de réglage pour l'instant.

## Outil associé

**ViewSmithFLU** (`viewsmithflu.html`) : lecteur autonome de fichiers `.s1p` — abaque de Smith sur une plage de fréquence réglable, avec R, X et ROS.

## Références

- C. Bowick, *RF Circuit Design*, chap. 4
- D. Pozar, *Microwave Engineering*, chap. 2 et 5
- *ARRL Handbook* et *ARRL Antenna Book* (TLW)
- F. W. Grover, *Inductance Calculations*
- R. G. Medhurst (1947), capacité propre des solénoïdes

Outils de comparaison : PASAN, SimSmith (AE6TY), TLW (ARRL).

## Auteur

Christophe — **F4FLU** 
GitHub : [F4flu](https://github.com/F4flu)

73 !
