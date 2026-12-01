# Studio des contes

Site du **Studio des contes** pour le livre *En chemin avec Max et Moritz*, fiction radiophonique d'Emmanuelle Maurs d'Incamps (libre adaptation de Wilhelm Busch, dessins de Françoise Pichard, musique d'Augustin Maurs).

Maquettes réalisées par [Arx Systema](https://www.arx-systema.fr) - novembre 2026.

## Les deux maquettes

| Maquette | Dossier | Style | Adresse Vercel |
|---|---|---|---|
| 1 - « Le papier crème » | racine du dépôt | Papier crème, bleu de couverture, Delius et EB Garamond | https://studio-des-contes.vercel.app |
| 2 - « La veillée » | `v2/` | Nuit bleue et ocre, Fraunces et Nunito, lecteur audio mis en avant | à renseigner à la création du second projet (Root Directory : `v2`) |

La maquette 2 reprend les mêmes textes et les mêmes classes ; son style est limité à `.sdc2` pour pouvoir passer dans WordPress sans toucher au thème (voir `v2/WORDPRESS.md`).

## Pages (identiques dans les deux maquettes)

| Page | Rôle |
|---|---|
| `/` | Vitrine du livre : bandeau Noël, présentation, extrait audio, équipe, commande, libraires et écoles, contact |
| `/ecouter` | Épisodes complets pour les lecteurs du livre (non indexée) |
| `/mentions-legales` | Mentions légales (à compléter) |
| `/conditions-de-vente` | Conditions de vente (provisoires) |

## Technique

Sites statiques, HTML et CSS seuls, sans dépendance ni étape de construction. Polices servies par Bunny Fonts (sans traceur). Déploiement Vercel à chaque poussée sur `main` : un projet par maquette (maquette 1 : racine ; maquette 2 : Root Directory `v2`). La maquette 2 est volontairement non indexée.

## Reste à fournir (emplacements marqués `EMPLACEMENT` dans le code)

- Photos HD : couverture, dos, deux ou trois dessins intérieurs.
- Extrait audio (30 à 60 s) et épisodes en mp3, convertis depuis les .wav.
- Lien de paiement Stripe au nom d'Emmanuelle.
- Adresse de contact définitive (contact@studiodescontes.fr).
- Biographie courte, mentions légales, statut, médiateur.
- Frais d'envoi à confirmer après pesée du livre (Lettre verte suivie jusqu'à 250 g : 5,74 € en 2026 ; hausse prévue au 1er janvier 2027).

## Règle fixe

Les adresses des QR codes imprimés dans le livre ne doivent jamais casser : toute migration commence par leur liste complète, puis des redirections 301 testées une par une.
