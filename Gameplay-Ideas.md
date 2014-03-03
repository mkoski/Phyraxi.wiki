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

## Upkeep

Empire upkeep should be enough of a burden to make other than "wide empire" tactics viable, but not too high to still keep it an option. Since upkeep models trade and support network, governance etc., it should rise with the number of colonies and also with distance from the home world.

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
