# UC-01 : Démarrer une nouvelle partie

| ID    | Nom                          | Acteur          | But                                                        |
| ----- | ---------------------------- | --------------- | ---------------------------------------------------------- |
| UC-01 | Démarrer une nouvelle partie | Joueur, Système | Initialiser une session de jeu et lancer la première bille |

### UC-01 : Démarrer une nouvelle partie (détaillé)

**Acteurs :** Joueur (via sélecion dans le menu et plunger), Système

**Préconditions :** La borne est sur l'écran d'accueil ou le menu principal, le serveur de jeu est joignable

**Scénario nominal :**

1. Le joueur appuie sur le bouton "Start" pour lancer une nouvelle session
2. Le système réinitialise l'état de partie : score à 0, nombre de vies par défaut, jauges remises à l'état initial
3. Le système prépare l'aire de jeu et place la bille dans le lanceur
4. Le joueur tire le plunger pour envoyer la première bille
5. Le système passe en état "partie en cours" et commence le suivi des événements de jeu

**Extensions :**

- 1a. Une partie est déjà active → le système demande confirmation avant réinitialisation
- 4a. Le joueur n'actionne pas le plunger dans le délai attendu → un rappel visuel/sonore est affiché, la partie reste en attente

**Postconditions :** Une nouvelle partie est active, la première bille est lancée, les compteurs sont initialisés

Arthur Jenck - v1.0.0 - 17/02/26

# UC-02 : Choisir un personnage

| ID    | Nom                   | Acteur | But                                         |
| ----- | --------------------- | ------ | ------------------------------------------- |
| UC-02 | Choisir un personnage | Joueur | Sélectionner un personnage avant une partie |

### UC-02 : Choisir un personnage (détaillé)

**Acteurs :** Joueur (via les boutons de navigation de la borne)

**Préconditions :** Le joueur est sur l'écran de sélection avant le lancement d'une partie, aucune partie n'est active

**Scénario nominal :**

1. Le système affiche l'écran de sélection de personnage sur le Backglass avec les personnages disponibles et leurs capacités
2. Le joueur utilise les boutons de navigation pour parcourir les personnages
3. Pour chaque personnage mis en avant, le système affiche ses statistiques et sa capacité spéciale (ultime) sur le Backglass
4. Le joueur valide son choix avec le bouton de confirmation
5. Le système enregistre le personnage sélectionné et redirige vers le mode de jeu correspondant

**Extensions :**

- 2a. Un seul personnage est disponible → la sélection est ignorée, le personnage est attribué automatiquement

**Postconditions :** Le personnage est sélectionné, ses statistiques et son ultime sont chargés pour le lancement de la partie (UC-01)

Arthur Jenck - v1.0.0 - 17/02/26

# UC-03 : Lancer et jouer une partie PvE

| ID    | Nom                   | Acteur | But                                    |
| ----- | --------------------- | ------ | -------------------------------------- |
| UC-03 | Lancer une partie PvE | Joueur | Démarrer un run solo contre les 3 boss |

### UC-03 : Lancer et jouer une partie PvE (détaillé)

