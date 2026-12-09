# Winning Powers — site vitrine

Site statique (HTML/CSS, aucun build) déployé sur Cloudflare Pages → https://winningpowers.com
L'application Blue reste sur https://blue.winningpowers.com (hors de ce dépôt).

## Fichiers
- `index.html` : contenu de la page
- `styles.css` : styles
- `_headers` : en-têtes de sécurité appliqués par Cloudflare Pages (CSP stricte : aucune ressource externe, pas de script)

## Faire une modification
1. Créer une branche (ou laisser ChatGPT ouvrir une Pull Request).
2. Cloudflare publie automatiquement une URL de prévisualisation pour la PR (commentaire dans la PR).
3. Vérifier la page sur cette URL.
4. Merger la PR dans `main` → mise en ligne automatique sur winningpowers.com en ~1 minute.

## Règles
- Pas de push direct sur `main` (branche protégée).
- Rester 100 % statique : pas de framework ni de commande de build.
- Toute ressource externe (police Google, image hébergée ailleurs, script d'analytics) est bloquée par la CSP de `_headers` : l'ajouter là si besoin.
- Retour arrière : dans Cloudflare Pages > Deployments, « Rollback » sur une version précédente, ou revert de la PR.
