# Loxya PHP Client v0.3.1

## Correction de compatibilité PHP 8.5

Cette préversion corrective retire l'appel à `curl_close()` dans le transport HTTPS. Depuis PHP 8.0, le handle cURL est un objet ; la fonction est dépréciée depuis PHP 8.5 et n'est plus nécessaire. Sa suppression ne modifie pas le contrat HTTP du SDK, les délais d'attente, la validation TLS, les restrictions de destination, ni les règles de gestion des erreurs.

Un test de non-régression sans réseau vérifie l'absence de cet appel dans le transport.

## Compatibilité

- Prérequis inchangés : PHP 8.2+, extensions cURL et JSON.
- Aucune nouvelle route Loxya ni modification de l'interface PHP publique.
- Le workflow de publication vérifie Composer, la syntaxe, les tests simulés et le contrat public sous PHP 8.2, 8.4 et 8.5.
- Les routes internes de Loxya restent non officielles et non versionnées ; la CI ne remplace pas une recette SaaS.

## Mise à jour

Dans le dépôt de l'application consommatrice, après publication effective du tag :

```sh
composer update electraudio/loxya-php-client --with-all-dependencies
```

Vérifier que le lock retient la version v0.3.1 et que les autres dépendances restent inchangées sauf nécessité justifiée. La publication du SDK ne modifie ni le Portail Electraudio ni ses environnements DEV et PROD.
