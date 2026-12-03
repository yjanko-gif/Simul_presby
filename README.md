# Simulateur d'audition binaural

Outil de démonstration pour la consultation ORL : faire entendre au patient et à son entourage ce que représente une perte auditive, **oreille par oreille**, au casque.

**Utilisation :** https://yjanko-gif.github.io/Simul_presby/

Fonctionne dans le navigateur (Safari, Chrome, Edge), sans installation ni compte. Peut être ajouté à l'écran d'accueil d'un iPhone, d'un iPad ou d'un Mac (application web installable). Après la première ouverture, il fonctionne hors connexion.

> **Mise à jour : vider le cache.** Si une version antérieure a déjà été ouverte ou installée sur l'écran d'accueil, l'appareil peut continuer à afficher l'ancienne. Supprimer d'abord les données du site, puis rouvrir le lien :
> - **iPhone / iPad** : supprimer l'icône de l'écran d'accueil, puis Réglages > Apps > Safari > Avancé > Données de sites web, supprimer `github.io`. Rouvrir le lien dans Safari et refaire « Sur l'écran d'accueil ».
> - **Mac (Safari)** : Réglages > Confidentialité > Gérer les données de sites web, supprimer `github.io`, puis recharger la page.
> - **Chrome / Edge** : Paramètres du site (icône à gauche de l'adresse) > Effacer les données, puis recharger la page.

## À quoi ça sert

- Expliquer une presbyacousie : quelles consonnes disparaissent, pourquoi « j'entends mais je ne comprends pas ».
- Montrer une perte **asymétrique**, par exemple un hydrops de type Ménière unilatéral avec son acouphène.
- Comparer en direct audition normale et audition simulée, sur les mêmes mots.

## Mode d'emploi

1. Mettre un **casque** (canal gauche = oreille gauche, canal droit = oreille droite).
2. Onglet **Écoute** : choisir une situation type (bilatérale, asymétrique, Ménière gauche ou droit) et un son (listes de mots, syllabes, fichier audio, micro).
3. Onglets **Oreille droite** et **Oreille gauche** : ajuster chaque côté (perte par bande, élargissement des filtres, recrutement, diplacusie, distorsion, acouphène). Un résumé de la perte s'affiche sous chaque onglet.
4. Barre du bas : **Lire**, puis comparer « Normale / Simulée / Normale + simulée » et écouter les deux oreilles ou une seule.

Le volume de l'appareil doit être réglé pour que la version « normale » ait un niveau de conversation (environ 65 dB SPL, vérifiable au sonomètre). Le curseur « Niveau de la parole » indique au modèle à quel niveau réel la parole est écoutée : c'est lui qui décide quelles bandes passent sous le seuil.

## Ce qui est simulé

| Élément | Principe |
|---|---|
| Perte auditive | Atténuation par bande de 1/3 d'octave, interpolée entre 6 fréquences (250 à 8000 Hz, curseurs de 0 à 90 dB HL). Seuil normal de type ISO 226. |
| Perte de sélectivité | Étalement spectral gaussien, largeur liée à l'ERB, facteur ×1 à ×6 par fréquence (inspiré de Baer et Moore, 1993). Représente l'atteinte des cellules ciliées externes. |
| Recrutement | Fonction linéaire en dB entre le seuil et le seuil d'inconfort, fixé à 100 dB SPL. |
| Diplacusie (graves) | Décalage de hauteur de la bande inférieure à 700 Hz, de −15 % à +15 %. |
| Distorsion (graves) | Rugosité (modulation d'amplitude à environ 55 Hz) et saturation douce, sur la même bande. |
| Acouphène | Bourdonnement grave (environ 150 Hz), ajouté seulement dans l'oreille concernée. |

Traitement : STFT (fenêtre de 1024 échantillons, pas de 256), tout en JavaScript dans la page, sans serveur ni envoi de données.

## Limites à connaître

- **Illustration pédagogique**, pas la perception réelle d'un patient donné. Ne pas utiliser pour un diagnostic.
- Seule l'élévation des seuils, l'élargissement des filtres et le recrutement reposent sur un modèle documenté. Diplacusie, distorsion et acouphène sont des **réglages indicatifs, sans étalonnage clinique** ; leur perception varie beaucoup d'un patient à l'autre.
- Non simulés : atteintes des cellules ciliées internes, de la strie vasculaire et des voies neurales, troubles du traitement temporel, vitesse du débit.
- Le son de départ est identique dans les deux oreilles : pas de localisation, pas d'effet d'ombre de la tête, pas de masquage croisé en cas de perte très asymétrique.
- Les niveaux en dB SPL sont estimés (calibrage approximatif).

## Listes de mots

Les listes 1 à 4 reprennent les listes de mots dissyllabiques de Fournier (10 mots). Ce sont des **voix de synthèse** (macOS : Thomas pour les listes 1 et 2, Audrey pour les listes 3 et 4, débit 130 mots par minute), de qualité inférieure à une voix enregistrée. Elles ne remplacent pas une audiométrie vocale réalisée avec les enregistrements de référence.

## Fichiers

- `index.html` : toute l'application (code, listes de mots intégrées).
- `manifest.webmanifest`, `sw.js`, icônes : installation sur l'écran d'accueil et fonctionnement hors connexion.

Après une mise à jour, incrémenter le numéro de version du cache dans `sw.js` (`presby-vN`) pour que les appareils déjà installés rechargent la page.
