# Cap Santé & Carrière

Application web mobile (site statique) de Cap Santé & Carrière (Yaoundé, Cameroun).
Six services à découvrir dans une fiche, puis un message WhatsApp prérempli selon le service choisi.
Tous les boutons d'action ouvrent WhatsApp au **+237 698 75 64 59**.

Aucune installation, aucun build : ce sont de simples fichiers HTML.

## Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | L'application (HTML, CSS et JavaScript dans un seul fichier) |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | Permettent « Ajouter à l'écran d'accueil » comme une vraie application |
| `404.html` | Page affichée quand une adresse n'existe pas |
| `favicon.svg` | Icône de l'onglet du navigateur |
| `vercel.json` | Réglages Vercel (URL propres, en-têtes de sécurité) |
| `robots.txt` | Consignes pour les moteurs de recherche |
| `.nojekyll` | Nécessaire si vous utilisez GitHub Pages |
| `.gitignore` | Fichiers que Git doit ignorer |

## Modifier les services ou le numéro

Dans `index.html`, cherchez `var N=` pour le numéro WhatsApp (format international sans +),
et `var S=[` pour la liste des services et de leurs prestations. Le numéro affiché
`+237 698 75 64 59` est à changer à deux endroits dans le même fichier, et dans `404.html`.

## Mettre en ligne

### 1. GitHub
1. Créez un dépôt sur github.com (bouton **New**), par exemple `cap-sante-carriere`.
2. Cliquez sur **uploading an existing file**.
3. Glissez **le contenu du dossier décompressé** (pas le fichier .zip), y compris `.nojekyll` et `.gitignore` s'ils sont visibles.
4. Cliquez sur **Commit changes**.

### 2. Vercel
1. Sur vercel.com, connectez-vous avec votre compte GitHub.
2. **Add New → Project**, puis importez le dépôt.
3. Framework Preset : **Other**. Laissez vides *Build Command* et *Output Directory*.
4. Cliquez sur **Deploy**. Vous obtenez une adresse en `.vercel.app`.

### 3. Nom de domaine (plus tard)
Dans le projet Vercel : **Settings → Domains**, ajoutez `capsantecarriere.com`
et recopiez chez votre bureau d'enregistrement les valeurs DNS indiquées.

### Alternative : GitHub Pages
Dans le dépôt : **Settings → Pages → Deploy from a branch → main / (root)**.
