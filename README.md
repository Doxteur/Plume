# Plume

**Dictée vocale pour Windows, 100 % sur ton PC.**

Maintiens une touche, parle, relâche : le texte s'écrit là où se trouve ton curseur, dans n'importe quelle
application (Discord, Chrome, Word, VS Code, un jeu…). Pas de compte, pas d'abonnement, et ta voix ne
quitte jamais ton ordinateur.

### [⬇ Télécharger Plume pour Windows](https://github.com/Doxteur/Plume/releases/latest)

Dernière version : **1.1.0** · [Plume_1.1.0_x64-setup.exe](https://github.com/Doxteur/Plume/releases/download/v1.1.0/Plume_1.1.0_x64-setup.exe) (16 Mo) ·
[toutes les versions](https://github.com/Doxteur/Plume/releases)

---

## Installation

1. Lance l'installeur. Pas besoin de droits administrateur.
2. Windows peut afficher « Windows a protégé votre ordinateur » : l'application n'est pas signée.
   Clique sur **Informations complémentaires**, puis **Exécuter quand même**.
3. Au premier lancement, Plume installe son moteur de transcription puis télécharge le modèle de voix.
   Compte quelques minutes, avec une connexion internet. Ensuite, tout fonctionne hors ligne.

Pour mettre à jour, installe la nouvelle version par-dessus l'ancienne : tes réglages sont conservés.

## Utilisation

| Action | Par défaut |
| --- | --- |
| Dicter | Maintenir **Ctrl droit**, parler, relâcher |
| Envoyer (Entrée) | Deuxième touche au choix, par exemple un bouton de souris |
| Ouvrir Plume | Icône près de l'horloge |
| Quitter | Clic droit sur l'icône → **Quitter** |

- Une petite icône apparaît à côté du texte pendant que tu parles.
- Fermer la fenêtre ne quitte pas Plume : il reste prêt dans la zone de notification.
- La dernière dictée et l'historique sont toujours consultables dans l'application.

## Réglages

- **Touche de dictée** : n'importe quelle touche du clavier, ou le clic molette / les boutons latéraux
  de la souris.
- **Touche Entrée** : envoie le message juste après la dictée. Le reste du temps, le bouton garde son rôle
  normal.
- **Mode** : maintenir pour parler, ou appuyer une fois pour démarrer et une fois pour arrêter.
- **Langue** : imposée, ou détection automatique.
- **Calcul** : CPU ou GPU (voir plus bas).
- **Micro**, sons de début et de fin, indicateur au curseur ou en bas de l'écran, thème clair ou sombre,
  lancement avec Windows.

## Mode GPU (cartes NVIDIA)

Par défaut, Plume tourne sur le processeur et marche sur tous les PC. Avec une carte graphique NVIDIA,
le mode **GPU** transcrit environ 4 fois plus vite les longues dictées.

- Les phrases courtes restent sur le processeur, elles y sont déjà instantanées.
- Le modèle se charge sur la carte graphique pendant que tu parles, et la libère après 5 minutes sans
  dictée.
- Il demande environ 6 Go de téléchargement en plus, et jusqu'à 6 Go de mémoire vidéo pendant une longue
  dictée.

## Langues

Français, anglais, espagnol, allemand, italien, portugais, néerlandais, polonais, ukrainien, russe,
ou détection automatique.

## Configuration requise

- Windows 10 ou 11, 64 bits
- Environ 2 Go d'espace disque (8 Go avec le mode GPU)
- Une connexion internet au premier lancement uniquement

## Confidentialité

La transcription utilise les modèles NVIDIA Canary 1B v2 et Parakeet v3, exécutés en local. Aucun son ni
aucun texte n'est envoyé sur internet. Le seul accès réseau sert à télécharger le moteur et les modèles
la première fois.

## En cas de problème

- **Plume ne démarre pas, ou l'installation échoue** : vérifie ta connexion, puis clique sur
  **Réessayer** dans l'écran d'installation.
- **Le texte ne s'écrit pas** : certaines applications lancées en administrateur refusent le collage
  venant d'une application normale.
- **Journaux** : `%APPDATA%\Plume\engine.log` (moteur) et `%APPDATA%\Plume\setup.log` (installation).

## Désinstaller

Paramètres Windows → Applications → Plume. Coche « supprimer les données » pour effacer aussi le moteur
installé au premier lancement.
