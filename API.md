PineconeLib contains an API, although it's a little basic. Currently, the only features included are the ability to register different *things*, easier.
In order to use the API, you need to add the following line to your `onInitialize` Method, in your main class, ***before*** anything else.
```java
PineLib.init(MOD_ID)
```
This registers your mod's id to be the "current" mod id, which sets the namespace for the different registries. Speaking of which, let's talk about the
# Registries
The mod contains method for registering 11 *things* in different ways. In all, there's 15 methods, each with different functions. The methods are contained in the `PineRegistries` class. This list of methods include:
- 1 for Blocks
- 1 for Enchantments
- 2 for Entities
- 1 for Items
- 2 for Block Items
- 2 for Item Groups
- 2 for Particles
- 1 for Potions
- 1 for Recipes
- 1 for Sound Events
- 1 for Status Effects

Each of the Registries have a value for the name/identifier and a value. For example, an `EntityType.Builder` or `Item` or `Block`

### Notice
When referring to *things*, I'm talking about Entity Types, Items, Blocks, Particles, etc.