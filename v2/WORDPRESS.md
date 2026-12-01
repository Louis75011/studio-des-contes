# Maquette 2 « La veillée » - passage vers WordPress

Tout le style est limité à la classe `.sdc2` : rien ne déborde sur le thème en place (Podcastin).

## Option A - CSS additionnel + blocs (recommandée, réversible)
1. Apparence > Personnaliser > CSS additionnel : coller le contenu de `assets/style.css`.
2. Ajouter dans le thème (ou via l'extension de polices locales) les polices Fraunces et Nunito ; à défaut, le texte retombe sur Georgia et la police système.
3. Dans l'éditeur de blocs, envelopper chaque page dans un bloc **Groupe** avec la classe CSS additionnelle `sdc2`.
4. Reprendre les sections de `index.html` en blocs Groupe (classes `heros`, `fond-nuit`, `fond-lune`), Colonnes (`grille-2`, `grille-3`), Bouton (`bouton`, `bouton nuit`), Lecteur audio (dans un Groupe `lecteur`).
5. Ne pas reprendre `.entete` ni `.pied` : l'en-tête et le pied appartiennent au thème.

## Option B - thème enfant
Placer `style.css` dans un thème enfant et charger les polices avec `wp_enqueue_style`. Plus propre, mais plus lourd à maintenir.

## Règle fixe
Les adresses des QR codes imprimés ne doivent jamais casser : lister les adresses audio de `wp-content/uploads` avant toute modification, puis tester chaque redirection 301.

Rien ne se fait sur studiodescontes.fr sans l'accord d'Emmanuelle ni avant validation de cette maquette en préproduction.
