# Studio des contes

> Archivé le 03/12/2026 : le site de référence est studiodescontes.fr (WordPress), sauvegardé sur GitLab arx-systema/studio-des-contes.

Site du **Studio des contes** pour le livre *En chemin avec Max et Moritz*, fiction radiophonique d'Emmanuelle Maurs d'Incamps (libre adaptation de Wilhelm Busch, dessins de Françoise Pichard, musique d'Augustin Maurs).

Maquettes réalisées par [Arx Systema](https://www.arx-systema.fr) - novembre 2026.

## Les deux maquettes

| Maquette | Dossier | Style | Adresse Vercel |
|---|---|---|---|
| 1 - « Le papier crème » | racine du dépôt | Papier crème, bleu de couverture, Delius et EB Garamond | https://studio-des-contes.vercel.app |
| 2 - « La veillée » | `v2/` | Nuit bleue et ocre, Fraunces et Nunito, lecteur audio mis en avant | https://studio-des-contes-v2.vercel.app (Root Directory : `v2`) |

La maquette 2 reprend les mêmes textes et les mêmes classes ; son style est limité à `.sdc2` pour pouvoir passer dans WordPress sans toucher au thème (voir `v2/WORDPRESS.md`).

## Pages (identiques dans les deux maquettes)

| Page | Rôle |
|---|---|
| `/` | Vitrine du livre : bandeau Noël (du 24/11 au 25/12), présentation, extraits audio, équipe, commande, libraires et écoles, contact |
| `/ecouter` | Épisodes complets pour les lecteurs du livre (non indexée) |
| `/mentions-legales` | Mentions légales (à compléter) |
| `/conditions-de-vente` | Conditions de vente (provisoires) |

## Technique

Sites statiques, HTML et CSS seuls, sans dépendance ni étape de construction. Polices servies par Bunny Fonts (sans traceur). Déploiement Vercel à chaque poussée sur `main` : un projet par maquette (maquette 1 : racine ; maquette 2 : Root Directory `v2`). La maquette 2 est volontairement non indexée.

## Images intégrées

Sept dessins de Françoise Pichard (extraits du PDF d'impression), en WebP de 900 px, sous 250 Ko, dans `assets/img/` et `v2/assets/img/` :

| Fichier | Page du livre | Emplacement |
|---|---|---|
| `vache-village.webp` | 39 | section Le livre |
| `fermiere-poules.webp` | 7 | galerie |
| `crapaud-sentier.webp` | 9 | galerie |
| `vache-etable.webp` | 17 | galerie |
| `bucheron-ruisseau.webp` | 21 | galerie |
| `chats-sous-la-table.webp` | 25 | galerie |
| `poulet-peche.webp` | 31 | galerie |

Couverture recto : `couverture-max-et-moritz.webp` (scan rogné `max_moritz_rogne_v2.jpg`, 400 × 546 px, taille native, non agrandi), dans le héros des deux maquettes, affichée à 400 px au plus.

## Livraison et vente

Le livre est expédié par La Poste (Lettre verte suivie, France) ; remise en main propre possible à Paris. Plusieurs exemplaires (école, kermesse, cadeaux) : tarifs définis ensemble, via contact@studiodescontes.fr. Le livre peut aussi se commander à la Librairie Duquesne et à la Librairie du Logos, à Paris.

## Reste à fournir

Aucun emplacement n'est visible sur les pages ; ce qui manque est listé ici (et dans `docs/a-fournir.md` du dépôt WordPress).

- Couverture : dos (absent du PDF intérieur) ; recto en haute définition (300 ppp) pour remplacer le scan actuel de 400 px.
- Libraires et écoles : adresses des deux librairies (la fiche titre PDF v2 est en ligne : `assets/fiche-titre-max-et-moritz.pdf`).
- Extraits audio : Emmanuelle choisira les siens. Les extraits actuels (épisodes 1 à 3 affichés) commencent 10 s après le début de l'épisode : coupés à l'extraction, à refaire.
- Lien de paiement Stripe au nom d'Emmanuelle.
- Adresse de contact définitive (contact@studiodescontes.fr) à créer.
- Médiateur de la consommation ; délai d'expédition.
- Frais d'envoi à confirmer après pesée du livre (Lettre verte suivie jusqu'à 250 g : 5,74 € en 2026 ; hausse prévue au 1er janvier 2027).

## À confirmer avec Emmanuelle

- Musique : instrument exact d'Alexander Babel (percussions, xylophone ?) à confirmer. Le site suit le livre : composée par Augustin Maurs, interprétée par Augustin Maurs au violoncelle, Michael Wilhelmi au piano et Alexander Babel aux percussions.

## Adresses des QR codes imprimés

Ces adresses vivent sur studiodescontes.fr et ne doivent jamais casser. Toute migration commence par cette liste, puis des redirections 301 testées une par une. Le QR code du dos de couverture n'est pas dans le PDF intérieur : son adresse reste à relever.

| Page | Contenu | Adresse |
|---|---|---|
| 5 | Histoire complète | https://www.studiodescontes.fr/wp-content/uploads/2026/05/Total.wav |
| 6 | Prologue | https://www.studiodescontes.fr/wp-content/uploads/2026/05/00-Prologue.wav |
| 10 | Épisode 1 | https://www.studiodescontes.fr/wp-content/uploads/2026/05/Episode-1.wav |
| 14 | Épisode 2 | https://www.studiodescontes.fr/wp-content/uploads/2026/05/Episode-2.wav |
| 18 | Épisode 3 | https://www.studiodescontes.fr/wp-content/uploads/2026/05/Episode-3.wav |
| 22 | Épisode 4 | https://www.studiodescontes.fr/wp-content/uploads/2026/05/Episode-4.wav |
| 28 | Épisode 5 | https://www.studiodescontes.fr/wp-content/uploads/2026/05/Episode-5.wav |
| 32 | Épisode 6 | https://www.studiodescontes.fr/wp-content/uploads/2026/05/Episode-6.wav |
| 38 | Épisode 7 | https://www.studiodescontes.fr/wp-content/uploads/2026/05/Episode-7.wav |
| 44 | Épisode 8 | https://www.studiodescontes.fr/wp-content/uploads/2026/05/Episode-8.wav |