**Acteurs :** Joueur (via boutons de navigation, flippers, plunger, boutons d'ultime et gyroscope)

**Préconditions :** Le joueur a sélectionné son personnage (UC-02), le mode PvE est choisi, les 3 écrans sont synchronisés, le serveur est joignable

**Scénario nominal :**

1. Le joueur lance une nouvelle partie sur la borne (UC-01)
2. Le système initialise le run PvE : 3 vies, HP du premier boss, score à 0, barre d'ultime à 0 — l'état est affiché sur le DMD et le Backglass
3. Le joueur joue au flipper ; chaque contact avec les zones du plateau génère des points et inflige des dégâts au boss (certaines zones spéciales infligent des dégâts bonifiés)
4. La barre d'ultime se charge progressivement au fil des points marqués
5. Quand les HP du boss atteignent 0, le système affiche un écran de transition sur le Backglass puis initialise le boss suivant avec plus de HP et de nouveaux malus — répété pour les 3 boss
6. Une fois les 3 boss vaincus, le système affiche la victoire finale sur le Backglass et le DMD, puis calcule l'XP gagné

**Extensions :**

- 3a. Le joueur perd sa bille → UC-06 déclenché (perte de vie)
- 4a. La barre d'ultime est pleine → le joueur peut déclencher UC-05 (ultime)
- 5a. Le joueur agite la borne → UC-07 déclenché (tilt)
- 6a. Le joueur perd sa dernière vie avant de vaincre les 3 boss → "Game Over" affiché sur le DMD, le run se termine, XP partiel attribué

**Postconditions :** Score et XP enregistrés sur le serveur, la borne repasse en mode veille/accueil

Arthur Jenck - v1.0.0 - 17/02/26

# UC-04 : Affronter un boss

| ID    | Nom               | Acteur          | But                                                           |
| ----- | ----------------- | --------------- | ------------------------------------------------------------- |
| UC-04 | Affronter un boss | Joueur, Système | Infliger des dégâts au boss via le flipper jusqu'à sa défaite |

### UC-04 : Affronter un boss (détaillé)

**Acteurs :** Joueur (via les flippers, plunger et boutons de la borne), Système (gestion des HP, des dégâts et des malus)

**Préconditions :** Une partie PvE est en cours (UC-03), le boss courant est initialisé avec ses HP et ses malus disponibles

**Scénario nominal :**

1. Le système affiche les HP du boss sur le Backglass et le DMD
2. Le joueur joue au flipper ; la bille entre en contact avec les différentes zones du plateau
3. Chaque zone touchée génère un nombre de points correspondant, convertis en dégâts infligés au boss
4. Les zones spéciales du plateau infligent des dégâts bonifiés au boss et sont mises en évidence visuellement sur le Playfield
5. Le boss réagit aux dégâts reçus : animations sur le Backglass, effets visuels sur le Playfield
6. Quand les HP du boss atteignent 0, le système déclenche une animation de défaite sur le Backglass et valide le passage au boss suivant (UC-03, étape 6)

**Extensions :**

- 2a. Le joueur perd sa bille en cours de combat → UC-06 déclenché, le boss conserve ses HP actuels
- 3a. Le joueur active son ultime (UC-05) → les dégâts du prochain contact sont massivement augmentés
- 5a. Le boss applique un malus au joueur (boss 2 et 3) → le système modifie temporairement le comportement du plateau (ex. flippers ralentis, zones neutralisées)

**Postconditions :** Le boss est vaincu, ses HP sont à 0, le système prépare la transition vers le boss suivant ou la victoire finale

Arthur Jenck - v1.0.0 - 17/02/26

# UC-05 : Activer l'ultime

| ID    | Nom              | Acteur | But                                                       |
| ----- | ---------------- | ------ | --------------------------------------------------------- |
| UC-05 | Activer l'ultime | Joueur | Déclencher la capacité spéciale une fois la barre chargée |

### UC-05 : Activer l'ultime (détaillé)

**Acteurs :** Joueur (via la combinaison de boutons dédiée sur la borne)

**Préconditions :** Une partie est en cours (PvE ou PvP), la barre d'ultime du joueur est pleine

**Scénario nominal :**

1. Le système indique que la barre d'ultime est pleine via une animation sur le Backglass et le DMD
2. Le joueur appuie simultanément sur les boutons d'ultime (bouton haut gauche + bouton haut droite)
3. Le système valide la combinaison et déclenche l'ultime du personnage sélectionné
4. Une animation dans le thème cyberpunk est jouée sur le Backglass
5. L'ultime inflige une rafale de dégâts massifs à la cible (boss en PvE, adversaire en PvP)
6. La barre d'ultime est remise à 0 après l'activation

**Extensions :**

- 2a. Le joueur appuie sur la combinaison avec une barre incomplète → aucune action, la combinaison est ignorée, aucun retour visuel perturbant
- 3a. En PvP, l'adversaire reçoit les dégâts en temps réel via le serveur → si la latence est trop élevée, les dégâts sont appliqués avec un léger délai et un indicateur visuel avertit les deux joueurs
- 5a. La cible est déjà à 0 HP au moment de l'impact (mort simultanée) → les dégâts excédentaires sont ignorés

**Postconditions :** La barre d'ultime est vide, les dégâts sont appliqués à la cible, le jeu reprend normalement

Arthur Jenck - v1.0.0 - 17/02/26

# UC-06 : Perdre une bille

| ID    | Nom              | Acteur          | But                                                |
| ----- | ---------------- | --------------- | -------------------------------------------------- |
| UC-06 | Perdre une bille | Joueur, Système | Gérer la perte d'une bille et décrémenter les vies |

### UC-06 : Perdre une bille (détaillé)

**Acteurs :** Joueur, Système

**Préconditions :** Une partie est en cours, le joueur possède au moins 1 vie restante

**Scénario nominal :**

1. La bille passe entre les flippers et tombe dans la gouttière
2. Le système détecte la perte de bille
3. Le système décrémente le compteur de vies du joueur (affiché sur le DMD)
4. Si le joueur a encore des vies restantes, la bille est replacée dans le lanceur après un court délai
5. Le joueur reprend la partie depuis l'état actuel (HP du boss conservés, score conservé, barre d'ultime conservée)

