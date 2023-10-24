## B - Authoring vs Runtime
Create Entity is fun, but not very designer friendly. Let's fix that with an authoring workflow!

### Updated ECS Dictionary
- ***E*ntity:** A key to data in the world
- ***C*omponent:** The data
- ***S*ystem:** Steers logic in the world
- **World:** Runs systems & stores data
- **Archetype:** A set of unique components
- **EntityQuery:** Filter world by Archetype
- **Iteration:** Efficient loop over EntityQuery
- **Structural Change:** Change Layout in World
- **Baking:** Serialize GO+MBs as Entity

Creating an Entity at Runtime can be moved to the Authoring process by using a baker. This means when a scene is put on disk it will run the baker, and request creation of an entity from a GO. 

In Runtime:
- `EntityManager.CreateEntity`
- `EntityManager.AddComponentData`
- `EntityManager.AddBuffer` 

In Baking: 
- `this.GetEntity`
- `this.AddComponent`
- `this.AddBuffer`

`GetEntity` will request the gameobject to become an entity, with a specfic transform. See, the Transform System is split into two components. `LocalTransform` and `LocalToWorld`. 

`LocalTransform` is your transform relative to your parent. This is what you should use in simulation to move around your Entity. E.g. the Physics package will move this transform around, so think of it like `UnityEngine.Transform`. 

`LocalToWorld` is for rendering. If `LocalTransform` is present it's calculated from that.

So, use `TransformUsageFlags` to request the kind of transform usage your feature is requiring. If your features is a damage system, `TUF.None` is best, as that feature will likely not require a  `LocalTransform`. But a floating boat system, would move it so `TUF.Dynamic` can be used here. (Strive to always pick the least restrictive, so optimizations can occur).

Now that you have an Entity from `GetEntity` you can add what you want to it.
So from:
```cs
public void OnCreate(ref SystemState state)
{
    var playerEntity = state.EntityManager.CreateEntity();
    state.EntityManager.AddComponentData(playerEntity,  new PlayerMovement
    {
        speed = 1.0f
    });
    state.EntityManager.SetName(playerEntity, "Player");
    state.EntityManager.AddComponentData(playerEntity, LocalTransform.Identity);
}
```
To This:
```cs
class Baker : Baker<PlayerMovementAuthor>
{
    public override void Bake(PlayerMovementAuthor authoring)
    {
        var playerEntity = GetEntity(TransformUsageFlags.Dynamic);
        AddComponent(playerEntity,  new PlayerMovement
        {
            speed = authoring.speed
        });
    }
}
```

As:
- `state.EntityManager.CreateEntity()` becomes `GetEntity(...)`
- `state.EntityManager.AddComponentData(...)` becomes `AddComponent(...)`
- `state.EntityManager.SetName(playerEntity, "Player")` is described by the baked GO's name
- `state.EntityManager.AddComponentData(playerEntity, LocalTransform.Identity)` is described by requesting `TransformUsageFlags.Dynamic` in `GetEntity`

### Summary
- **SubScenes** only stores Runtime Data 
- **SubScenes** request GameObjects to Bake
- Baking turns a GO into an **Entity**
- Inherit `Baker<T>` defines MB -> XYZ components
- `GetEntity` is your friend

---------

## Task
- No longer add the two ‘fake’ `Lifetime` entities.
- Without adding any new components to the prefab **SpellBall**, make the object use `Lifetime`.

### Expect Result
<img src="Course-of-a-Boat/images/TaskBExpectedResult.gif">

### Bonus Task
Think about how you can use Bakers to create authoring workflows. 
E.g. using nanoseconds during runtime but still wanting to type in seconds as a level designer.

Remember, ask for help if you're stuck. The answer is here, but not going to learn much if you just open the answer :P When done, you can use it to validate your solution. [Task B Solution](https://github.com/Daxode/ECS-Workshop/commit/741e4cf858d0608db22636271e4adfefd2b6f740).

-----
[<- Previous Chapter](NS-A-Make-An-Entity) | [Next Chapter ->](NS-C-Instantiate-Prefab)
