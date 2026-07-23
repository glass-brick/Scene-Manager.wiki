# Table of contents

> - [Methods](#methods)
>   - [Transition Methods](#transition-methods)
>     - [change_scene()](#change_scene)
>     - [reload_scene()](#reload_scene)
>     - [fade_in_place()](#fade_in_place)
>     - [fade_out()](#fade_out)
>     - [fade_in()](#fade_in)
>     - [Transition Options](#transition-options)
>   - [Background loading Methods](#background-loading-methods)
>     - [preload_scene()](#preload_scene)
>     - [is_scene_ready()](#is_scene_ready)
>     - [get_load_progress()](#get_load_progress)
>     - [drop_preloaded_scene()](#drop_preloaded_scene)
>   - [Loading screens](#loading-screens)
> - [Variables](#Variables)
> - [Signals](#Signals)

# Methods

## Transition Methods

These functions are the bread and butter of scene manager. They allow you to change and reload scenes, or just use transitions without any effect. They're all configurable through an [optional "options" parameter](#transition-options), so you can make your transition _just right_. 

### change_scene()

```gd
SceneManager.change_scene(scene: (String || PackedScene)?, options: Dictionary = defaultOptions) -> void
```

This method lets you easily change scenes with transitions.

The `scene` paremeter accepts an absolute file path for your new scene (i.e: 'res://demo/test.tscn') or a `PackedScene`. If `null` is passed as the scene, it will reload the current scene,
but for ease-of-use we recommend using the `reload_scene()` function explained further down.

By default the new scene is loaded on a worker thread so the load overlaps the fade out instead of stalling it. For scenes big enough that the fade doesn't cover the load, you can show a [loading screen](#loading-screens) with the `loading_screen` and `min_loading_time` options, or start the load even earlier with [`preload_scene()`](#preload_scene).

### reload_scene()

```gd
SceneManager.reload_scene(options: Dictionary = defaultOptions) -> void
```

This method reloads your current scene scene, resetting it to it's initial state.

Of note, is that this method will not trigger the `scene_unloaded` signal, since nothing is being unloaded. It will however trigger the `scene_loaded` signal. If a legitimate use-case for a `scene_reloaded` signal arises please open an issue and we will change it.

### fade_in_place()

```gd
SceneManager.fade_in_place(options: Dictionary = defaultOptions)
```

This method will simply trigger the transition, without modifying anything. You can use the `fade_complete` signal or the `on_fade_out` callback if you want to change something while the screen is completely black.

### fade_out()

```gd
SceneManager.fade_out(options: Dictionary = defaultOptions)
```

This method fades out the screen, useful when you want to fade to black and do some calculations/processing manually. Works well in conjunction with the `"skip_fade_out"` option.

```gd
await SceneManager.fade_out()
// Do something
SceneManager.change_scene(new_scene, { "skip_fade_out": true })
```

It can take the following options, with the same defaults as `change_scene`:

- `speed`
- `color`
- `pattern`
- `invert_on_enter`
- `ease`

### fade_in()

```gd
SceneManager.fade_in(options: Dictionary = defaultOptions)
```

This method fades in the screen, useful to do if you want an initial transition when opening the game.

It can take the following options, with the same defaults as `change_scene`:

- `speed`
- `color`
- `pattern`
- `invert_on_leave`
- `ease`

### Transition Options

All the above functions optionally take a [simple godot Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) as a parameter. You can define some or all of the following options, and the remaining ones will stay as their default value.

For example, if you write something like this:
```gd
SceneManager.reload_scene({ "speed": 4 })
```
Your scene will reload with a transition that is twice as fast, but all the other parameters (animation, color, wait time, etc.) will stay the same.

Here are all the possible options with their type, default value, and explanation:

|Key|Type|Default value|Explanation|
|---|----|----|--------------------|
|speed|float|2| Speed of the moving transition.
|color|Color|Color('#000000')| Color to use for the transition screen. It's black by default.
|wait_time|float|0.5| Time spent in the transition screen while switching scenes. Leaving it at 0 with fade will result in the screen not turning black, so it waits a little bit by default.
|skip_scene_change|Bool|false| If set to true, skips the actual scene change/reload, leaving only the transition.
|skip_fade_out|Bool|false| If set to true, skips the initial "fade" part of the transition
|skip_fade_in|Bool|false| If set to true, skips the final "fade" part of the transition
|pattern|String or Texture|'fade'|Pattern to use for the transition. Using a simple name will load the premade patterns we have designed ([check the list down below!](#built-in-patterns)). Otherwise, you may pass an absolute path to your own pattern `"res://my_pattern.png"` or a `Texture` object.
|pattern_enter|String or Texture|Same as 'pattern' value|Same as `pattern`, but overrides the pattern only for the fade-to-black transition.
|pattern_leave|String or Texture|Same as 'pattern' value|Same as `pattern`, but overrides the pattern only for the fade-from-black transition.
|invert_on_enter|Bool|false|Wether the transition should invert when fading into of black. 
|invert_on_leave|Bool|true|Wether the transition should invert when fading out of black. This usually looks better on, the effect is that the first pixels that turned black are the first ones that fade into the new screen. This generally works for "sweep" transitions like `"horizontal"`, but others such as `"curtains"` might look better with this flag turned off.
|ease|float|1.0|Amount of ease the animation should have during the transition.
|ease_enter|float|Same as 'ease' value|Amount of ease the animation should have during the fade-to-black transition.
|ease_leave|float|Same as 'ease' value|Amount of ease the animation should have during the fade-from-black transition.
|background_loading|Bool|true|Loads the new scene on a worker thread so the load overlaps the fade out instead of blocking it. On by default.
|loading_screen|Bool, String or PackedScene|null|A [loading screen](#loading-screens) to show while the new scene loads. Pass `true` for the built-in one, or a `PackedScene`/absolute path for your own. Setting this implies `background_loading`.
|min_loading_time|float|0.0|Minimum time in seconds to keep the loading screen up, so a fast load doesn't make it flash past. Setting it above 0 implies `background_loading`.
|cache_mode|ResourceLoader.CacheMode|CACHE_MODE_IGNORE|The [cache mode](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html#enumerations) to load the new scene with.
|on_tree_enter|Callable(new_scene: Node)|Empty Callable|Custom callback called when the new scene enters the tree hierarchy
|on_ready|Callable(new_scene: Node)|Empty Callable|Custom callback called when the new scene is ready
|on_fade_out|Callable|Empty Callable|Custom callback called when the fade_out is finished (screen completely black)
|on_fade_in|Callable|Empty Callable|Custom callback called when the fade_in is finished (transition completely finished)

### Built-in patterns:

- `"fade"`
- `"circle"`
- `"curtains"`
- `"diagonal"`
- `"horizontal"`
- `"radial"`
- `"scribbles"`
- `"squares"`
- `"vertical"`

## Background loading Methods

These methods let you control threaded loading directly. You usually don't need them — `change_scene()` already loads in the background — but they're handy when you want to load a scene well ahead of time and swap it in instantly later.

### preload_scene()

```gd
SceneManager.preload_scene(path: String, cache_mode: int = ResourceLoader.CACHE_MODE_IGNORE) -> void
```

Starts loading `path` on a worker thread so a later `change_scene()` to the same path can swap it in with no wait. Does nothing if that scene is already loaded or currently in flight.

Track it with the [`background_load_progress`](#Signals) and [`background_load_finished`](#Signals) signals, or poll [`get_load_progress()`](#get_load_progress) and [`is_scene_ready()`](#is_scene_ready).

### is_scene_ready()

```gd
SceneManager.is_scene_ready(path: String) -> bool
```

Returns `true` if `path` has finished preloading and is waiting to be swapped in.

### get_load_progress()

```gd
SceneManager.get_load_progress(path: String) -> float
```

Returns how far along the threaded load of `path` is, from 0.0 to 1.0. Returns 1.0 once the scene is ready, and 0.0 for a path that was never requested.

### drop_preloaded_scene()

```gd
SceneManager.drop_preloaded_scene(path: String) -> void
```

Throws away a scene kept by `preload_scene()`, freeing the memory it holds.

Godot can't cancel a threaded request, so a load still in flight isn't stopped: it's marked and discarded the moment it arrives.

## Loading screens

When a scene is big enough that the fade isn't long enough to hide the load, you can show a loading screen over it. Pass `true` as the `loading_screen` option to use the built-in one (a simple centred progress bar):

```gd
SceneManager.change_scene("res://levels/big_level.tscn", {
  "loading_screen": true,
  "min_loading_time": 1.0,
})
```

To use your own instead, pass a `PackedScene` or an absolute path to one. The only thing SceneManager asks of it is a `set_progress(value: float)` method, which it calls every frame while the scene loads with a value from 0.0 to 1.0. A loading screen without that method is still shown, it just never gets told how far along the load is.

```gd
extends Control

func set_progress(value: float) -> void:
  $ProgressBar.value = value * $ProgressBar.max_value
```

Requesting a loading screen (or a `min_loading_time`) implies `background_loading`, since neither can do anything while the main thread is blocked by a synchronous load.

# Variables

- `SceneManager.is_transitioning: bool`: This variable changes depending on whether a transition is active or not. You can use this to make sure a transition is finished before starting a new one if the `transition_finished` signal does not suit your use-case.

# Signals

Signals are useful to connect methods to them, or wait for them to happen before executing the next line.

```gd
# wait for the "scene_loaded" signal to be emitted
await SceneManager.scene_loaded

# connect the method "_on_scene_loaded" from your object so it runs when SceneManager emits the signal
SceneManager.scene_loaded.connect(_on_scene_loaded)
```

- `scene_unloaded`: Emitted after the outgoing scene is freed
- `scene_loaded`: Emitted once the new scene is in the tree. Also fires for scene changes made by other code, such as a direct `SceneTree.change_scene_to_file()` call.
- `fade_started`: Emitted when a fade starts, in either direction
- `fade_complete`: Emitted when the fade-to-black animation finishes
- `transition_finished`: Emitted when the transition finishes and the screen is clear again
- `background_load_started(path: String)`: Emitted when a threaded load of `path` starts
- `background_load_progress(path: String, progress: float)`: Reports threaded loading progress for `path`, from 0.0 to 1.0. Emitted per path, since several loads can be in flight at once.
- `background_load_finished(path: String)`: Emitted when `path` has finished loading and is ready to be swapped in
- `background_load_failed(path: String)`: Emitted when `path` failed to load. The scene swap is abandoned and the screen fades back in rather than stranding the player behind an opaque overlay.