**Extensions :**

- 3a. C'était la dernière vie du joueur → le système déclenche la séquence "Game Over" (affichée sur le DMD et le Backglass), la partie se termine
- 4a. En PvP, le joueur n'a plus de billes mais son adversaire en a encore → le joueur ne peut plus jouer, il attend la fin de partie (UC-08)
- 5a. Une désynchronisation des vies est détectée entre borne et serveur → le système resynchronise le compteur avant la reprise

**Postconditions :** Le compteur de vies est décrémenté, la bille est relancée ou la partie se termine selon les vies restantes

Arthur Jenck - v1.0.0 - 17/02/26

# UC-07 : Provoquer un tilt

| ID    | Nom               | Acteur          | But                                                             |
| ----- | ----------------- | --------------- | --------------------------------------------------------------- |
| UC-07 | Provoquer un tilt | Joueur, Système | Détecter une secousse via le gyroscope et sanctionner le joueur |

### UC-07 : Provoquer un tilt (détaillé)

**Acteurs :** Joueur (involontairement ou intentionnellement), Système (via le gyroscope de la borne)

**Préconditions :** Une partie est en cours, le gyroscope est actif et calibré

**Scénario nominal :**

1. Le joueur secoue ou pousse physiquement la borne au-delà du seuil de tolérance défini
2. Le gyroscope détecte le mouvement et envoie le signal au système
3. Le système déclenche immédiatement la séquence de tilt : "TILT" affiché sur le DMD, animation sur le Backglass
4. La bille en jeu est considérée comme perdue
5. UC-06 est déclenché (perte de bille / décrémentation des vies)

**Extensions :**

- 1a. Le mouvement est en dessous du seuil → avertissement "DANGER" affiché sur le DMD sans pénalité (comportement classique des vrais flippers)
- 2a. Le gyroscope détecte un faux positif (vibration externe) → le système applique quand même la pénalité (contrainte matérielle, à améliorer si possible)
- 5a. C'était la dernière vie → Game Over déclenché immédiatement

**Postconditions :** La bille est perdue, le compteur de vies est décrémenté, la partie continue ou se termine selon les vies restantes

Arthur Jenck - v1.0.0 - 17/02/26

# UC-08 : Jouer un match PvP

