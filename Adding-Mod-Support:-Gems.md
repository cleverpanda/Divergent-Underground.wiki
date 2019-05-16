### The following is a portion of code that explains how to add gems

```java
@CompatibilityPlugin("biomesoplenty")
public class BiomesOPlentyCompat implements ICompatibilityPlugin {

	private static final String texturePath = "biomesoplenty:blocks/";
	private static final String modid = "bop";
	
	//Note the DU block type is #2 here, for gems.
	public static final Block HARD_AMETHYST = ModBlocks.makeHardBlock(BOPBlocks.gem_ore.getStateFromMeta(0),2,texturePath+"amethyst_ore",modid,"amethyst");
	public static final Item GEM_AMETHYST = ModItems.makeGem(modid,"amethyst");
	
    @Override
    public void preInit() {
        MinecraftForge.EVENT_BUS.register(this);
    }
	
	@Override
	public void init(){
		
		//Amethyst spawns in end stone so tell the rock registry to drop end stones for it
		RockRegistry.addRock(BOPBlocks.gem_ore,0, ModItems.ROCK_ENDSTONE);

		//Do not drop uncut gems if the player does not want them
		if(ConfigDivergentUnderground.doGemDrops){
			GemRegistry.addGem(BOPBlocks.gem_ore,0, GEM_AMETHYST);
		}
	}

	@SubscribeEvent
	public void registerBlocks(RegistryEvent.Register<Block> event) {
		IForgeRegistry<Block> registry = event.getRegistry();

		registry.register(HARD_AMETHYST);
	}
	
	@SubscribeEvent
	public void registerItems(RegistryEvent.Register<Item> event) {
		IForgeRegistry<Item> registry = event.getRegistry();
		
		registry.register(GEM_AMETHYST);
		ModItems.registerItemBlock(registry, HARD_AMETHYST);

		//Note that uncut gems use the format "uncutType"
    	doDicts("Amethyst",GEM_AMETHYST);
	}
    
    private static void doDicts(String type,Item ore){
    	OreDictionary.registerOre("uncut"+type, ore);
    }
    
    @SideOnly(Side.CLIENT)
    @SubscribeEvent
    public void registerModels(ModelRegistryEvent event) {
    	ClientProxy.registerItemModel(GEM_AMETHYST);
    }
}

```