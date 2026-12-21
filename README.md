# Rapports d'intervention

PWA (application web installable) hors ligne pour rédiger des rapports d'intervention d'électricité (dépannage), les faire relire et signer par le client sur le téléphone, générer un PDF A4 et le partager.

Un seul utilisateur. Toutes les données restent sur l'appareil. Interface entièrement en français.

Cibles : Firefox Android et Chrome Android (Google Pixel 8).

## Fonctionnalités

- **Accueil** : liste des rapports (du plus récent au plus ancien), recherche, badges Brouillon / Signé / PDF généré, boutons « Voir » et « Modifier ».
- **Sélecteur de vue** : le titre de l'accueil est un menu déroulant (⌄) pour passer de « Rapports d'intervention » (par défaut) à « Demandes de devis ». Les deux listes sont séparées ; la recherche et le bouton `+` suivent la vue active.
- **Rapport** (sauvegarde automatique) :
  - client (nom, prénom, adresse, téléphone, e-mail) avec autocomplétion depuis la base clients ;
  - plages horaires (date, début, fin, personnes, intervenant par plage), durées et main-d'œuvre calculées ;
  - interventions : description, 0 à 2 photos, matériel fourni (quantité, unité, désignation, référence) ;
  - observations ;
  - intervenant du rapport.
- **Aperçu client** : lecture seule, texte lisible sans zoom, affichage de la signature et de sa date-heure.
- **Signature** : plein écran au doigt ou au stylet (pointer events), trait lissé, Effacer / Valider / Annuler.
- **PDF A4** : généré avec jsPDF (ou un générateur interne de repli), pagination « Page X/Y », photos, matériel, signature.
- **Partage** : bouton « Partager » (Web Share, si disponible), « Télécharger le PDF », copie du texte du mail et des destinataires.
- **Paramètres** : image d'en-tête, intervenant, initiales, e-mails, coordonnées entreprise, pied de page, thème clair/sombre/auto, sauvegarde et restauration JSON (photos et signatures comprises).

## Demandes de devis

Module interne (mêmes écrans qu'un rapport, sans signature) :

- **Formulaire** : client (autocomplétion partagée avec les rapports), temps estimé, travaux à réaliser (description, 0 à 2 photos, matériel fourni), observations. Badges : Brouillon / PDF généré.
- **Temps estimé** : lignes durée (virgule ou point) × unité `h` ou `j` × personnes (entier ≥ 1). `1 j = 7 h`. Total en heures avec équivalent en jours (ex. `10,5 h (1,5 j)`, `10 h (≈ 1,43 j)`). Ligne incomplète = 0.
- **Numéro** : `AAAAMMJJ-NN-II-Devis`, compteur indépendant des rapports (max du jour + 1), figé à la création avec la date et l'intervenant (Paramètres).
- **Aperçu et PDF A4** (jsPDF ou générateur de repli) : encadrés CLIENT / DEMANDE (date de création, intervenant), sans bloc signature. Fichier `<NUMERO>.pdf`.
- **Partage** : mêmes actions que les rapports ; e-mail interne (objet « Demande de devis n° … »), destinataires = e-mails entreprise et intervenant des Paramètres, **jamais** l'e-mail du client.

## Règles de calcul

- **Numéro** : `AAAAMMJJ-NN-II`
  - `AAAAMMJJ` = date de la première plage horaire (date du jour si vide) ;
  - `NN` = rang sur 2 chiffres parmi les rapports du même jour ;
  - `II` = initiales de l'intervenant (Paramètres).
  - Recalculé tant que le rapport n'est pas signé ; les autres rapports ne sont jamais renumérotés.
- **Durée** d'une plage = fin − début ; si fin < début, 24 h sont ajoutées. Format `XhMM`. Plage incomplète = 0.
- **Main-d'œuvre** = durée × nombre de personnes. Totaux = sommes, sans arrondi.
- **Photos** : redimensionnées à 472 px de hauteur (largeur max 1100 px), JPEG qualité 0,85, orientation EXIF respectée, jamais agrandies.
- **Quantités** affichées sans zéros inutiles, avec virgule (`1,5`).

## Stockage

- IndexedDB (version 2) : `reports`, `quotes`, `clients`, `settings` (la migration depuis la version 1 ajoute `quotes` sans toucher aux autres stores).
- Photos et signatures en dataURL.
- `navigator.storage.persist()` est demandé au démarrage si disponible.
- Aucun appel réseau à l'exécution.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Application complète (HTML, CSS et JavaScript inline) |
| `manifest.json` | Manifeste PWA |
| `sw.js` | Service worker (cache d'abord, fonctionnement hors ligne) |
| `icon.svg`, `icon-192.png`, `icon-512.png` | Icônes |
| `lib/jspdf.umd.min.js` | jsPDF 2.5.1 (copie locale) |
| `lib/README.txt` | Adresse de téléchargement de jsPDF |

Aucun framework, aucun npm, aucun bundler, aucune étape de build.

## Installation et utilisation

1. Placer `lib/jspdf.umd.min.js` (jsPDF 2.5.1) : https://cdn.jsdelivr.net/npm/jspdf@2.5.1/dist/jspdf.umd.min.js
   Sans ce fichier, un générateur PDF interne prend le relais.
2. Servir le dossier en **HTTPS** (GitHub Pages, Netlify, serveur perso…). Le service worker et l'installation exigent HTTPS (ou `localhost`).
3. Ouvrir l'adresse sur le téléphone, charger la page une fois, puis l'installer :
   - Chrome Android : menu ⋮ → « Installer l'application » ;
   - Firefox Android : menu ⋮ → « Installer ».
4. L'application fonctionne ensuite en mode avion.

Test local rapide : `python3 -m http.server 8000` dans ce dossier, puis `http://localhost:8000`.

## Mises à jour

À chaque modification des fichiers, changer le nom du cache dans `sw.js` (`const V = 'rapports-vN'`) pour que les appareils récupèrent la nouvelle version. Les données (IndexedDB) ne sont pas touchées.

## Sauvegarde

Paramètres → « Sauvegarder tout (JSON) » exporte rapports, demandes de devis, clients, paramètres, photos et signatures. « Restaurer (JSON) » les réimporte, par exemple dans un navigateur vierge ; les anciennes sauvegardes sans demandes de devis restent compatibles.

## Limites connues

- Une seule personne utilise l'appli ; pas de synchronisation entre appareils.
- Les données sont liées au navigateur : vider les données du site les supprime. Faire des sauvegardes JSON régulières.
- Le partage de fichiers (Web Share) dépend du navigateur ; le téléchargement du PDF est toujours disponible.

## Licence

jsPDF est distribué sous licence MIT. Choisir une licence pour le reste du projet avant publication.
