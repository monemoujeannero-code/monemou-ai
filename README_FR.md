# MONEMOU AI — Version initiale (V1)

Cette version transforme la maquette HTML en application web progressive (PWA) et prépare une connexion à un moteur IA hébergé côté serveur.

## Ce qui est déjà préparé
- Interface responsive pour ordinateur, Android et iPhone.
- Manifest et service worker pour proposer l'installation comme application.
- Interface de chat connectée à `/api/chat`.
- Worker serveur séparé : aucune clé secrète n'est exposée dans le navigateur.
- Prompt système initial et validation de longueur des messages.

## Architecture gratuite de départ
- Cloudflare Workers + Workers AI, avec allocation gratuite annoncée de 10 000 Neurons par jour (les limites et modèles disponibles peuvent évoluer).
- Déploiement des fichiers statiques via Workers Assets.
- Pas de base de données, de comptes utilisateurs, d'historique synchronisé ni de mémoire personnelle dans cette V1.

## Déploiement
1. Créer un compte Cloudflare gratuit et activer Workers AI.
2. Installer Node.js sur l'ordinateur, puis Wrangler : `npm install -g wrangler`.
3. Ouvrir un terminal dans ce dossier et se connecter : `wrangler login`.
4. Déployer : `wrangler deploy`.
5. Tester l'adresse `*.workers.dev` fournie par Cloudflare.

## Limites importantes
- Le service IA ne répondra qu'après activation du compte Cloudflare et déploiement du Worker avec le binding AI.
- Le quota gratuit est limité et peut être épuisé; les requêtes peuvent alors échouer jusqu'au renouvellement du quota.
- Cette version est une base de test, pas encore une plateforme de production : pas d'authentification, de limitation anti-abus avancée, de base de données, de gestion des utilisateurs, ni de système de modération complet.
- Le modèle initial est un modèle de démarrage. Il faudra tester sa qualité en français et comparer d'autres modèles avant d'en faire le moteur définitif.

## Prochaines étapes
1. Déployer et vérifier le chat réel.
2. Ajouter gestion d'erreurs, quotas par utilisateur et protection anti-abus.
3. Ajouter comptes et historique sécurisé.
4. Ajouter documents et base de connaissances (RAG).
5. Construire le routeur multi-agents et les outils web, fichiers et multimédia.
