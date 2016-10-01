#Version Française
(English version below)


#Aide pour DuckHunt :
Le but du jeu est de tuer les canards dès que vous les voyez ! C'est un peu un fps, mais pour discord :°)

##Les commandes disponibles sont les suivantes :

###Commandes joueur:

!bang      Pour (tenter) de tuer le canard qui est apparu. Ne pas tirer quand il n'y a pas de canards, sinon...

!reload    Recharge ou décoince votre arme

!duckstats Affiche les statistiques DuckHunt

!shop [N° ITEM] \<argument\> Permet d'acheter des items à l'aide de points d'experience.

!top \<Nombre de joueurs maxi\> Affiche les meilleurs scores

!aide Affiche l'aide

!ping Vérifie si le bot est connecté



###Commandes admin serveur:
!claimserver Vous définit comme administrateur du serveur

!addchannel Ajoute la channel courante a la liste des channels ou le bot est actif

!delchannel Supprime la channel courante de la liste des channels ou le bot est actif

!coin Fait apparaitre un canard

!info Affiche des informations sur le channel en cours

!set Change les préférences du bot pour le serveur

!duckplanning Permet de voir les temps avant les prochains canards et les canards déjà passés. Les canards à venir ont des nombres négatifs

!dearm Confisque une arme. Elle ne sera PAS rendue a l'armurerie

!rearm Rends son arme à une personne désarmée

!giveexp Donne de l'experience à un joueur. Accepte les nombres négatifs.

!purgemessages Supprime les derniers messages de la channel, afin de la rendre blanche comme neige (max. 500 messages)

###Commandes admins globaux:
!giveback Donne aux joueurs leurs armes et des chargeurs, comme à minuit !

!nextduck Envoie par MP le temps avant l'apparition et la channel du prochain canard


###Liste des items dans le shop:

N°1 Ajoute une balle a votre arme (7 exp)

N°2 Ajoute un chargeur à votre réserve (13 exp)

N°3 Munitions AP qui doublent vos dégâts pour 1 journée (15 exp)

N°4 Munitions Explosives qui triplent vos dégâts pour 1 journée (25 exp)

N°5 Rachat d'arme confisquée (40 exp)

N°6 Achat de graisse pour réduire l'enrayement de l'arme de 50% (8 exp)

N°12 Achat de vêtements de rechange qui annulent l'effet du seau d'eau (7 exp)

N°16 Seau d'eau, empêche \<argument\> de chasser avec des vêtements mouillés pour 1 heure (10 exp)

N°17 Sabote l'arme de \<argument\> (14 exp)

N°18 Vous donne de l'exp a chaque mort, pendant 1 semaine, le nombre étant le nuiveau du tueur /2 (10 exp)

N°20 Appeau : attire un canard dans les 10 prochaines minutes. (8 exp)

N°22 Détecteur de canards : vous avertit lorsque le prochain canard apparait sur le channel (5 exp)

N°23 Invoque un canard mécanique (faux canard), 75 secondes aprés la commande sur le chan (50 exp)

##Comment inviter le bot sur mon serveur:

Allez sur ce lien : https://discordapp.com/oauth2/authorize?&client_id=187636051135823872&scope=bot&permissions=-1
Puis sélectionnez les permissions suivantes :
- Changer de pseudo
- Lire les messages
- Envoyer des messages
- Gerer les messages
- Intégrer des liens
- Mentionner @everyone
- Se connecter
- Envoyer des messages TTS

Dans n'importe quel channel, tapez !claimserver.
Puis, une fois les channels ou vous souhaitez activez le bot définits, allez dans chacun d'eux taper !addchannel.
Réglez les préférences avec !set
C'est tout ;)

Pour le support du bot, rejoignez notre discord > https://discord.gg/2BksEkV, ou envoyez une issue sur github > https://github.com/DuckHunt-discord/DuckHunt-Discord/issues
English version

#Help for DuckHunt :

The goal of this game is to shoot the ducks as soon as they appear. It's like an FPS, but for Discord!

Available commands follow:

##Player commands

!bang To (try to) kill a duck. Don't shoot when there are no ducks, otherwise...

