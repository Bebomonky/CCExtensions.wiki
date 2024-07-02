Current Version: 1.1 Release

A Framework for creating Menu's in Cortex Command

KeyCodes can be found here

https://github.com/cortex-command-community/Cortex-Command-Community-Project-Data/wiki/SDL-Keycode-and-Scancode-enum-values-in-Lua

You can use the GUI Editor to design your Menu (Not tested with 1.1 release)

https://github.com/cortex-command-community/Cortex-Command-Community-Project-GUI-Editor

## REQUIRED
- Game Version 6.2.2 and above

## How to include the library
The first step is to make sure you have ExtensionMan installed

This script uses stuff from ExtensionMan so we need it.
```
require("Mods.Extensions.ExtensionMan")
```
## Create
There are multiple ways to use this library in a Create function.

Based on which method you choose also applys to your Update functions!
- Regular way is to just written like this
```
self.Menu = table.Copy(require("Mods.Extensions.imenu.core"))
self.Menu:Initialize(self)
```

- Since your menu is fresh everytime, we can do this to keep the same instance of that menu
```
--Same Instance
self.Menu = table.Copy(require("Mods.Extensions.imenu.core"))
self.Menu:Initialize(self)
self.Menu.ForceOpen = true
self.Menu.OneInstance = true
```

## Update
There are multiple ways to use this library in a Update function

Based on which method you choose also applys to your Create functions!
```
--If you want your menu to run once
if self:NumberValueExists("MyMenu") then
	self.Menu:New(self, myMenuFunc)
	self:RemoveNumberValue("MyMenu")
end
```

```
--If you are using the same instance, do this instead! No need for check
self.Menu:New(self, myMenuFunc)
```

if self.Menu:Update(self) then
	self.Menu.Main:Update(self, {Cursor = self.Menu.Cursor})
	self.Menu:DrawCursor(self.Menu.Screen)
end
```
`self.Menu:DrawCursor(screen)` is a function that draws the cursor, it is best to have it below all your menu updates!

Documentation is W.I.P with the 1.1 system!

## Accurate Cursors

NOTE: I am not sure if this still applies with the rewritten release. So uhhh use this with risk


If you want your Cursor to be accurate, make sure that...
It's at least within the box size (13 X 13 )
It hits the Red Boxs displayed in the image below (It doesn't have to be 3 pixels wide to be detected, just so it's accurate visibility wise!)

If you don't feel like using a custom cursor you can also use the default one
```bash
Data/Base.rte/GUIs/Skins/Menus/Cursor.png
```

![Accuracy](https://github.com/Bebomonky/InteractiveMenu/assets/64169768/3490ad0b-64a9-408a-9e2b-25ac38f8a9da)


![BoundingBox](https://github.com/Bebomonky/InteractiveMenu/assets/64169768/ebd94130-4cc6-4370-aa4b-0d67d0bfc3e7)

# IGUI

## NOTE
In order to parent things, you have to do it after you set the name of the element!

Elements cannot have the same name or one will overwrite the other!

There is no perfect Derived data (Only the position)
# CollectionBox

## Description
The CollectionBox is a simple box. 98% of the time you will parent your elements to this.

Default size of a CollectionBox is 80 x 50

### Usage
1. Making a CollectionBox

```
self.CollectionBox = self.Menu:CreateGUI("CollectionBox")
self.CollectionBox:SetTitle("Title")
self.CollectionBox:SetPos(10, 25)
self.CollectionBox:SetSize(150, 100)
self.CollectionBox:Color(146)
self.CollectionBox:OutlineColor(71)
self.CollectionBox:OutlineThickness(2)
```
This is how the CollectionBox looks

![Cortex_Command_bJtpKUJwLb](https://github.com/Bebomonky/InteractiveMenu/assets/64169768/05c3372c-7487-463e-a49b-ce1d3b790442)
- In a update function you can do this below

```
function Update()
	if self.Menu:Update(self) then
		self.CollectionBox:Update(self, {Cursor = self.Menu.Cursor})
		self.Menu:DrawCursor(self.Menu.Screen)
	end
