---
permalink: /projects/dreamcatcher
layout: single
author_profile: true
author: Daniel Munteanu
toc: true
toc_sticky: true
toc_label: "Table of Contents"
toc_icon: "cog"
---

# Dreamcatcher

## Short Description

I made this **2D pixel-art Godot project** as the subject of my Bachelor's thesis on **Rogue-like video games with procedurally generated levels**.

In the span of 7 months, I developed a **dungeon-crawler** video game, where the player can explore multiple rooms, fighting enemies in order to collect resources. Said resources can be used to purchase upgrades or HP points from a Shopkeeper NPC found in one of the rooms. The player's final objective is defeating the floor's boss.

This project was my first attempt at using Godot and drawing pixel-art assets, which is why the priority of this project was creating a single floor with all necessary systems. However, I plan to expand this game in the future, adding more floors, playable characters, enemies, bosses, and more impactful upgrades.

For now, these are the more interesting systems I have implemented:
- Procedural generation
- Save file system
- Shop and upgrade system

This project can also be found on 
<i class="fa-brands fa-github"></i>
<a href="https://github.com/DaniMunteanu/DreamCatcher" target="_blank" rel="noopener noreferrer">Github</a> 
and 
<i class="fa-brands fa-itch-io"></i>
<a href="https://danimunteanu.itch.io/dreamcatcher" target="_blank" rel="noopener noreferrer">itch.io</a> 

## Gameplay Video

{% include video id="hr7SA7ZzB7s" provider="youtube" %}

## Playable Web Build

<div class="itchio-widget-wrapper">
    <iframe frameborder="0" src="https://itch.io/embed/3703612?bg_color=141010&amp;fg_color=ffffff&amp;link_color=f21368&amp;border_color=5d5d5d" width="552" height="167"><a href="https://danimunteanu.itch.io/dreamcatcher">Dreamcatcher by DaniMunteanu</a></iframe>
</div>

## Class Diagram

{% include figure popup=true image_path="/assets/images/dreamcatcher/class-diagram.png" alt="UML diagram describing the relationship between game object classes" caption="UML diagram describing the relationship between game object classes" %}

## Implemented Mechanics

### Procedural generation

{% include figure popup=true image_path="/assets/images/dreamcatcher/generation-preview.gif" alt="Zoomed out preview of multiple floor generations" caption="Zoomed out preview of multiple floor generations" %}

{% include figure popup=true image_path="/assets/images/dreamcatcher/room-indexes.png" alt="Every room spot has its own index" caption="Every room spot has its own index" %}

{% include figure popup=true image_path="/assets/images/dreamcatcher/door-indexes.png" alt="Every door/wall spot has its own index" caption="Every door/wall spot has its own index" %}

