# Cour de code et PICO-8

Pico-8 est un moteur de jeu vidéo permettant la création de jeu complet avec d’énorme contrainte. 

On peut le voir comme un équivalent Processing version Unity3D, pour un équivalent open source → [Tic80](https://tic80.com/).

Idéal pour apprendre des bases de code et simplifier le procédé créatifs. 

- ⚠️  Ce logiciel n’est pas open source - 15$ ou [-80% étudiant](https://www.lexaloffle.com/info.php?page=schools) → 3$ ~> ☕️☕️
    
    Il existe des alternatives gratuites (TIC-80, PICOLOVE etc)
    

### Specs:

- **Affichage -** 128x128 16 colours
- **Taille Cartridge -** 32k
- **Sons -** 4 channel chip blerps
- **Code -** Lua
- **Sprites -** 256 8x8 sprites
- **Map -** 128x32 cels
- **Inputs** - 6 boutons

## Liens utiles

- Cheatsheet - [https://wh0am1.dev/pico8-api/](https://wh0am1.dev/pico8-api/)
- Wiki - [https://pico-8.fandom.com/wiki/Pico-8_Wikia](https://pico-8.fandom.com/wiki/Pico-8_Wikia)
- Tutos FR - [https://fairedesjeux.fr/](https://fairedesjeux.fr/)
- Collection d’outils - [https://github.com/outkine/pico-kit](https://github.com/outkine/pico-kit)
- Liste de resources utiles - [https://github.com/pico-8/awesome-PICO-8](https://github.com/pico-8/awesome-PICO-8)
- Bonnes pratiques - [https://web.archive.org/web/20190406014820/http://blog.jvscott.net/post/128051478244/clear-code](https://web.archive.org/web/20190406014820/http://blog.jvscott.net/post/128051478244/clear-code)
- [https://mboffin.itch.io/gamedev-with-pico-8-issue1](https://mboffin.itch.io/gamedev-with-pico-8-issue1)
- https://github.com/Divoolej/picobu

Pico a un comportement de base un peu particulier, plusieurs mode de rendu sont disponible. Les plus importants sont, le mode terminal et le mode éditeur. Nous pouvons basculer de l’un à l’autre en appuyant sur la touche échappe `esc`. Le mode éditeur nous permet d’éditer tout les assets du jeux, le code, les sprites, les tiles, les fx et les musics. Le terminal lui se comporte comme un terminal classique, cest une representation non graphique de l’ordinateur, en l’occurrence de l’instance du logiciel pico. Le troisième important est le mode jeu `cmd` + `r` ou run en mode terminal.

## Installation de base

Lors du lancement du logiciel Pico, le projet est vierge. La commande `folder` vous permet d’afficher le dossier racine du projet. c’est l’emplacement qui contiendra tous vos projet. Lors de la première ouverture du logiciel, le dossier sera vide. Si vous enregistrez votre projet sans spécifier de chemin (`save *nom_de_fichier*` en mode terminal ou simplement `cmd` + `s`), le projet s’ enregistrera dans une fichier avec l’ extension `*.pico*`, par exemple *`nom_de_fichier.pico`.* Ce fichier contiendra l‘entièreté du projet (code, tile, spite, music et fx). Le fichier pico du projet est éditable dans n’importe quel éditeur de code/text, mais attention, un accident est très vite arrivé lors de la sauvegarde du projet.  Nous avons également la possibilité d’importer un fichier externe pour séparer le code et pouvoir coder dans des conditions plus confortable, comme dans VSCode par exemple. Grace à la commande `#include code*.lua*`, nous pouvons rajouter un fichier externe uniquement pour le code, finis les conflits. 

voici deux exemple de structure de dossier possible.

**Exemples :**

Template par défaut

```csharp
cart.p8
```

```lua
pico-8 cartridge // http://www.pico-8.com
version 38

__lua__

function _draw()
    cls(7)
    spr(0, 60, 60) -- dessine un sprite
end

__gfx__
00000000009999900099999000999990000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000009999900099999000999990000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00700700009999900099999000999990000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00077000000666000066660000066660000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00077000006666600006666000066600000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00700700000666000066660000666660000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000606000060060000060060000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000606000000060000060000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000066000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000060600000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000060600000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000060060000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000060006000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000060006000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000060060000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000060000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000006660000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000006006600000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000006660600000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000006600000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000660000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000006066000000006000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000006066000000006000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000660000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
__sfx__
00010000000000000000000000003105000000000000000000000000000000000000000002c050000003725037250000003725037250372501805018050180501a05020050240500000000000000000000000000
```

Template avec un fichier code séparé → https://github.com/RobinMoretti/Pico8-starterkit

```csharp
ProjetPico/
├── cart.p8
└── app.lua
```

```lua
pico-8 cartridge // http://www.pico-8.com
version 38

__lua__

#include app.lua

__gfx__
00000000009999900099999000999990000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000009999900099999000999990000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00700700009999900099999000999990000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00077000000666000066660000066660000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00077000006666600006666000066600000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00700700000666000066660000666660000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000606000060060000060060000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000606000000060000060000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000066000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000060600000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000060600000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000060060000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000060006000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000060006000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000060060000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000060000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000006660000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000006006600000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000006660600000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000006600000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000660000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000006066000000006000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000006066000000006000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000660000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
__sfx__
00010000000000000000000000003105000000000000000000000000000000000000000002c050000003725037250000003725037250372501805018050180501a05020050240500000000000000000000000000
```

```lua
function _init()

end

function _draw()
    cls(7)
    spr(0, 60, 60) -- dessine un sprite
end
```

- Installez un plugin VSCode comme [pico8-ls](https://marketplace.visualstudio.com/items?itemName=PollywogGames.pico8-ls) pour avoir de l’auto complétion et la définition des fonctions facilement consultable

## Commandes et raccourcis

**Dans le terminal :**

`splore` - permet d’explorer des jeux Pico-8

`help` - affiche les commandes de bases 

`reboot` - relance la console virtuel

`ls` - affiche les fichiers dans lequel se trouve le terminal

`cd <**DIRNAME**>` - permet de changer d’emplacement le terminal

`load` - charge une cart 

`folder`  - affiche l’emplacement du fichier 

`run`- lancer le jeu 

`save` - sauvegarde le jeu

`alt`+`enter`- active/desactive le plein écran

**Dans le terminal :**

`esc` - Toggle entre la vue terminal et l’éditeur

`cmd` + `r` - lancer le jeu 

# Coding

Pico8 est basé sur le langage Lua, un code populaire supporté sur de nombreuse plateformes.

## Quelques Termes

Statements 

## Les types

Toutes les variables ont des types. Ces types ne changes plus une fois définis. En Lua, le type est défini lors de la première initialisation d’une variable. 

```lua
a_variable; -- type nil
another_variable = 10; -- type number
another_great_variable = "blablabla"; -- type string
```

### *nil*

`nil` est un équivalent à `null` et `undefined`. 

C’est le type de variable qui permet de comprendre qu’une variable est vide, non-définie, null, nill. Il est notamment souvent visible lorsque le code est cassé et que l’erreur affiche que l’opération ne peut pas être effectué car les types ne correspondent pas. 

```lua

```

### *boolean*

Les booléens sont des variables qui ne peuvent être que `true` ou `false` (0 ou 1)**.** 

Ils sont utiles pour conditionner des actions.

```lua
ghost_is_visible = true;

if ghost_is_visible == false then 
	print("C'est vide ici, non ?");
else
	print("AAAAAAaaaaaaaaa IiiiiiIIIiiiiiiih");
end
```

### *number*

Les nombres sont des nombres entiers ou decimals. 

valeur max: `-32768.0` valeur min: `32767.9999847412109375`

```lua
life_point = 10;

life_point = life_point - 1;

if life_point == 0 then
	print("you are dead")
end
```

### *string*

Les chaines de caractères sont des ensembles de lettres (y compris les espaces  ``). Afin des les différencier avec du code, il faut les insérer entre des **`“`** ou des `‘`. 

Si vous souhaiter intégrer les mêmes guillemets à l’intérieur de cette chaine de caractère, vous devez alors “échapper” les guillemets (grâce aux antislashes `\`) pour qu’ils soient considéré comme des caractères et non comme du code.

```lua
print("Vous voyez de qui je parle ?");

print("Oui, celui qui fait toujour des \"guillemets\" avec ces doigts lorqu'il parle");
																		 		^						^
```

### *function*

Une fonction est un ensemble d'instructions qui peuvent être exécutées en l'appelant, une fois déclaré. 

Le comportement d'une fonction est donc unique et paramétrable (via les paramètres).  Les fonctions peuvent également retourner une valeur. 

Les fonctions sont notamment utiles lorsque que du code se répète ou lorsque nous désirons regrouper un ensembles d’instructions représentant une chose entière et nommable.

```lua
number = 0;

print("Compte jusqu'a dix avant de venir nous chercher, ok ?");
print("Ok ok...");

function count_and_yield_it()
	number += 1;
	print(number .. "...");
end

function count_multiple_time(how_much)
	for i = 0,how_much do
		count_and_yield_it();
	end
end

count_multiple_time(10);
```

### *table*

Un tableau est une variable contenant un ensemble non prédéfini de donnée indexé. Ils sont aussi connu sous le nom de dictionnaire, liste (`array`, `list`, `table` etc). Par défaut ils sont indexé automatiquement et numériquement mais nous avons la possibilité de les indexé via des chaines de caractère. Ils nous permettent de ranger de la donnée mais également de représenter des ensembles, des entités nommées et logiques, des objets. 

```lua
room = { "lit", "bibliothèque",  "tapis", "TV" }
kitchen = { "four", "plaques électriques",  "évier", "frigo" }
--							1			 				2								 3				4				
print(kitchen [4]); // "frigo"
```

Une fois créé, les éléments contenus dans un tableau peut être accédé de plusieurs manières : 

- via leur index numérique, comme dans l’exemple précédent ````````kitchen**[2]**`
    
    Contrairement à la plus part des codes, l’index d’un tableau commence par 1 et non 0. 
    
- via leur index textuel, nommé et là nous avons deux manières
    - via le point, que nous pouvons traduire par “à l’intérieure de” `flat.latitude`
    - via une chaine de caractère (comme dans l’exemple suivant) `flat[”latitude”]`
    

```lua
flat = {
	longitude = 48.833246,
	latitude = 2.369389,
	postal_adress = {
		code_postal = "45000",
		adress = "18 rue dupont",
		ville = "Orléans",
	},
	rooms = { room, kitchen }
}

print(flat.postal_adress.ville); // "Orléans"
print(flat["postal_adress"]["ville"]); // "Orléans" 
-- les deux méthodes sont identiques

flat["postal_adress"]["ville"] = "Marseille"
print(flat["postal_adress"]["ville"]); // "Marseille"

print(flat.rooms[2][4]); // "frigo"
```

La taille d’un tableau peut varier dans le temps. Il peut être créé vide puis au fur à mesure du temps, grandir ou rétrécir. 

Pour connaitre la taille d’un tableau, il nous suffit de rajouter un `#` précédent le tableau.

```lua

numberSequence = {2, 3, 5, 7, 11}
-- indexes :      ^1	^2 ^3 ^4 ^5 								
print(#numberSequence)  -- affichera "5"

-- Méthode pour ajouter un élément à la fin d'un tableau
numberSequence[#numberSequence+1] = 13
-- {2, 3, 5, 7, 11, 13}
--                   ^

-- Deuxième méthode d'ajout
add(numberSequence, 17, 3);
-- {2, 3, 17, 5, 7, 11, 13}
--         ^          
--  indexe 3          

-- méthode pour supprimer des éléments d'une liste
numberSequence[7]=nil
-- {2, 3, 17, 5, 7, 11 }
--                     ^ ~~13~~         

-- deuxième méthode de supression
del(numberSequence, 17); -- supprime le premier élément correspondant
-- {2, 3, 5, 7, 11 }
--      ^ ~~17~~  

```

```lua
foule = {
    {
        position_x = 120,
        position_y = 60,
        sprite_number = 1,
        update_frame_limit = 0,
    }
}

function _draw()
    cls();

    for i=1, #foule do
        draw_sprites(foule[i])
    end

    if btn(0) then
        add(foule, {
                position_x = 120,
                position_y = 60,
                sprite_number = 1,
                update_frame_limit = 0,
            })
    end
end

function draw_sprites(character)
    spr(character.sprite_number, character.position_x, character.position_y);

    character.position_x = character.position_x - 1;
end
```

## Functions

Une fonction est un ensemble de commande, déclaration prédéfini, réutilisable. 

Il faut dans un premiers temps la définir. Un fois défini, il suffi de la rappeler via son nom et de lui rajouter `()` s’il n’a pas de paramètre pour l’exécuter. 

```lua
function crier()
	print("YYYYYYYYYAAAAaaaaAAAAaaaaaaaoooOOOoOoOoOo");
end

crier(); -- affichera YYYYYYYYYAAAAaaaaAAAAaaaaaaaoooOOOoOoOoOo
```

Les fonctions peuvent posséder des paramètres. ces paramètre seront remplacé par ceux renseigné lors de sont exécution.

```lua
function parler(volume)
	if volume < 0 then
		print("...");
	else if volume > 0 && volume < 5 then
		print("Oui j'aime le bon café, équitable et bio.");
	else volume >= 5 then
		print("OUIII, JAIME LE BON CAFE OK ?!! SURTOUT L'ÉQUITABLE ET LE BIOOOOO !");
	end
end

parler(6); -- affichera OUIII, JAIME LE BON CAFE OK ?!! SURTOUT L'ÉQUITABLE ET LE BIOOOOO !
parler(1); -- affichera Oui j'aime le bon café, équitable et bio.
parler(-1); -- affichera ...
```

Elle peuvent également **retourner** une valeur.

## CONDITIONS

## LOOPS

```lua
t = {111, 222, 333}
for k, v in pairs(t) do
  print(k..': '..v)
end
-- 1: 111
-- 2: 222
-- 3: 333

t = {n=42, x=100, y=200}
for k, v in pairs(t) do
  print(k..': '..v)
end
-- x: 100
-- y: 200
-- n: 42
```

```lua
-- note this is only guaranteed to work correctly with
-- a table that has no duplicate values, except nil gaps
t = {1, 3, nil, 5}
add(t, 7)
add(t, 9)

for v in all(t) do
  print(v)  -- prints 1, 3, 5, 7, 9
end

function no_primes(t)
  for e in all(t) do
    if is_prime(e) then
      del(t, e)
    end
  end
end
```

```lua
tbl = {2, 3, 5, 7, 11}
for v in all(tbl) do
  print(v)
end

tbl = {a=1, b=2, c=3}
for k,v in pairs(tbl) do
  print(k.."="..v)
end
```

```lua
-- draws 16 color bars
for c=0,15 do
  rectfill(c*8, 0, c*8+7, 127, c)
end

-- prints 1, 3, 5, 7, 9
for i=1,10,2 do
  print(i)
end
```

## **Opérateurs**

**Opérateurs Relationnels**
- `+` addition
- `-` soustraction
- `*` multiplication
- `/` division
- `^` puissance
- `%` modulo
- `<` inferieur de …
- `>` superieur de …
- `<=` inferieur ou égale à …
- `>=` superieur ou égale à …
- `~=` différent de
- `==` égale à

**Opérateurs Logiques**
- `and` et
- `or` ou
- `not` différent de

- `#list` affiche la taille du tableau
- `"A".."B"` ajoute deux chaine de character ensemble

## Exemples:
[https://github.com/RobinMoretti/Pico8-exemples](https://github.com/RobinMoretti/Pico8-exemples)

**Comments and Statements**
[examples | p5.js](https://p5js.org/examples/)