| ID    | Nom                | Acteur             | But                                                   |
| ----- | ------------------ | ------------------ | ----------------------------------------------------- |
| UC-08 | Jouer un match PvP | Joueur 1, Joueur 2 | S'affronter en temps réel, chaque joueur sur sa borne |

### UC-08 : Jouer un match PvP (détaillé)

**Acteurs :** Joueur 1 (Borne A), Joueur 2 (Borne B sur Ordinateur)

**Préconditions :** Les deux bornes sont appairées sur la même session PvP, chaque joueur a sélectionné son personnage (UC-02), le serveur distant valide la session

**Scénario nominal :**

1. Le serveur synchronise les deux bornes et affiche un compte à rebours de départ sur les deux DMD
2. Les deux joueurs lancent leur partie locale puis tirent leur bille simultanément via leur plunger respectif (UC-01)
3. Chaque joueur joue sur sa propre borne ; les points marqués sont convertis en dégâts infligés à la barre de vie de l'adversaire
4. Le serveur centralise et redistribue l'état en temps réel via WebSocket : HP de chaque joueur, score, événements d'ultime
5. Chaque borne affiche les HP de l'adversaire en temps réel sur son DMD et Backglass
6. Un joueur peut déclencher son ultime (UC-05) pour infliger un burst de dégâts à l'adversaire
7. Quand un joueur perd une bille, son compteur de vies décrémente (UC-06) ; quand il n'a plus de vies, il ne peut plus jouer
8. La partie se termine quand les deux joueurs ont épuisé leurs vies ; le vainqueur est celui dont la barre de vie adverse est la plus basse
9. Le résultat est affiché simultanément sur les deux bornes, l'XP est distribué (UC-09)

**Extensions :**

- 4a. Latence réseau trop élevée → mode dégradé, synchronisation ralentie, joueurs avertis sur leur DMD
- 7a. Un joueur provoque un tilt → UC-07 déclenché, la bille est perdue immédiatement
- 8a. Les deux joueurs terminent avec des barres de vie adverses identiques → match nul (**question ouverte** : round supplémentaire ou égalité acceptée ?)
- 9a. Un joueur déconnecte en cours de partie → forfait déclaré après un délai de grâce, l'adversaire est déclaré vainqueur

**Postconditions :** Résultats enregistrés sur le serveur, les deux bornes retournent à l'écran d'accueil de façon synchronisée

Arthur Jenck - v1.0.0 - 17/02/26

# UC-09 : Terminer une partie

| ID    | Nom                 | Acteur  | But                                          |
| ----- | ------------------- | ------- | -------------------------------------------- |
| UC-09 | Terminer une partie | Système | Évaluer le résultat final et distribuer l'XP |

### UC-09 : Terminer une partie (détaillé)

**Acteurs :** Système

**Préconditions :** Une condition de fin de partie est remplie (dernier boss vaincu en PvE, ou vies épuisées pour tous les joueurs en PvP, ou Game Over)

**Scénario nominal :**

1. Le système détecte la condition de fin de partie
2. Le système calcule le score final, les dégâts infligés et l'XP à distribuer
3. Le système affiche l'écran de résultats sur le Backglass : score, XP gagné, résultat (victoire / défaite / Game Over)
4. Le DMD affiche un récapitulatif chiffré (score, niveau atteint)
5. Le système enregistre les données sur le serveur (score, XP, statistiques de la partie)
6. Après un délai ou une action du joueur, la borne repasse en mode veille/accueil

**Extensions :**

- 2a. En PvP, les résultats des deux joueurs sont réconciliés via le serveur avant affichage
- 5a. Le serveur est indisponible → les données sont conservées localement si possible, un message avertit le joueur que la progression n'a pas pu être sauvegardée
- 6a. Le joueur appuie sur "Start" pendant l'écran de résultats → la borne démarre une nouvelle session (UC-01)

**Postconditions :** La progression est sauvegardée, la borne est revenue en mode veille, prête pour une nouvelle partie

Arthur Jenck - v1.0.0 - 17/02/26