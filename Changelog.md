15-03-2013

- Fixed issue #1 where  Layer hit test was blocking the test from continuing down the scene graph.
- Modified the Scene method addLayer to stop automatically setting the added Layer size to the bounds of the owning Scene.

16-02-2013

- Fixed issue #2 a bug in AppInjector where the static injector wasn't recreated after a tear-down by the OS.
- Removed ActorEx which wasn't needed anymore since the core library fixed the problem it was trying to solve.