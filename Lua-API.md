## Logging

```lua
DuskLog(level, message)

-- Example

DuskLog("info", "Logging message from Lua!")
```

## Events

```lua
local eventDisp = Dusk.Events.IEventDispatcher()
```

```lua
eventDisp:AddEventListener(eventId, callback)

-- Example

local prog = Dusk.GetProgram()

function onUpdate(timeInfo) end

prog:AddEventListener(prog.EVT_UPDATE, "onUpdate")
```

```lua
eventDisp:RemoveEventListener(eventId, callback)

-- Example

local prog = Dusk.GetProgram()

function onUpdate(timeInfo) end

prog:RemoveEventListener(prog.EVT_UPDATE, "onUpdate")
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
local inputSys = Dusk.Input.GetInputSystem()
```

```lua
--- Events
inputSys.EVT_KEY_PRESS
inputSys.EVT_KEY_RELEASE
inputSys.EVT_MOUSE_MOVE
inputSys.EVT_MOUSE_SCROLL
inputSys.EVT_MOUSE_BUTTON_PRESS
inputSys.EVT_MOUSE_BUTTON_RELEASE
inputSys.EVT_MAPPED_INPUT_PRESS
inputSys.EVT_MAPPED_INPUT_RELEASE
```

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

local button = Dusk.Input.GetMappedMouseButton("fire")
```