# Autopilot SEO – weddingplanner-marrakech.com

Branche d'état : `seo/autopilot-etat` (jamais fusionnée dans `main`, donc jamais publiée sur le site).
Mis en place le 30/11/2026 à la demande du propriétaire.

## Le site
- Site statique HTML bilingue : FR à la racine, EN sous `/en/`. Versions Markdown `.md` de chaque page, `sitemap.md`, `llms.txt`, cartes `llm/topics/*.md`.
- Hébergement OVH. Tout envoi sur `main` part en ligne automatiquement (workflow `.github/workflows/deploy-ovh.yml`, SFTP, identifiants dans les secrets GitHub).
- Formulaires de devis : `envoi-devis.php` (mail vers ocrewedding.marrakech@gmail.com), repli `mailto:`. Script `assets/js/main.js` (version en cache `?v=` dans toutes les pages).
- Coordonnées (ne pas modifier sans le propriétaire) : +212 656 394 642 (téléphone et WhatsApp), ocrewedding.marrakech@gmail.com, Avenue Mohammed VI, Quartier Hivernage, Marrakech. Zone : Marrakech et tout le Maroc.
- Analytics : nouvelle propriété GA4 créée le 30/11/2026 dans le compte « Master key » : `properties/566351147`, flux web `G-XGLLGQ1KB5` (PR #5 remplace l'ancienne balise G-9S1R6ERCWM, inaccessible). Données à partir de la mise en ligne de la PR #5.

## Règles du propriétaire
1. **Aucune mise en ligne sans son accord.** Chaque amélioration = une branche `seo/<sujet>` depuis `main` + une PR. On fusionne seulement quand il répond « OK PR n ». L'autopilot ne fusionne jamais seul.
2. Ne jamais inventer : prix, chiffres, références clients, avis, noms d'équipe, délais. Réutiliser uniquement les informations déjà validées sur le site (ex. FAQ Location : livraison Marrakech et tout le Maroc, réservation conseillée 3 mois avant, montage compris, pas de minimum, pas de caution, prix sur devis).
3. FR et EN toujours ensemble ; mettre à jour la version `.md`, `sitemap.md`, la carte `llm/topics/*.md` et `sitemap.xml` (nouvelle page) dans la même PR.
4. Ne pas toucher sans demande explicite : `.htaccess`, `.github/`, `envoi-devis.php`, coordonnées, balises Google (gtag, google-site-verification).
5. Le propriétaire a retiré volontairement les affirmations non vérifiables (ex. témoignages d'exemple, note agrégée, page Équipe). Ne pas les réintroduire.
6. Contenu juridique (guide « Se marier au Maroc ») : sources officielles citées, date de vérification, mention « pas un conseil juridique ».
7. Réponses au propriétaire en français simple, non technique.

## Routine permanente (consignes du propriétaire, à appliquer à chaque passage)
1. **Photos des lieux (07/12/2026)** : compléter la page `lieux-mariage-marrakech.html` / `en/wedding-venues-marrakech.html` avec des photos **sous licence libre de Wikimedia Commons** (API `commons.wikimedia.org`, fichiers sur `upload.wikimedia.org`, hôtes déjà autorisés). Pour chaque photo : vérifier visuellement qu'elle montre bien le lieu (attention aux homonymes, ex. « Royal Mansour Meridien » = Casablanca), vérifier la licence (CC BY, CC BY-SA, domaine public uniquement), redimensionner (1200 px max, < 250 Ko), ajouter sous la photo le crédit « Photo : auteur, licence, via Wikimedia Commons » avec lien vers la page du fichier. **Ne jamais copier les photos des sites des hôtels** (droits d'auteur), même si le propriétaire le redemande : proposer dossier de presse ou ses propres photos. Wikimedia limite le débit (HTTP 429, retry-after jusqu'à 10 min) : un fichier à la fois, en arrière-plan, sans insister au-delà du passage ; noter ce qui reste dans le backlog. Les photos envoyées par le propriétaire passent avant.
2. **Volumes de mots-clés** : rafraîchir `seo/keyword-map.md` une fois par mois (Planificateur Google Ads, lecture seule) et chercher les recherches à fort volume sans page dédiée.
3. **Questions longues** : filtre regex hebdomadaire (voir section Données) pour ajouter des intertitres-questions sur les pages qui ont déjà des impressions.
4. **Méthodes vues dans des vidéos du propriétaire** : les appliquer quand elles relèvent du référencement naturel ; ne jamais créer de campagne Google Ads ni engager de budget sans accord explicite.

## Données
- Search Console via Composio : outil `GOOGLE_SEARCH_CONSOLE_SEARCH_ANALYTICS_QUERY`, compte `google_search_console_unsee-lanas`, `site_url` = `https://www.weddingplanner-marrakech.com/`. Données à partir du 17/11/2026 ; les 2–3 derniers jours sont incomplets.
- Analytics via Composio : `GOOGLE_ANALYTICS_RUN_REPORT`, compte `google_analytics_yok-revue`, `property` = `properties/566351147` (lecture seule ; la connexion n'a pas le droit de modifier). À inclure dans chaque rapport hebdo dès qu'il y a des données : utilisateurs, sessions, pages vues (7 j vs 7 j), sessions par canal (dont recherche organique et assistants IA), pages d'entrée, événements `generate_lead` (méthodes quote_form_server, quote_form_email, quote_form_whatsapp, whatsapp_link). Seules les visites ayant accepté les cookies sont comptées (mode de consentement).
- Filtre « questions longues » (méthode vue dans une vidéo transmise par le propriétaire le 03/12/2026) : chaque semaine, Search Console → filtre requête en regex `^(\S+\s+){7,}\S+$` (8 mots et plus) ; tant que le site est jeune, utiliser aussi `^(\S+\s+){3,}\S+$` (4 mots et plus). Repérer les questions où une page a des impressions mais peu de clics (position 8–60), puis proposer d'ajouter sur CETTE page un H2 qui reprend la question mot pour mot, suivi d'une réponse directe en 2 phrases, uniquement avec des faits déjà présents ou sourcés.
- Volumes de mots-clés : non disponibles (Distribb est configuré pour AV CONNECT). Google Ads Keyword Planner via Composio (`GOOGLEADS_*`, Maroc = geoTargetConstants/2504) possible en lecture seule, sans créer de campagne.

## Positionnement et pages cibles
Volumes réels : voir `seo/keyword-map.md` (Planificateur Google Ads, 07/12/2026). À rafraîchir chaque mois avec GOOGLEADS_GENERATE_KEYWORD_HISTORICAL_METRICS (compte googleads_tana-guardo, géos 2504/2250/2826/2840, lecture seule, ne jamais créer de campagne).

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

## Faits confirmés par le propriétaire (16/12/2026)
- Mariages depuis 2012.
- 200 mariages et événements privés organisés.
- Capacité : 30 invités minimum, 500 maximum.
- Délai minimum : 2 mois.
- Pas de fourchette de budget à publier.
