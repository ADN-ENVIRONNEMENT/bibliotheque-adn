# Bibliothèque documentaire ADN : mode d'emploi

Ce dossier contient un petit site web gratuit, hébergé par GitHub. Il sert à :

- **publier vos PDF**, avec un lien fixe et un QR code pour chaque document ;
- **les consulter sur téléphone ou tablette, même sans réseau**, une fois que l'appareil a ouvert la bibliothèque au moins une fois avec du réseau ;
- **imprimer les QR codes** (étiquettes ou affiches).

> ⚠️ **Tout ce que vous publiez ici est public.** N'importe qui ayant le lien peut lire le document. N'y déposez que des documents sans caractère confidentiel : notices, FDS, consignes générales, affichages.

---

## 1. Mise en place (une seule fois, environ 15 minutes)

### Étape 1 : créer le compte GitHub
1. Allez sur **github.com** et cliquez sur **Sign up**.
2. Utilisez de préférence une adresse e-mail générique de l'entreprise (ex. `documents@…`), pour que le compte ne dépende pas d'une seule personne.
3. Le **nom du compte** apparaîtra dans l'adresse du site. Par exemple, avec le compte `adn-environnement`, l'adresse sera `https://adn-environnement.github.io/bibliotheque-adn/`.

### Étape 2 : créer le dépôt
1. En haut à droite, cliquez sur **+** puis **New repository**.
2. **Repository name** : `bibliotheque-adn`. Choisissez **Public**, puis cliquez sur **Create repository**.

### Étape 3 : envoyer les fichiers
1. Sur la page du dépôt, cliquez sur le lien **uploading an existing file**.
2. Ouvrez ce dossier sur votre PC, sélectionnez **tout son contenu** (`site`, `pdf`, `scripts`, `.github`, `README.md`, `.gitignore`) et glissez-le dans la page.
3. Cliquez sur **Commit changes**.
4. **À vérifier :** le dossier `.github` doit apparaître dans la liste des fichiers. Windows et macOS masquent parfois les dossiers qui commencent par un point. S'il manque :
   - cliquez sur **Add file**, puis **Create new file** ;
   - tapez exactement `.github/workflows/publier.yml` comme nom ;
   - collez le contenu du fichier `publier.yml` de ce dossier (ouvrez-le avec le Bloc-notes) ;
   - cliquez sur **Commit changes**.

### Étape 4 : activer la publication
1. Ouvrez l'onglet **Settings**, puis **Pages** dans le menu de gauche.
2. Sous **Build and deployment** › **Source**, choisissez **GitHub Actions**.
3. Ouvrez l'onglet **Actions** et cliquez sur **Publier la bibliothèque**, puis sur **Run workflow**.
4. Après 1 à 2 minutes, une coche verte ✅ apparaît. Votre site est en ligne à l'adresse `https://<votre-compte>.github.io/bibliotheque-adn/`.

### Étape 5 (facultative) : personnaliser
Ouvrez `site/config.js` sur GitHub et cliquez sur le crayon ✏️. Vous pouvez y changer le titre, le texte imprimé sous les QR codes, et ajouter le logo. Pour le logo, déposez d'abord `logo.png` dans `site/icons/`, puis écrivez `logo: 'icons/logo.png'`.

---

## 2. Utilisation courante

