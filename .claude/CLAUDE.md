# weddingplanner-marrakech.com

Site statique HTML/CSS/JS bilingue FR / EN, sans build : mariages, événements et location de décoration à Marrakech.

## Règles à ne pas enfreindre
- **Un push sur `main` met le site en ligne** (OVH, `.github/workflows/deploy-ovh.yml`). Une branche et une pull request par sujet. Ne fusionner que sur accord du propriétaire (« OK PR n »).
- **Ce dépôt est public et presque tout y est publié sur le site** (seuls `.git/`, `.github/`, `.claude/` et `.gitignore` sont exclus). Aucune note interne, aucun mot de passe, aucune donnée client.
- Le déploiement ne supprime rien sur le serveur : une page retirée du dépôt reste en ligne.
- Ne pas toucher sans demande explicite : `.htaccess`, `.github/`, `envoi-devis.php`, coordonnées, balises Google.
- Ne pas envoyer de formulaire de test sur le site en ligne : il part vers la vraie boîte mail.

## Contenu
- Ne rien inventer : prix, chiffres, clients, avis, noms, délais. Reprendre seulement ce qui est déjà validé sur le site.
- Ne pas réintroduire ce que le propriétaire a retiré : témoignages d'exemple, note moyenne, page Équipe.
- Guide « Se marier au Maroc » : sources officielles citées, date de vérification, mention « pas un conseil juridique ».
- Photos : jamais copiées des sites des hôtels.

## Structure
- `*.html`, `theme/`, `guide/` : pages FR. `en/` : pages EN (noms de fichiers traduits, voir les balises hreflang).
- Presque chaque page a une version `.md` à côté du `.html`. `sitemap.md`, `llms.txt` et `llm/topics/*.md` en sont l'index.
- `assets/css/variables.css` : couleurs et polices. `assets/css/style.css` : styles. `assets/js/main.js` : menu, formulaires, galerie.
- `assets/images/location/` : photos du catalogue de location.
- L'en-tête et le pied de page sont recopiés dans chaque page : une modification doit être faite partout.

## À chaque modification
1. Modifier FR et EN ensemble, et la version `.md` de chaque page.
2. Nouvelle page : hreflang réciproque, `sitemap.xml`, `sitemap.md`, `llm/topics/*.md`, et des liens depuis des pages existantes.
3. CSS ou JS modifié : changer `?v=` dans toutes les pages.
4. Vérifier liens, images, JSON-LD et affichage mobile. Aperçu : `python3 -m http.server` (l'envoi du formulaire n'y fonctionne pas).

## SEO
Lire seulement si la tâche est SEO. Le suivi est sur la branche `seo/autopilot-etat`, à ne jamais fusionner dans `main` :
`git fetch origin seo/autopilot-etat && git show FETCH_HEAD:seo/context.md` (de même pour `seo/backlog.md`, `seo/log.md`, `seo/keyword-map.md`).
