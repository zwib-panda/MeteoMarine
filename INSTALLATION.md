# Le Conseil du Quai — Installation PWA

## Ce que vous avez
Un dossier `meteo-marine-pwa/` contenant :
- `index.html` — l'application complète
- `manifest.json` — configuration PWA
- `sw.js` — service worker (cache offline)
- `icon-192.png` / `icon-512.png` — icônes
- `INSTALLATION.md` — ce fichier

---

## Option 1 — Hébergement gratuit en 2 minutes (recommandé)

### Netlify Drop (le plus simple)
1. Allez sur **https://app.netlify.com/drop**
2. Glissez-déposez le dossier `meteo-marine-pwa` entier dans la page
3. Netlify génère une URL du type `https://nom-aléatoire.netlify.app`
4. C'est en ligne, HTTPS, accessible depuis n'importe quel téléphone

### GitHub Pages (si vous avez un compte GitHub)
1. Créez un nouveau repo public sur github.com
2. Uploadez les 6 fichiers
3. Settings → Pages → Branch: main → Save
4. URL : `https://votrenom.github.io/nom-du-repo`

---

## Option 2 — Serveur local (test sur PC)

Depuis le dossier `meteo-marine-pwa/`, lancez :
```bash
# Python 3
python3 -m http.server 8080

# Node.js
npx serve .
```
Puis ouvrez `http://localhost:8080`

> ⚠ Le service worker (cache offline) ne fonctionne qu'en HTTPS ou localhost.
> Sur un simple double-clic du fichier HTML (`file://`), l'app fonctionne mais sans cache offline.

---

## Installer sur iPhone (Safari)

1. Ouvrez l'URL de votre hébergement dans **Safari**
2. Appuyez sur le bouton **Partager** (carré avec flèche ↑)
3. Faites défiler et tapez **"Sur l'écran d'accueil"**
4. Nommez-le "Quai" ou "Météo Marine" → **Ajouter**
5. L'icône ancre apparaît sur votre écran d'accueil ⚓

## Installer sur Android (Chrome)

1. Ouvrez l'URL dans **Chrome**
2. Menu (⋮) → **"Ajouter à l'écran d'accueil"**
   — ou la bannière d'installation apparaît automatiquement
3. Tapez **Installer**
4. L'icône ancre apparaît sur votre écran d'accueil ⚓

---

## Cache et mises à jour

- Le bulletin est **mis en cache 3 heures** — si vous rouvrez l'app dans ce délai, il s'affiche instantanément sans requête IA
- Un bouton **"Nouvelle recherche"** permet de changer de port à tout moment
- Un bouton **"Actualiser"** force une nouvelle requête même avant les 3h
- Après 3 heures, le cache expire automatiquement

---

## Note importante

Cette app utilise l'API Anthropic (Claude) pour récupérer et analyser les données météo marines.
Elle fonctionne dans l'interface Claude.ai uniquement (l'API key est gérée par Claude).

Pour un déploiement complètement autonome (hors Claude.ai), il faudrait ajouter votre propre clé API Anthropic dans `index.html` (ligne fetch vers api.anthropic.com).

---

**Consultez toujours Météo France (VHF 16, bulletins côtiers) avant toute sortie en mer.**
