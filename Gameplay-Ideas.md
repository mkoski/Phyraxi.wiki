# Assumptions (somewhat) set in stone

* game is turn-based
 * later on, real-time "battle resolvers" (ie. tactical sub-game) may stray from this
* species/civilizations/factions/whatever (should agree on a term and use it consistently!) start controlling a single planet, ie. homeworld, and have no contact with others
* managing units, troops etc. should be minimized - apart from "special" single units (probes, scouts, colony ships), units should move as fleets and armies
 * even colony ships could be abstracted, have colonization be a "mega-project" (comparable to Civ "wonders") that is constructed on a planet with a supply line to the target planet

# Planet management

* balance between abstraction and boredom must be kept in mind - it's easy to come up with working, pseudo-realistic game mechanics, which work but feel like a spreadsheet
* also, aiming for realism can easily get out of hand and make the game seem intangible!
 * favor board game feel: points, counters, markers, units and other game-like concepts are tangible, accurate statistics are not
* most production-improving improvements need to be "activated", ie. "worked by colonists" similarly to Civ hexes
* population happiness/discontent left out (at least for now)?
* no production queues? industry generates "production points" (perhaps a "waste percentage" for accumulation, that can be reduces with tech etc?) which are expended to "buy" improvements, units and such - improvements etc. can affect where things can be built, eg. no ships can be deployed at systems without a star dock

## Upkeep

Empire upkeep should be enough of a burden to make other than "wide empire" tactics viable, but not too high to still keep it an option. Since upkeep models trade and support network, governance etc., it should rise with the number of colonies and also with distance from the home world.

### Production point upkeep

Pays for governance and support/trading network. If upkeep is not paid, distant self-reliant colonies could temporarily cease contributing to the empire, costing no upkeep - if this condition continues long, they could revolt and either become independent or seek to join another empire. If there are no self-reliant distant colonies, the colonies will have shortages of industrial products and problems with under-budgeted governance - some colonists will flee the troubles to more well-off and less distant colonies, until upkeep is balanced again. In rare occasions, whole colonies can be abandoned and downgraded to mere outposts.

### Food upkeep

Surplus food production is "pooled", reduced by a "waste factor" that increases with empire size (trade/support network size). Surplus is distributed to colonies with food deficit. Should any colony go underfed, colonists will migrate and potentially abandon the colony.

## Population

Population should be expressed in "population points", with a scale balancing the exponential growth of population, for example:

1. < 101
2. 101 - 1000
3. 1001 - 10000
4. 10001 - 100000
5. 100001 - 1M
6. 1M - 10M
7. 10M - 100M
8. 100M - 1000M
9. 1B - 10B
10. 10B <

For example, with 2% growth, going up a population point takes roughly 116 years. This may or may not be a bit long, depending on the time scales of travel, research etc. The scale can be adjusted accordingly.

Alternative scale: 1 = < 500, 2 = 2500, 3 = 12500, 4 = 62500, 5 = 312500, 6 = 1562500 (1.5M), 7 = 7812500 (8M), 8 = 39062500 (40M), 9 = 195312500 (200M), 10 = 1B, 11 = 5B, 12 = 25B+. With 2% growth, going up a point would take about 82 years.

Population growth rate should be based on several factors:
* colony size - in small colonies, growth is encouraged
* food supply
* health care and longevity technologies
 * improvements?
* species bonuses/penalties

As a rule of thumb, growth should be 1.5% to 3% in "normal conditions" for Humans and comparable species.

### Population, alternative idea

Population points are more abstract: 1 = hundreds, 2 = thousands, 3 = tens of thousands, etc. Excess food is turned into "population points" used to increase population?

* colonization starts by building an outpost (pop. 1)
* outpost can be expanded by spending production points (or food, if naturally habitable)
* after expansion, outpost has pop. 2, gets specialization:
 * naval outpost (extend detection radius, resupply ships, minor defense bonus)
 * trading outpost (exploit luxury resources, minor economy bonus?)
 * mining outpost (exploit mineral resources, minor production bonus?)
* pop. 2 outpost can be expanded or grow into a full-fledged colony, pop. 3
 * specialization gets turned into an improvement?

## Migration

* what should the mechanism be - automatic, somewhat abstract, or concrete population movement initiated by the player?
 * overpopulation (ie. population growing over sustainable limits, or hard limits set by life support) should automatically migrate - planet screen should clearly indicate when such emigration pressure is in effect!
* player could set different factors to encourage emigration/immigration?
 * tax rates? or if we don't want to go into setting per-planet tax-rates, have a "tax-exemption threshold" that allows small colonies under the threshold to attract immigrants



## Industrial production

* production points (PPs from now on) should be determined by:
 1. population points
 1. tech level (probably esp. certain production and materials related technology categories?)
 1. mineral resources
 1. improvements built (need to be activated, ie. have an allocated "colonist")
* PPs are divided to two production queues and number of investment/upkeep budgets (sliders?):
 1. unit production
 1. improvement/infrastructure production
 1. planetary budgeting: research, agriculture, defense, happiness

### Unit/improvement production

## Research

Research points (RP) produced should depend on:
 1. population points
 1. allocated PPs
 1. improvements

## Agriculture

Agricultural production should be determined by:
* planet biosphere
* agricultural tech level
* active agricultural improvements

## Planetary defense

# Unit movement

* as said earlier, fleet/army movement, only special units moved independently
* concept of "fuel" should be abstracted away, instead have an operational range dependent on technology
 * ships can only enter star systems within operational range from nearest own/allied colony or outpost