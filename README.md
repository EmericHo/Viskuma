# Viskuma

Viskuma est une application web dynamique conçue pour booster la production des créateurs de contenu sur OBS. Initialement pensée pour diffuser des médias (images et vidéos) avec des animations fluides via une simple URL, Viskuma évolue pour devenir une plateforme complète d'interaction en direct.

## Fonctionnalités clés

- **Overlays dynamiques** : affichez n'importe quel contenu média en temps réel avec des animations professionnelles, sans logiciel complexe.
- **Intégration Twitch native** : centralisez vos interactions communautaires. Viskuma détecte automatiquement les événements de votre stream (nouveaux abonnements, dons, raids, ou points de chaîne) pour déclencher des alertes visuelles personnalisées.
- **Boîte à outils du streamer** : au-delà de l'affichage, Viskuma propose une suite d'outils utilitaires pour optimiser votre flux de travail, gérer vos transitions, et automatiser des tâches répétitives durant vos sessions.
- **Interface intuitive** : un tableau de bord unique pour générer vos liens d'overlay, configurer vos alertes et piloter vos outils, le tout conçu pour être léger et parfaitement intégré à votre configuration OBS.

Viskuma transforme la technique en magie pour que vous puissiez vous concentrer sur l'essentiel : votre communauté et votre contenu.

## Déploiement Netlify

Le dépôt est prêt pour un déploiement statique sur Netlify via le fichier `/tmp/workspace/EmericHo/Viskuma/netlify.toml`.

Étapes rapides :

1. Connectez votre compte GitHub à Netlify.
2. Importez le dépôt `EmericHo/Viskuma`.
3. Laissez les réglages par défaut (le `publish` est déjà configuré sur `.`).
4. Lancez le déploiement.

Netlify servira automatiquement `/tmp/workspace/EmericHo/Viskuma/index.html` comme page d'accueil.
