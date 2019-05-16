### The following is a portion of code that explains how to create a compatibility plugin and add ores

```java
@CompatibilityPlugin("quark")
public class QuarkCompat implements ICompatibilityPlugin {
	
	private static final String modid = "quark";
	private static final String texturePath = "quark:blocks/";
	
	public static final Block qmarble = RevampStoneGen.marble;
	
	//Some trickery is needed because Quark stones return null if they are disabled in the config.
	//This is fine because HARD_MARBLE will not have any use if Quark's stones are disabled.
	public static final Block HARD_MARBLE = ModBlocks.makeHardBlock(qmarble != null? qmarble.getDefaultState():Blocks.AIR.getDefaultState(),0,texturePath+"stone_marble",modid,"marble");
	public static final Item ROCK_MARBLE = ModItems.makeRock(modid,"marble");
	
	public static final Item ROCK_FIRESTONE = ModItems.makeRock(modid,"firestone");
	public static final Item ROCK_ICYSTONE = ModItems.makeRock(modid,"icystone");
	
	//Add a cobblestone block so we can craft the marble items back to marble blocks
	public static final Block MARBLE_COBBLE = ModBlocks.simply((BlockHardStone) new Block(Material.ROCK).setResistance(10f).setHardness(1.5f),modid+"_limestone_cobblestone");

    @Override
    public void preInit() {
        MinecraftForge.EVENT_BUS.register(this);
    }
	
	@Override
	public void init(){
		
		//Tell the rock registry to drop end stones from biotite ore.
		//We don't need to make a hard biotite ore block becasue end blocks do not have depth values in DU yet
		//We don't need to make a biotite ore item because it already drops an item
		RockRegistry.addRock(Biotite.biotite_ore, ModItems.ROCK_ENDSTONE);
		
		if(UndergroundBiomes.firestoneEnabled){
			//Associate Quark's fire stone block with our fire stone item
			RockRegistry.addRock(UndergroundBiomes.firestoneState.getBlock(),0, ROCK_FIRESTONE);
		}
		if(UndergroundBiomes.icystoneEnabled){
			RockRegistry.addRock(UndergroundBiomes.icystoneState.getBlock(),1, ROCK_ICYSTONE);
		}
		
		if(RevampStoneGen.enableMarble) {
			//Associate Quark's marble block with our marble rock item
			RockRegistry.addRock(RevampStoneGen.marble,0, ROCK_MARBLE);	
			
			GameRegistry.addSmelting(new ItemStack(MARBLE_COBBLE), new ItemStack(RevampStoneGen.limestone), 0.1f);
		}
	
	}

	@SubscribeEvent
	public void registerBlocks(RegistryEvent.Register<Block> event) {
		IForgeRegistry<Block> registry = event.getRegistry();
	
		if(RevampStoneGen.enableLimestone) {
		    registry.register(HARD_LIMESTONE);
		    registry.register(LIMESTONE_COBBLE);
		}
	}
	
	@SubscribeEvent
	public void registerItems(RegistryEvent.Register<Item> event) {
		IForgeRegistry<Item> registry = event.getRegistry();


		if(UndergroundBiomes.icystoneEnabled){
			registry.register(ROCK_ICYSTONE);
			OreDictionary.registerOre("rockIcystone",ROCK_ICYSTONE);
		}
		
		if(UndergroundBiomes.firestoneEnabled){
			registry.register(ROCK_FIRESTONE);
			OreDictionary.registerOre("rockFirestone",ROCK_FIRESTONE);
		}
		
		if(RevampStoneGen.enableMarble) {
			registry.register(ROCK_MARBLE);
			ModItems.registerItemBlock(registry, HARD_MARBLE);
			ModItems.registerItemBlock(registry, MARBLE_COBBLE);
			
			//We don't need any "ore" entries so just add a rock one
			OreDictionary.registerOre("rockMarble",ROCK_MARBLE);
		}

	}
	
	@SideOnly(Side.CLIENT)
	@SubscribeEvent
    public void registerModels(ModelRegistryEvent event) {
		if(UndergroundBiomes.firestoneEnabled){
			ClientProxy.registerItemModel(ROCK_FIRESTONE);
		}
		
		if(UndergroundBiomes.icystoneEnabled){
			ClientProxy.registerItemModel(ROCK_ICYSTONE);
		}
		
		if(RevampStoneGen.enableMarble) {
			ClientProxy.registerItemModel(ROCK_MARBLE);
			ClientProxy.registerBlockModel(HARD_MARBLE);
			ClientProxy.registerBlockModel(MARBLE_COBBLE);
		}
	}
}


```