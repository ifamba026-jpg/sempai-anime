# sempai-anime
Application de recommandations, calendrier et notifications d’animés par Sempaï AI


## Vérification des corrections de collection et PWA

Exécuter `node --test tests/regressions.cjs` (Node.js 22 ou version ultérieure).

Les favoris historiques sont repris dans la collection locale. Les titres de secours et MyAnimeList restent sur cet appareil ; seuls les identifiants AniList sont synchronisés avec Supabase. Aucune migration SQL nécessaire.

Après déploiement : rechercher un titre, ouvrir sa fiche, l’ajouter, vérifier Ma liste puis recharger. Vérifier que Tendances efface les filtres de recherche. Sur Android, ouvrir une première fois en ligne, attendre l’installation du cache, fermer l’application, activer le mode avion et rouvrir : accueil, collection et fiches sauvegardées doivent rester accessibles. Les affiches externes ne sont pas garanties hors connexion.

Les tests automatisés simulent les API et le cache ; ils ne remplacent pas le test Android ni une synchronisation avec un compte réel.

## Stabilisation des comptes et PWA

- Les collections, favoris et modifications en attente sont isolés par identifiant de compte. La collection historique sans propriétaire reste dans l’espace invité (aucune importation implicite vers un compte). Les données AniList déjà synchronisées sont rechargées depuis le compte. Les titres de secours restent locaux.
- La synchronisation lit d’abord le serveur, n’envoie que les modifications explicites, compare leur date à la dernière modification distante et conserve les opérations en attente en cas d’échec. Une synchronisation au retour du réseau est prévue. La comparaison repose sur les horodatages : une résolution atomique des conflits entre appareils simultanés nécessiterait une évolution serveur.
- Ma liste s’affiche localement avant la synchronisation. Une session expirée hors connexion reste identifiable localement ; une session expirée ne peut pas autoriser d’appel distant. Les erreurs réseau temporaires ne suppriment pas les sessions.
- Le cache PWA v10 sert les ressources versionnées locales en priorité et rend les illustrations locales facultatives à l’installation. Les affiches externes ne sont toujours pas garanties hors connexion.
- Avant fusion : node --test tests/regressions.cjs ; refaire les neuf tests Android, tester deux comptes sur un même appareil, vérifier les conflits de progression, les suppressions et une session expirée hors ligne. Aucune migration SQL incluse.
