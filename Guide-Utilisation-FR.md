# Bienvenue sur le Wiki d'Ambiantica (Guide Français)

> 🇬🇧 **English Guide:** [Home / Full English Wiki](Home)

**Ambiantica** est un studio visuel nodal en jeu pour **Minecraft Java 1.21.1** (**Fabric + Iris Shaders**). Il permet de créer vos propres shaderpacks multi-passes directement en jeu à partir de **117 nœuds** et **10 préréglages**, avec aperçu 3D en temps réel, options exposables dans Iris et export `.zip` prêt à partager — sans écrire de code GLSL à la main.

---

## 1. Installation & Prérequis

- **Minecraft Java** : `1.21.1` (mod **client uniquement**, ne pas installer sur un serveur dédié).
- **Mod Loader** : **Fabric Loader** (`>= 0.16.0`) + **Java 21+**.
- **Mods obligatoires** :
  1. **Fabric API**
  2. **Iris Shaders** (`>= 1.7.0`, obligatoire dans `fabric.mod.json`)
  3. **Sodium** *(requis par Iris)*
- **Optionnel recommandé** : **Mod Menu**

Placez `ambiantica-1.0.0.jar`, `fabric-api`, `sodium` et `iris` dans `.minecraft/mods/`, puis lancez une partie.

---

## 2. Ouvrir le Studio & Découvrir l'Interface

En partie (solo ou multijoueur) :
- Appuyez sur **`O`** (modifiable dans *Options → Contrôles → Attribution des touches → Ambiantica*) pour ouvrir **Ambiantica Studio**.
- Appuyez sur **`Échap`** ou **`O`** pour refermer le studio tout en gardant votre shader actif dans Minecraft.

### Organisation de l'écran

