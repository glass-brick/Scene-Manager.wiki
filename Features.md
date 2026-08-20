# Features

## Simple functions to change/reload scenes with a nice transition (no manual animation required)

When SceneManager is installed, you will gain access to the `SceneManager` singleton. You can then trigger it's methods directly like so:

```gd
SceneManager.change_scene('res://demo/test.tscn')
```

![Demonstration of Simple Fade](https://github.com/glass-brick/Scene-Manager/blob/main/simple_fade_demo.gif)

There are similar methods for reloading your scene and making a fade without transition, read the [API docs](https://github.com/glass-brick/Scene-Manager/wiki/API-(Godot-4))!

## Loading screens and background loading

By default, `change_scene()` loads the new scene on a worker thread while the fade out plays, so the load overlaps the transition instead of freezing the game on top of it. For scenes big enough that the fade isn't long enough to hide the load, you can show a loading screen:

```gd
SceneManager.change_scene("res://levels/big_level.tscn", {
  "loading_screen": true,
  "min_loading_time": 1.0,
})
```

Passing `true` uses the built-in loading screen (a simple progress bar). To use your own, pass a `PackedScene` or an absolute path to one instead. The only thing SceneManager asks of it is a `set_progress(value)` method, which it calls every frame with the load progress from 0 to 1:

```gd
extends Control

func set_progress(value: float) -> void:
  $ProgressBar.value = value * $ProgressBar.max_value
```

You can also kick a load off ahead of time with `SceneManager.preload_scene('res://levels/big_level.tscn')`, so a later `change_scene()` to the same path swaps in instantly. Check the [API docs](https://github.com/glass-brick/Scene-Manager/wiki/API-(Godot-4)) for the full set of loading methods and signals.

## Callbacks

Since GDScript supports Callables, we can easily send functions as parameters in our transition options. This allows a pretty useful pattern to be easily implemented: Callbacks.

If you want some snippet of code to run at specific moments of a transition, you can send it inside of a callable like so:
```gd
SceneManager.change_scene("res://demo/test2.tscn", {
  "on_tree_enter": func(scene): print("wow I just entered the tree!")
})
```

This is somewhat similar to how you could use Signals before, but the main advantage is that you can execute code declared in nodes that are already unmounted.

There are 4 currently available callbacks: 
- "on_tree_enter": called when the new scene enters the tree
- "on_ready": called when the new scene is ready
- "on_fade_out": called when the fade_out is complete (screen is completely black)
- "on_fade_in": called when the fade_in is complete (transition is completely finished)

As always, check the demo in this repo or the [API docs](https://github.com/glass-brick/Scene-Manager/wiki/API-Reference) for more info!