```gdscript
# floor.gd

extends Node2D

# minimum number of rooms to generate per floor
const MINIMUM_ROOMS = 10

# stores the room scenes that can be instantiated, ordered by their assigned index
var rooms_res = []

# same as above, but for the "fog" layers displayed on every room besides the current one 
var room_fills_res = []

# same as above, but with the doors/walls, ordered by the door/wall index
var doors_res = []
var walls_res = []

# tracks the currently placed rooms' indexes
# contains an element for every room index
# if placed_rooms[x] is null, it means the room with index x was not added yet
# else, placed_rooms[x] stores the instance of the room that was added at that index
var placed_rooms = []

# same as above, but each element is either a door or a wall
var placed_doors_or_walls = []

# whenever a room is cleared, its doors need to open
# that's why we also need to store the indexes of placed doors
var placed_doors_indexes = []

# every door connects two rooms: Room A <-> Room B
# evert element in this list is a pair (Room A index, Room B index)
# the pair's index is the door/wall index
var room_pairs = []

# markers are object storing the location coordinates where rooms/doors/walls will be instanced
var room_markers = []
var door_markers = []

# number of rooms that will be generated
var number_of_rooms = 0

# tracks the indexes of the rooms that could still allow neighbours to be generated
# (rooms who can still add doors to other rooms)
var extendable_rooms = []

var rng = RandomNumberGenerator.new()

func generate_rooms():
	# only stores the indexes of added rooms, except for the first one
	var potential_shop_spawn_rooms = []
	
	# randomly pick the number of rooms to be generated
	number_of_rooms = rng.randi_range(MINIMUM_ROOMS, MINIMUM_ROOMS+2)
	
	# room with index 0 is always the first one generated
	placed_rooms[0] = rooms_res[0].instantiate()
	placed_rooms[0].global_position = room_markers[0].global_position
	
	add_child(placed_rooms[0])
	extendable_rooms.append(0)
	
	for i in range (1,number_of_rooms):
		# next room to be generated should always be a neighbour of one of the previously added rooms
		var room_to_extend = extendable_rooms.pick_random()
		
		# pick a random, not yet added, neighbour
		var next_room = placed_rooms[room_to_extend].next_room()
		
		# instantiate the respective room scene
		placed_rooms[next_room] = rooms_res[next_room].instantiate()
		placed_rooms[next_room].global_position = room_markers[next_room].global_position
		
		# update its neighbor data, but also the data of all previously placed rooms next to it
		placed_rooms[next_room].update_neighbours(placed_rooms, extendable_rooms)
		add_child(placed_rooms[next_room])
		
		# every newly added room can be picked to have a shop NPC inside it
		potential_shop_spawn_rooms.append(next_room)
		
		# if the newly added room can still have neighbours, store it
		if placed_rooms[next_room].can_extend:
			extendable_rooms.append(next_room)
	
	# randomly pick which of the added rooms to host the shop NPC
	var shop_room_index = potential_shop_spawn_rooms.pick_random()
	placed_rooms[shop_room_index].is_shop_room = true
	Global.shop_room_picked.emit(shop_room_index)

func generate_doors_and_walls():
	# loop through every possible room pairing established in placed_rooms[]
	for j in 48:
		var new_door_or_wall
		
		# if the current pair's rooms have both been added, then a new door between them should also be instantiated 
		if (placed_rooms[room_pairs[j][0]] != null) and (placed_rooms[room_pairs[j][1]] != null):
			new_door_or_wall = doors_res[j].instantiate()
			new_door_or_wall.set_rooms(room_pairs[j][0],room_pairs[j][1])
			placed_doors_indexes.append(j)
		else:
			# if not, a wall should be instantiated
			new_door_or_wall = walls_res[j].instantiate()
			
		# regardless, the door/wall instance should be added and stored 
		new_door_or_wall.global_position = door_markers[j].global_position
		add_child(new_door_or_wall)
		placed_doors_or_walls[j] = new_door_or_wall
```

### Save file system

{% include figure popup=true image_path="/assets/images/dreamcatcher/save-system-preview.gif" alt="Game can save and load the player's position, stats and current room" caption="Game can save and load the player's position, stats and current room" %}

All of this data is stored into multiple Resources (Godot's equivalent to Unity's Scriptable Objects). The following example shows the loading and saving of the floor data: what doors were placed, which rooms were generated. Every room data is serialized, so the game also remembers which rooms have been previously cleared. 

```gdscript
extends Resource
class_name FloorSaveData

# every element is a room scene, or null
@export var room_array : Array[PackedScene]

# every element is a door or a wall
@export var door_or_wall_array : Array[PackedScene]

# stores the indexes of all placed doors
@export var door_index_array : Array[int]
```

```gdscript
func save_floor():
	# Create a Resource of a specific type in order to store floor data
	# Resources are similar to Unity's Scriptable Objects
	# Resources can't store scenes directly, they need to be serialized
	var floor_data = FloorSaveData.new()
	floor_data.room_array.resize(31)
	floor_data.door_or_wall_array.resize(48)
	
	for i in 31:
		# Every room is a scene
		# In order to be saved in a file, it needs to be packed (serialized) into a Resource 
		var packed_room = PackedScene.new()
		if placed_rooms[i].has_method("save_room"):
			placed_rooms[i].save_room()
		packed_room.pack(placed_rooms[i])
		floor_data.room_array[i] = packed_room
		
	for j in 48:
		var packed_door_or_wall = PackedScene.new()
		packed_door_or_wall.pack(placed_doors_or_walls[j])
		floor_data.door_or_wall_array[j] = packed_door_or_wall
		
	for index in placed_doors_indexes:
		floor_data.door_index_array.append(index)
	
	# All serialized data can be saved at a given file path through ResourceSaver
	# ResourceSaver is Godot's built-in Singleton for saving Resources to the filesystem
	ResourceSaver.save(floor_data, floor_save_file_path)
```

