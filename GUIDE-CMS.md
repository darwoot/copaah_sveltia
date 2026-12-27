# Guide de deploiement du CMS COPAAH (copaah_sveltia)

Ce depot est la copie d'experimentation du site COPAAH (Hugo, theme Blowfish).
Le site de production est darwoot/copaah_hugo : il n'est jamais modifie depuis ce CMS.

## Ce qui est en place

- static/admin/index.html : interface du CMS (Sveltia)
- static/admin/config.yml : configuration en francais
  - Collection Documentation : toutes les pages content/docs/**/index.fr.md,
    creation de nouvelles pages sur le modele de retrospective de journee
  - Collection Pages du site : accueil, activites, adhesion, a propos, contact,
    mentions legales, page d'accueil de la rubrique documentation
- Flux editorial actif : toute modification cree une branche et une pull request.
  Rien n'est publie sans validation (merge) par le proprietaire du depot.
- config/_default/hugo.toml : baseURL adaptee a l'apercu GitHub Pages
  (https://darwoot.github.io/copaah_sveltia/)

## Derniere etape a realiser : la passerelle d'authentification GitHub

Le CMS doit identifier les administrateurs via GitHub. GitHub ne permet pas
l'authentification directe depuis une page statique : il faut une passerelle OAuth.

Solution recommandee (gratuite, sans serveur) : le service
sveltia-cms-auth deploye sur Cloudflare Workers.

1. Creer un compte gratuit sur https://dash.cloudflare.com (si besoin)
2. Suivre le guide officiel : https://github.com/sveltia/sveltia-cms-auth
   - Deployer le Worker (bouton "Deploy to Cloudflare" du README)
   - Creer une OAuth App GitHub :
     Settings > Developer settings > OAuth Apps > New OAuth App
     - Application name : CMS COPAAH
     - Homepage URL : https://darwoot.github.io/copaah_sveltia/
     - Callback URL : https://<nom-du-worker>.<sous-domaine>.workers.dev/callback
   - Noter dans le Worker : GITHUB_CLIENT_ID et GITHUB_CLIENT_SECRET
3. Ajouter dans static/admin/config.yml, sous backend :
   base_url: https://<nom-du-worker>.<sous-domaine>.workers.dev

## Acces des administrateurs

Chaque administrateur doit :
1. Avoir un compte GitHub
2. Etre ajoute comme collaborateur du depot (Settings > Collaborators)
3. Se connecter sur : https://darwoot.github.io/copaah_sveltia/admin/

## Test prealable recommande

Avant ouverture aux administrateurs :
1. Creer une page de test via le CMS (Collection Documentation > Nouvelle page)
2. Verifier la branche et la pull request creees automatiquement
3. Consulter l'apercu de la branche (Settings > Pages > branche cms/...)
4. Valider (merge), verifier la reconstruction du site
5. Supprimer la page de test

## Passage en production (plus tard, apres experimentation)

Une fois le dispositif valide :
1. Copier le dossier static/admin/ dans copaah_hugo
2. Adapter repo et site_url dans config.yml (copaah_hugo, copaah.fr)
3. Le CMS sera accessible sur https://copaah.fr/admin/

## Important : verification apres chaque edition

Le CMS reecrit les fichiers Markdown qu'il enregistre. Les champs du front matter
non configures dans config.yml pourraient etre retires. Avant chaque merge d'une
pull request issue du CMS, verifiez le diff : il montre exactement ce qui change.
En cas de doute, dites-le-moi et j'ajouterai les champs manquants a la configuration.
