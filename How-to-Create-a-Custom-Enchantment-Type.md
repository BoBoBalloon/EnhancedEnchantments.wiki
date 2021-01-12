Here's a question, why would you ever need to make a custom enchantment type? Well, here's the awnser. For example, let's say you want to make a custom enchantment that can only be applied to carved pumpkins because you're just as weird as me. Now looking through the [javadocs](https://boboballoon.github.io/EnhancedEnchantments/apidocs/index.html) you see that there is no enchantment superclass that exists that supports ONLY carved pumpkins, so you leave a bad review and cry yourself to sleep. Well now you don't have to! This tutorial will show you exactly how to make your pumpkin dreams a reality!

Now lets get started, first you need to decide what superclass best fits your type. For example, let's say you want to make a type that works on all iron tools, but ONLY iron tools, the best class to extend would be the [ToolEnchantment](https://boboballoon.github.io/EnhancedEnchantments/apidocs/me/boboballoon/enhancedenchantments/enchantment/ToolEnchantment.html) class. But in this case there is nothing we can do so we'll just extend the highest superclass [Enchantment](https://boboballoon.github.io/EnhancedEnchantments/apidocs/me/boboballoon/enhancedenchantments/enchantment/Enchantment.html).

    public abstract class PumpkinEnchantment extends Enchantment {}

Now we got some issues, we need to write a constructor and implement/override some methods, it should look a little something like this!

    public PumpkinEnchantment(String name, int maxLevel, EnchantmentTier tier, EnchantmentTrigger trigger, List<String> description) {
        super(name, maxLevel, tier, trigger, description);
    }

    @Override
    public String applicableTo() {
        return null;
    }

    @Override
    public boolean canEnchant(ItemStack itemStack) {
        return false;
    }

Depending on wether you extended a superclass other then [Enchantment](https://boboballoon.github.io/EnhancedEnchantments/apidocs/me/boboballoon/enhancedenchantments/enchantment/Enchantment.html) some things may look a bit different, for instance the [trigger](https://boboballoon.github.io/EnhancedEnchantments/apidocs/me/boboballoon/enhancedenchantments/enchantment/EnchantmentTrigger.html) peramater, in that case leave it be or change it to a subclass of your choosing (find a subclass on the [javadocs enchantment package](https://boboballoon.github.io/EnhancedEnchantments/apidocs/me/boboballoon/enhancedenchantments/enchantment/package-summary.html)). Now once we have that we need to change some of the values we're returning on our two methods! For the [applicableTo](https://boboballoon.github.io/EnhancedEnchantments/apidocs/me/boboballoon/enhancedenchantments/enchantment/Enchantment.html#applicableTo()) method all we need is a string that describes what type of items the enchantment can be applied to (will show up in the [enchanted book itemstack](https://boboballoon.github.io/EnhancedEnchantments/apidocs/me/boboballoon/enhancedenchantments/enchantment/EnchantedBook.html#getBook())), in this case, im going to choose "pumpkins".

    public PumpkinEnchantment(String name, int maxLevel, EnchantmentTier tier, EnchantmentTrigger trigger, List<String> description) {
        super(name, maxLevel, tier, trigger, description);
    }

    @Override
    public String applicableTo() {
        return "pumpkins";
    }

    @Override
    public boolean canEnchant(ItemStack itemStack) {
        return false;
    }

As for the [canEnchant](https://boboballoon.github.io/EnhancedEnchantments/apidocs/me/boboballoon/enhancedenchantments/enchantment/Enchantment.html#canEnchant(org.bukkit.inventory.ItemStack)) method, we need to return a boolean that will be true when the itemstack provided is ok to enchant, this is very simple, in this case we just need to check if the [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) enum is equal to a carved pumpkin.

    public abstract class PumpkinEnchantment extends Enchantment {
        public PumpkinEnchantment(String name, int maxLevel, EnchantmentTier tier, EnchantmentTrigger trigger, List<String> description) {
            super(name, maxLevel, tier, trigger, description);
        }

        @Override
        public String applicableTo() {
            return "pumpkins";
        }

        @Override
        public boolean canEnchant(ItemStack itemStack) {
            return itemStack.getType() == Material.CARVED_PUMPKIN;
        }
    }

And that's it! To use our new enchantment all we have to do is [create a new enchantment](https://github.com/BoBoBalloon/EnhancedEnchantments/wiki/How-to-Create-a-Custom-Enchantment) using the enchantment class we just made, as the superclass!