!reload Reloads or unsticks your weapon

!duckstats Displays your DuckHunt statistics

!shop [ITEM #] \<argument\> Allows you to buy items for exp points

!top \<max number of players\> Displays the high scores

!help Shows the help message (Usually a link to this page)

!ping Pings the bot to see if it is connected

##Server Admin Commands:

!claimserver Labels you as server administrator

!addchannel Adds the channel you are messaging in to the list of active channels. It will enable the bot in the channel.  

!coin Spawns a duck

!info Displays information about the current channel

!set Changes bot settings for the current server

!duckplanning Displays a schedule showing when the previous ducks appeared and when the next ducks will appear. Negative values indicate ducks that have yet to appear. Times are in minutes.

!dearm [player] Takes a weapon from someone (bans them from using the bot). The weapon will NOT be given back. See !rearm

!rearm [player] Gives a dearmed player his weapon back (unbans them).

!giveexp Gives a player a certain amount of exp points.  Use a negative value to steal exp points from a player.

!purgemessages Delete all messages from the channel (max. 500 messages)

##Global Admin Commands:

!giveback Give back everything, from chargers to weapons (except to dearmed people)

!nextduck Send using private messages the next duck to spawn in every channel.

##List of Shop Items:

N°1 Add a bullet to your weapon (7 exp)

N°2 Add a charger to your weapon (13 exp)

N°3 AP Ammo: doubles your damage for one day (15 exp)

N°4 Exploding Ammo: triples your damage for one day (25 exp)

N°5 Buy back your confiscated weapon (40 exp)

N°12 Buy some new clothes: nullifies the water bucket effect (7 exp)

N°16 Water bucket: wets the clothes of \<argument\>, stopping them from hunting for 1 hour (10 exp)

N°17 Sabotage the weapon of \<argument\> (14 exp)

N°20 Decoy: attracts a duck in the next 10 minutes (8 exp)

N°22 Duck detector: will PM you when the next duck spawns on the current channel. Single time use. (5 exp)

N°23 Create a mechanical (fake) duck 75 seconds after the command is used (50 exp)

## Explanation of !set settings :

SCactif > Enable Super Ducks (True/False)

SCchance > Chance for a duck spawned to be a super duck

SClevelmultiplier > Exp multiplier for super ducks

SCviemax > Maximum number of shots to kill a super duck

SCviemin > Minimum number of shots to kill a super duck

canardsJours > number of ducks per day

deleteCommands > If the bot should delete commands entered to prevent spam [won't work on your server, I haven't quite figured how to do it with 2FA)

duckChanceLeave > Chance for duck to leave after a missed shot

duckLeaves > if the ducks can leave after a missed shot

expParCanard > exp awarded by duck

findObjects > Can hunters find some useless objects in the wood ?

global > Mark the server as global, will have every channel share the same scores. Chanel scores won't be deleted, but everybody will restart from scratch

lagOnBang > Thime before the bot edit the BANG message to show the result of a shot

lang > Lang used by the bot (en/fr)

malusFauxCanards > When a player post a fake duck (write the duck message), should he be punished (experimental)

pmMostMessages >Should the bot respond by PM for non essentilals commands to prevent spam (!reload, !duckstats...)

randomCanard > Randomize the duck text

tempsAttente > time in seconds before a duck fly away
trefleMax > Max exp awarded (by duck) with the 4 leaf clover

trefleMin > Min exp awarded (by duck) with the 4 leaf clover


##OMG I LOVE IT ! How to get DuckHunt on my server:

Go to this link : https://discordapp.com/oauth2/authorize?&client_id=187636051135823872&scope=bot&permissions=-1 Then select the folllowing permissions :

Change Nickname
Send messages
Manage messages
Mention Everyone
Read messsages
Send TTS messages
Embed Links
Connect

Type !claimserver in any channel to confirm. Type !addchannel in each channel where you want the bot to be enabled.  You only need to type this once per channel.  You can set the language with !set lang en if you wish.  

For the bot support, join our discord > https://discord.gg/2BksEkV, or open an issue on GitHub > https://github.com/DuckHunt-discord/DuckHunt-Discord/issues