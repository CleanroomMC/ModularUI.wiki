For synced GUI's you need to consider a lot more things. You can't just open a screen and everyone is happy.

First you need to decide how you want to open the GUI. Through a right click on a block or by right clicking an item?
ModularUI has helpers for both of those cases, but you can also implement custom behaviour if that's needed.

In this tutorial we will open a GUI on right clicking a block.
## Creating the Block
At the top we subscribe to some events to register the block and the item form.
Whats interesting for us is the method at the bottom `onBlockActivated()`. This is called when the block is right clicked.
Inside we first check if the method is called on server side. This is important. **Synced GUI's MUST be opened ONLY from server side!**.
Then we simply call `GuiInfos.TILE_ENTITY.open(playerIn, worldIn, pos);`. This will find the tile entity at the blocks position and tries to open the GUI on client and server side.
```java
public class TestBlock extends Block implements ITileEntityProvider {

    public static final Block testBlock = new TestBlock();
    public static final ItemBlock testItemBlock = new ItemBlock(testBlock);

    public static void preInit() {
        ResourceLocation rl = new ResourceLocation("tutorial_mod", "test_block");
        testBlock.setRegistryName(rl);
        testItemBlock.setRegistryName(rl);
        GameRegistry.registerTileEntity(TestTile.class, rl);
    }

    @SubscribeEvent
    public static void registerBlocks(RegistryEvent.Register<Block> event) {
        IForgeRegistry<Block> registry = event.getRegistry();
        registry.register(testBlock);
    }

    @SubscribeEvent
    public static void registerItems(RegistryEvent.Register<Item> event) {
        IForgeRegistry<Item> registry = event.getRegistry();
        registry.register(testItemBlock);
    }

    public TestBlock() {
        super(Material.ROCK);
    }

    @Nullable
    @Override
    public TileEntity createNewTileEntity(@NotNull World worldIn, int meta) {
        return new TestTile();
    }

    @Override
    public boolean onBlockActivated(World worldIn, @NotNull BlockPos pos, @NotNull IBlockState state, @NotNull EntityPlayer playerIn, @NotNull EnumHand hand, @NotNull EnumFacing facing, float hitX, float hitY, float hitZ) {
        if (!worldIn.isRemote) {
            GuiInfos.TILE_ENTITY.open(playerIn, worldIn, pos);
        }
        return true;
    }
}
```

## Creating the TileEntity
This is fairly simple. Extend `TileEntity` and implement `IGuiHolder`. Then override `buildUI()`. You can also override `createScreen()` to create a custom screen, but most of the time you wont need that.

Inside the `buildUI()` is where the fun stuff happens. The method is called on both client and server side, but only on client side the widgets are kept. But on both sides the syncing information is kept.
Here we currently only create a panel and attach the player inventory. **The GUI must be synced for ANY slots to work!**
```java
public class TestTile extends TileEntity implements IGuiHolder {
    
    @Override
    public ModularPanel buildUI(GuiCreationContext guiCreationContext, GuiSyncManager guiSyncManager, boolean isClient) {
        ModularPanel panel = ModularPanel.defaultPanel("tutorial_gui");
        panel.bindPlayerInventory();
        return panel;
    }
}
```