## Sim

Flag | Info | Example
---|---|---
yf| specify your fortresses | 'yf "Phobos Station, Lightning Cannon"'
ef| specify enemy fortresses | 'ef "Phobos Station, Corrosive Spore"'
-e/effect| specify global effects | '-e "Devour"'
ye| specify your effects | 'ye "Plasma Burst"'
ee| specify enemy effects | 'ee "Progenitor Tech"'
-o| specify path to inventory file | '-o="data\ownedcards2.txt"'
-o-| don't use inventory file | '-o-'
dom-| sim all dominions | 'dom-'
dom+| sim dominions in inventory | 'dom+'
dom-none| don't sim dominions | 'dom-none'
-L| limit deck size between two values | '-L 3 7'
target| limit winrate | 'target 98'
fund| run fund sim with the specified amount of SP | 'fund 9999'
-c| keep commander | '-c'
-F| keep the first _n_ cards in exact order | '-f 3'
-t| specify the amount of threads for tuo | '-t 4'
vip| specify vip cards | 'vip " HyperSec Hunter, Ymir of the Void"'

## Output

Flag | Info | Example
---|---|---
+so| shorter tuo score output| '+so'
+uc| print an extra list of upgraded cards at the end| '+uc'
