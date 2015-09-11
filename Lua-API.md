## Logging

```lua
Dusk.Log(level, message)

-- Example

Dusk.Log("info", "Logging message from Lua!")
```

## Graphics

```lua
local window = Dusk.Graphics.GetWindow()
```

```lua
window:SetSize(width, height)

-- Example

window:SetSize(640, 480)
```

```lua
window:GetWidth()

-- Example

local width = window:GetWidth()
```

```lua
window:SetWidth(width)

-- Example

window:SetWidth(640)
```

```lua
window:GetHeight()

-- Example

local height = window:GetHeight()
```

```lua
window:SetHeight(height)

-- Example

window:SetWidth(480)
```

```lua
window:GetTitle()

-- Example

local title = window:GetTitle()
```

```lua
window:SetTitle(title)

-- Example

window:SetTitle("Window Title")
```

## Input

```lua
Dusk.Input.MapKey(inputId, key)

-- Example

Dusk.Input.MapKey("jump", Dusk.Input.Keys.SPACE)
```