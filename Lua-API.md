## Logging

```lua
DuskLog(level, message)

-- Example

DuskLog("info", "Logging message from Lua!")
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

Dusk.Input.MapKey("jump", Dusk.Input.Keys.Space)
```

```lua
Dusk.Input.MapMouseButton(inputId, button)

-- Example

Dusk.Input.MapMouseButton("fire", Dusk.Input.MouseButtons.Left)
```

```lua
Dusk.Input.GetMappedKey(inputId)

-- Example

local key = Dusk.Input.GetMappedKey("jump")
```

```lua
Dusk.Input.GetMappedMouseButton(inputId)

-- Example

local button = Dusk.Input.GetMappedMouseButton("jump")
```