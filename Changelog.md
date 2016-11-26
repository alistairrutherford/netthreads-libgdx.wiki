25-11-2016

- Converted to use gradle build and Android Studio.

15-03-2013

- Fixed issue #1 where  Layer hit test was blocking the test from continuing down the scene graph.
- Modified the Scene method addLayer to stop automatically setting the added Layer size to the bounds of the owning Scene.

16-02-2013

- Fixed issue #2 a bug in AppInjector where the static injector wasn't recreated after a tear-down by the OS.
- Removed ActorEx which wasn't needed anymore since the core library fixed the problem it was trying to solve.

28-07-2014

- The core library has been updated to work with v1.2.0 of LibGDX. This long awaited update pulls the LibGDX from the Sonatype central repo so build is seamless.

04-08-2014

- Fixed scaling bug due to introduction of stretch viewport.