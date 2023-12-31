On this Page you will see anything you can do with the Simple Config.

SimpleConfigBuilder Functions:
* push(String)          -> Create a new Category where all following Values will be saved in,
* pop()                 -> Remove the current set Category
* comment(String)       -> Set a comment for the Category or the Value, has to be used before push(), define() or defineInRange(). Comments get ignored when it is a ranged Value.
* define(String, Value) -> Set the default Value for your Supplier
* defineInRange(String, Value) -> Set a default Value and the allowed Range for the Value. When the Value inside the .toml is outside of the Range it will be reset to its default Value the next Time the Config gets loaded.

````java
import net.xstopho.simpleconfig.builder.SimpleConfigBuilder;

import java.util.function.Supplier;

public class ExampleConfig {

    public static final SimpleConfigBuilder BUILDER = new SimpleConfigBuilder();

    public static final Supplier<Integer> normalInteger, rangedInteger;
    public static final Supplier<Double> normalDouble, rangedDouble;
    public static final Supplier<String> normalString, rangedString;
    public static final Supplier<Boolean> normalBoolean;

    static {
        BUILDER.push("Integer Values"); // Set a new Category

        normalInteger = BUILDER.define("normalInteger", 100);
        rangedInteger = BUILDER.defineInRange("rangedInteger", 5, 0, 10);

        BUILDER.pop();// Remove the current Category
        BUILDER.comment("This is a Category Comment").push("Double Values"); // Set a new Category with a comment

        normalDouble = BUILDER.define("normalDouble", 5.3);
        rangedDouble = BUILDER.defineInRange("rangedValue", 0.5, 0.0, 1.0);

        BUILDER.pop(); // Remove the current Category
        BUILDER.push("String Values"); // Set a new Category

        normalString = BUILDER.define("normalString", "This is a String.");
        rangedString = BUILDER.defineInRange("rangedString", "This String has only 35 characters!", 0, 35);

        BUILDER.pop();// Remove the current Category
        BUILDER.push("Boolean Values"); // Set a new Category

        normalBoolean = BUILDER.define("normalBoolean", true);
    }
}
````

### Config Registration
Regsiter your Config throught the SimpleConfigRegistry, when you choose the register(mod_id, SimpleConfigBuilder) Method the Mod ID will be used as the Filename.
<details>
<summary>Fabric</summary>

````java

import net.fabricmc.api.ModInitializer;
import net.xstopho.simpleconfig.api.SimpleConfigRegistry;

public class ExampleConfigMod implements ModInitializer {

    @Override
    public void onInitialize() {
        SimpleConfigRegistry.INSTANCE.register("examplemod", ExampleConfig.BUILDER);
        // or
        SimpleConfigRegistry.INSTANCE.register("examplemod", "exampleFileName", ExampleConfig.BUILDER);
    }
}

````
</details>
<details>
<summary>Neo-/Forge</summary>

````java
import net.minecraftforge.fml.common.Mod;
import net.xstopho.simpleconfig.api.SimpleConfigRegistry;

@Mod(SimpleConfigConstants.MOD_ID)
public class SimpleConfig {

    public SimpleConfig() {
        SimpleConfigRegistry.INSTANCE.register("examplemod", ExampleConfig.BUILDER);
        // or
        SimpleConfigRegistry.INSTANCE.register("examplemod", "exampleFileName", ExampleConfig.BUILDER);
    }
}
````
</details>

### Generated config File with the Toml Format
````Toml
["Integer Values"]
	normalInteger = 100
	# Range: 0 ~ 10 - Default: 5
	rangedInteger = 5
# This is a Category Comment
["Double Values"]
	normalDouble = 5.3
	# Range: 0.0 ~ 1.0 - Default: 0.5
	rangedValue = 0.5
["String Values"]
	normalString = "This is a String."
	# Allowed Length: 0 ~ 35 chars.
	rangedString = "This String has only 35 characters!"
["Boolean Values"]
	# Allowed: true - false   Default: true
	normalBoolean = true
````

### How to use these Config Values

As an Example we will use the "normalInteger" Variable for the Durability of an Item:
````java
    public static class ExampleItem extends Item {
        
        public ExampleItem() {
            super(new Item.Properties().defaultDurability(ExampleConfig.normalInteger.get()));
        }
    }
````
Since all Values are Supplier you can get all Config Values by using the .get() function after the variable.