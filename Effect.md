base weapon class : res://Scenes/Effect.tscn

*see res://Scenes/Effects/Effect_Bleed.tscn for reference*

# Create a New Effect by :
- Go to Scene/New Inherited Scene...
- Select res://Scenes/Effect.tscn
- Change Name to Effect_YourEffect
- Save To res://Scenes/Effects/ Folder
- Right Click on the Root Node and Extend Script 
- Make a Function `func _setup(_config:Dictionary):`

`_config` is a Dictionary that Contains Your Effect Settings, You Can Use Any Keys You Like, Just Make Sure When You Use It, Name Those Keys Exactly as in Here

`applyee` (currently) References to the Zomber Instance, or Any Enemy, Use `applyee.hurt()` or Other Stuff to Make the Effect

It *Should* Reference to Any Entity Including Player

- Make Your Effect, Add Nodes, Cool Code, Whatever

# How To Use :

On Weapon, You Can Use `add_effects()`

`add_effects(PackedScene of the Effect, {"dmg": 0.5, "whateverKey": whateverValue})`

The Keys Must Match the Ones You Use in That Effect Script Exactly

This Will Inflict the Effect on Hit

Or If You Have Reference to an Enemy, `thatEnemy.hurt(0, [{"PackedScene": PackedScene of the Effect, "Config": {"dmg": 0.5, "whateverKey": whateverValue}}])` Should Also Work, as Well as `thatEnemy.inflict({"PackedScene": PackedScene of the Effect, "Config": {"dmg": 0.5, "whateverKey": whateverValue}})`. This Mess Will Be Improved.