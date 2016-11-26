Pre-requisites
--------------

Java
-----

You will need at least Java 6

Third Party jars
----------------

The "tween engine" and "fixture atlas"  will have to be installed into your local repository.

I have bundled the relevant jars under the lib folder. To install run the install-libs.bat (windows) or install-libs.sh shell script (osx/linux).

Build
-----

To build the main library it's a straightforward maven build.

gradlew build

You will then need to publish to your local repo. You can use the publish.bat (windows) or publish.sh (osx/linux) scripts.