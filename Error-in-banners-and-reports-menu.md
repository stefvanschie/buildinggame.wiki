MC version: 1.21.11
BuildingGame version: 14.0.0
PaperMC version: 1.21.11-110-main@c59990d

Hi, when I try to generate a banner I get this error in console:

`[15:57:21 ERROR]: [BuildingGame] Exception while handling click event in inventory '§aBase color', slot=13, item=LIGHT_BLUE_BANNER
com.gmail.stefvanschiedev.buildinggame.inventoryframework.exception.XMLReflectionException: java.lang.reflect.InvocationTargetException
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.pane.Pane.lambda$loadItem$2(Pane.java:594) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.GuiItem.callAction(GuiItem.java:178) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.pane.OutlinePane.click(OutlinePane.java:288) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.InventoryComponent.click(InventoryComponent.java:205) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.type.ChestGui.click(ChestGui.java:207) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.GuiListener.onInventoryClick(GuiListener.java:84) ~[?:?]
        at co.aikar.timings.TimedEventExecutor.execute(TimedEventExecutor.java:80) ~[paper-api-1.21.11-R0.1-SNAPSHOT.jar:?]
        at org.bukkit.plugin.RegisteredListener.callEvent(RegisteredListener.java:71) ~[paper-api-1.21.11-R0.1-SNAPSHOT.jar:?]
        at io.papermc.paper.plugin.manager.PaperEventManager.callEvent(PaperEventManager.java:54) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at io.papermc.paper.plugin.manager.PaperPluginManagerImpl.callEvent(PaperPluginManagerImpl.java:131) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at org.bukkit.plugin.SimplePluginManager.callEvent(SimplePluginManager.java:628) ~[paper-api-1.21.11-R0.1-SNAPSHOT.jar:?]
        at net.minecraft.server.network.ServerGamePacketListenerImpl.handleContainerClick(ServerGamePacketListenerImpl.java:3296) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.network.protocol.game.ServerboundContainerClickPacket.handle(ServerboundContainerClickPacket.java:59) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.network.protocol.game.ServerboundContainerClickPacket.handle(ServerboundContainerClickPacket.java:14) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.network.PacketProcessor$ListenerAndPacket.handle(PacketProcessor.java:99) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.network.PacketProcessor.executeSinglePacket(PacketProcessor.java:33) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.server.MinecraftServer.pollTask(MinecraftServer.java:1504) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.server.MinecraftServer.recordTaskExecutionTimeWhileWaiting(MinecraftServer.java:1230) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.server.MinecraftServer.runServer(MinecraftServer.java:1346) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.server.MinecraftServer.lambda$spin$2(MinecraftServer.java:388) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at java.base/java.lang.Thread.run(Thread.java:1570) ~[?:?]
Caused by: java.lang.reflect.InvocationTargetException
        at java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:118) ~[?:?]
        at java.base/java.lang.reflect.Method.invoke(Method.java:580) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.pane.Pane.lambda$loadItem$2(Pane.java:589) ~[?:?]
        ... 20 more
Caused by: com.gmail.stefvanschiedev.buildinggame.inventoryframework.exception.XMLLoadException: Specified method could not be found
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.pane.Pane.loadItem(Pane.java:606) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.pane.OutlinePane.load(OutlinePane.java:601) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.type.util.Gui.loadPane(Gui.java:732) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.InventoryComponent.load(InventoryComponent.java:329) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.type.ChestGui.load(ChestGui.java:382) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.type.ChestGui.load(ChestGui.java:325) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.type.ChestGui.load(ChestGui.java:402) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.utils.guis.buildmenu.bannermenu.ColorBannerMenu.<init>(ColorBannerMenu.java:49) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.utils.guis.buildmenu.bannermenu.BaseColorBannerMenu.bannerClick(BaseColorBannerMenu.java:84) ~[?:?]
        at java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:103) ~[?:?]
        ... 22 more`

And when I right click in the reports menu I get this error:

`[16:08:25 ERROR]: [BuildingGame] Exception while handling click event in inventory '§aReports', slot=1, item=PLAYER_HEAD
com.gmail.stefvanschiedev.buildinggame.inventoryframework.exception.XMLLoadException: Specified property type is not registered
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.pane.Pane.loadItem(Pane.java:448) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.pane.StaticPane.load(StaticPane.java:473) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.type.util.Gui.loadPane(Gui.java:732) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.InventoryComponent.load(InventoryComponent.java:329) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.type.ChestGui.load(ChestGui.java:382) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.type.ChestGui.load(ChestGui.java:325) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.type.ChestGui.load(ChestGui.java:402) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.utils.guis.ConfirmationMenu.<init>(ConfirmationMenu.java:39) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.utils.guis.ReportMenu.lambda$new$2(ReportMenu.java:82) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.GuiItem.callAction(GuiItem.java:178) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.pane.OutlinePane.click(OutlinePane.java:288) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.pane.PaginatedPane.click(PaginatedPane.java:332) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.InventoryComponent.click(InventoryComponent.java:205) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.type.ChestGui.click(ChestGui.java:207) ~[?:?]
        at Building Game [v14.0.0].jar//com.gmail.stefvanschiedev.buildinggame.inventoryframework.gui.GuiListener.onInventoryClick(GuiListener.java:84) ~[?:?]
        at co.aikar.timings.TimedEventExecutor.execute(TimedEventExecutor.java:80) ~[paper-api-1.21.11-R0.1-SNAPSHOT.jar:?]
        at org.bukkit.plugin.RegisteredListener.callEvent(RegisteredListener.java:71) ~[paper-api-1.21.11-R0.1-SNAPSHOT.jar:?]
        at io.papermc.paper.plugin.manager.PaperEventManager.callEvent(PaperEventManager.java:54) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at io.papermc.paper.plugin.manager.PaperPluginManagerImpl.callEvent(PaperPluginManagerImpl.java:131) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at org.bukkit.plugin.SimplePluginManager.callEvent(SimplePluginManager.java:628) ~[paper-api-1.21.11-R0.1-SNAPSHOT.jar:?]
        at net.minecraft.server.network.ServerGamePacketListenerImpl.handleContainerClick(ServerGamePacketListenerImpl.java:3296) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.network.protocol.game.ServerboundContainerClickPacket.handle(ServerboundContainerClickPacket.java:59) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.network.protocol.game.ServerboundContainerClickPacket.handle(ServerboundContainerClickPacket.java:14) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.network.PacketProcessor$ListenerAndPacket.handle(PacketProcessor.java:99) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.network.PacketProcessor.executeSinglePacket(PacketProcessor.java:33) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.server.MinecraftServer.pollTask(MinecraftServer.java:1504) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.server.MinecraftServer.recordTaskExecutionTimeWhileWaiting(MinecraftServer.java:1230) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.server.MinecraftServer.runServer(MinecraftServer.java:1346) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at net.minecraft.server.MinecraftServer.lambda$spin$2(MinecraftServer.java:388) ~[paper-1.21.11.jar:1.21.11-110-c59990d]
        at java.base/java.lang.Thread.run(Thread.java:1570) ~[?:?]`