# 🗝️ Sous Clé

**Tes papiers, garanties, budget et entretien — chiffrés, 100 % sur ton téléphone.**
Pas de compte, pas de cloud, pas de pistage. Une PWA installable qui fonctionne hors ligne.

## Fonctionnalités
- Coffre chiffré **AES-256-GCM** (clé dérivée par PBKDF2, mot de passe jamais stocké)
- Papiers : contrats, fiches de paie, factures, assurances… avec lecture automatique des PDF
- **Recherche intelligente** locale (titres, notes, texte extrait des PDF, multi-mots)
- Budget : reste à vivre, taux d'endettement, matelas de sécurité
- Garanties : garantie légale de 2 ans + garantie commerciale, modèle de courrier au vendeur
- Véhicules : entretiens et prochaines échéances
- Assurance habitation : vérifie quels biens sont mentionnés dans ton contrat
- Export des échéances vers l'agenda (.ics), sauvegarde export/import
- Sécurité : CSP stricte, verrouillage automatique, aucune requête réseau

## Déploiement (GitHub Pages)
1. Créer un dépôt public, y déposer tous les fichiers à la racine
2. Settings → Pages → Branch `main` / `(root)` → Save
3. Ouvrir `https://<utilisateur>.github.io/<dépôt>/`

## Vie privée
Aucune donnée ne quitte l'appareil. Perdre le mot de passe = perdre les données : exporte des sauvegardes.

## Licence
MIT. Lecture des PDF : [PDF.js](https://mozilla.github.io/pdf.js/) (Mozilla, Apache-2.0).
