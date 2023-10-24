## A - Make An Entity
I want do a basic player movement system. 

So, let's first mock out the data we need:
```cs
using Unity.Entities;

struct PlayerMovement : IComponentData
{
    public float speed;
}
```

Underneath, let's make a our very first system. _(I recommend typing this out by hand)_:
```cs
using Unity.Entities;
using UnityEngine;

// ...

partial struct PlayerMovementSystem : ISystem
{
    public void OnCreate(ref SystemState state)
    {
        Debug.Log("OnCreate");
    }
}
```

Let's create an entity, with the component:
```cs
// ...
public void OnCreate(ref SystemState state)
{
    // Create an entity during runtime
    var playerEntity = state.EntityManager.CreateEntity();

    // Add PlayerMovement to the entity `Player`
    state.EntityManager.AddComponentData(playerEntity,  new PlayerMovement
    {
        speed = 1.0f
    });
    
    // Test that we can get the component data back out
    var playerMovementData = SystemAPI.GetComponent<PlayerMovement>(playerEntity);
    Debug.Log($"Speed: {playerMovementData.speed}");
}
// ...
```
_**Hint:** to help debugging. Use `state.EntityManager.SetName(playerEntity, "Player")` to give your entity a debug name._

Let's make sure that entity has a position too. In Entities this is described by a component `Unity.Transforms.LocalTransform`.
```cs
public void OnCreate(ref SystemState state)
{
    // ...
    state.EntityManager.AddComponentData(playerEntity, LocalTransform.Identity);
    // ...
}
```

Now, let's make it so we actually update position based on player input every frame.

Note that `SystemAPI.Query` is an iteration API. It filters the world for any entity containing the component (described by `RefRW`/`RefRO`) named `PlayerMovement` and the component `LocalTransform`.
```cs
// ...
public void OnUpdate(ref SystemState state)
{
    // Iterate world with EntityQuery filtering for any entity with component PlayerMovement, and LocalTransform, 
    // each match, retrieves a tuple of `(RefRO<PlayerMovement>, RefRW<LocalTransform>)`.
    // C# has `var (val1Named, val2Named) = (val1, val2)` this we use below to deconstruct the tuple.
    foreach (var (playerMovementRef, localTransformRef) in SystemAPI.Query<RefRO<PlayerMovement>, RefRW<LocalTransform>>())
    {
        var input = new Vector2(Input.GetAxis("Horizontal"), Input.GetAxis("Vertical"));
        var velocity = new float3(input.x, 0, input.y) * playerMovementRef.ValueRO.speed;
        localTransformRef.ValueRW.Position += velocity * SystemAPI.Time.DeltaTime;
        Debug.Log($"Player position: {localTransformRef.ValueRW.Position}");
    }
}
```

### Summary
- [Entities Documentation][EntitiesDocs] is your friend
- Game code in **Systems** with `ISystem`
- `EntityManager` makes changes to world
- World can store **components** and **buffers**
- `SystemAPI` accesses the world
- `SystemAPI.Query` can iterate the world
- `LocalTransform` ≈ `GameObject.Transform`

---------

## Task
Given a component:
```cs
struct Lifetime : ...
{
    public float timeLeft;
}
```
Write a system creating two entities. Both should decrement timeLeft every frame.

### Expect Result
<img src="New-Start/images/TaskAExpectedResult.gif">

### Bonus Task
1. Find documentation on `EntityCommandBuffer` (hint, it's a deffered `EntityManager`)
2. Use it to make the entity be destroyed when `timeLeft` is bellow 0.

Remember, ask for help if you're stuck. The answer is here, but not going to learn much if you just open the answer :P When done, you can use it to validate your solution. [Task A Solution](https://github.com/Daxode/ECS-Workshop/commit/f546edc7c5bd707696954f65dda7b37a8b0e93d1).

-----
[<- Back to Home](Home) | [Next Chapter ->](NS-B-Authoring-vs-Runtime)

[EntitiesDocs]: https://docs.unity3d.com/Packages/com.unity.entities@latest
