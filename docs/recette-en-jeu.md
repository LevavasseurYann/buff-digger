# Recette en jeu — à faire par les testeurs

## Recette courte, à chaque version (10 min)

1. Copier l'addon **et** le journal (README § Développer). Relancer WoW.
2. `/console scriptErrors 1`, barres de nom alliées allumées (`/bd nameplates`), monde ouvert.
3. `/bdj clear`. Puis, hors combat, avec un buff sur soi : `/bdj probe`. Attendre « probe OK ».
4. Demander un buff à un joueur (clic sur l'icône). Quand il l'a donné : clic *Thank* sur sa ligne.
5. Faire deux combats, le second plus d'une minute après le clic *Thank*. Après chacun, aucune ligne
   *Thank* ne doit revenir dans Get buffs.
6. `/reload`, puis quitter le jeu.
7. Dire à Claude de lire le journal (`SavedVariables/BuffDiggerJournal.lua`). Résultat dans l'issue #1.

La suite de ce document est un inventaire : un test ne se joue que quand sa fonction change.

Ce que le test sans le jeu (`tests/run_smoke.py`) ne peut pas prouver : tout ce qui dépend de Blizzard
(valeurs secrètes, blocages, barres de nom, sorts lancés). Chaque test dit **qui** il faut (quelle
classe) et **ce qu'on doit voir**. Résultat à reporter dans l'issue #1 (une ligne par test : OK / KO
+ ce qu'on a vu, et le rapport `/bd` collé en entier).

**Avant de commencer** : `/console scriptErrors 1` (pour voir les erreurs Lua), barres de nom
alliées allumées (`/bd nameplates`), monde ouvert ou capitale (pas d'instance).

**Le journal de recette** (`dev/BuffDiggerJournal`, voir README § Développer) note ce qui se passe
pendant la partie. Une fois le jeu fermé, Claude lit `SavedVariables/BuffDiggerJournal.lua` et remplit
les tests qui ne demandent pas de regarder l'écran.

**`/bdj probe`** (journal installé, hors combat, avec n'importe quel buff sur soi, 2 s) : teste les API
d'auras avant, pendant et après la restriction de combat forcée (CVar `addonCombatRestrictionsForced`,
toujours remise à sa valeur d'origine). Puis `/reload` : le résultat est dans
`SavedVariables/BuffDiggerJournal.lua`, sous `BuffDiggerJournalDB.probe` (les événements bruts sous `.events`).

**L'aide-mémoire, c'est `/bd`** : chaque pari affiche `YES` / `NO` / `not seen yet`, et le premier
`YES` reste noté avec sa date (« confirmed 2026-11-08 ») d'une session à l'autre. Un testeur peut
jouer normalement puis coller `/bd` : la plupart des lignes se remplissent toutes seules.

## Demander (n'importe quelle classe, un buffeur croisé)

| # | Test | Ce qu'on doit voir | Ligne `/bd` |
|---|---|---|---|
| 1 | Clic gauche sur l'icône à côté d'une barre de nom | Le MP part, avec le lien du sort | Receive a click / Send a whisper |
| 2 | Le MP contient un lien dont le texte est le nom **anglais** (client français) | Le message apparaît bien comme envoyé ; sinon, noter le message d'erreur du serveur | Send a whisper |
| 3 | Maj+clic sur l'icône | La demande part en /dire | Talk in /say |
| 4 | Raccourcis > AddOns > Buff Digger > *Ask the best buff around me*, puis la touche | Le bon joueur est choisi, la demande part | Ask with a key binding |
| 5 | Se faire buffer après une demande, puis cliquer *Thank* sur sa ligne | Rien ne part tout seul ; sa ligne devient dorée dans Get buffs ; le clic envoie `/merci` + message dans le canal de la demande | Know who put a buff on me / Send /thank |
| 42 | Sans rien demander, hors combat : manger, boire, prendre à une table de rafraîchissement | Aucune ligne *Thank* (un buff spontané d'un joueur en donne une depuis #43, voir 88) | — |
| 43 | Juste après avoir reçu un buff, demander à un joueur plus fort de le remettre (« Ton buff est plus costaud… ») ; il le relance dans la minute | Une ligne *Thank* pour lui ; clic = `/merci` **et** le message lui arrivent | Send /thank |
| 53 | Demander la Robustesse à un prêtre A ; un autre prêtre B la donne d'abord ; puis A la donne ; et, prêtre, se la lancer soi-même avec une demande ouverte | Ligne *Thank* pour A (sa demande) et pour B (cadeau, #43), rien pour soi. Puis `/bd` : noter la ligne *Buffs received with no identifiable giver* (si elle grimpe avec des inconnus, leurs lignes manquent) | Send /thank |
| 77 | En ville, demander un buff à un joueur dont la barre de nom clignote (foule), ou qui s'éloigne juste après avoir lancé le sort (#41) | Une ligne *Thank* à son nom complet « Prénom Nom », comme sur sa barre de nom (le nom vient de `GetPlayerInfoByGUID` : s'il arrive sans le nom de famille ou avec le royaume, aucune ligne : le noter, ce joueur en cible : `/dump GetPlayerInfoByGUID(UnitGUID("target"))`, 6ᵉ et 7ᵉ valeurs) | Know who put a buff on me |
| 19 | Avec un buff déjà sur soi, faire une demande puis se transformer (Loup fantôme, forme de druide) | Aucune ligne *Thank* | — |
| 20 | Réglages > General > *Icons on nameplates* : essayer les 4 choix ; en *Every buff*, clic sur la 2e icône d'un paladin | Rien / petite icône Buff Digger / une icône / une par béné ; la demande porte sur l'icône cliquée ; survol = nom du sort et rang ; en foule, les icônes ne gênent pas le clic sur un voisin | Receive a click on that icon |
| 21 | Get buffs en ville (plus de 10 joueurs) | Plusieurs icônes par ligne, clic = ce buff, clic sur le nom = le cible (sans MP, Shift/Ctrl-clic aussi) ; la molette fait défiler, même le curseur sur une ligne ou une icône ; petites flèches haut/bas seulement quand il reste des joueurs de ce côté (clic = défile) ; le coin bas-droit agrandit la fenêtre (plus de lignes), taille et position gardées après /reload ; les flèches et le coin s'affichent bien (pas de carré vert) ; cadenas de l'en-tête : fermé = ni déplacement ni coin, ouvert = libre ; il s'affiche bien (sinon : `/dump GetFileIDFromPath("Interface\\Buttons\\LockButton-Locked-Up")`) | — |
| 22 | Get buffs, et barres de nom en *Every buff* | Toutes les icônes en pleine opacité, dans l'ordre de mes priorités ; buffs déjà sur soi en gris | — |
| 23 | Get buffs : clic sur un nom, hors instance puis en instance ; puis Réglages > Requests & Thanks (mode avancé) > *Get buffs: target the player I ask*, clic sur une icône | Le joueur devient ma cible, aucun MP ; avec l'option, l'icône le cible **et** envoie la demande ; clic droit = menu, sans ciblage ; aucune erreur « action bloquée » en entrant en combat fenêtre ouverte | — |
| 29 | Get buffs en ville, Réglages > General (mode avancé) > *Get buffs: only those with something better* coché puis décoché | Coché : seuls restent les joueurs qui m'apportent un buff manquant, un rang plus fort ou un buff qui expire ; les autres disparaissent : ceux dont j'ai déjà tout, et ceux qui n'ont rien de ma liste de priorités (un mage pour un guerrier) (en moins d'une seconde). Personne d'utile : « Nobody around has anything better for you. » Décoché : ils reviennent, en fin de liste | — |
| 30 | Se faire bénir par un paladin, puis le regarder dans Get buffs et sur sa barre de nom (*Every buff*) | Sa bénédiction sur moi a un liseré doré (et est grise : je l'ai) ; survol = « They gave you this one. » ; survol d'une autre de ses bénédictions = « Replaces the Bénédiction des rois they gave you. » (nom du sort en doré) ; un autre paladin : pas de liseré ; le liseré disparaît quand la bénédiction tombe | — |

## Rang lu sur le buff (#8) et relevé des valeurs (#2) — n'importe quelle classe

| # | Test | Ce qu'on doit voir | Ligne `/bd` |
|---|---|---|---|
| 6 | Avoir un buff (Robustesse, Puissance…), faire `/reload`, puis `/bd spells` | `(on you, rank N)` avec un **chiffre**, pas `rank ?` | Read the value of my buffs |
| 7 | `/bd log` après une soirée à se faire buffer | Chaque buff reçu avec `+valeur = rank N`. **Une valeur en rouge « not in Data.lua »** : copier la ligne entière dans #2, c'est une correction de la table (ou un talent « Amélioré » du donneur : le préciser si on le sait) | — |
| 8 | Avec un buff de rang bas (donné par un bas niveau), croiser un buffeur plus haut | L'icône propose le rang supérieur (info-bulle « higher rank than yours ») | — |

## Redemander avant expiration — n'importe quelle classe

Réglage : *Ask again when a buff has less left than* (5 min par défaut ; Never pour couper).

| # | Test | Ce qu'on doit voir | Ligne `/bd` |
|---|---|---|---|
| 9 | Garder un buff jusqu'à ses 5 dernières minutes, près d'un joueur qui peut le donner | L'icône réapparaît (« yours is running out ») ; le message dit « about to wear off » | Read the time left on my buffs |
| 10 | Le joueur rafraîchit le buff | Une ligne *Thank* pour lui (une seule) | — |
| 11 | Un buffeur de **plus bas** niveau que celui qui m'a buffé | Ne propose **pas** de rafraîchir (il ferait baisser le rang) | — |

## Côté buffeur — paladin, prêtre, mage ou druide

| # | Test | Ce qu'on doit voir | Ligne `/bd` |
|---|---|---|---|
| 12 | Maj+clic droit sur le bouton de minimap : fenêtre Give buffs | Les joueurs proches sans mon buff ; **vide partout** = le jeu cache les buffs des autres (le signaler) | Read another player's buffs |
| 13 | Give buffs, comme Get buffs : une icône par buff qui lui manque (dans l'ordre de **sa** classe, 3 au plus ; paladin : rien si ma bénédiction est déjà sur lui), pas de nom de sort sur la ligne. Survol d'une icône, clic sur une icône, clic sur le nom | Info-bulle : nom du sort, mon rang, « Click: cast it. » (pas de nom : il est sur la ligne) ; clic sur l'icône : ce sort part sur ce joueur ; clic sur le nom : il devient ma cible, rien n'est lancé ; joueur trop loin : ligne et icônes grises, clic = « Too far » | Cast a buff from a Buff Digger click or key |
| 14 | Raccourcis > *Give my buff to the next player around*, puis presser la touche plusieurs fois en ville (WoW relancé : `Bindings.xml` a changé) | Le sort part au **relâchement** de la touche ; un joueur différent à chaque pression ; personne → « Nobody around lacks your buffs » | Cast a buff… |
| 15 | Même touche, cible bien plus basse que mon rang (ex. Robustesse rang 5 sur un niveau 10) | Le jeu baisse-t-il le rang tout seul, ou refuse-t-il le sort ? **Noter le message exact** | — |
| 16 | Avec un 2ᵉ joueur qui a Buff Digger : il me demande un buff | Un son (pas celui d'un MP), un chiffre sur le bouton de minimap, **aucune fenêtre ne surgit** ; Ctrl+clic droit sur le bouton : fenêtre Requests : son nom et l'icône du buff demandé (info-bulle : le sort), un clic sur l'icône lance le sort, un clic sur le nom le cible | — |
| 36 | Give buffs en ville (plus de lignes que la fenêtre) : laisser la souris sur la fenêtre 10 s (des joueurs passent), molette vers le bas, puis clic sur l'icône de la 1re et de la dernière ligne | Flèches haut/bas comme dans Get buffs ; le sort part sur le joueur **affiché** sur la ligne après défilement, pas sur celui d'avant ; pareil dans Requests avec beaucoup de demandes | Cast a buff… |

## Viser sans macro — avant de retirer `/target` + `/targetlasttarget` (bilan § 3)

Rien de tout ça n'a été vu marcher dans Forever (l'essai du 2026-11-08 date d'avant la correction
`AnyUp` : il ne compte pas). Hors combat, **une autre cible déjà choisie** avant chaque clic. Créer
le bouton de test (carré au centre de l'écran), puis lister les jetons des joueurs visibles :

```
/run B=CreateFrame("Button","BDT",UIParent,"SecureActionButtonTemplate") B:SetSize(48,48) B:SetPoint("CENTER") B:SetNormalTexture(134400) B:SetAttribute("useOnKeyDown",false) B:RegisterForClicks("AnyUp")
/run for i=1,40 do local n=UnitName("nameplate"..i) if n then print(i,n) end end
```

`N` = un numéro affiché, `Sort` = le nom exact de ton buff (langue du jeu), `Nom` = un joueur hors groupe.
Pour chaque test : le sort part-il ? sur qui ? ta cible a-t-elle changé ?

| # | Ligne à taper, puis clic sur le carré | Question |
|---|---|---|
| 31 | `/run B:SetAttribute("type","spell") B:SetAttribute("spell","Sort") B:SetAttribute("unit","nameplateN")` | Le sort part-il sur ce joueur, sans changer ma cible ? |
| 32 | `/run B:SetAttribute("spell",1243)` juste après le 31, même jeton (1243 = Robustesse rang 1, ou l'ID de ton buff) | L'ID du sort marche-t-il à la place du nom ? |
| 33 | `/run B:SetAttribute("type","target") B:SetAttribute("unit","nameplateN")` | Le joueur devient-il ma cible ? |
| 34 | `/run B:SetAttribute("type","spell") B:SetAttribute("spell","Sort") B:SetAttribute("unit","Nom")` | Un nom marche-t-il à la place du jeton ? |
| 35 | Taper dans le chat : `/cast [@Nom] Sort` | Une macro peut-elle viser un joueur hors groupe par son nom, sans le cibler ? |

## Noms à deux mots (Forever : prénom + nom, avec une espace)

Vu en jeu le 2026-11-09 : `UnitName` renvoie « Jean », « Dupont » (le nom de famille à la place
du royaume). L'addon affiche et retient « Jean Dupont », envoie les MP à « Jean-Dupont », et garde le
prénom seul pour `/target` et `/merci` (c'est ce qui a marché). Avec un joueur à prénom + nom :

| # | Test | Ce qu'on doit voir | Ligne `/bd` |
|---|---|---|---|
| 44 | Get buffs, Give buffs, Requests, info-bulles | Prénom **et** nom sur chaque ligne ; les info-bulles ne répètent pas le nom | — |
| 37 | Taper `/target Jean Dupont` dans le chat, puis `/target Jean-Dupont` | Noter lequel le cible (aucun, l'un, les deux) : si oui, les clics viseront le nom entier au lieu du prénom seul (deux « Jean » voisins ne seraient plus confondus) | — |
| 45 | Réglages > General (mode avancé) > *Debug messages in chat* coché, clic sur son icône dans Give buffs | Noter la ligne « Spell sent: … on X » : X = « Jean », « Jean-Dupont » ou « Jean Dupont » ? Puis il disparaît de Give buffs quelques secondes | Cast a buff… |
| 46 | Barres de nom alliées affichées (on voit les joueurs), taper `/run for _,c in ipairs({"nameplateShowFriends","nameplateShowFriendlyPlayers","nameplateShowAll","nameplateShowFriendlyNPCs"}) do print(c, C_CVar.GetCVar(c)) end` ; puis Réglages de Buff Digger | Noter les 4 valeurs ; Réglages : *Friendly nameplates* montre le style actuel (Full, Name only ou Icons only), pas *Off* | — |
| 38 | Lui demander un buff (clic sur son icône, il n'a pas Buff Digger) | Le MP part, à lui seul (pas d'erreur « joueur introuvable ») | Send a whisper |
| 39 | Se faire buffer par lui après une demande, cliquer *Thank* | `/merci` vise bien lui, et le remerciement en MP lui arrive | Send /thank |
| 40 | S'il a Buff Digger : il me demande un buff | La demande arrive dans Requests à son nom entier, un clic sur l'icône le buffe ; l'étoile ★ Buff Digger apparaît après son nom dans Get buffs | — |
| 41 | Voit-on des noms avec un tiret (« Jean-Pierre Dupont ») ? | Noter oui / non : l'addon lit tout tiret venu du chat comme l'espace entre prénom et nom | — |

## Deux Buff Digger (2 testeurs, hors groupe, monde ouvert) — #10

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 17 | A clique sur l'icône de B | Pas de MP ; demande ajoutée chez B (son, chiffre sur la minimap) ; étoile sur l'icône de B chez A |
| 18 | B ne répond pas (pas de buff) | **Aucun MP tout seul**. Au bout de 30 s, Get buffs chez A affiche « no answer: click a buff to whisper » sur la ligne de B ; un clic sur un buff de B envoie le MP, une seule fois |
| 24 | Chez B : déplacer, agrandir, verrouiller (cadenas) la fenêtre Requests, `/reload` | Même place, même taille ; le cadenas verrouille aussi Get buffs et Give buffs |
| 25 | Chez B : entrer en combat avec la fenêtre Requests ouverte | Elle disparaît, aucune erreur « action bloquée » ; elle revient après le combat. Une demande reçue en combat fait monter le chiffre de la minimap |
| 26 | Chez B : décocher *Sound when a request arrives* | Une demande arrive sans son |
| 27 | A et B en instance (donjon) : A clique sur l'icône de B | MP direct, comme avant (Blizzard bloque les messages d'addon en instance) |
| 28 | A demande un buff à B (barres de nom alliées allumées chez B) | Chez B, au-dessus de la barre de nom de A : grande icône du buff demandé, avec une lueur qui pulse, bien distincte des petites icônes ; un seul marqueur même si A redemande ; il disparaît quand A a le buff, au bout de 90 s, ou quand B clique sur la demande (rang supérieur ou rafraîchissement) ; A s'éloigne puis revient (barre de nom qui disparaît puis réapparaît) = le marqueur suit, jamais sur un autre joueur ; caché en combat ; Réglages > Requests & Thanks (mode avancé) > *Marker above players who request a buff* décoché = aucun marqueur ; le marqueur ne gêne pas le clic sur la barre de nom |

## Groupe et menu du jeu (#16, #17)

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 47 | En groupe, en monde ouvert : Get buffs, Give buffs | En-tête « Group (n) » puis les membres, puis « Around » et les autres ; un membre n'apparaît qu'une fois (pas aussi dans Around) ; hors groupe, pas d'en-tête |
| 48 | Membre de groupe loin (hors des barres de nom) | Toujours listé ; dans Give buffs : icônes rouges, sans « (too far) », en fin de partie Group ; la touche *Give my buff…* le saute |
| 49 | En donjon (barres de nom alliées verrouillées) | Les membres apparaissent dans Get buffs et Give buffs ; un clic sur une icône de Give buffs buffe le bon membre ; si la partie Group reste vide, noter ce que dit `/bd` (identité lisible ?) |
| 50 | En raid | Tout le raid dans Group (seuls ceux qui ont quelque chose à donner ou recevoir) |
| 51 | Clic droit sur le portrait d'un paladin ciblé, puis sur un membre dans le cadre de groupe | En bas du menu : titre « Buff Digger » et ses bénédictions ; un clic envoie la demande ; aucune ligne sur soi-même ni sur un guerrier ; Réglages > General (mode avancé) > *Buff requests in the right-click menu* décoché : plus rien, sans /reload ; aucune erreur « action bloquée » après usage, puis *Set Focus* et (chef de raid) promouvoir / exclure depuis ce même menu : marchent toujours, sans « action bloquée » |
| 52 | Get buffs avec seulement des mages / prêtres autour, puis avec un paladin ; Requests ; Give buffs en mage | Pas de vide entre les icônes et les noms ; les noms restent alignés entre eux ; avec un paladin, la colonne s'élargit et les icônes d'un mage restent collées à son nom ; rien ne bouge en faisant défiler |
| 17 | A clique sur l'icône de B | Pas de MP ; fenêtre Requests chez B ; étoile sur l'icône de B chez A |
| 18 | B ne répond pas (fenêtre Requests fermée, réglage décoché) | Un MP part chez A au bout d'une seconde et demie |

## Merci à la main (#21, #37) — n'importe quelle classe, un ou deux buffeurs croisés

Le merci ne part que d'un clic ou d'une touche : buff demandé, ou cadeau d'un joueur connu (#43, réglage *Thank line for buffs I didn't ask for too*).

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 54 | *Retiré : plus de fenêtre Thanks, la ligne dorée reste dans Get buffs (68)* | — |
| 55 | Clic sur sa ligne (demande en MP, puis une autre en /dire) | `/merci` et le message partent **tout de suite**, sans autre clic, y compris en /dire ; la ligne redevient normale |
| 56 | *Retiré (#37) : un buff non demandé ne donne plus de ligne, voir 42* | — |
| 57 | Demander la Marque à un druide, qui pose Marque puis Épines | Une seule ligne : Marque (demandée) puis Épines (cadeau, #43) ; le merci part dans le canal de la demande |
| 58 | Croix sur une ligne dorée ; attendre 5 min une autre | Ligne retirée sans rien envoyer ; l'autre redevient normale seule après 5 min |
| 59 | Raccourcis > AddOns > Buff Digger > *Thank the last player who buffed me* | Remercie la ligne dorée la plus récente (Get buffs fermée aussi, en combat aussi) ; sans personne, « Nobody to thank right now. » |
| 60 | En donjon puis en monde ouvert, en groupe : buff de groupe (Intelligence des arcanes de groupe) puis un buff demandé | La demande donne une ligne ; le buff de groupe d'un membre aussi (cadeau, #43), noter si c'est gênant en donjon (rebuffs). Groupe replié : les lignes dorées restent visibles |
## Mes propres phrases (#20) — n'importe quelle classe, un buffeur croisé

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 61 | Réglages > onglet *Phrases* ; dans *Missing buff*, écrire `Salut, un {spell} stp ?` puis *Try one (only you see it)* | La phrase s'affiche dans **mon** chat avec un lien cliquable (tooltip au survol) ; rien n'est envoyé |
| 62 | Demander un buff en MP, puis Maj+clic (en /dire) | Ma phrase part dans les deux cas, lien cliquable ; le receveur voit le tooltip |
| 63 | Taper 15 lignes dans la boîte | Le curseur reste visible en bas (la boîte défile toute seule), la molette défile ; clic dans la zone vide = la boîte prend le focus ; Échap une fois = quitte la saisie, deux fois = ferme la fenêtre |
| 64 | Taper `100% sûr {spell}`, puis `|cffff0000rouge {spell}`, puis une ligne de 250 caractères | La première part telle quelle, sans erreur Lua ; les deux autres sont refusées en rouge avec la raison (noter si un `|` tapé s'affiche doublé `||`) |
| 65 | Vider la boîte *Missing buff* ; `/reload` avec des phrases dans *Thank-you* | Retour aux phrases de Buff Digger ; après `/reload`, les phrases sont toujours là |
| 66 | Ouvrir l'onglet *Phrases* et le lire sans aide | Chaque onglet se comprend (la ligne jaune dit quand il sert), l'onglet choisi est en surbrillance (pas grisé), la boîte de saisie se voit, la ligne d'état dit si ce sont mes phrases ou celles de Buff Digger qui partent |
| 67 | Onglet vide > *Start from Buff Digger's* | La boîte se remplit des phrases de Buff Digger avec `{spell}`, modifiables ; le bouton se grise dès que la boîte n'est plus vide |

## Merci dans Get buffs, style ready check (#24)

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 68 | Get buffs : clic sur une icône d'un buffeur, attendre son buff, cliquer la ligne | Attente : nom couleur de classe, bandeau ambre qui s'efface vers la droite, icône « ? » du ready check, croix. Buff reçu : bandeau doré qui clignote 2 fois, coche verte, « Thank » doré, nom jamais caché dessous. Pas de carré vert (sinon : `/dump GetFileIDFromPath("Interface\\RaidFrame\\ReadyCheck-Ready")`). Le titre de section (Group / Around) : ligne dorée, un peu plus vive qu'avant |

## Anti-relance par personnage (#38) — deux personnages du même compte

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 69 | Après la mise à jour, **relancer WoW** (`.toc` modifié). Perso A : demander un buff à X. Se déconnecter, perso B : demander à X | B demande sans « Already asked ». Retour sur A (moins d'une heure) : X compte toujours comme demandé. `/dump BuffDiggerCharDB.asked` propre à chaque perso, `/dump BuffDiggerDB.asked` = nil |

## Suivi par `UNIT_AURA` updateInfo (#30) — un chaman, un prêtre croisé, le journal actif

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 70 | Avoir la Robustesse d'un prêtre, lui demander une relance, puis Loup fantôme avant qu'il relance | Aucune ligne Thank. Journal : le retrait et l'ajout arrivent-ils dans **un seul** `UNIT_AURA` ou deux ? Fin (`expirationTime`) et durée lisibles sur l'aura ajoutée ? |
| 71 | Il relance ensuite la Robustesse demandée | Une ligne dorée Thank, une seule |
| 72 | En combat, il me donne le buff demandé ; attendre la fin du combat | La ligne Thank arrive à la fin du combat (ou dans les 30 s). Noter s'il était encore en vue à ce moment-là (sinon : pas de ligne, limite connue) |

## Coût des rafraîchissements en ville (#35)

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 73 | `/run BuffDiggerDB.debug=true`, en capitale bondée, toutes fenêtres fermées. **Avant** (ancien comportement : une demande en attente) : `/bd selftest`, fermer Requests, `/bd perf` (remet à zéro), 60 s, `/bd perf`. **Après** (aucune demande, attendre 90 s qu'elle expire) : `/bd perf`, 60 s, `/bd perf`. Refaire avec Get buffs + Give buffs ouvertes | Noter dans l'issue #35 les ms/s de `refreshNow`, `refreshWindow`, `refreshIncoming` dans chaque cas ; `refreshIncoming` doit chuter dans « après » |

## Plusieurs buffs en une demande (#39) — un mage ou un démoniste, un prêtre 40+ croisé (ou deux testeurs)

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 74 | Sans Robustesse ni Esprit divin, dans Get buffs : clic simple sur la Robustesse du prêtre. Puis (après le délai, ou un autre prêtre) Ctrl+clic sur Robustesse et Esprit divin, puis clic sur la flèche au bout de la ligne (#40) | Clic simple : une MP avec la Robustesse **seule**. Ctrl+clic : rien ne part, une coche sur chaque icône, la flèche apparaît. Flèche : **une seule** MP avec les deux liens cliquables (« [Robustesse] and [Esprit divin] »), la MP part bien (le serveur accepte deux liens) ; coches et flèche disparaissent. Maj+clic sur la flèche : en /s. Un paladin : cocher une 2ᵉ bénédiction décoche la 1ʳᵉ |
| 75 | Il lance la Robustesse seule | La ligne dorée Thank arrive. Il lance ensuite l'Esprit : toujours une seule ligne, deux icônes. Un clic *Thank* : un seul merci |
| 76 | Deux Buff Digger : le prêtre a la fenêtre Requests ouverte | Une ligne pour le mage, deux icônes ; chaque clic lance son sort, la ligne part quand les deux sont posés |
| 78 | Réglages > General : *Friendly nameplates* sur Full, Name only, Icons only, Off (#22) | Full : barres du jeu. Name only : nom en couleur de classe, icône Buff Digger collée à gauche du nom. Icons only : ni barre ni nom (sauf la cible), icônes de taille normale. Off : plus personne, le bouton dit *Off* en rouge. Changer le réglage dans les options du jeu : les icônes suivent |
| 79 | Get buffs, sans mots (#22) : un buff qui va expirer ; un rang supérieur ; un joueur à remercier qui s'éloigne ; un membre loin | Rang orange ; rang vert ; nom gris ; icônes rouges. Aucun « (running out) », « (higher rank) », « (out of sight) », « (too far) » ; l'infobulle garde les mots |
| 80 | Un paladin m'a mis Rois, je préfère Puissance (#22) | Rois grisé à cadre doré ; Puissance avec de petites flèches circulaires en bas à droite, lisibles sur la barre de nom et dans Get buffs ; pas de « (swap) » |

## Trier Get buffs et Give buffs (#42)

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 81 | Get buffs ouverte : survoler puis cliquer la petite flèche rouge en haut à gauche de la barre de titre (taille du cadenas, avec une marge) | La flèche s'affiche (bouton rouge, pas un carré vert) ; l'infobulle dit le critère et son sens ; le menu montre 6 choix, Best coché. Choisir Level : les plus hauts niveaux d'abord, le groupe reste en tête, une ligne ambre/or reste première de sa section |
| 82 | Choisir Name dans Get buffs, Level dans Give buffs, puis `/reload` | Chaque fenêtre garde son tri, l'infobulle de la flèche le dit |
| 83 | Prêtre (ou mage, druide), hors combat, en ville : Give buffs triée par Missing / fading | D'abord ceux qui n'ont aucun de mes buffs, puis celui dont mon buff expire le plus tôt. En combat : rien ne casse (fenêtre cachée), le tri revient après |
| 84 | Get buffs triée par Range, un paladin ou un prêtre proche et un autre loin (mais barre de nom visible) | Noter si le jeu distingue « à portée de sort » de « en vue » (sinon : seulement en vue / trop loin, limite connue) |

## Style des fenêtres (#44)

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 85 | Réglages > General (mode avancé) > *Window style* : Minimal, Get buffs et Give buffs ouvertes | Plus de cadre Blizzard (bordure, fond pierre, barre de titre) : fond noir uni transparent, on voit le monde derrière. Titre, croix, cadenas, flèche de tri, poignée et défilement restent et marchent. Rien ne dépasse ni ne reste du cadre |
| 86 | Souris hors des fenêtres, puis dessus | Elles pâlissent doucement (~60 %) puis reviennent pleines dès que la souris entre ; noms et rangs lisibles pâlis, sur fond clair (neige) comme sombre |
| 87 | En Minimal : une ligne dorée Thank, un combat, `/reload`, puis retour à Classic | Ligne dorée visible ; après combat les fenêtres reviennent en Minimal ; le style tient après `/reload` ; Classic remet le cadre complet, opacité pleine |

## Cadeaux et fenêtre Thanks retirée (#43)

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 88 | Hors combat, Get buffs ouverte : un joueur me buffe sans que je demande | Sa ligne devient dorée dans Get buffs (grise s'il n'est pas en vue) ; *Thank* = MP + `/merci`. Aucune fenêtre au milieu de l'écran |
| 89 | Il relance le même buff, puis un autre buff dans la minute après mon merci | Pas de nouvelle ligne |
| 90 | Un buff reçu en combat, sans demande | Aucune ligne après le combat |
| 91 | Réglages > Requests & Thanks (mode avancé) : décocher *Thank line for buffs I didn't ask for*, se faire buffer | Aucune ligne ; une demande honorée en donne toujours une |
| 92 | Réglages > Requests & Thanks : décocher */thank emote when I click Thank*, cliquer *Thank* | Seul le message part, dans le canal de la demande (MP pour un cadeau), pas d'émote |
| 93 | Cadeaux actifs, déjà buffé par d'autres : tout ce qui fait relire mes buffs au jeu (écran de chargement, fin de combat, `/reload` ; forme pour un chaman ou un druide) | Aucune ligne *Thank* nouvelle |
| 94 | Le joueur A m'a donné Robustesse ; B la relance par-dessus | Ligne cadeau pour B (attendu) |
| 95 | Une demande ouverte reçue, puis 5 cadeaux d'autres joueurs (ville) | La ligne de la demande reste ; c'est le plus vieux cadeau qui part |
| 96 | En groupe (donjon, hors combat) : un membre me rebuffe sans demande ; puis je lui demande un buff qu'il me donne | Pas de ligne pour le rebuff ; une ligne dorée pour la demande |
| 97 | Une demande honorée et un cadeau en même temps (Get buffs ouverte) | Même bande dorée ; la demande a la coche ✓, le cadeau l'icône du buff reçu ; survol de l'icône du cadeau : « Gift: … (unasked) ». Lisible en Minimal et sur une ligne grise (hors de vue) |
| 98 | Même situation, cadeau arrivé après la demande : touche *Thank the last player* deux fois | 1er appui = la demande, 2e = le cadeau |

## Ton des messages (#49, #23)

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 99 | Réglages > Requests & Thanks : *Tone* sous *Write to players in* ; choisir Polite, `/reload` | Le réglage se voit et se lit (Casual / Polite / Role play) ; Polite est toujours choisi après `/reload` |
| 100 | Onglet *Phrases* > *Try one*, dans les 3 tons, en anglais puis en français | La phrase suit le ton : familière en Casual, soignée (vous en français) en Polite, RP en Role play ; *Start from Buff Digger's* copie les phrases du ton choisi |
| 101 | Une vraie demande en MP puis en /s, dans chaque ton | Le message part, le lien du sort est cliquable, rien n'est coupé |
| 102 | Role play : demander un nouveau buff à un prêtre ou un paladin, puis à un druide, puis à un mage | Une touche de Lumière, de nature ou d'arcane ; pour un rang supérieur ou un rafraîchissement, la phrase RP neutre |
| 103 | Demande puis *Thank* au même joueur, plusieurs fois, dans chaque ton | La fin du merci n'est jamais celle de la demande (plus de « Safe travels! » deux fois) |
| 104 | *Write to players in* : Deutsch, *Tone* : Role play, *Try one* | Une phrase Polite allemande (Sie), pas d'anglais |
| 105 | Une phrase perso dans l'onglet *Phrases*, puis une demande dans chaque ton | La phrase perso part quel que soit le ton |
| 106 | Un ancien profil (mise à jour depuis 1.3.0, sans toucher aux réglages) | *Tone* : Casual |

## Fenêtre des options (#52) — de préférence un paladin ou un prêtre (la liste de priorités la plus longue)

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 107 | Clic gauche sur le bouton de la minicarte, puis `/bd config` | La fenêtre s'ouvre sur *General* ; 4 onglets sous le cadre, avec l'art Blizzard (comme la fenêtre Personnage), *General* sélectionné |
| 108 | Passer par les 4 onglets | Le cadre garde sa taille ; tous les réglages visibles, rien ne déborde ni ne se chevauche ; *Buffs* centré comme les autres onglets : priorités à gauche, *When to ask again* à droite, marges gauche et droite égales ; *Reset to default* dans le cadre |
| 109 | (retiré : plus de *Show advanced options*) | |
| 110 | (retiré : plus de *Show advanced options*) | |
| 111 | Survoler une case, puis son libellé ; un bouton à choix et son libellé ; une ligne des priorités ; *Reset to default* | Une infobulle : le libellé, puis ce que le réglage change ; cliquer sur le libellé d'une case la coche |
| 112 | *General* > *Key bindings* : clic gauche sur le bouton d'un raccourci non attribué, puis Ctrl+F ; `/reload` ; rouvrir | Le bouton dit *Press a key...*, puis *CTRL-F* (avant : *Not bound* en gris) ; la touche marche ; toujours là après `/reload` et dans *Esc > Options > Keybindings > AddOns* ; *Set key bindings...* ouvre toujours la page du jeu (sinon un message dit où la trouver : noter lequel) |
| 113 | Onglet *Phrases* : taper une phrase, *Try one*, changer de cas, *Start from Buff Digger's* | Comme l'ancienne fenêtre, dans le cadre ; infobulle sur chaque cas |
| 114 | Échap avec la fenêtre ouverte (sur *Phrases*, curseur hors de la zone de texte) | La fenêtre se ferme ; rouverte, elle revient sur *General* |
| 115 | Fenêtre ouverte, entrer en combat ; changer une case, un choix, d'onglet | Aucune erreur, les réglages restent utilisables ; un bouton de raccourci en combat dit qu'on ne peut pas ; *Set key bindings...* en combat donne le chemin au lieu d'ouvrir la page |
| 132 | Raccourcis : clic gauche, Maj seule puis Échap ; clic gauche puis une touche déjà prise (ex. Espace) ; clic droit ; clic gauche puis entrer en combat avant d'appuyer | Maj seule ne s'attribue pas, Échap annule sans fermer la fenêtre ; la touche prise passe à Buff Digger, le chat dit à quelle action elle était (la remettre ensuite) ; clic droit efface (*Not bound*) ; le combat annule l'attente, le clavier n'est pas bloqué, aucune erreur Lua (ADDON_ACTION_BLOCKED compris) |

## Eau et nourriture du mage (#47)

**Seul**, avec n'importe quel mage (sans Buff Digger) :

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 120 | Icônes en mode *All*, un mage de niveau ≥ 10 en vue ; perso de niveau 20 | Deux icônes de plus (*Conjure Water*, *Conjure Food*), jamais grises, vertes ni orange ; dans Get buffs, le chiffre = le rang que je peux boire (≤ 3 au niveau 20) ; survol : « Rank N (usable from level …) » |
| 121 | Clic sur l'eau (MP), puis Maj+clic sur la nourriture (/s), dans chaque ton | Le message parle d'eau ou de nourriture, pas de buff ; lien cliquable, puis « (lvl 20) » (« niv. 20 » en français) ; rien n'est coupé |
| 122 | Ctrl+clic Arcane Intellect + eau, puis la flèche | Un seul MP, la phrase du buff puis celle de l'eau |
| 123 | Juste après la demande d'eau | Sa ligne Get buffs est dorée tout de suite, avec l'icône de l'eau à la place de la coche ; survol : « Asked: Conjure Water » ; *Thank* = MP + `/merci`, sans « buff » ; la croix ferme sans rien envoyer ; sans clic, la ligne part après 5 min |
| 124 | Icône *Best* et touches *Ask the best buff around me* / *Ask my target for a buff*, sur un mage, buffs déjà tous pris | Jamais d'eau ni de nourriture : seul le clic sur leur icône les demande |
| 125 | Ancien profil dont j'avais modifié les priorités | Eau et nourriture en bas de la liste, décochées ; un profil jamais touché : cochées (eau seulement pour une classe à mana) |
| 126 | Infobulle du joueur, menu clic droit, `/bd spells`, Give buffs sur mon mage | Aucune erreur Lua ; le menu propose l'eau avec son rang ; Give buffs ne propose jamais d'eau |
| 127 | `/run InitiateTrade("target")` collé à un joueur (≤ 10 m) | Note seulement : une demande d'échange part-elle ? (au premier essai de T0, rien ; non utilisé par l'addon) |

**À deux Buff Digger, plus tard** (un ami ou deux comptes) :

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 128 | Mon mage reçoit une demande d'eau d'un joueur de niveau 23 | Ligne Requests avec l'icône de l'eau et le chiffre 3 (ou moins si je n'ai pas acheté ce rang) |
| 129 | Clic sur l'icône d'eau | Le **rang 3** est invoqué (bouton par ID de sort, pas un rang plus haut) ; l'icône quitte la ligne ; clic sur le nom = cible, puis échange ouvert à la main |
| 130 | Le demandeur à jour, mage déjà connu comme Buff Digger, première demande d'eau | MP **et** Requests une fois ; la demande suivante : Requests seule, pas de MP |
| 131 | Le mage avec une version d'avant #47 | Le demandeur envoie toujours le MP pour l'eau ; une demande de buffs seuls reste silencieuse |

## Get buffs en combat (#46)

Get buffs ouverte, avec au moins une ligne ambrée (demande envoyée) et une ligne dorée (*Thank*) ; un mob à taper.

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 140 | Avant tout : `/run local b=CreateFrame("Button",nil,BuffDiggerNearby.rows[1]); b:SetAllPoints(); b:SetScript("OnClick",function() print("clic ok") end)` puis entrer en combat et cliquer sur la première ligne | « clic ok » s'affiche en combat : un bouton non sécurisé enfant d'une ligne sécurisée répond (sinon : noter, le *Thank* en combat ne marche pas, plan B = petite fenêtre Thanks en combat) ; `/reload` ensuite |
| 141 | Entrer en combat | Get buffs reste à l'écran, telle quelle ; Give buffs et Requests se cachent ; aucune erreur « Interface action failed because of an AddOn » ni ADDON_ACTION_BLOCKED |
| 142 | En combat : clic gauche, Maj+clic, Ctrl+clic, clic droit sur une icône | Icônes grises ; rien ne part (ni MP ni /s), aucune cible, aucun menu, aucune erreur |
| 143 | En combat : clic gauche sur un nom (ligne non dorée) | Le joueur est ciblé par son nom (`/target Prénom`) ; s'il est parti, rien ou un homonyme (noter) |
| 144 | En combat : *Thank* sur la ligne dorée, puis Maj+*Thank* sur une autre | MP (ou /s) + `/merci` partent ; la ligne perd sa bande dorée tout de suite ; aucune erreur  ; le clic sur son nom ne cible plus personne jusqu'à la fin du combat (voulu) |
| 145 | En combat : la croix d'une ligne ambrée | Rien n'est envoyé, la bande disparaît |
| 146 | En combat : molette, flèches, [-] du groupe, flèche de tri, poignée de taille, glisser la fenêtre, croix de fermeture de la fenêtre | Rien ne bouge, la fenêtre ne se ferme pas, aucune erreur ; le cadenas marche toujours |
| 146b | Commencer à glisser (ou tirer la poignée de) Get buffs, prendre l'aggro, relâcher en combat ; puis la touche *Get buffs* ou `/bd get` en combat | La fenêtre s'arrête là où elle est, aucune erreur ; la touche dit « Can't change that in combat. » et la fenêtre reste |
| 147 | Un joueur entre ou sort de vue en combat ; un buff demandé arrive en combat | La liste ne change pas ; à la sortie du combat : nouvelles lignes, tri, icônes en couleur, la ligne du buff arrivé devient dorée |
| 148 | Sortir du combat, cliquer une icône | La demande part normalement, au bon joueur |
| 149 | Style *Minimal* en combat ; touche *Thank the last player who buffed me* en combat | Le fondu marche ; la touche remercie, la ligne dorée reste dorée jusqu'à la fin du combat (seul le bouton l'éteint), aucune erreur |

## Notification des demandes reçues (#50)

**À deux Buff Digger** (un ami ou deux comptes), hors instance ; A demande, B (un prêtre) reçoit :

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 150 | Fenêtre Requests de B fermée ; A clique sur Robustesse au-dessus de B | Chez B : le son, puis une ligne dans le chat « [Buff Digger] A asks you for [Power Word: Fortitude]. Ctrl + right-click… /bd requests » ; le lien du sort s'ouvre au clic ; rien ne s'ouvre tout seul |
| 151 | A redemande dans les 10 s, puis après 10 s | Dans les 10 s : ni son ni ligne ; après : une nouvelle ligne |
| 152 | Fenêtre Requests de B ouverte ; A demande | Le son et la ligne dans Requests, **pas** de ligne dans le chat |
| 153 | B en combat (fenêtre fermée) ; A demande | La ligne arrive dans le chat, aucune erreur Lua, rien d'autre à l'écran |
| 154 | B décoche *Chat line when a request arrives* (*Requests & Thanks*) ; A demande | Le son seul, pas de ligne ; la case garde sa valeur après `/reload` |
| 155 | Bouton de la minicarte de B caché (minicarte masquée, ou addon de rangement des boutons) ; A demande | La ligne du chat suffit à savoir qu'une demande attend ; `/bd requests` ouvre la fenêtre. Noter si le chiffre reste visible quelque part (compartiment d'addons, rangement) |
| 156 | Le son à côté d'une vraie invitation de groupe | Noter si on les confond encore une fois la ligne présente (sinon : un son distinct, à rouvrir dans #50) |
| 157 | A demande Robustesse + Esprit divin (Ctrl+clic) | Une seule ligne, pour le premier buff ; les deux icônes dans Requests |
| 158 | En ville, trois joueurs Buff Digger demandent en quelques secondes | Une ligne par joueur, pas plus ; noter si c'est trop |

## Role play selon la classe (#51) — *Tone* : Role play, en anglais puis en français ; remplace la 2e moitié de la 102

| # | Test | Ce qu'on doit voir |
|---|---|---|
| 160 | Demander un nouveau buff à un paladin, un prêtre, un druide, un mage | Une phrase de sa classe : la Lumière (paladin), la foi ou la prière (prêtre), la nature ou les bois (druide), les arcanes (mage) ; lien du sort cliquable |
| 161 | Rang supérieur (*upgrade*) puis rafraîchissement (*refresh*) chez ces quatre classes | Une phrase de sa classe aussi : la 102 attendait encore la phrase RP neutre pour ces deux cas |
| 162 | Paladin : remplacer sa bénédiction (*replace*) | Une phrase de paladin (la Lumière, la bénédiction) |
| 163 | Ctrl+clic deux buffs d'un prêtre (Fort + Esprit), puis d'un druide (Marque + Épines) | Un seul MP, une phrase de sa classe, les deux liens |
| 164 | Mage : eau, nourriture, puis les deux | Une phrase de mage (arcanes, « magus » / « maître des arcanes »), le lien et le niveau (« lvl 23 », « niv. 23 ») |
| 165 | *Thank* après un buff de chacune des quatre classes | Le merci est de sa classe (« Light bless you! », « Cenarius vous garde, l'ami ! »…), la fin reste neutre et jamais celle de la demande |
| 166 | Mage : Ctrl+clic *Arcane Intellect* + l'eau, flèche d'envoi | Un seul MP, les deux liens et le niveau, aucune erreur Lua (le repli vers le sac neutre, pour une partie absente du sac de classe, n'est vérifié que par le test sans le jeu : un paladin ne peut pas cocher deux bénédictions) |
| 167 | Mêmes demandes en Casual puis en Polite | Aucune touche de classe : seul le Role play en a |
| 168 | *Write to players in* : Deutsch, Role play, demande à un druide | Phrase Polite allemande, pas d'anglais ni de français |
| 169 | Relire les phrases envoyées (Yann) | Rien ne sonne faux ni ridicule ; noter les phrases à corriger dans l'issue #51 |
