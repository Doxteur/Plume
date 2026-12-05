<p align="center"><img src="docs/banner.png" alt="Plume : un assistant à qui parler, et une volière de petits outils pour Windows" width="100%"></p>

**Un assistant à qui parler, et une volière de petits outils pour Windows.**

Appuie sur un raccourci (ou appelle-le : « Dis Plume »), pose ta question à voix haute ou par écrit : Plume
répond, et peut agir sur ton PC pour toi. Autour de lui : la dictée au curseur, le volume de chaque appli,
la capture d'écran, l'enregistrement vidéo prêt pour Discord, des rappels, ton presse-papiers…

Plume 2 remplace l'ancienne Plume (la dictée seule) : tout ce qu'elle faisait est dedans.

### [⬇ Télécharger Plume pour Windows](https://github.com/Doxteur/Plume/releases/latest)

Dernière version : **2.2.0** · [Plume_2.2.0_x64-setup.exe](https://github.com/Doxteur/Plume/releases/download/v2.2.0/Plume_2.2.0_x64-setup.exe) (19 Mo) ·
[toutes les versions](https://github.com/Doxteur/Plume/releases)

---

## Installation

1. Télécharge et lance l'installeur depuis les [Releases](https://github.com/Doxteur/Plume/releases/latest).
   Pas besoin de droits administrateur.
2. Windows peut afficher « Windows a protégé votre ordinateur » : l'application n'est pas signée.
   Clique sur **Informations complémentaires**, puis **Exécuter quand même**.
3. Au premier lancement, Plume se présente et fait le tour de ses outils. Pendant ce temps, il installe
   sa voix (quelques minutes avec une connexion internet). Le modèle de reconnaissance vocale
   (environ 1 Go) se télécharge la première fois que tu lui parles.

Si l'ancienne Plume est installée, la nouvelle s'installe par-dessus et la remplace.
Pour mettre à jour, installe la nouvelle version par-dessus : tes réglages sont conservés.

## Configuration requise

- Windows 10 ou 11, 64 bits
- Une connexion internet au premier lancement (installation de la voix et du modèle)
- Pour que Plume réponde à tes questions, une IA que tu as déjà : **Claude Code** par défaut (voir ci-dessous)

### Le cerveau

Au choix, dans **Réglages → Plume → Cerveau** :

| Cerveau | Ce qu'il faut |
| --- | --- |
| **Claude Code** (par défaut) | [Claude Code](https://claude.com/claude-code) et un abonnement Claude (Pro ou Max). Pas installé ? La présentation, ou **Réglages → Plume**, a un bouton **Installer** qui s'occupe de tout : installation, puis connexion |
| **ChatGPT** | Codex CLI installé et connecté |
| **Local** | [Ollama](https://ollama.com) avec un modèle téléchargé (par défaut `qwen3:8b`) |

Si le cerveau choisi n'est pas prêt (pas installé, pas connecté), Plume répond avec un autre qui l'est, et le dit.
Les outils (son, capture, dictée, rappels…) marchent même sans cerveau.

---

## Raccourcis

| Action | Par défaut |
| --- | --- |
| Barre rapide : parler ou écrire à Plume | **Ctrl + Espace** |
| Discussion ancrée à gauche de l'écran | **Ctrl + D** |
| Tableau de bord | **Ctrl + Maj + Espace** |
| Roue d'outils | Maintenir **Alt + W**, viser, relâcher |
| Enregistrer l'écran (Paon) | **Ctrl + Alt + R** |
| Dictée au curseur | Maintenir la touche de dictée (réglable), parler, relâcher |
| « Dis Plume » | À activer dans les réglages |

Tous les raccourcis se changent dans les réglages (clic sur l'icône Plume près de l'horloge).

## Ce que sait faire Plume

**L'assistant**
- **Barre rapide** : parle ou tape. Plume répond dans la barre, et après sa réponse le micro se rouvre
  pour enchaîner. Échap ferme.
- **Agir sur le PC** : avec Claude Code, Plume peut ouvrir un site, lancer une appli, chercher un fichier,
  en plusieurs étapes, et il voit l'écran. Tu vois chaque action pendant qu'il la fait. Désactivable :
  **Réglages → Plume → Claude agit sur le PC**.
- **« Dis Plume »** : écoute permanente, mains libres. « Dis Plume, ouvre YouTube ».
- **Dictée** : maintiens ta touche, parle, relâche : le texte s'écrit là où est ton curseur, dans
  n'importe quelle appli (Discord, Chrome, Word, un jeu…).

**Les outils**

| Outil | Rôle |
| --- | --- |
| **Rossignol** | Le son : volume de chaque appli, volume général, sortie audio |
| **Faucon** | Capture une zone de l'écran : copiée, et rangée dans `Images\Plume`. Lit aussi le texte de l'image |
| **Paon** | Enregistre l'écran avec le son du PC, dans `Vidéos\Plume`. Dis « discord » dans la barre : la vidéo passe sous la limite d'envoi de Discord, puis Ctrl+V dans Discord |
| **Pie** | L'historique de ce que tu as copié, avec des textes épinglés |
| **Coucou** | Minuteurs et rappels : « dans 20 min », « demain à 9 h » |
| **Perroquet** | Traduction |
| **Plumitif** | Tes flux RSS, résumés |
| **Chouette** | Processeur, carte graphique, mémoire, températures |
| **Duvet** | Mode jeu : les notifications de Plume se taisent |
| **Mue** | Conversion d'images (PNG, JPEG, WebP, ICO), depuis la barre |

**Agenda.** Dans Réglages → Agenda, colle l'« adresse secrète au format iCal » de Google Agenda
(marche aussi avec Outlook, iCloud, Proton). Le prochain rendez-vous s'affiche alors sur le tableau de bord.
Plume lit l'agenda sans pouvoir le modifier ; l'adresse reste sur ton PC.

**Historique et discussion.** Dans la barre, « Historique » retrouve tes dernières demandes et leurs
réponses. « Discussion » (ou Ctrl+D) ancre la conversation à gauche de l'écran, en colonne : elle reste
ouverte, avec tout l'échange, jusqu'à sa croix, et « Dis Plume » y répond tant qu'elle est là.

## Connecteurs (MCP)

Des outils en plus pour Claude : Roblox Studio, GitHub, Notion, un dossier… n'importe quel
[serveur MCP](https://modelcontextprotocol.io). Dans **Réglages → Connecteurs**, tu peux importer ceux déjà
réglés dans Claude Desktop et Claude Code, ou en ajouter un toi-même. Tu peux aussi le demander à Plume :
« Dis Plume, ajoute le MCP Roblox ».

## Serveur vocal (facultatif)

Par défaut, la reconnaissance vocale tourne sur ton PC. Si tu préfères laisser le processeur aux jeux, elle
peut tourner sur une autre machine de la maison que tu gères toi-même : **Réglages → Voix → Reconnaissance :
Serveur**. Si le serveur ne répond pas, Plume transcrit sur le PC. Plume parle le format de l'API OpenAI
(`/v1/audio/transcriptions`), donc il marche aussi avec les serveurs compatibles.

## Confidentialité

- **Ta voix reste chez toi.** La reconnaissance vocale (NVIDIA Canary) et la détection de « Dis Plume »
  (Vosk) tournent sur ton processeur, ou sur ton propre serveur vocal. Rien n'est envoyé ailleurs, sauf si
  tu choisis toi-même un service en ligne comme serveur vocal.
- **Tes réglages, ton historique et tes captures restent sur ton PC.**
- **Tes questions** partent vers le cerveau choisi (Claude, ChatGPT), sauf avec le cerveau local (Ollama).
- **Agir sur le PC** donne à Claude l'accès à ton ordinateur pendant qu'il répond. Garde un œil sur ce que
  tu demandes, ou coupe l'option.
- Pas de compte, pas d'abonnement à Plume.

## Mémoire

Plume reste léger au repos (environ 1 Go en tout) : le gros modèle de voix n'est chargé que quand tu parles
à Plume, puis libéré, et les fenêtres cachées rendent leur mémoire à Windows au bout de quelques secondes.

## Désinstaller

Paramètres Windows → Applications → **Plume** → Désinstaller. Restent sur le disque, à supprimer à la
main si tu veux :

| Dossier | Contenu |
| --- | --- |
| `%APPDATA%\Plumier` | Réglages, historique, journaux |
| `%LOCALAPPDATA%\com.plume.plumier` | Composants de la voix, petit modèle « Dis Plume » |
| `%USERPROFILE%\.cache\huggingface` | Modèle de voix Canary (≈ 1 Go) |
| `Images\Plume`, `Vidéos\Plume` | Tes captures et tes vidéos |