```gdscript
func load_floor():
	var floor_data = ResourceLoader.load(floor_save_file_path) as FloorSaveData
	
	for i in 31:
		var room_node = floor_data.room_array[i].instantiate()
		add_child(room_node)
		placed_rooms[i] = room_node
		if placed_rooms[i].has_method("load_room"):
			placed_rooms[i].load_room()
			
	# If the player previously saved their progress during the boss fight
	if placed_rooms[0].is_ongoing_boss_fight:
		placed_rooms[0].instant_raise_walls()
		Global.boss_summoned.emit()
		
	for j in 48:
		var door_or_wall_node = floor_data.door_or_wall_array[j].instantiate()
		add_child(door_or_wall_node)
		placed_doors_or_walls[j] = door_or_wall_node
		
	for index in floor_data.door_index_array:
		placed_doors_indexes.append(index)
	floor_data.door_index_array.clear()
```

### Shop and upgrade system

This game has 3 currency types: _Coins_, _Feathers_ and _Quartz_. Each of them has a different drop chance, that is also affected by the player's **Luck** stat. Coins are the most common drop. The higher the Luck, the more likely it will be that enemies will drop the other types of resource.

{% include figure popup=true image_path="/assets/images/dreamcatcher/resources-preview.gif" alt="Killing enemies grants randomly picked resources" caption="Killing enemies grants randomly picked resources" %}

```gdscript
class_name MobDrop
extends Node2D

var speed: float = 250.0
var is_moving: bool = false

var default_coin_chance = 60
var default_feather_chance = 30
var default_quartz_chance = 10

@export var picked_loot_type = Global.loot_types
@export var picked_loot_ammount = 0
@export var picked_loot_color : Color

var coin_color = Color(0.988, 1, 0.192, 1)
var feather_color = Color(0.271, 0.196, 0.055)
var quartz_color = Color(0.855, 0.475, 0.882, 1)

func pick_drop():
	var rng = RandomNumberGenerator.new()
	var picked_number = rng.randi_range(1,100)
	
	#if luck = 5
	var quartz_threshold = 100 - default_quartz_chance - Global.player_luck   #100 - 10 - 5 = 85
	var feather_threshold = quartz_threshold - default_feather_chance - Global.player_luck   #85 - 30 - 5 = 50
	
	if picked_number > quartz_threshold:
		picked_loot_color = quartz_color
		picked_loot_type = Global.loot_types.QUARTZ
		picked_loot_ammount = 1
	elif picked_number > feather_threshold:
		picked_loot_color = feather_color
		picked_loot_type = Global.loot_types.FEATHER
		picked_loot_ammount = rng.randi_range(10,20)
	else:
		picked_loot_color = coin_color
		picked_loot_type = Global.loot_types.COIN
		picked_loot_ammount = rng.randi_range(20,50)

func _ready() -> void:
	is_moving = true
	$DropTrail.default_color = picked_loot_color
	audio_player.play()

# The drop moves every frame towards the player
func _physics_process(delta):
	if is_moving:
		var direction = (Global.player_current_position - global_position).normalized()
		var distance = global_position.distance_to(Global.player_current_position)
		
		# until it gets close enough to the player
		if distance > 2.0:
			global_position += direction * speed * delta
		else:
			global_position = Global.player_current_position
			is_moving = false
			Global.loot_received.emit(picked_loot_type, picked_loot_ammount)
			queue_free()

```

{% include figure popup=true image_path="/assets/images/dreamcatcher/shop-preview.gif" alt="Shop UI offers stat upgrades by purchasing tomes. HP can also be restored for a price" caption="Shop UI offers stat upgrades by purchasing tomes. HP can also be restored for a price" %}

{% include figure popup=true image_path="/assets/images/dreamcatcher/progress-bars.png" alt="Each stat progress bar visible in the Shop has another progress bar underneath it" caption="Each stat progress bar visible in the Shop has another progress bar underneath it" %}

```gdscript
class_name FutureProgressBar

# Progress Bar class already defined by the Godot engine
# The bar fill amount is determined by the "value" attribute 
extends TextureProgressBar

# The green bar filling
var future_value_positive_texture = load("res://Sprites/SpritesUI/FutureStatBarPositive.png")

# The red bar filling
var future_value_negative_texture = load("res://Sprites/SpritesUI/FutureStatBarNegative.png")

# The "Future" value is the value after purchasing an upgrade, taking damage etc.
func update(current_value: int, future_value: int):
	# The progress bar in the front should always have the smallest value between the two
	# Otherwise, the back progress bar would not be visible
	if future_value > current_value:
		value = current_value
		
		get_node("FutureProgressBar").value = future_value
		get_node("FutureProgressBar").texture_progress = future_value_positive_texture
	elif future_value < current_value:
		value = future_value
		
		get_node("FutureProgressBar").value = current_value
		get_node("FutureProgressBar").texture_progress = future_value_negative_texture
	else:
		value = future_value
		get_node("FutureProgressBar").value = 0
```