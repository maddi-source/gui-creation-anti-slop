# Luau UI patterns

The following is a proposed API shape, not a claim that every library supports it. Keep configuration easy to scan and group controls by purpose.

```lua
local Window = Library:Window({
    Name = "My Window",
    FadeSpeed = 0.25,
})

-- Settings tab
do
    local SettingsSection = SettingsTab:Section({ Name = "General", Side = 1 })

    SettingsSection:Toggle({
        Name = "Enabled",
        Flag = "GeneralEnabled",
        Default = false,
        Callback = function(Value)
            print(Value)
        end,
    }):Keybind({
        Name = "Hotkey",
        Flag = "GeneralHotkey",
        Default = Enum.KeyCode.Z,
        Mode = "Toggle",
        Callback = function(Value)
            print(Value)
        end,
    })
end
```

The following is an example of a different API family. The `Library` value must already be loaded in the user's supported environment. Callbacks are demonstrations and should be replaced with requested behavior.

```lua
local Window = Library:CreateWindow({
    Title = "My Window",
    Center = true,
    AutoShow = true,
})

local MainTab = Window:AddTab("Main")
local General = MainTab:AddLeftGroupbox("General")

General:AddToggle("NotificationsEnabled", {
    Text = "Notifications",
    Default = false,
    Callback = function(Value)
        print("Notifications", Value)
    end,
})

General:AddSlider("Volume", {
    Text = "Volume",
    Default = 50,
    Min = 0,
    Max = 100,
    Rounding = 0,
    Callback = function(Value)
        print("Volume", Value)
    end,
})

General:AddDropdown("Theme", {
    Text = "Theme",
    Values = { "Dark", "Light" },
    Default = 1,
    Multi = false,
    Callback = function(Value)
        print("Theme", Value)
    end,
})

local Appearance = MainTab:AddLeftTabbox()
local Colors = Appearance:AddTab("Colors")
Colors:AddToggle("UseAccent", {
    Text = "Use accent color",
    Default = true,
})
```

The first example's `SettingsTab` is assumed to exist, since tab creation differs among APIs. For executable code, create it using the selected library's documented method. Verify optional fields and keybind syntax against the actual version in use.