![Aperçu complet d'Ambiantica Studio](images/studio-overview.png)
*Ambiantica Studio ouvert en jeu avec fond transparent `Glass (25%)`, rendu monde Iris en direct, inspecteur de nœud et minimap.*

1. **Barre supérieure** :
   - **`[T]` / `[N]`** : replier/déplier la **Bibliothèque de nœuds** (gauche) et l'**Inspecteur de propriétés** (droite).
   - **`Projets`** : sauvegarder/charger des projets `.ambiantica`, sauvegarder vos préréglages personnels ou créer un projet vide.
   - **`Préréglages`** : charger l'un des 10 préréglages intégrés ou vos propres presets sauvegardés.
   - **Opacité du fond** (`Clair 5%` / `Verre 25%` / `Sombre 85%`) : voir le monde 3D derrière vos nœuds !
   - **`-`, `%`, `+`, `Cadrer` (`F`), `Organiser` (`L`)** : zoom, centrage du graphe et rangement automatique.
   - **`Bugs` (`F8`)** : tracker et export de rapports de bug (`.json`/`.txt`).
   - **`Exporter Zip`** : exporter un shaderpack partageable dans `.minecraft/shaderpacks/<Nom>.zip`.
   - **`GLSL`** : lire tous les fichiers générés + onglet `Diagnostics` Iris/OpenGL.
   - **`Paramètres`** : personnalisation complète (6 thèmes, 8 couleurs d'accent, coins, épaisseur/flux des câbles, animations, langue Auto/FR/EN).
   - **`ON / OFF` & `Live Reload` (`F5`)** : activer le rechargement automatique d'Iris à chaque modification ou forcer un rechargement manuel.

---

## 3. Démarrage rapide : créer votre premier shader en 2 minutes

1. En jeu, appuyez sur **`O`**. Au premier lancement, le preset *Realistic Cinematic ACES* est prêt.
2. Vérifiez que le bouton **`ON`** (éclair) à côté de `Live Reload` est actif, ou appuyez sur **`F5`** pour activer le pack live `Ambiantica-Live` dans Iris.
3. Passez l'opacité du fond sur **`Clair (5%)`** ou **`Verre (25%)`**, puis faites **Clic Droit + Glisser** sur une zone vide du graphe pour faire tourner la caméra 3D dans le monde sans fermer le menu !
4. Ajoutez un effet :
   - Appuyez sur **`Shift + A`** (ou faites un **Clic Droit rapide** sans glisser), tapez **`Blur`**, **`Bloom`** ou **`Vignette`**, puis cliquez dessus.
5. Reliez le nœud dans la chaîne :
   - Faites **`Ctrl + Clic Gauche + Glisser`** sur le câble qui entre dans **`Master Output → Screen Color`** pour le couper au couteau (ou rebranchez la sortie précédente dans l'entrée `Color` de votre nouveau nœud, puis reliez sa sortie `Out` vers `Master Output → Screen Color`).
6. Ajustez les curseurs directement sur la carte (ou cliquez sur un chiffre pour saisir une valeur précise au clavier) : le rendu Minecraft se met à jour en direct !

![Ajout rapide de nœud et graphe Cyberpunk](images/quickadd-cyberpunk.png)
*Menu d'ajout rapide (`Shift + A` ou Clic Droit court) directement sur un graphe.*

---

## 4. Fonctionnement des nœuds & câbles

### Couleurs des broches (Sockets)
- **Jaune (`Color` / `vec4`)** : image / couleur RGBA.
- **Gris (`Float`)** : nombre décimal (intensité, seuil, vitesse...).
- **Vert sauge (`Int`)** : nombre entier.
- **Indigo / Bleu-violet / Violet (`vec2` / `vec3` / `vec4`)** : vecteurs 2D/3D/4D, normales, coordonnées.
- **Lavande (`Boolean`)** : vrai / faux pour les nœuds logiques (`If`, `Logic Gate`, conditions...).
- **Vert (`Sampler2D`)** : texture brute (`colortex0`, profondeur `depthtex0`...) — *ne se relie qu'à une autre broche `Sampler2D`.*

Les types compatibles se convertissent automatiquement en GLSL, et les boucles infinies sont bloquées à la connexion.

### Fonctions pratiques sur les nœuds
- **Mute (`M`)** : contourne temporairement un nœud sans débrancher ses câbles pour comparer avant/après.
- **Aperçu isolé (`Ctrl + Shift + Clic` ou bouton `Aperçu`)** : affiche uniquement la sortie d'un nœud précis à l'écran (bordure cyan `PREVIEW`), idéal pour vérifier un masque, une profondeur ou un bruit.
- **Replier (`H`)** : compacter un nœud terminé.
- **Documentation intégrée** : sélectionnez n'importe quel nœud pour lire l'encadré **« À QUOI ÇA SERT ? »** + **Astuce** dans le panneau droit (`[N]`).

---

## 5. Exposer des réglages dans les options d'Iris

Pour que les joueurs qui téléchargent votre `.zip` puissent régler des paramètres directement dans **Iris → Paramètres du shader** :
1. Ajoutez un nœud **`Float Value`** ou **`Color Constant`** et reliez-le à un paramètre (ex. densité du brouillard, force du bloom).
2. Sélectionnez ce nœud et cochez **`Exposer dans Iris`** dans le panneau droit (`[N]`).
3. Définissez le nom affiché, le type (`Curseur` ou `Valeurs cliquables`), `Min / Max / Pas`.
4. À l'export `.zip`, Ambiantica génère automatiquement `shaders/shaders.properties` et `shaders/lang/*.lang` !

---

## 6. Projets, Préréglages & Export `.zip`

- **10 Préréglages intégrés** : *Realistic Cinematic ACES*, *Anime / Toon Shading*, *Manga / Comic Blocks*, *Dreamy Fantasy Atmosphere*, *Cyberpunk Neon & Bloom*, *Retro Arcade & PS1*, *Tropical Ocean & Caustics*, *Vibrant 3D Shadows & Water*, *Glowing Ores & Torchlight*, *Adaptive Night, Biome & Water*.

| Vibrant 3D Shadows & Water (Jour) | Cyberpunk Neon & Bloom (Crépuscule) |
|---|---|
| ![Rendu Vibrant 3D Shadows en jeu](images/world-vibrant-shaders.png) | ![Rendu Cyberpunk Neon en jeu](images/world-cyberpunk-bloom.png) |
- **Emplacements de sauvegarde** :
  - Graphe actif : `.minecraft/ambiantica/autosave.json`
  - Préférences studio : `.minecraft/ambiantica/studio-state.json`
  - Projets nommés : `.minecraft/ambiantica/projects/<Nom>.ambiantica`
  - Presets utilisateur : `.minecraft/ambiantica/user-presets/<Nom>.ambiantica`
  - Pack live : `.minecraft/shaderpacks/Ambiantica-Live/`
  - Export final partageable : **`.minecraft/shaderpacks/<Nom>.zip`** *(utilisable par n'importe quel joueur avec Iris seul, sans avoir besoin d'installer Ambiantica !)*.

---

## 7. Personnalisation & Animations (`Paramètres`)

Trois onglets dédiés dans **`Paramètres`** :
- **Apparence** : langue (`Auto`, `Français`, `English`), **6 thèmes** (*Blender Dark*, *Obsidian Cyan*, *Nord Slate*, *Amber Graphite*, *Midnight Violet*, *Emerald Noir*), **8 accents de couleur**, **3 styles de coins**, opacité des panneaux et opacité du fond 3D.
- **Éditeur & Anim.** : vitesse des animations (`Réactif`, `Fluide`, `Désactivées`), style & épaisseur des câbles + **Flux animé sur les câbles**, grille, aimant 10 px, minimap.
- **Compil. & Touches** : rechargement auto Iris, descriptions au survol, guide inspecteur, et liste des raccourcis clavier.

![Paramètres d'apparence et thèmes Ambiantica](images/settings-themes.png)
*Onglet Apparence avec les 6 thèmes visuels, 8 couleurs d'accent, styles de coins et curseurs d'opacité.*

---

## 8. Raccourcis clavier & souris

| Action | Raccourci |
|---|---|
| Ouvrir / Fermer le Studio | `O` / `Échap` |
| Ouvrir le Bug Reporter | `F8` |
| Compiler & Recharger Iris | `F5` |
| Ajout rapide de nœud | `Shift + A` ou `Clic Droit` court sur le canvas |
| Déplacer le graphe (Pan) | `Clic Gauche + Glisser` dans le vide, `Clic Molette`, ou `Espace + Glisser` |
| Zoom avant / arrière | `Molette` |
| Tourner la caméra 3D derrière le menu | `Clic Droit + Glisser` (`>= 4 px`) |
| Centrer le graphe / Organiser proprement | `F` / `L` |
| Sélection multiple / Zone | `Shift + Clic` / `Shift + Glisser` |
| Couper des câbles au couteau | `Ctrl + Clic Gauche + Glisser` sur les câbles |
| Dupliquer / Supprimer | `Ctrl + D` / `Suppr` ou `Retour arrière` |
| Replier / Désactiver (Mute) | `H` / `M` |
| Isoler l'aperçu d'un nœud | `Ctrl + Shift + Clic` sur le nœud |
| Panneau Bibliothèque / Propriétés | `T` / `N` |
| Annuler / Rétablir | `Ctrl + Z` / `Ctrl + Y` |

---

## 9. Dépannage & Signaler un bug (`F8`)

- **Le shader ne change pas à l'écran** : vérifiez que votre chaîne finit bien dans **`Master Output → Screen Color`**, que `ON` (Auto-Reload) est activé ou appuyez sur **`F5`**, et qu'Iris utilise bien les shaders dans les options vidéo.
- **Bouton `! GLSL` rouge** : cliquez sur **`GLSL` → `Diagnostics`** pour afficher l'erreur OpenGL / Iris précise.

![Inspecteur GLSL et Diagnostics Iris](images/glsl-diagnostics.png)
*Onglet Diagnostics vérifiant la compilation et l'état du pipeline Iris en direct.*
- **Signaler un bug** : appuyez sur **`F8`** (ou cliquez sur **`Bugs`**), décrivez le problème et exportez `.json` / `.txt` (dans `.minecraft/ambiantica/bug-reports/`) avant de l'envoyer sur [GitHub Issues](https://github.com/CameleonGamer/Ambiantica/issues).
