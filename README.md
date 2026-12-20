# DEVISKIT

Générateur de devis en euros, en français, dans un seul `index.html`. HTML, CSS et JavaScript natifs. Aucun paquet, serveur applicatif, compte ou service externe.

## Lancer et déployer

- Localement : dans ce dossier, lancer `python3 -m http.server 8000`, puis ouvrir `http://localhost:8000/`. Utiliser un navigateur moderne. Préférer HTTP à `file://` pour un stockage prévisible.
- GitHub Pages : publier les deux fichiers à la racine du dépôt. Dans Settings → Pages, choisir la branche de publication et `/ (root)`.
- Cloudflare Pages : téléverser le dossier statique via Direct Upload, sans compilation. Utiliser une origine dédiée et HTTPS en production.

## Utilisation

1. Le premier lancement crée 24 exemples. Les supprimer via le menu latéral ou les paramètres. Un exemple modifié reste un exemple ; le dupliquer pour conserver sa copie.
2. Renseigner **Mon entreprise** et **Personnalisation**. Les valeurs par défaut sont copiées dans les nouveaux devis. Le logo PNG/JPEG est limité à 500 Ko ; les logos identiques sont mutualisés.
3. Créer un devis. Les saisies sont enregistrées automatiquement, sauf erreur signalée. Un devis incomplet reste un brouillon. Fermer ne rétablit pas l’état initial. Les coordonnées clients proviennent des devis, regroupées par nom.
4. Dans **Mes devis**, rechercher, filtrer ou ouvrir le menu `…` pour modifier, dupliquer, consulter le journal ou supprimer. Le journal conserve au maximum 100 événements par devis, pas des versions restaurables.
5. Ouvrir l’aperçu puis **Imprimer / PDF**. Choisir A4, échelle 100 %, désactiver les en-têtes/pieds de page du navigateur et activer les arrière-plans si nécessaire. Vérifier les sauts de page avant envoi. La disponibilité de l’enregistrement PDF dépend du navigateur et du système.

## Calculs et vérifications

Quantités et taux à deux décimales maximum. Par ligne : montant HT arrondi au centime, remise globale appliquée et arrondie, puis TVA sur le net HT arrondie au centime. Les demi-centimes sont arrondis vers le haut. Les totaux additionnent ces montants ; une méthode d’arrondi par taux peut différer. Maximum 100 lignes, quantité 10 000 et prix unitaire 1 000 000 €.

- Ouvrir `/?tests` (ou ajouter `?tests` à l’URL publiée) pour lancer le parcours automatisé dans une mémoire isolée, sans toucher au stockage utilisateur. Lire le rapport affiché. Il ne simule pas une impression système ni une vraie fermeture du navigateur.
- Cas témoin : 2 × 100 € HT à 20 % + 1 × 50 € HT à 5,5 %, remise 10 % → HT brut 250 €, remise 25 €, HT net 225 €, TVA 38,48 €, TTC 263,48 €.
- Recette manuelle avant publication : créer un brouillon, actualiser, modifier et dupliquer ; vérifier numéros, statuts, historique et suppressions. Exporter puis restaurer une sauvegarde dans un profil vierge. Tester la navigation à 360, 768 et 1440 px, les deux thèmes et l’impression des trois modèles avec logo et plusieurs pages.

## Données et limites

`localStorage` (`deviskit.v1`) dépend du navigateur, du profil et de l’origine. Quota variable, données non chiffrées, effaçables par l’utilisateur ou le navigateur. Éviter les postes partagés et les modifications simultanées. Dans **Paramètres**, télécharger régulièrement une sauvegarde JSON et la protéger : elle contient les coordonnées et documents. La restauration remplace toutes les données. Ne pas publier les sauvegardes dans le dépôt.

Ce qui fonctionne localement : tableau de bord (tous statuts inclus), gestion des devis, clients dérivés des devis, modèles, sauvegarde/restauration JSON et impression native. Pour un service multiutilisateur, prévoir un backend ou service dédié pour comptes, permissions, synchronisation, numérotation centralisée, sauvegardes distantes, envois automatisés et journal d’audit fiable.

Aucune garantie de conformité juridique ou fiscale. Faire valider notamment l’identification de l’entreprise, les mentions sectorielles, assurances, règles de TVA et d’exonération, validité, délais, paiement et modalités d’acceptation avant usage professionnel
