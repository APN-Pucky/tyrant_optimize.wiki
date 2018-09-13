## Sim

Flag | Info | Example
---|---|---
effect| specify global effects | 'effect "Devour"' or '-e "Devour"'
yeffect| specify your fortresses | 'yeffect "Phobos Station, Lightning Cannon"' or 'yf "Phobos Station"'
eeffect| specify enemy fortresses | 'eeffect "Phobos Station, Lightning Cannon"' or 'ef "Phobos Station"'
ye| specify your effects | 'ye "Plasma Burst"'
ee| specify enemy effects | 'ee "Progenitor Tech"'
target| limit winrate | 'target 98'
-t| specify the amount of threads for tuo | '-t 4'
vip| specify vip cards | 'vip " HyperSec Hunter, Ymir of the Void"'
+hm| use harmonic mean | '+hm'
timeout| stop the sim after _n_ hours | 'timeout 0.5'
-m| specify a faction for a mono deck sim | '-m xeno'

## Order
Flag | Info | Example
---|---|---
random| play randomly (**default**)| 'random'
ordered| play ordered, meaning always playing the furthest to the front card, from 3 card hand | 'ordered' or '-r' or 'enemy:ordered'
exact-ordered| play in exact order| 'exact-ordered' or 'enemy:exact-ordered'
flexible| play flexible, meaning always playing the card with best random winrate at current state (estimated by 3 random sims with _flexible-iter_ iterations)| 'flexible' or 'enemy-flexible'
flexible-iter| set the iteration number for flexible (**default**=20,**integer**)| 'flexible 10'


## Card Selection

Flag | Info | Example
---|---|---
-o=| specify path to inventory file | '-o="data\ownedcards2.txt"'
-o| equals '-o=data/ownedcards.txt'| '-o'
-o-| don't use inventory file | '-o-'
fund| run fund sim with the specified amount of SP | 'fund 9999'
keep-commander| keeps current commander | 'keep-commander' or '-c'
dom-maxed| sim all maxed dominions | 'dom-maxed' or 'dominion-' or 'dom-'
dom-owned| sim dominions in inventory | 'dom-owned' or 'dominion+' or 'dom+'
dom-none| don't sim dominions, but use the dominion from passed deck | 'dom-none'
factions/mono| specify which factions should be used | 'factions progenitor' or 'mono bloodthirsty' or 'factions imperial factions raider'
no-factions| specify which factions shouldn't be used. This flag conflicts with factions flag | 'no-factions progenitor' or 'no-mono bloodthirsty' or 'no-factions imperial no-factions raider'
skill/strategy| specify which skill should be used| 'skill jam' or 'skill enfeeble strategy strike'
no-skill| specify which skill shouldn't be used| 'no-skill jam' or 'no-skill enfeeble no-strategy strike'
prefered-skill| specify which skill should be used more often when testing for improvments| 'prefered-skill jam' of 'prefered-strategy jam'
prefered-factor| specify how heavily to prefer (**default**=3,**integer**)| 'prefered-factor 3'
recent-percent| specify the percentage id-based border of recent cards (**default**=5,**integer**)| 'recent-percent 5'

## Deck
Flag | Info | Example
---|---|---
freeze| keep the first _n_ cards in exact order | 'freeze 5' or '-F 3'
-L| limit deck size between two values | '-L 3 7'


## Optimization



## Gamemode

Flag | Info | Example
---|---|---
fight| you play the first unit (**default**)| 'fight'
surge| the enemy plays the first unit| 'surge' or '-s'
win| goal is winning| 'win'
defense| goal is winning or stalling| 'defense'
raid| goal is maxing the raid score| 'raid'
campaign| goal is maxing the amount of survived cards, also sets gamemode to surge| 'campaign'
brawl| goal is maxing the brawl score, also sets gamemode to surge| 'brawl'
brawl-defense| goal is maxing the brawl score, also sets gamemode to fight| 'brawl-defense'
gw| goal is maxing the gw score, also sets gamemode to surge| 'gw'
gw-defense| goal is maxing the gw score, also sets gamemode to fight| 'gw-defense'
pvp| equals 'win fight' | 'pvp'
pvp-defense| equals 'defense surge' | 'pvp-defense'

## Output

Flag | Info | Example
---|---|---
+so| shorter tuo score output| '+so'
+uc| print an extra list of upgraded cards at the end| '+uc'
