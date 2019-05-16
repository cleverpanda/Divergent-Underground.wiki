### # The following is a portion of code that explains how to create a compatibility plugin and add ores

```java
//mark this class as a plugin
@CompatibilityPlugin("immersiveengineering")
public class ImmersiveEngineeringCompat implements ICompatibilityPlugin {

	//base location where the block textures are
	private static final String texturePath = "immersiveengineering:blocks/";
	
	//The mod id for naming purposes. This can be shortened to a nickname
	private static final String id = "ie"; 
	
	//Make the hard copper ore block that will generate with:
	//The block state to be replaced
	//The Divergent Underground block type (0 = rock,1 = ore, 2 = gem)
	//the resource location of the block texture.  (here it is immersiveengineering:blocks/ore_copper)
	//the mod id from before
	//the ore name
	public static final Block HARD_COPPER = ModBlocks.makeHardBlock(IEContent.blockOre.getStateFromMeta(BlockTypes_Ore.COPPER.getMeta()),1,texturePath+"ore_copper",id,"copper");
	
	//Make the ore item to be dropped
	public static final Item ORE_COPPER = ModItems.makeOre(id,"copper");
	
	//required
    @Override
    public void preInit() {
        MinecraftForge.EVENT_BUS.register(this);
    }
	
	@Override
	public void init(){
		//Tell the rock registry to drop stones from the IE copper ore, because IE copper generates in vanilla stone.
		//Note that we don't need our hard copper, because the game will associate them after and replace drops properly.
		//Requires a BLOCK reference and an optional META value
		RockRegistry.addRock(IEContent.blockOre,BlockTypes_Ore.COPPER.getMeta(), ModItems.ROCK_STONE);			
		
		//Tell the ore registry to associate the IE copper ore block with our new item ore drop
		OreRegistry.addOre(IEContent.blockOre,BlockTypes_Ore.COPPER.getMeta(), ORE_COPPER);

		//Add any necessary crafting/smelting support for our item.
		//In this case, the IE copper block has a smelting recipe, so we need to add that recipe for our ore item
		GameRegistry.addSmelting(ORE_COPPER, new ItemStack(IEContent.itemMetal,1,0), 0.3F);
	}

	@SubscribeEvent
	public void registerBlocks(RegistryEvent.Register<Block> event) {
		IForgeRegistry<Block> registry = event.getRegistry();
		//Register our block with forge
		registry.register(HARD_COPPER);
	}

	@SubscribeEvent
	public void registerItems(RegistryEvent.Register<Item> event) {
		IForgeRegistry<Item> registry = event.getRegistry();
		//Register our item block and ore item with forge
		registry.register(ORE_COPPER);
		ModItems.registerItemBlock(registry, HARD_COPPER);

		//Adds ore dictionary entried for "oreCopper" and "rockOreCopper"
		DivergentUnderground.doDicts("Copper",ORE_COPPER,HARD_COPPER);
	}

	@SideOnly(Side.CLIENT)
	@SubscribeEvent
	public void registerModels(ModelRegistryEvent event) {
		//Register model handlers
		ClientProxy.registerItemModel(ORE_COPPER);
		ClientProxy.registerBlockModel(HARD_COPPER);
	}

}

```
