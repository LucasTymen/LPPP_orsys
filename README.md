# Landing ORSYS — page statique

Ce dossier contient **la landing ORSYS en un seul fichier HTML** générée par Django (`manage.py export_landing_static`). Même rendu que Django sur `/p/orsys/` (thème #FDFEFE, vidéo hero CDN, overlay, scanlines).

**Génération :**
```bash
# À la racine du repo LPPP
python manage.py export_landing_static orsys --json docs/contacts/orsys/landing-proposition-aboubakar.json --output deploy/static-orsys-vercel/index.html
```

**Push vers GitHub (LPPP_orsys) :** voir `deploy/PUSH-ORSYS.md`.

**Vercel :** Framework = **Other**, Build Command = vide, Output Directory = `.`. La page est servie directement.
