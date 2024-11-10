Current Version: 2.0 Release

A Framework for creating Menu's in Cortex Command

KeyCodes can be found here

https://github.com/cortex-command-community/Cortex-Command-Community-Project-Data/wiki/SDL-Keycode-and-Scancode-enum-values-in-Lua

## REQUIRED
- Game Version 6.2.2 and above

## How to include the library
The first step is to make sure you have ExtensionMan installed

This script uses stuff from ExtensionMan so we need it.
```
require("Mods.Extensions.ExtensionMan");
```
## Create
```
self.Menu = table.Copy(require("Mods.Extensions.imenu.core"));
self.Menu:Initialize();
```

## Update
You have to find a way to get your actor
- Global Script

```
if UInputMan:KeyPressed(Key.P) then
	local actor = self.gameActivity:GetControlledActor(Activity.PLAYER_1);
	if actor then
		actor = _G["To" .. actor.ClassName](actor);
		if self.Menu:ToOpen(actor, Controller.CIM_DISABLED) then
			MyMenuFunction(self);
		end
	end
end

if self.Menu:Update() then
	self.Menu:DrawCursor();
end
```
- Actor

If using a pie menu to open a menu you could do something like this
```
if self:NumberValueExists("MyMenu") and self.Menu:ToggleOpen(self, Controller.CIM_DISABLED) then
	MyMenuFunction(self);
	self:RemoveNumberValue("MyMenu");
end
```

When updating it's important to do
```

if self.Menu:Update() then
	--self.box:Update();
	self.Menu:DrawCursor();
end
```

`self.Menu:DrawCursor()` is a function that draws the cursor, it is best to have it below all your menu updates!

## Accurate Cursors

If you want your Cursor to be accurate, make sure that...
It's at least within the box size (13 X 13 )
It hits the Red Boxs displayed in the image below (It doesn't have to be 3 pixels wide to be detected, just so it's accurate visibility wise!)

If you don't feel like using a custom cursor you can also use the default one
```bash
Data/Base.rte/GUIs/Skins/Menus/Cursor.png
```

![Accuracy](https://github.com/Bebomonky/InteractiveMenu/assets/64169768/3490ad0b-64a9-408a-9e2b-25ac38f8a9da)


![BoundingBox](https://github.com/Bebomonky/InteractiveMenu/assets/64169768/ebd94130-4cc6-4370-aa4b-0d67d0bfc3e7)

# GUI
## CollectionBox

### Description
The CollectionBox is a simple box. 98% of the time you will parent your elements to this.

Default size of a CollectionBox is 80 x 50

#### Example Usage
Making a CollectionBox

```
self.box = self.Menu:CreateGUI("COLLECTIONBOX");
self.box:SetTitle("Title");
self.box:SetPos(10, 25);
self.box:SetSize(150, 100);
self.box:Color(146);
self.box:OutlineColor(71);
self.box:OutlineThickness(2);
```
This is how the CollectionBox looks

![CollectionBox](https://github.com/Bebomonky/InteractiveMenu/assets/64169768/05c3372c-7487-463e-a49b-ce1d3b790442)

## Button

### Description
A standard point and click button

Default size of a Button is 80 x 50

Think is update function that has the entity (the controlled actor in question). Aswell the screen towards the player that is controlling the actor

#### Example Usage

```
local button = self.Menu:CreateGUI("BUTTON", self.box)
button:SetPos(10, 15);
button:SetSize(26, 26);
button:Color(146);
button:OutlineColor(144);
button:OutlineThickness(2);

button.Think = function()
	button:OutlineColor(button:IsHovered() and 117 or 144);
end
```
![Button](https://github.com/user-attachments/assets/d89802cd-a2d2-4790-93a4-b1b64a7199de)

## Label

### Description
A standard text label

#### Example Usage
We parent the label to the button, set the button text to blank, and set ContentAlignment to the center of the button based on the label size we gave it
```
local label = self.Menu:CreateGUI("LABEL", button);
button:SetText("");
label:SetText("Label");
label:SetSize(button:GetWidth(), button:GetHeight());
label:SetSmallText(true);
label:SetContentAlignment(5);
```
![Label](https://github.com/user-attachments/assets/d4d7980f-9cfd-4705-a52e-9c33e41927ae)
## ProgressBar

### Description
A standard progressbar that can be adjusted in size (and will always reach the end)

The progress bar works with fractions between 0 and 1 where 0 is 0% and 1 is 100%.

#### Example Usage

```
local pBar = self.Menu:CreateGUI("PROGRESSBAR", self.box);
pBar:SetPos(13, 70);
pBar.Timer = Timer();
pBar.Delay = 1000;
pBar.IsRunning = false;
pBar:SetFraction(0);

pBar.OnComplete = function(entity)
	pBar:SetText("Completed!");
	pBar.IsRunning = false;
end

pBar.OnProgress = function(entity, screen)
	if pBar.IsRunning then
		if pBar.Timer:IsPastSimMS(pBar.Delay) then
			pBar:SetFraction(pBar:GetFraction() + 0.05);
			pBar.Timer:Reset();
		end
		pBar:SetText(string.format("%.0f%%", pBar:GetFraction() * 100));
	end
end

local button = self.Menu:CreateGUI("BUTTON", self.box);
button:SetText("Start");
button:SetPos(10, 25);
button:SetSize(26, 26);
button:Color(146);
button:OutlineColor(144);
button:OutlineThickness(2);

button.Think = function()
	button:OutlineColor(button:IsHovered() and 117 or 144);
end

button.OnPress = function(key)
	if key == Controller.PRIMARY_ACTION then
		if pBar.IsRunning then return end
		pBar.IsRunning = true;
	end
end
```
![ProgressBar](https://github.com/user-attachments/assets/ce3b2307-109c-42c0-82c4-9b471790eefb)