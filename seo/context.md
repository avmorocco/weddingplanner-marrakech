# Autopilot SEO – weddingplanner-marrakech.com

Branche d'état : `seo/autopilot-etat` (jamais fusionnée dans `main`, donc jamais publiée sur le site).
Mis en place le 30/11/2026 à la demande du propriétaire.

## Le site
- Site statique HTML bilingue : FR à la racine, EN sous `/en/`. Versions Markdown `.md` de chaque page, `sitemap.md`, `llms.txt`, cartes `llm/topics/*.md`.
- Hébergement OVH. Tout envoi sur `main` part en ligne automatiquement (workflow `.github/workflows/deploy-ovh.yml`, SFTP, identifiants dans les secrets GitHub).
- Formulaires de devis : `envoi-devis.php` (mail vers ocrewedding.marrakech@gmail.com), repli `mailto:`. Script `assets/js/main.js` (version en cache `?v=` dans toutes les pages).
- Coordonnées (ne pas modifier sans le propriétaire) : +212 656 394 642 (téléphone et WhatsApp), ocrewedding.marrakech@gmail.com, Avenue Mohammed VI, Quartier Hivernage, Marrakech. Zone : Marrakech et tout le Maroc.
- Analytics : balise G-9S1R6ERCWM présente sur le site, mais la propriété GA4 n'est PAS accessible via Composio (compte « Master Key ») au 30/11/2026.

## Règles du propriétaire
1. **Aucune mise en ligne sans son accord.** Chaque amélioration = une branche `seo/<sujet>` depuis `main` + une PR. On fusionne seulement quand il répond « OK PR n ». L'autopilot ne fusionne jamais seul.
2. Ne jamais inventer : prix, chiffres, références clients, avis, noms d'équipe, délais. Réutiliser uniquement les informations déjà validées sur le site (ex. FAQ Location : livraison Marrakech et tout le Maroc, réservation conseillée 3 mois avant, montage compris, pas de minimum, pas de caution, prix sur devis).
3. FR et EN toujours ensemble ; mettre à jour la version `.md`, `sitemap.md`, la carte `llm/topics/*.md` et `sitemap.xml` (nouvelle page) dans la même PR.
4. Ne pas toucher sans demande explicite : `.htaccess`, `.github/`, `envoi-devis.php`, coordonnées, balises Google (gtag, google-site-verification).
5. Le propriétaire a retiré volontairement les affirmations non vérifiables (ex. témoignages d'exemple, note agrégée, page Équipe). Ne pas les réintroduire.
6. Contenu juridique (guide « Se marier au Maroc ») : sources officielles citées, date de vérification, mention « pas un conseil juridique ».
7. Réponses au propriétaire en français simple, non technique.

## Données
- Search Console via Composio : outil `GOOGLE_SEARCH_CONSOLE_SEARCH_ANALYTICS_QUERY`, compte `google_search_console_unsee-lanas`, `site_url` = `https://www.weddingplanner-marrakech.com/`. Données à partir du 17/11/2026 ; les 2–3 derniers jours sont incomplets.
- Volumes de mots-clés : non disponibles (Distribb est configuré pour AV CONNECT). Google Ads Keyword Planner via Composio (`GOOGLEADS_*`, Maroc = geoTargetConstants/2504) possible en lecture seule, sans créer de campagne.

## Positionnement et pages cibles
| Requêtes | Page cible |
|---|---|
| wedding planner marrakech / marrakech wedding planner(s) / wedding planners in marrakech | `/` (FR) et `/en/` |
| organisation mariage marrakech / destination wedding morocco | `mariages.html` / `en/weddings.html` |
| mariage désert agafay / agafay desert wedding | pages thème Agafay |
| se marier au maroc / getting married in morocco | `guide/se-marier-au-maroc.html` / `en/guide/getting-married-in-morocco.html` |
| location mobilier / chaise marrakech, mobilier événementiel | `location-mobilier.html` / `en/rental-furniture.html` |
| location déco / décoration marrakech, décoration mariage marrakech | `location-decoration.html` / `en/rental-decor.html` |
| location matériel / événementiel marrakech | `location.html` / `en/rental.html` |
| location tentes / chapiteaux marrakech | `location-tentes-scenographie.html` / `en/rental-tents-staging.html` |
