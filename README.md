# Eclipse RCP Test App

## About

Eclipse RCP application made with the plug-in wizard's view template, with a product configuration.

## Context

The project is the output of the plug-in project wizard with the template "RCP application with a view", and the product configuration [`test.product`](test.product). The view shows a list with three items.

![The RCP Application window](doc/eclipse-rcp-test-app.png)

## Run the application on macOS

These steps use macOS on Apple silicon and the latest release of the [Eclipse platform](https://download.eclipse.org/eclipse/downloads/). Step 2 finds the latest release. Step 4 finds the Java version that this release needs.

Before you start, clone this repository. Do all the steps in the same terminal window.

1. Make an empty folder and go to it:

   ```sh
   mkdir test-app-run
   cd test-app-run
   ```

2. Find the name of the latest Eclipse release:

   ```sh
   ECLIPSE_BUILD=$(curl -s https://download.eclipse.org/eclipse/downloads/data.json | grep -oE 'R-[0-9.]+-[0-9]{12}' | head -1)
   ECLIPSE_VERSION=$(echo "$ECLIPSE_BUILD" | cut -d- -f2)
   echo "$ECLIPSE_BUILD"
   ```

3. Download the Eclipse platform and extract it:

   ```sh
   curl -L -O "https://download.eclipse.org/eclipse/downloads/drops4/$ECLIPSE_BUILD/eclipse-platform-$ECLIPSE_VERSION-macosx-cocoa-aarch64.tar.gz"
   tar -xzf "eclipse-platform-$ECLIPSE_VERSION-macosx-cocoa-aarch64.tar.gz"
   ```

4. Find the Java version that Eclipse needs, and find a JDK for it:

   ```sh
   ECLIPSE="$PWD/Eclipse.app/Contents/Eclipse"
   JAVA_VERSION=$(grep -o 'requiredJavaVersion=[0-9]*' "$ECLIPSE/eclipse.ini" | cut -d= -f2)
   JDK_HOME=$(/usr/libexec/java_home -v "$JAVA_VERSION+")
   JDK_VERSION=$("$JDK_HOME/bin/java" -XshowSettings:properties -version 2>&1 | awk -F' = ' '/java.specification.version/ {print $2}')
   echo "Eclipse needs Java $JAVA_VERSION. The JDK is version $JDK_VERSION: $JDK_HOME"
   ```

   The JDK version must be equal to or more than the Java version. If it is less, install a JDK of the necessary version, for example from [Amazon Corretto](https://aws.amazon.com/corretto/) or [Eclipse Temurin](https://adoptium.net/temurin/releases/). Then do this step again. If no applicable JDK is installed, `java_home` gives a different JDK and shows no error. If you extracted the JDK from a `.tar.gz` file, set `JDK_HOME` to its `Contents/Home` folder after this step.

5. Set `REPO` to the path of your clone:

   ```sh
   REPO=~/eclipse-rcp-test-app
   ```
6. Compile the plug-in:

   ```sh
   PLUGIN="$REPO"
   ECLIPSE_JARS=$(find "$ECLIPSE/plugins" -name '*.jar' | tr '\n' ':')
   mkdir -p build/classes
   "$JDK_HOME/bin/javac" -nowarn -cp "$ECLIPSE_JARS" -d build/classes $(find "$PLUGIN/src" -name '*.java')
   ```

7. Make the plug-in jar and copy it to the `dropins` folder of Eclipse:

   ```sh
   (cd "$PLUGIN" && cp -R plugin.xml META-INF icons splash.bmp "$OLDPWD/build/classes/")
   (cd build/classes && "$JDK_HOME/bin/jar" cfm ../test_1.0.0.jar META-INF/MANIFEST.MF .)
   mkdir -p "$ECLIPSE/dropins"
   cp build/test_1.0.0.jar "$ECLIPSE/dropins/"
   ```

   The files in the jar are the files that `build.properties` of the plug-in names.

8. Start the application:

   ```sh
   Eclipse.app/Contents/MacOS/eclipse -vm "$JDK_HOME/lib/libjli.dylib" -application test.application -product test.product -data "$PWD/workspace"
   ```

   Use the two options `-application` and `-product`. Without `-application`, Eclipse starts its own workbench.

9. If the window does not come to the front, click **Eclipse** in the Dock.

These steps were tested on macOS 26.7 with Eclipse 4.42 and Temurin JDK 25.0.5.

## Credits

- The code and the images are from the Eclipse RCP application templates, under the Eclipse Public License.
