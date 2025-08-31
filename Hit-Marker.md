# Overview
Hit marker is a feature that provides sensory feedback to the player when a successful attack takes place. It acts as a damage indicator which flashes the entity in opacity.

# Usage
Add the component to the entity you want the hit markers on.

    Entity player =
        new Entity()
            .addComponent(new TextureRenderComponent("images/box_boy_leaf.png"))
            .addComponent(new PhysicsComponent())
            .addComponent(new ColliderComponent())
            .addComponent(new HitboxComponent().setLayer(PhysicsLayer.PLAYER))
            .addComponent(new PlayerStatsDisplay())
                .addComponent(new HitMarkerComponent());

