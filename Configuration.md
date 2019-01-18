## Guide to configuring FreakyEnchants
#### FreakyEnchants has a large amount of customization within it. Nearly every single enchantment you can customize.

Jump to Section:
* Global
* Sound
* GUI

Per-Enchantment Settings:
* Generic
* Progress Bar


***


## F.A.Q
**How do I disable an Enchantment?**

The easiest way to disable an enchantment is to remove it from the GUI. Note that administrators will still have access to it. In order to prevent this, you should also add the enchantment id under the `DisabledWorlds` in the config.yml

**Can I change the max levels for enchantments?**

No, however administrators can override the max levels with /addenchant. If you add support for extra levels in the configuration, it will be utilized.


***


### Global Settings
_These settings apply everywhere when applicable._


Name | Explanation | Example
--- | --- | ---
StatusMessage | This denotes the format that status messages will be sent to the player. | Can be set to CHAT or ACTIONBAR
NPC.Type | The EntityType that the NPC will be | You can view all entity types [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)
NPC.Name | The Display name that the NPC will have | "&a&lEnchanter"
NPC.AllowLeftClick | Whether or not the NPC can be interacted with using left click | True or False
NPC.AllowRightClick | Whether or not the NPC can be interacted with using right click | True or False
Economy.Type | What type of Economy to use. XP won't work for offline players | XP, TOKEN, VAULT
Economy.Precision | Only applies if you use XP. Number of digits after the decimal. | 2 is recommended for legibility