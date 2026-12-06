# MossWare: Introduction

```lua
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/FarmingKing/MossWare/refs/heads/main/MossWare"))()

local main = Library:Init {
	name = "MossWare",
	width = 650,
	height = 460,
}

local home = main:CreateTab { name = "General" }
local display = home:Section { name = "Display", column = "left" }

display:Label { text = "Example settings" }

display:Button {
	text = "Print a message",
	callback = function()
		print("MossWare button clicked")
	end,
}

display:Toggle {
	text = "Show extra information",
	default = false,
	callback = function(enabled)
		print("Extra information:", enabled)
	end,
}

display:Slider {
	title = "Volume",
	min = 0,
	max = 100,
	default = 50,
	step = 5,
	callback = function(value)
		print("Volume:", value)
	end,
}

local quality = home:Dropdown {
	title = "Quality",
	callback = function(value, id)
		print("Quality:", value, id)
	end,
}
quality:Add("Low", "low")
quality:Add("Medium", "medium")
quality:Add("High", "high")

local behavior = home:Section { name = "Behavior", column = "right" }

behavior:Input {
	title = "Player name",
	placeholder = "Type a name",
	enterOnly = true,
	callback = function(value)
		print("Submitted name:", value)
	end,
}

behavior:Keybind {
	title = "Action key",
	default = Enum.KeyCode.G,
	callback = function(keyCode)
		print("Action key:", keyCode.Name)
	end,
}
```

## 3. How the API fits together

`Library` is the table returned by `require()`. `Library:Init { ... }` creates a window. `main:CreateTab { ... }` adds a tab. Controls can be added directly to a tab or to a section inside that tab.

The colon syntax matters: call library methods as `main:CreateTab { name = "General" }`, including the colon. The table after the method name supplies its options. Most text controls accept either `text` or `title`.

### Window

```lua
local main = Library:Init {
	name = "Settings",
	width = 650,
	height = 460,
}

main:SetTitle("Audio Settings")
-- Later, when this UI is no longer needed:
main:Destroy()
```

`name` sets the window title and generated `ScreenGui` name. `width` and `height` set the starting size in pixels; MossWare clamps them to 420–1000 wide and 300–800 high. The title bar has minimize and close controls, and dragging it moves the window.

### Tabs and sections

```lua
local tab = main:CreateTab { name = "Audio" }
local left = tab:Section { name = "Music", column = "left" }
local right = tab:Section { name = "Effects", column = "right" }

left:Label { text = "Music controls go here" }
right:Label { text = "Effect controls go here" }
```

Each tab has two columns. `column` accepts `1`, `2`, `"left"`, or `"right"`. If omitted, sections alternate columns in creation order. Calling a control directly on a tab creates a `GENERAL` section automatically:

```lua
tab:Button { text = "Save", callback = function() print("Saved") end }
```

You can select an existing tab with `tab:Select()`.

## 4. Controls

All controls take an options table. Callbacks run in the LocalScript that created the window. A callback error is caught and reported with `warn`, so it does not break the rest of the UI.

### Button

```lua
section:Button {
	text = "Save settings",
	callback = function()
		print("Save clicked")
	end,
}
```

`text` or `title` supplies the button caption. `callback` runs after a click. The return value has an `Instance` field containing the `TextButton`.

### Label

```lua
local status = section:Label { text = "Ready" }
status:SetText("Saved")
```

Use `text` or `title` for the initial text. `color` can be a `Color3`. `SetText(value)` changes the text later.

### Toggle

```lua
local enabled = section:Toggle {
	text = "Notifications",
	default = true,
	callback = function(value)
		print("Notifications enabled:", value)
	end,
}

enabled:SetValue(false)
```

`default` is `true` or `false`. The callback receives the new boolean. It also receives the starting value once when the control is created; set `fireOnInit = false` to suppress that initial call. `SetValue(value, fireCallback)` changes it in code; pass `false` as the second argument to update without calling the callback.

### Slider

```lua
local volume = section:Slider {
	title = "Volume",
	min = 0,
	max = 100,
	default = 50,
	step = 1,
	callback = function(value)
		print("Volume:", value)
	end,
}

volume:SetValue(75)
```

`min` must be less than `max`. `default` is clamped to that range. `step` rounds values to increments from the minimum; it defaults to `1` for whole-number bounds and `0.1` otherwise. The callback receives a number. The initial value is sent once unless `fireOnInit = false`. `SetValue(value, fireCallback)` updates it in code.

### Dropdown

```lua
local theme = section:Dropdown {
	title = "Theme",
	default = "dark",
	callback = function(value, id)
		print("Selected theme:", value, id)
	end,
}

theme:Add("Dark", "dark")
theme:Add("Light", "light")
theme:SetValue("light")
```

Call `Add(value, id)` once for each option. `id` is optional and defaults to `value`. The callback receives both the displayed `value` and its `id`. Set `default` to an option's value or ID to select it; the callback fires when that matching option is added unless `fireOnInit = false`. Without a default, the first added option is shown, and its callback waits until the user selects an option. `SetValue(idOrValue, fireCallback)` selects by value or ID and returns `true`; it returns `false` if no option matches.

### Text input

```lua
section:Input {
	title = "Display name",
	placeholder = "Type a name",
	default = "Guest",
	enterOnly = true,
	callback = function(value)
		print("Submitted:", value)
	end,
}
```

`callback` receives the entered string when the text box loses focus. Set `enterOnly = true` to call it only when the player presses Enter. `SetValue(value, fireCallback)` changes the text programmatically.

### Keybind

```lua
section:Keybind {
	title = "Toggle panel",
	default = Enum.KeyCode.G,
	callback = function(keyCode)
		print("Pressed:", keyCode.Name)
	end,
}
```

`default` should be an `Enum.KeyCode`. Click the key button to choose a new key. The callback receives that `KeyCode` when it is rebound and when the bound key is pressed. `SetValue(keyCode, fireCallback)` changes the binding in code.