end
```
You have to find a way to get your actor
- Global Script

```
local actor = self.GameActivity:GetControlledActor(Activity.PLAYER_1)

if actor.ClassName == "Actor" then
	actor = ToActor(actor)

	if self.Menu:Update(actor) then
		self.CollectionBox:Update(actor, {Cursor = self.Menu.Cursor})
		self.Menu:DrawCursor(screen)
	end
end
```
- Actor
```
if self.Menu:Update(self) then
	self.CollectionBox:Update(self, {Cursor = self.Menu.Cursor})
	self.Menu:DrawCursor(screen)
end
```

- Device
```
local actor = self:GetRootParent()
if actor and IsActor(actor) then
	actor = ToActor(actor)

	if self.Menu:Update(actor) then
		self.CollectionBox:Update(actor, {Cursor = self.Menu.Cursor})
		self.Menu:DrawCursor(screen)
	end
end
```
# Button

## Description
A standard point and click button

Default size of a Button is 80 x 50

Think is update function that has the entity (the controlled actor in question). Aswell the screen towards the player that is controlling the actor

### Example Usage

```
local button = self.Menu:CreateGUI("Button", self.CollectionBox)
button:SetPos(10, 15)
button:SetSize(26, 26)
button:Color(146)
button:OutlineColor(144)
button:OutlineThickness(2)

button.Think = function(entity, screen)
	button:OutlineColor(button.IsHovered and 117 or 144)
end
```
![Cortex_Command_WXGXh9gTgI](https://github.com/Bebomonky/InteractiveMenu/assets/64169768/e3136d86-0193-46da-90dd-78eae86b23ba)

# Label

## Description
A standard text label

There is no size to a label (Subject to change)
The position of a vector is Vector(0, 0)
When parented it goes to the left of the menu (like any other element aswell)

### Example Usage

```
local label = self.Menu:CreateGUI("Label", self.CollectionBox)
label:SetText("Button01")
label:SmallText(true)
```
![Cortex_Command_CvCgHluN2M](https://github.com/Bebomonky/InteractiveMenu/assets/64169768/3b5ae161-1e0f-4d55-9d2a-7c57c711ccd4)

# ProgressBar

## Description
A standard progressbar that can be adjusted in size (and will always reach the end)

The progress bar works with fractions between 0 and 1 where 0 is 0% and 1 is 100%.

Everytime you reopen the menu, the progress will reset


(unless you have a ForceOpen and OneInstance set to true)

### Example Usage

```
local button = self.Menu:CreateGUI("Button", self.CollectionBox)
button:SetPos(10, 15)
button:SetSize(26, 26)
button:Color(146)
button:OutlineColor(144)
button:OutlineThickness(2)

button.Think = function(entity, screen)
	button:OutlineColor(button.IsHovered and 117 or 144)
end

local progressTimer = Timer()
local progressDelay = 1000
local progressIsRunning = false

button.OnPress = function(key)
	if key == Controller.PRIMARY_ACTION then
		if progressIsRunning then return end
		progressIsRunning = true
	end
end

local pbar = self.Menu:CreateGUI("ProgressBar", self.CollectionBox)
pbar:SetPos(13, 70)
pbar:SetSize(100, 10)
pbar:BGColor(146)
pbar:FGColor(117)
pbar:OutlineColor(144)
pbar:DrawAfterParent(true)

pbar.OnComplete = function(entity)
	pbar:SetText("Completed!")
	progressIsRunning = false
end

pbar.OnProgress = function(entity, screen)
	if progressIsRunning then
		if progressTimer:IsPastSimMS(progressDelay) then
			pbar:SetFraction(pbar:GetFraction() + 0.05)
			progressTimer:Reset()
		end
		pbar:SetText(string.format("%.0f%%", pbar:GetFraction() * 100))
	end
end
```
![Cortex_Command_C03iS8SWI3](https://github.com/Bebomonky/InteractiveMenu/assets/64169768/e12cceb6-74d3-472a-9c1a-697610dc623e)