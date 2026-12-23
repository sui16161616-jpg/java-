# java-

#pack.mceta

{
  "pack": {
    "pack_format": 81,
    "description": "Tutorial Data Pack"
  }
}

#gameover.mcfunction

title @a title {"text":"そして誰もいなくなった","color":"yellow","bold":true}

tag @a add player

#kousenn.mcfunction

execute positioned ^ ^ ^0.1 run particle composter ~ ~1 ~ 0.1 0.1 0.1 0 1 force 

execute positioned ^ ^ ^0.1 run function base:kousenn

#mainmcfunction

execute as @a[scores={death=1..}] run tag @s remove player

execute as @a[scores={death=1..}] run scoreboard players set @s death 0

scoreboard players set 現在の残り人数 test 0

execute as @e[tag=player] run scoreboard players add 現在の残り人数 test 1

execute if score 現在の残り人数 test matches 0 run function base:gameover

execute as @a[scores={sneak=1..},nbt={OnGround:1b}] run effect give @s levitation 1 10 true

execute as @a[scores={sneak=1..}] run scoreboard players set @s sneak 0

execute as @a at @s if block ~ ~-1 ~ gold_block run kill @s

execute as @a[scores={rod=1..}] at @s run summon minecraft:chicken ~ ~ ~ {NoAI:1b}

execute as @a[scores={rod=1..}] run scoreboard players set @s rod 0

execute as @e[type=minecraft:chicken] at @s run tp @s ^ ^ ^1 facing entity @e[type=minecraft:ender_dragon,limit=1,sort=nearest]

execute as @e[type=minecraft:chicken] at @s if entity @e[type=minecraft:ender_dragon,distance=..7] run summon minecraft:arrow ~ ~3 ~

execute as @e[type=minecraft:chicken] at @s if entity @e[type=minecraft:ender_dragon,distance=..7] run summon minecraft:end_crystal

#reload.cfunction

say Reloaded!

#load.json

{
	"values" : [
		"base:reload"
	]
}

#tick.json

{
	"values" : [
		"base:main"
	]
}
