[English](https://github.com/fibo3090-code/uni-tf3/wiki/en) · **Français** · [Deutsch](https://github.com/fibo3090-code/uni-tf3/wiki/de) · [Español](https://github.com/fibo3090-code/uni-tf3/wiki/es) · [Italiano](https://github.com/fibo3090-code/uni-tf3/wiki/it) · [Nederlands](https://github.com/fibo3090-code/uni-tf3/wiki/nl) · [Polski](https://github.com/fibo3090-code/uni-tf3/wiki/pl) · [Português (Brasil)](https://github.com/fibo3090-code/uni-tf3/wiki/pt-br) · [Русский](https://github.com/fibo3090-code/uni-tf3/wiki/ru) · [日本語](https://github.com/fibo3090-code/uni-tf3/wiki/ja) · [한국어](https://github.com/fibo3090-code/uni-tf3/wiki/ko) · [简体中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-cn) · [繁體中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-tw)

# Uni : aide et dépannage

**[Signaler un problème](https://github.com/fibo3090-code/uni-tf3/issues/new?template=fr.yml)**

Uni n'est pas encore sorti : ce guide décrit la première version. Les noms en *italique* sont ceux du jeu en anglais.

## Le jeu plante ou se fige

1. Relancez le jeu et chargez une sauvegarde faite **avant** le problème. Pour les sauvegardes automatiques : *Load Game*, puis l'icône de réglages sur la carte de votre partie.
2. Si cela recommence au même moment, [cherchez le mod en cause](#fault).
3. Dans les deux cas, [envoyez un rapport](#report) avec les [fichiers de plantage](#files). Après un plantage, Uni met un point sur son bouton et propose de vous aider.

## Le jeu ne démarre pas

1. **Vérifiez les fichiers du jeu.** Steam : clic droit sur le jeu, *Properties*, puis l'option qui vérifie les fichiers. Epic : les trois points à côté du jeu, *Verify*. GOG Galaxy : *Manage Installation*, *Verify / Repair*.
2. **Mettez à jour le pilote** de votre carte graphique.
3. **Jeu fermé, supprimez le dossier `shader_cache`.** Il est à côté de [`crash_dump`](#files), et le jeu le refait. Ne supprimez rien d'autre à cet endroit : vos sauvegardes y sont aussi.

## Une partie ne se charge pas

- **Le bouton *Load Game* est gris :** il manque sans doute un mod. Cliquez sur l'icône de réglages de la carte de la partie, regardez sa liste de mods et abonnez-vous de nouveau à celui qui manque.
- **Le jeu plante au chargement :** désactivez tous les mods pour ce chargement, déconnectez-vous du *Mod Hub* et relancez le jeu. Ce n'est qu'un essai : **n'enregistrez pas par-dessus votre partie**, sans ses mods elle peut être abîmée.

## Uni n'apparaît pas

- **S'abonner ne suffit pas :** un mod s'active pour chaque partie. Nouvelle partie : l'onglet *Add Mods*, puis *Activate*. Partie existante : l'icône de réglages de sa carte, puis la liste des mods.
- **Activez aussi Uni: Core.** Tous les autres mods Uni en ont besoin.
- **Le téléchargement échoue (erreur 20997) :** dans le *Mod Hub*, cliquez sur votre nom, déconnectez-vous, puis reconnectez-vous.

<a name="fault"></a>

## Trouver le mod en cause

1. Commencez une **nouvelle partie** avec seulement les mods Uni. Si le problème est là, il vient d'Uni : envoyez un rapport.
2. Sinon, réactivez vos autres mods par moitié, jusqu'à ce qu'il revienne. Le mod en cause est dans la dernière moitié : partagez-la encore.
3. Nommez ce mod dans votre rapport, même si ce n'est pas Uni : deux mods peuvent se gêner. Cela marche aussi quand le jeu rame.

<a name="files"></a>

## Trouver les fichiers de plantage

Dans la fenêtre de rapport d'Uni, **Ouvrir le dossier des plantages**. Sans Uni : *Settings* du jeu, *Advanced*, *Open User Data Folder*, puis le dossier `crash_dump`. Si le jeu ne s'ouvre pas, cherchez ici :

| | |
|---|---|
| Steam, Windows | `C:\Program Files (x86)\Steam\userdata\<number>\3493540\local\crash_dump` |
| Steam, Linux | `~/.local/share/Steam/userdata/<number>/3493540/local/crash_dump` |
| Steam, macOS | `~/Library/Application Support/Steam/userdata/<number>/3493540/local/crash_dump` |
| GOG / Epic, Windows | `%APPDATA%\Transport Fever 3\crash_dump` |
| GOG, Linux | `~/.local/share/Transport Fever 3/crash_dump` |
| GOG / Epic, macOS | `~/Library/Application Support/Transport Fever 3/crash_dump` |

Prenez le fichier `.json` le plus récent et le `.txt` de la même heure. Faites-le avant de relancer le jeu si vous voulez `stdout.txt` : il est réécrit à chaque démarrage.

**Ces fichiers peuvent contenir le nom de votre compte Windows.** Cherchez-le et retirez-le avant l'envoi, car les rapports sont publics.

## Retirer Uni d'une partie

1. Ouvrez **Réglages Uni**, l'onglet **Retirer Uni**, puis **Préparer le retrait**. Laissez tourner le jeu jusqu'à ce qu'Uni dise que tout est prêt.
2. Enregistrez, quittez, puis désactivez les mods Uni pour cette partie. Le jeu dira qu'il manque des mods : c'est normal.

<a name="report"></a>

## Signaler un problème

1. Dans le jeu, ouvrez **Réglages Uni**, puis **Signaler un problème** en bas. Ce bouton arrive avec la première version.
2. Dites ce qui ne va pas. Le jeu vous donne alors une seule adresse : copiez-la.
3. Ouvrez-la dans votre navigateur. Le formulaire arrive en français, déjà rempli : cliquez sur **Create**.

**Le formulaire est vide ?** Dans le jeu, cliquez sur **Enregistrer le rapport complet**, ouvrez `uni_report.lua` avec le Bloc-notes et collez son texte dans la première case.

**Sur console, ou si le jeu ne s'ouvre pas :** [ouvrez le formulaire](https://github.com/fibo3090-code/uni-tf3/issues/new?template=fr.yml) vous-même. Ajoutez une photo de la carte du rapport, ou écrivez « aucun » dans la première case.

**Cette page est publique.** Tout le monde peut lire ce que vous envoyez.

### Ce que contient le rapport

La version du jeu, la langue, les mods Uni et leur version, les autres mods vus, le nombre de lignes et de véhicules, le temps joué, les réglages changés, les erreurs qu'Uni a attrapées et ce que vous avez écrit. Le jeu vous montre tout avant la copie. Il ne contient ni nom, ni entreprise, ni sauvegarde.

---

Le problème arrive aussi sans aucun mod ? Il vient alors du jeu : [aide d'Urban Games](https://www.transportfever3.com/support/).
