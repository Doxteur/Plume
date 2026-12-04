# Plume

Dictée vocale pour Windows. Maintiens une touche, parle, relâche : le texte s'écrit là où se trouve ton
curseur, dans n'importe quelle application (Discord, Chrome, Word, jeux…).

La transcription tourne **entièrement sur ton PC** (NVIDIA Canary 1B v2 et Parakeet v3) : ta voix ne part
jamais sur internet, pas de compte, pas d'abonnement.

## Télécharger

**[Plume_1.0.0_x64-setup.exe](https://github.com/Doxteur/Plume/raw/main/Plume_1.0.0_x64-setup.exe)** (16 Mo)

## Installer

1. Lance l'installeur. Pas besoin d'être administrateur.
2. Windows peut afficher « Windows a protégé votre ordinateur » : l'application n'est pas signée.
   Clique sur **Informations complémentaires**, puis **Exécuter quand même**.
3. Au premier lancement, Plume installe son moteur de transcription puis télécharge le modèle de voix
   (quelques minutes, connexion internet nécessaire). Ensuite, tout fonctionne hors ligne.

## Utiliser

- **Ctrl droit** (par défaut) : maintiens, parle, relâche. Le texte est collé à l'endroit du curseur.
- Une petite icône apparaît à côté du texte pendant la dictée.
- Réglages : touche de dictée (touche du clavier ou bouton de souris), deuxième touche pour **Entrée**,
  mode maintenir / basculer, langue, micro, lancement avec Windows.
- Fermer la fenêtre la cache : Plume reste dans la zone de notification, près de l'horloge.
  Clic droit sur l'icône → **Quitter** pour l'arrêter.
- Expérimental : dicter au regard avec la webcam.

## Configuration

- Windows 10 ou 11, 64 bits
- Environ 2 Go d'espace disque (moteur + modèles de voix)
- Pas de carte graphique nécessaire : tout tourne sur le processeur

## Langues

Français, anglais, espagnol, allemand, italien, portugais, néerlandais, polonais, ukrainien, russe,
ou détection automatique.

## Désinstaller

Paramètres Windows → Applications → Plume. Coche « supprimer les données » pour effacer aussi le moteur
installé au premier lancement.