| Je veux… | Comment faire |
|---|---|
| **Ajouter un document** | Ouvrez le dossier `pdf` (ou un sous-dossier), puis **Add file** › **Upload files**. Glissez le PDF et cliquez sur **Commit changes**. Le site est à jour 1 à 2 minutes plus tard. |
| **Créer une catégorie** | Sur votre PC, mettez les PDF dans un dossier portant le nom de la catégorie (ex. `Notices machines`). Ouvrez ensuite `pdf` sur GitHub, cliquez sur **Upload files** et glissez **le dossier entier**. Chaque sous-dossier devient une catégorie. Pour ajouter plus tard un PDF à une catégorie, ouvrez son sous-dossier sur GitHub avant de cliquer sur **Upload files**. |
| **Mettre à jour un document** | Envoyez le nouveau PDF **avec exactement le même nom, dans le même dossier**. Le lien et le QR code ne changent pas, donc **rien à réimprimer**. Les appareils téléchargent la nouvelle version à leur prochaine connexion. |
| **Retirer un document** | Ouvrez le fichier sur GitHub, cliquez sur **…** puis **Delete file**, et validez. Ses anciens QR codes afficheront « Document introuvable ». |
| **Obtenir le QR code d'un document** | Dans la bibliothèque, appuyez sur le bouton **QR** du document. Vous pouvez alors l'enregistrer en PNG ou en SVG, ou l'imprimer en grand format. |
| **Imprimer une planche d'étiquettes** | Filtrez la liste (recherche ou catégorie), puis cliquez sur **Imprimer les QR codes affichés** en bas de page. Vous obtenez 9 étiquettes par page A4. |

**Le nom du fichier devient le titre affiché.** Nommez donc vos fichiers clairement : `Notice tronçonneuse MS 261.pdf` plutôt que `scan0042.pdf`. Les tirets bas `_` sont remplacés par des espaces.

> ⚠️ **Renommer ou déplacer un PDF change son lien**, et l'ancien QR code ne fonctionnera plus. Choisissez le nom définitif **avant** d'imprimer les QR codes.

---

## 3. Sur les téléphones et tablettes

1. **Avec du réseau**, ouvrez l'adresse de la bibliothèque une première fois, par exemple en scannant n'importe quel QR code.
2. Attendez le message **« ✓ Les N documents sont disponibles hors ligne sur cet appareil »**.
3. Conseillé : ouvrez le menu du navigateur (⋮) et choisissez **Ajouter à l'écran d'accueil**. La bibliothèque s'ouvre alors comme une application.
4. Ensuite, **même sans réseau**, scanner un QR code ouvre directement le document.

Bon à savoir :
- Le téléphone se met à jour tout seul : à chaque ouverture avec du réseau, il récupère les nouveaux documents et les nouvelles versions.
- **Sur Android** (Chrome), les données sont conservées durablement.
- **Sur iPhone** (Safari), le système peut effacer les données d'un site après plusieurs semaines sans utilisation. Il suffit alors de rouvrir la bibliothèque une fois avec du réseau.
- Si un appareil n'a jamais ouvert la bibliothèque, le premier scan demande du réseau.

---

## 4. Conseils pour l'impression des QR codes

- **Taille minimale : 2,5 cm de côté.** Pour une lecture à plus d'un mètre (affichage mural, porte de véhicule), prévoyez 5 cm ou plus.
- **Testez toujours un QR code avec un téléphone** avant une impression en série.
- En extérieur ou sur une surface exposée (cabine, remorque), plastifiez l'étiquette ou utilisez une étiquette vinyle, et gardez un bon contraste (noir sur blanc).
- Le générateur de QR codes fourni à part (`Generateur QR codes ADN.html`) sert à créer des QR codes pour **n'importe quel lien** : OneDrive, Google Drive, site web… Il permet aussi de choisir une robustesse renforcée pour l'extérieur.

---

## 5. Limites de la solution gratuite

- Site **public**, limité à **1 Go** au total. Cela représente plusieurs centaines de PDF de 1 à 10 pages.
- Envoi par le navigateur limité à **25 Mo par fichier**. Compressez les PDF scannés trop lourds (par exemple « Réduire la taille du fichier » dans Acrobat, ou ilovepdf.com).
- L'hébergement est gratuit, sans publicité et sans date d'expiration. Les QR codes ne dépendent d'aucun service payant.

## 6. Composants utilisés (logiciels libres)
- QR codes : *qrcode-generator* (Kazuhiko Arase, licence MIT)
- Affichage des PDF : *PDF.js* (Mozilla, licence Apache 2.0) : voir `site/vendor/LICENSE-pdfjs.txt`
