# How to install

Method 1 (Via Godot, **this will always download the latest released version**)
1. Open Asset Store (or AssetLib, if you're on Godot version 4.6 or earlier) or  in your Godot project, look for Scene Manager, download it and add it to your project.
2. Godot will prompt you which files you want to add to your project. You only have to select the `addons/scene_manager` folder. All other files are optional.
3. Open Project Settings -> Plugins and enable the SceneManager plugin

Method 2 (Via Github releases, you can choose whatever released version you want):
1. Go to [Releases](https://github.com/glass-brick/Scene-Manager/releases), look for the specific version of the plugin you want, and download the source code (zip) file under "Assets".
2. From your downloaded `.zip` file, extract the `addons` folder into your project.
3. In Godot, open Project Settings -> Plugins and enable the SceneManager plugin

Method 3 (Via Github source, **this will download the latest code, even if it's not been released yet**):
1. Download the .zip from [this link](https://github.com/glass-brick/Scene-Manager/archive/refs/heads/main.zip) or in the Code dropdown in the [main page](https://github.com/glass-brick/Scene-Manager)
2. From your downloaded `.zip` file, extract the `addons` folder into your project.
3. In Godot, open Project Settings -> Plugins and enable the SceneManager plugin

# Use the library

The most common methods are `SceneManager.change_scene('res://path-to-scene.tscn')` and `SceneManager.reload_scene()`. They already come with pre-packaged animations, and large scenes are loaded in the background automatically, so you can also drop in a loading screen with a single option. You can read more about these and other features in the [API docs](https://github.com/glass-brick/Scene-Manager/wiki/API-(Godot-4)).


<img width="960" height="540" alt="Anatomy of a scene change" src="https://github.com/user-attachments/assets/50141644-61c4-44dd-94c2-4ba614030405" />
