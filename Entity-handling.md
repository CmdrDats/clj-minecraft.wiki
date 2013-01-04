# Recipe management

```clojure
(:require [cljminecraft.entity :as ent])
```
Source: [entity.clj](https://github.com/CmdrDats/clj-minecraft/blob/master/src/cljminecraft/entity.clj)

## Description

Lets you do stuff with entities, like mobs and players

## Usage

We have a convenience map of all the entity types in the `entitytypes` var, so:

```clojure
cljminecraft.entity> (keys entitytypes)
(:ender_signal :thrown_exp_bottle :item_frame :boat :primed_tnt :blaze :bat :villager :wither_skull :firework :witch :painting :giant :enderman :player :cow :experience_orb :pig :arrow :fireball :ender_pearl :chicken :sheep :spider :silverfish :dropped_item :squid :ender_crystal :splash_potion :ghast :small_fireball :ender_dragon :cave_spider :creeper :snowball :falling_block :egg :fishing_hook :wolf :magma_cube :unknown :skeleton :snowman :pig_zombie :ocelot :lightning :weather :iron_golem :slime :complex_part :zombie :minecart :wither :mushroom_cow)
```

If you'd like to search for a specific entity type, you can use `find-entity` :

```clojure
cljminecraft.entity> (find-entity "chick")
("chicken")
```

Then if we want the actual chickens in the world :

```clojure
cljminecraft.entity> (seq (get-entities (first (cljminecraft.bukkit/worlds)) :type-keys [:chicken]))
(#<CraftChicken CraftChicken>)
```

We can specify multiple types :
```clojure
cljminecraft.entity> (seq (get-entities (first (cljminecraft.bukkit/worlds)) :type-keys [:chicken :sheep]))
(#<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftChicken CraftChicken> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep> #<CraftSheep CraftSheep>)
```

And then we can even spawn a chicken at every player's location!
```clojure
(doseq [player (cljminecraft.bukkit/online-players)]
  (spawn-entity (.getLocation player) :chicken))
```