*NOTE* I am making ongoing changes to convert this project to use Gradle build so the following is probably out of date. Most still applies with the exception you will have to gradlew to build and publish.bat/.sh to publish to your local repo. I will try to get this updated as soon as I can.

Pre-requisites
--------------

Maven
-----

At least Maven 3.0.4

Java
-----

You will need at least Java 6

tween-engine
--------------

The project is fully mavenized with all of the libraries you will need with one exception. The "tween engine" will have to be installed into your local repository.

Download the tween engine distribution (6.3.3) from the tween-engine Google code site here:

https://code.google.com/p/java-universal-tween-engine/downloads/list

Unzip the jar files.

You will need to install these to your local repository. I have bundled a batch file which illustrates how to do this but basically it's the following:

mvn install:install-file -Dfile=tween-engine-api.jar -DgroupId=aurelienribon.tweenengine -DartifactId=tween-engine-api -Dversion=6.3.3 -Dpackaging=jar -DgeneratePom=true

mvn install:install-file -Dfile=tween-engine-api-sources.jar -DgroupId=aurelienribon.tweenengine -DartifactId=tween-engine-api-sources -Dversion=6.3.3 -Dpackaging=jar -DgeneratePom=true

*NOTE* I have bundled the relevant libraries under the "lib" directory for now. I may remove them in which case you will have to follow the manual instructions above.

Build
-----

To build the main library it's a straightforward maven build.

mvn install

Eclipse
-------
To build the Eclipse project run the following Maven command in the root of the project:

mvn eclipse:eclipse

You will also have to ensure the **M2_REPO** class path variable is set in your Eclipse. Go to:

    Window->Preferences->Java->Build Path->Classpath Variables

Add **M2_REPO**. Enter the path to your local repo e.g. **c:\Users\Alistair\\.m2\repo** (for windows, I have no idea what it would be for Mac or Linux).