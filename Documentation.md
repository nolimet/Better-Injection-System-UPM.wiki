# Better Injection System: how it works

These pages explain how the injection system works and why, for people and AI agents working on code that uses it. The
[main README](https://github.com/nolimet/Better-Injection-System-UPM/wiki/Home) is the reference that lists every feature. These pages build the mental model behind it and
point out the mistakes that come up most.

The Unity package ships these pages in its hidden `Documentation~` folder. Unity doesn't import folders ending in `~`,
but they're on disk, so tools and agents that read the package source can find them.

AI agents have shorter instructions of their own: [`AGENTS.md`](https://github.com/nolimet/Better-Injection-System-UPM/blob/v0.3.3/AGENTS.md) at the package root
and task-focused [agent skills](https://github.com/nolimet/Better-Injection-System-UPM/wiki/Home#agent-instructions-and-skills) (`Skills~/`), which **Window > Better
Injection System > Install Agent Skills** copies into the project. They summarize these pages and link back to them.

## Read this first (especially as an AI agent)

This is **not** Zenject, Extenject, VContainer or Microsoft.Extensions.DependencyInjection. APIs from those don't exist
here, and their habits often lead to wrong code. The rules that matter most:

1. **Field injection only.** Fields marked `[Inject]` (`BetterInjectionSystem.Attributes`) are set by
   `Injector.Inject(target, layer)`. There is no constructor, property or method injection.
2. **The container never injects what it creates.** `Bind<T>()` calls `new T()`, a factory binding calls your factory,
   and neither one injects the result's `[Inject]` fields. Pass dependencies through a factory, or have the object call
   `Injector.Inject(this, layer)` itself. See [Maps and bindings](https://github.com/nolimet/Better-Injection-System-UPM/wiki/03-Maps-And-Bindings).
3. **Everything is static.** `Injector` and `InjectionLayerManager` are static facades over one process-wide container.
   The `DiContainer` you get in `IInjectionMap.Construct` is only for `Bind` and `UnBind` inside that call.
4. **Every call returns a handle. Keep it and dispose it.** Disposing a handle undoes the call: it clears fields,
   releases instances, removes a map, or tears down a layer. In Unity, dispose in `OnDestroy`. The analyzer warns about
   discarded handles.
5. **Every binding needs a lifetime.** `Bind<T>()` alone is rejected when the map is registered. Use `AsSingleton()`,
   `AsTransient()`, `AsCached()` or `AsPooled()`. `Bind(instance)` needs `AsSingleton()` as well.
6. **A type is only resolvable as itself unless you alias it.** `Bind<Foo>()` doesn't make `IFoo` resolvable. Use
   `.As<IFoo>()` or `.AsAll()`.
7. **Injection is all-or-nothing.** If one `[Inject]` field can't be resolved, nothing is set and an
   `InjectionFailedException` lists every missing field.
8. **Never dispose the root layer handle.** It throws. `InjectionLayerManager.ClearRootLayer()` resets everything.
9. **`[Inject]` fields are `readonly` and have no initializer.** The analyzer enforces both (BIS012, BIS003).
10. **One class per map.** Outside unit tests, never a generic map built from construct and deconstruct delegates (an "action map"): every
    map then has the same type in the Inspector and in errors, and its bindings and state hide in closures. See
    [Common mistakes](https://github.com/nolimet/Better-Injection-System-UPM/wiki/10-Common-Mistakes#maps-built-from-delegates-action-maps).

## Pages

1. [Mental model](https://github.com/nolimet/Better-Injection-System-UPM/wiki/01-Mental-Model): the container, layers, maps, bindings and handles, and how they fit together.
2. [Layers and resolution](https://github.com/nolimet/Better-Injection-System-UPM/wiki/02-Layers-And-Resolution): how a type is looked up, child overrides, named layers.
3. [Maps and bindings](https://github.com/nolimet/Better-Injection-System-UPM/wiki/03-Maps-And-Bindings): `Construct`, the three ways to bind, aliases, getting dependencies
   into what the container creates.
4. [Lifetimes and ownership](https://github.com/nolimet/Better-Injection-System-UPM/wiki/04-Lifetimes-And-Ownership): who creates, keeps and disposes each instance.
5. [Injection](https://github.com/nolimet/Better-Injection-System-UPM/wiki/05-Injection): `Inject`, `ResolveHandle`, all-or-nothing, cycles, injecting the same object twice.
6. [Deferred injection](https://github.com/nolimet/Better-Injection-System-UPM/wiki/06-Deferred-Injection): injecting objects whose bindings show up later.
7. [Handles and teardown](https://github.com/nolimet/Better-Injection-System-UPM/wiki/07-Handles-And-Teardown): what disposing each handle undoes, and in what order.
8. [Fallback resolver](https://github.com/nolimet/Better-Injection-System-UPM/wiki/08-Fallback-Resolver): bridging to an older injection system while migrating away from it.
9. [Unity patterns](https://github.com/nolimet/Better-Injection-System-UPM/wiki/09-Unity-Patterns): map components, scene layers, `MonoBehaviour` targets, execution order.
10. [Common mistakes](https://github.com/nolimet/Better-Injection-System-UPM/wiki/10-Common-Mistakes): wrong code that looks right, with the fix.

## Further reading

- [Main README](https://github.com/nolimet/Better-Injection-System-UPM/wiki/Home): every feature and its exact behavior, including what throws.
- [Analyzer rules](https://github.com/nolimet/Better-Injection-System-UPM/wiki/Analyzers): each BIS rule with examples.
- [Samples](https://github.com/nolimet/Better-Injection-System-UPM/wiki/Home#samples): one small Unity sample per feature, each with its own README.
- The XML docs on `Injector` and `InjectionLayerManager` describe each method and its exceptions.
