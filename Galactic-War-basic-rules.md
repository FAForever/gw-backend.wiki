# General set-up
## Playing Field: The Universe
The universe is initially created from 300 randomly placed solar systems. Each solar system has 5-7 planets. Planets have a few attributes like the distance to their sun, the size, the main ground on the surface which will impact the kind of FA map, that will be chosen for battles on this planet.

Solar systems are usually connected with a quantum gateway to their nearest neighbours. In certain cases (if it was found to be more tactical challenging) additional connections can be created or nearest neighbours can be disconnected. In general rule, each solar system is at least reachable from two others. Of course all solar systems are somehow linked into the quantum network and therefore traversable.


## Start of Game
The game starts in a procedurally generated universe. All planets are equally distributed among the four factions. We are trying to setup all factions with a connected realm, but due to the restrictions of the solar system connections, this is not 100% possible.


## End of Game
The game ends, if one faction conquers all planets in all solar systems and defends all planets under assault. In this case, no other faction has a starting point for a new assault, so no more assaults can be initiated, making the total ownership of the winning faction permanent.

If the game has ended, a new season will start, probably with a changed set of rules.


# Roleplaying Elements

## Character Creation
If a player joins galactic war for the first time of the running season, he needs to choose a faction. A player can not change this faction for the running game (but of course he can choose a different one in the next season). 

Upon character generation, the server will offer the player 5 randomly generated names of which the player has to choose one. This name will represent the player in the game, the account name is not visible.

The created character starts with the lowest rank of the factions hierarchy, with 0 experience points and with a starting amount of credits.

If a character dies, the player can create a new character (while skipping the faction selection). To prevent your character from dying, you can perform a recall.

## Recalling
> In order to understand the world, one has to turn away from it on occasion.<br>
> _― Albert Camus_

Not every battle is a life-or-death struggle. If your opponent has outmached you and is preparing his final strike, you still have the chance to perform an emergency recall. If you activate it, it works like a teleport. Once it has charged up, it brings you back into your homeworlds, where you are safe. Match-wise it has the same effect as dying, but you can keep your experience, rank and credits. Especially in team games it's a mixed blessing. Recalling will give up your position and endanger your teammates. So proof yourself. What are you? Coward or killer?

## Ranks & XP
With every battle you survive, you will gain experience. With enough experience you will be promoted to higher ranks in your faction. For now, the rank is just the galactic war-counterpart of your global rating.


## Credits & Reinforcements
Reinforcements are not yet implemented.


# Planetary Assault

To conquer a planet, a faction needs to run a successfull assault on a planet.
This makes the planetary assault *the* key process in Galactic War. 

## Summary

Phase | Short description
----- | -------
Initiation | A new assault is validated and set up
Participant gathering | Attackers and defenders join or leave the assault until the timer runs out
Match | The assault is played out in a Forged Alliance match
Result processing | Parsing the match results and applying them to the universe


## Initiation

To conquer a planet, every active character can start an assault on any planet, if the following conditions are met:

Condition | Description
--------- | -----------
Free for battle | The initiating character can not be participating in another assault at the same time.
Not your planet | The planet is currently owned by a different faction than the attacker's faction.
Planet in reach | A planet is in reach, <br> a) if the attacker's faction already owns a planet in the same solar system or <br> b) if the attacker's faction owns a solar system (= all planets of it), which is connected to the solar system of the selected planet.
No running assault | A player can't start an assault on a planet, if there is an unfinished assault in progress.
Protected | After every assault, a planet is protected from further assaults for a short period of time.

## Participant Gathering
Once the assault is set up, the game progress is 0% and the initiator is set up as an attacker. Depending on the map size of this planet, a predefined number of defenders and additional attackers can join the assault. The phase ends and the match starts if the game is full (all slots are occupied) or if the time triggered progress has reached 100%. Until then every attacker or defender can leave the assault. However, if the last attacker leaves the assault, the defenders win automatically.

The game progresses time based. The more participants in the battle, the faster the progress goes along. Especially relative superior numbers on any side (i.e. 4 attackers on 1 defender) makes the progress increase faster. This adds some tactical elements about how to split the faction player resources.

It is important to understand that it is not required to have equal numbers of attackers and defenders to enter the match phase.

## Match
_Note: This phase is skipped if there participan gathering phase ends with 0 attackers or 0 defenders._

The galactic war server starts matchmaking with the participants of the assault. It sets up the map (corresponding to the planet), the featured mod (faf with some additional gw-elements), the teams, etc.


## Result Processing
After the match, the winning faction becomes or remains owner of the planet. The planet is now protected for a short period of time. Surviving characters now gain experience and credits based on their achievements (did they win? did they kill an enemy ACU? etc.)