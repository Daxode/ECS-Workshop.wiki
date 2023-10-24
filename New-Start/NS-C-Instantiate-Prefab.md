## C - Instantiate Prefab
Let's add the ability to shoot!

In runtime instantiating a prefab, is just copying an existing entity. `EntityManager.Instantiate` enables you to do just that. So all we need is an entity to copy. Hopefully one that doesn't move or gets rendered.

Here's the trick, `GetEntity` works on prefabs. It requests that prefab GO to also be baked, and returns an Entity representing the prefab being baked. When a prefab is baked it implicitly gets an `IComponentData` called `Prefab`.

The ECS `Prefab` component is special: 
1. It acts like the ECS `Disabled` component, so all EntityQueries, unless specified otherwise, will exclude this entity implicitly. (You can use `EntityQueryOptions.IncludePrefabs` to include them in the query. For `Disabled` there's `EntityQueryOptions.IncludeDisabledEntities`)
2. Any `GetEntity` call on a GameObject representing a prefab will implicitly add the `Prefab` component to that entity.

Let's make a component to store the data
```cs
struct Shooter : IComponentData
{
    public Entity projectile;
    public Entity shootLocationEntity;
}
```

And create a coresponding baker for the existing monobehavoiur `ShooterAuthor`
```cs
class Baker : Baker<ShooterAuthor>
{
    public override void Bake(ShooterAuthor authoring)
    {
        var entity = GetEntity(TransformUsageFlags.Renderable);
        AddComponent(entity, new Shooter
        {
            projectile = default,
            shootLocationEntity = entity
        });
    }
}
```

If GetEntity is used on a reference inside the subscene, it will just get that entity. 
So let's implement so if we have a `authoring.shotPos` set. We'll use its position instead.
```cs
new Shooter
{
    projectile = default,
    shootLocationEntity = authoring.shotPos ? GetEntity(authoring.shotPos, TransformUsageFlags.Renderable) : entity
}
```

If we use GetEntity on an object not in our scene, we will instead request it to give us a baked result.
So, let's get the Entity with `prefab` on it.
```cs
new Shooter
{
    projectile = GetEntity(authoring.projectile.gameObject, TransformUsageFlags.Dynamic),
    shootLocationEntity = ...
}
```

Now that we requested the scene to include a copy of the baked GO, but containing `prefab` so it's disabled from all system.
And since we have a reference stored with that too. We use it to make a copy of the prefab entity. 
```cs
﻿using System;
using Unity.Entities;
using Unity.Transforms;
using UnityEngine;

// ...

partial struct ShooterSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        if (!Input.GetKeyDown(KeyCode.Mouse0))
            return;

        foreach (var shooterRef in SystemAPI.Query<RefRO<Shooter>>())
        {
            // shoot
            var instance = state.EntityManager.Instantiate(shooterRef.ValueRO.projectile);
            var shootLtw = SystemAPI.GetComponent<LocalToWorld>(shooterRef.ValueRO.shootLocationEntity);
            SystemAPI.SetComponent(instance, LocalTransform.FromPosition(shootLtw.Position));
        }
    }
}
```

Now, at some point, you'll want to run something based on an asset, but only once. In MonoBehavoiurs we can implement `Start`. But with `OnCreate` it's called before the scene is loaded. Reason being, Subscenes are loaded async. To solve it, here are two concepts.
1. `state.RequireForUpdate` will stop a system from running on update until at ceartin EntityQuery, or singular component exists.
2. You can implement `ISystemStartStop`, which adds methods that run just before the very first `OnUpdate`, and the first time `OnUpdate` is no longer updated.
```cs
partial struct MySystem : ISystem, ISystemStartStop
{
    public void OnCreate(ref SystemState state)
    {
        state.RequireForUpdate<BuyingStationData>();
    }

    public void OnStartRunning(ref SystemState state)
    {
        Debug.Log("MySystem started");
    }

    public void OnStopRunning(ref SystemState state)
    {
        Debug.Log("MySystem stopped");
    }
}
```

### Summary
- `RequireForUpdate` waits System until match
- `ISystemStartStop` to wait until scene load
- `EM.Instantiate` copies any entity
- `Prefab` is just an IComponentData, `EM.Instantiate` will exclude that component from copying.
- `GetEntity` works on prefabs

---------
## Task
Given a component:
```cs
struct SpawnerData : IComponentData
{
    public Entity enemyPrefab;
    public float spawnInterval;
    public float spawnTimer;
}
```
Finish `EnemySpawnAuthor` to make enemies spawn at intervals


### Expect Result
<img src="Course-of-a-Boat/images/TaskCExpectedResult.gif">

### Bonus Task
- Make it spawn at a given location based on the authoring object's transform. Making it possible to have multiple spawners.

Remember, ask for help if you're stuck. The answer is here, but not going to learn much if you just open the answer :P When done, you can use it to validate your solution. [Task C Solution](https://github.com/Daxode/ECS-Workshop/commit/42c30774163bf9a975c0602c3e305e64767a796b).

-----
[<- Previous Chapter](NS-B-Authoring-vs-Runtime) | Next Chapter (WIP) ->
