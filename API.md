Want to use FreakyEnchants in your plugin? Lucky for you, the API is very simple and easy to understand!

## Example of how to set the player's item in hand with an enchantment
```java
public void addEnchantmentToPlayer(Player player, String customName, int level) {
	FreakyEnchants fe = (FreakyEnchants) Bukkit.getPluginManager().getPlugin("FreakyEnchants");
	if (fe == null)
		return;
	fe.getEnchManager().addEnchant(player.getItemInHand(), level, fe.getEnchant(customName));
}
```

Note that FreakyEnchants is [open source](https://github.com/MSWS/FreakyEnchants), if you have any questions make sure to check the source first!