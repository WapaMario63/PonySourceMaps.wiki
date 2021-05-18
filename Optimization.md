## Optimizing your mares

The pony models were not really meant to be used in TF2 maps, so they can bloat your map if you don't change certain bits of their configuration.

### Disable Collision

TF2 (and other Source 2007 games) has a more restrictive index buffer compared to Garry's Mod (what these models were made for), going over this limit while doing collision detection with something detailed (e.g. rocket explosions calculating where splash damage should be done) will crash everyone's game. Our mares have complex collision models on their heads, so it is crucial you set your mare's prop_dynamic property "Collision" to either "Not Solid" or "Use Bounding Box" (the selection box surrounding your mare in Hammer).

### Disable Bone Followers

In the source engine, every instance of a collision model is considered an entity, this is used for models to collide properly with other objects when being animated and for ragdoll physics. Our mares have a bunch of collision models that can really bloat up the entity buffer, so since they are mostly just standing there with occasional animation changes and sometimes tracked movement, the prop_dynamic property "Disable Bone Followers" must be set to "Yes".