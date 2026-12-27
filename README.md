# AGO Super Admin Web — build public

Console de contrôle de la plateforme, publiée à :

https://daviekue-png.github.io/ago-super-admin/

Ce dépôt ne contient aucun code source : uniquement le build Flutter Web généré
depuis le dossier source `ago_admin/` avec le mode Super Admin.

- Branche : `gh-pages`
- Commande de build :
  `flutter build web --release --no-pub --dart-define=ESPACE_SUPER_ADMIN=true --base-href /ago-super-admin/`
- Le site bureau/services est publié séparément à partir de la même source avec
  `--base-href /ago-admin/` sur https://daviekue-png.github.io/ago-admin/
  (dépôt `daviekue-png/ago-admin`).
- En mode Super Admin, l'application démarre sur l'onglet Super Admin et
  n'autorise l'accès qu'aux comptes déclarés `super_admin` dans
  `plateforme_admins`.
