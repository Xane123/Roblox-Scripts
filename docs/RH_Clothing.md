# Intro (Abstract?)
In modern Royale High, clothing (at least the more recent sets) is very customizable — each item has multiple "toggles", which affect them in different ways from item to item, but can completely change the clothing's style, or may just adjust the item's height (like some shoes and skirts), things which would be more appropriate for the newer **variations**.

Although the player is intended to switch toggles and pick their variations using the on-screen list and buttons respectively, this document will explain how to do these actions through scripts, as a reference for **RH Accessory Preserver**'s possible *automation update*, making saving whole toggles as easy as clicking/tapping a button.

Here's a table of contents (added by ), if you would like to jump to any section:
<!--toc:start-->
- [Trying On Clothes](#trying-on-clothes)
- [Toggles & Styles](#toggles-styles)
- [Adding Variation (Advanced)](#adding-variation-advanced)
<!--toc:end-->
# Trying On Clothes
To try on arbitrary clothes, just fire the `PreviewItem` RemoteEvent with the desired item's model name, like so:
```lua
--[[
	Replace this with an item you would like to try on! The face light is "unavailable",
	hidden from the shop, but you can safely check it out like if it was for sale there.
]]--
local ITEM_NAME = "Picture Perfect Face Light"

local metadata = game:GetService("ReplicatedStorage").Inventory.GetDetailedAsset:InvokeServer(
    ITEM_NAME
)
if metadata and type(metadata) == "table" then
	if not metadata.CantTryOn then
		game:GetService("ReplicatedStorage").ItemPreviewNetwork.PreviewItem:FireServer(
			ITEM_NAME
		)
	else
		warn(metadata.Alias, "is a halo or other item that you can't try on. For your safety, this request has been canceled.")
	end
else warn("Couldn't get this item's info to make sure it's legally able to be \"tried\".")
end
```
If an invalid name's used, nothing will happen. This RemoteEvent will let you try on items marked as "unavailable" in their metadata, but I haven't tried previewing halos this way. Those items have a `CantTryOn` variable set, which may block "try on" mode, even when calling this RemoteEvent directly, bypassing the missing "try on" button in the shop.
> [!WARNING]
> Being able to try on and "wear" any halo without trading for or winning a halo from the Dream Fountain would be game-breaking, and exploiters could deceive other players by hiding the "try on" icon or covering it with other overhead icons, which can be shown at any time by firing their RemoteEvents, so it doesn't seem likely that Royale High would have an oversight like this.
> 
> At worst, they could use it as a "honeypot", since only exploiters could request to try on halos like this, so doing this could lead to a ban from Royale High. That's why the code block above uses `GetDetailedAsset` before requesting to try on the item; If it isn't supposed to happen, my code won't even ask the server.

Fun fact: You can use `GetDetailedAsset` to get any item's proper name (`results`.Alias), description (`results`.ShortDescription), price (`results`.Price), and credits (`results`.Creator)! RH Accessory Preserver doesn't use this RemoteFunction (it grabs items' names from Royale High's toggle/variation GUI), but it could come in handy for RH scripts that need to dynamically call items by their full names instead of the sometimes inconsistent "internal names" that their models use. These shortened names are also used in saved outfits' data.
# Toggles & Styles
After you've entered Try On Mode, changing toggles through code is *really* easy! Just use the `Equip` RemoteEvent to "equip" a different toggle, which will keep you in Try On if you request the same item here. This is the same RemoteEvent Royale High uses when clicking on toggles in its list.
```lua
game:GetService("ReplicatedStorage").TogglesNetwork.Equip:FireServer(
    "Picture Perfect Face Light",	-- Replace this with the item you're editing/trying on.
    1,	-- Toggle number. (For items with fem/masc sections, they're in that order.)
    nil,
    nil,	-- Array of "Multicolor#" Color3 values. The item reverts to default colors without it.
    nil
)
```
For items with feminine and masculine toggles, Royale High shows its usual bias and puts "ladies first" — feminine toggles use the first numbers, then *masculine* toggles use the numbers after them.
# Adding Variation (Advanced)
Unlike toggles, variations are somewhat more complicated. Any decently modern Royale High item will include at least a couple variation categories and some optional "features". When you begin customizing or trying on one of these items, the server automatically sends data like what each category (CycleGroup) is called, what each of its options are named (which I call "variations").

You can use `LoadDynamicVariantsInfo` to intercept and make use of this data, which you will need to switch between variations, since you need the category and variation's **exact** names when you make a request using `SetDynamicToggleVariantData`.

To grab this data, use code like this to automatically copy it to a variable, so other functions can reference it later:
```lua
local LastVariationData = nil
game:GetService("ReplicatedStorage").TogglesNetwork.LoadDynamicVariantsInfo.OnClientEvent:Connect(function(_info)
	LastVariationData = _info
end)
```
The next time you open the customization GUI (by entering Try On Mode) or change toggles/variations, a table like the one below will be stored in the `LastVariationData` variable in the code block above. You can reference this to know what the table's structure is, and if you know what data you need, you can use this to automate saving outfits or automatically changing between variations.
```lua
{	-- Positions of each SubToggle, CycleGroup, and variations within their respective lists (for its UI), all thrown into this single messy list.
	["LayoutOrderData"] = 	{
		["No Stockings"] = "3"
		["Fur on Stockings"] = "1"
		["Cycle Shorts or Pants"] = "2"
		["See-Through Stockings"] = "1"
		["Cycle Stockings Transparency"] = "1"
		["Opaque Stockings"] = "2"
		["Leggings"] = "3"
		["Fur on Boots"] = "3"
		["Garters & Sock Frill"] = "2"
		["Short Shorts"] = "1"
		["Gemstone"] = "4"
		["Longer Shorts"] = "2"
		["Ribbon"] = "5"
	}
	["ModelObjectValue"] = ReplicatedStorage.Value	-- ObjectValue pointing to the current item, which disappears after a couple seconds.
	["CurrentData"] = 	{
		["CyclesData"] = 		{	-- Selected variations within each category/CycleGroup.
			["Cycle Stockings Transparency"] = "See-Through Stockings"
			["Cycle Shorts or Pants"] = "Short Shorts"
		}
		["SubToggles"] = 		{	-- Represents which "optional features" are shown/enabled.
			["Fur on Boots"] = true
			["Fur on Stockings"] = true
			["Gemstone"] = true
			["Garters & Sock Frill"] = true
			["Ribbon"] = true
		}
	}
	["CycleGroups"] = 	{	-- THE most important section, the categories and lists of variations in each.
		["Cycle Stockings Transparency"] = 		{
			"See-Through Stockings", "Opaque Stockings", "No Stockings"
		}
		["Cycle Shorts or Pants"] = 		{
			"Short Shorts", "Longer Shorts", "Leggings"
		}
	}
}
```
To use a specific variation, just send a request using the `SetDynamicToggleVariantData` RemoteEvent. Like the section before this one, it's *still* more complicated to modify variations; Instead of just giving the item's internal name, you have to reference its model within EquippedStorage, which is more technical than anything you have to do for toggles.

For this example, try on the Lullaby Nikolai & Lauralai heels, then run the code below to make its stockings opaque. This example will only work out of the box for heels/shoes, though. For most accessories, you'll have to link to `workspace.EquippedStorage.Accessories` instead, and skirts (for whatever reason) have their own folder, `workspace.EquippedStorage.Skirts`.
```lua
game:GetService("ReplicatedStorage").TogglesNetwork.SetDynamicToggleVariantData:FireServer(
	workspace.EquippedStorage.Heels[game:GetService("Players").LocalPlayer.Name].Heels,	-- Target model (usually in Accessories, but this example uses heels)
	nil,	-- Unknown
	{
		["Cycle Stockings Transparency"] = "Opaque Stockings"	-- CycleGroup to affect, then the variation name within it
	}
)
```
