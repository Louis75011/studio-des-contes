# Studio des contes

Site du **Studio des contes** pour le livre *En chemin avec Max et Moritz*, fiction radiophonique d'Emmanuelle Maurs d'Incamps (libre adaptation de Wilhelm Busch, dessins de Françoise Pichard, musique d'Augustin Maurs).

Maquette réalisée par [Arx Systema](https://www.arx-systema.fr) - novembre 2026.

## Pages

| Page | Rôle |
|---|---|
| `/` | Vitrine du livre : bandeau Noël, présentation, extrait audio, équipe, commande, libraires et écoles, contact |
| `/ecouter` | Épisodes complets pour les lecteurs du livre (non indexée) |
| `/mentions-legales` | Mentions légales (à compléter) |
| `/conditions-de-vente` | Conditions de vente (provisoires) |

## Technique

Site statique, HTML et CSS seuls, sans dépendance ni étape de construction. Polices servies par Bunny Fonts (sans traceur). Déploiement Vercel à chaque poussée sur `main`.

## Reste à fournir (emplacements marqués `EMPLACEMENT` dans le code)

- Photos HD : couverture, dos, deux ou trois dessins intérieurs.
- Extrait audio (30 à 60 s) et épisodes en mp3, convertis depuis les .wav.
- Lien de paiement Stripe au nom d'Emmanuelle.
- Adresse de contact définitive (contact@studiodescontes.fr).
- Biographie courte, mentions légales, statut, médiateur.
- Frais d'envoi à confirmer après pesée du livre (Lettre verte suivie jusqu'à 250 g : 5,74 € en 2026 ; hausse prévue au 1er janvier 2027).

## Règle fixe

Les adresses des QR codes imprimés dans le livre ne doivent jamais casser : toute migration commence par leur liste complète, puis des redirections 301 testées une par une.
