# Cymascope

**Le son rendu visible** : la surface d'une cuve d'eau éclairée par un anneau de lumière, et de vraies figures de Chladni dessinées par du sable sur une plaque vibrante.

👉 **[Ouvrir le Cymascope](https://adxao.github.io/cymascope/)** — Chrome ou Edge récent, sur ordinateur.

## Ce qui est réel

- **Plaques vibrantes** (vue Sable) : théorie des plaques minces de Kirchhoff, bords libres.
  - Carrée et rectangulaire : méthode de Ritz (20 × 20 fonctions de poutre libre-libre). Premières valeurs propres à moins de 0,3 % des tables de Leissa.
  - Ronde : solution exacte J_n + I_n (vérifiée contre Itao & Crandall).
  - Fréquences réelles selon le matériau (laiton, acier, aluminium, cuivre, verre, contreplaqué), la taille et l'épaisseur.
  - Réponse forcée complète à une excitation ponctuelle (centre, bord ou coin). Le sable se pose là où la plaque reste immobile.
  - Mode « amplitude réelle » : le sable ne saute que si la plaque l'accélère au-delà de 1 g, donc seulement près des résonances.
- **Eau** : modes exacts d'une cuve ronde, carrée ou rectangulaire, optique de l'anneau réfléchi. La correspondance fréquence → figure est, elle, un choix artistique.

## Commandes

| Touche | Action |
|---|---|
| E | réglages |
| 1 / 2 / 3 | eau / sable (Chladni) / les deux |
| N | note pure — ← → demi-ton, ↑ ↓ octave, Pg↑ / Pg↓ résonance suivante |
| X / W | réglages au hasard / précédent |
| Espace | figer |
| F | plein écran |
| C | capture PNG |

Sources : son du PC (Chrome/Edge sous Windows : « Écran entier » + « Partager l'audio du système »), micro, fichier audio, démo, note pure (sélecteur, souris ou main devant la caméra).

## Confidentialité

Tout est calculé dans le navigateur. Le son, l'écran partagé et la caméra ne quittent jamais l'ordinateur. Seuls le code du suivi de la main (MediaPipe, via jsDelivr) et son modèle (Google) sont téléchargés si l'on choisit ce mode.

---
© Alain Deschamps — [adxao.xyz](https://adxao.xyz)
