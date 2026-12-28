# Site vitrine Groupe E1'ING (Next.js, export statique)

## Démarrer
```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # -> dist/ (à déposer dans public_html de l'hébergement)
```

## Configuration
- `.env.production` : adresse finale du site (`NEXT_PUBLIC_SITE_URL`, utilisée pour le SEO, le sitemap et le partage) et formulaire (`/contact.php`).
- `content/e1ing/site.json` : coordonnées, textes, couleurs. `services.json`, `projects.json`, `partners.json`, `gallery.json`, `seo.json` : le reste du contenu.
- `content/e1ing/assets/` : logo, icônes, image de partage, photos.
- `content/e1ing/contact.php` : script qui envoie les demandes du formulaire par e-mail (copié à la racine du site au build).
- `content/e1ing/google*.html` : fichier de vérification Google Search Console (copié à la racine au build).

## Mise en ligne
Déposer le contenu de `dist/` sur l'hébergement, puis déclarer `/sitemap.xml` dans Google Search Console.
# site_e1ing
