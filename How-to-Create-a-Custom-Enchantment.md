So first things first, decide what type of enchantment you want to make and what type of item it will be applied to, once you do, look at the [javadocs](https://boboballoon.github.io/EnhancedEnchantments/apidocs/index.html) to see what class to use, in this case i'm going to make a chestplate enchantment called _Ultra Thorns_.

For that we are gonna need to do something a little like this:

    public class UltraThorns extends ChestplateEnchantment {}

Now our IDE is gonna tell us we have some errors, reason being we need to write the constructor and implement a method, now it should look a little something like this:

    public class UltraThorns extends ChestplateEnchantment {
        public UltraThorns(String name, int maxLevel, EnchantmentTier tier, ArmorEnchantmentTrigger trigger, List<String> description) {
            super(name, maxLevel, tier, trigger, description);
        }

        @Override
        public void effect(Event event, ActiveEnchantment enchantment) {
       
        }
    }

Now we have a good starting point, but we need to hard code these enchantments in, meaning having those parameters on our constructor is a bad idea, lets fix that!

Let's break it down for each parameters:

[name](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) - the name of the enchantment you want to make

[maxLevel](https://docs.oracle.com/javase/7/docs/api/java/lang/Integer.html) - the maximum level of your enchantment

[tier](https://boboballoon.github.io/EnhancedEnchantments/apidocs/me/boboballoon/enhancedenchantments/enchantment/EnchantmentTier.html) - the tier of the enchantment

[trigger](https://boboballoon.github.io/EnhancedEnchantments/apidocs/me/boboballoon/enhancedenchantments/enchantment/EnchantmentTrigger.html) - the type of event that activates your enchantment

[description](https://docs.oracle.com/javase/8/docs/api/java/util/List.html) - a description of your enchantment

Now I made my values, but you can really do whatever you want at this point:

    public class UltraThorns extends ChestplateEnchantment {
        public UltraThorns() {
            super("Ultra Thorns", 1, EnchantmentTier.MYTHIC, ArmorEnchantmentTrigger.ON_DAMAGE_TAKEN, Collections.singletonList("Insta kill attacker when 
    hit"));
        }

        @Override
        public void effect(Event event, ActiveEnchantment enchantment) {
        
        }
    }

Now we have most of it done, but we still haven't made the code that runs when our enchantment has been triggered, that's what the **effect** method is for, it has two parameters given to it that you can use however you want, lets see them:

[event](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/Event.html) - the bukkit/spigot event that was triggered (if you cast it to the right event you can grab all the info from it you want)

[enchantment](https://boboballoon.github.io/EnhancedEnchantments/apidocs/me/boboballoon/enhancedenchantments/enchantment/ActiveEnchantment.html) - the enchantment on an item that was responsible for the trigger

Now lets see it in action:

    public class UltraThorns extends ChestplateEnchantment {
        public UltraThorns() {
            super("Ultra Thorns", 1, EnchantmentTier.MYTHIC, ArmorEnchantmentTrigger.ON_DAMAGE_TAKEN, Collections.singletonList("Insta kill attacker when 
    hit"));
        }

        @Override
        public void effect(Event event, ActiveEnchantment enchantment) {
            if (!(event instanceof EntityDamageByEntityEvent)) {
                return;
            }

            EntityDamageByEntityEvent damage = (EntityDamageByEntityEvent) event;

            if (!(damage.getDamager() instanceof LivingEntity)) {
                return;
            }

            LivingEntity entity = (LivingEntity) damage.getDamager();
            entity.setHealth(0);
        }
    }

Lets review what's going on here:

    if (!(event instanceof EntityDamageByEntityEvent)) {
        return;
    }

The event that triggered is [EntityDamageEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.html), so to check if it is really another entity damaging them, we need to use the **instanceof keyword**, this will allow us to check if the [EntityDamageEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.html) is an instance of [EntityDamageByEntityEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageByEntityEvent.html), and if it's not, stop the code right there.

    EntityDamageByEntityEvent damage = (EntityDamageByEntityEvent) event;

    if (!(damage.getDamager() instanceof LivingEntity)) {
        return;
    }

This next part casts the event to [EntityDamageByEntityEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageByEntityEvent.html) so we can use its methods, than we check if the damager of this event is an intanceof a [LivingEntity](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/LivingEntity.html), if its not, stop the code right there.

    LivingEntity entity = (LivingEntity) damage.getDamager();
    entity.setHealth(0);

This last part is very easy, we just cast the damager to [LivingEntity](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/LivingEntity.html), and set its health to zero, killing it.

Now that we have our enchantment all we have to do is register it, do it like so _**inside of our onEnable method**_:

    @Override
    public void onEnable() {
        EnhancedEnchantmentsAPI.getEnchantmentManager().registerEnchantments(new UltraThorns());
    }

And boom, we did it!

P.S. Remember, whenever you make a field in your enchantment class, remember to give it the _**transient**_ keyword to ensure it is not serialized along with the rest of the enchantment!