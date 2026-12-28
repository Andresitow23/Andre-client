
package com.andre.client;

import net.fabricmc.api.ClientModInitializer;
import net.fabricmc.fabric.api.client.rendering.v1.hud.HudElementRegistry;
import net.minecraft.client.Minecraft;
import net.minecraft.resources.Identifier;

public class AndreClientClient implements ClientModInitializer {
    @Override
    public void onInitializeClient() {
        HudElementRegistry.addLast(
            Identifier.fromNamespaceAndPath("andre-client", "fps"),
            (graphics, delta) -> {
                Minecraft mc = Minecraft.getInstance();
                String texto = "Andre Client | FPS: " + mc.getFps();
                graphics.text(mc.font, texto, 5, 5, 0xFF55FFFF);
            }
        );
    }
}
