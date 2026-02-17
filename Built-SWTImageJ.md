## Built SWTImageJ

Requirements: Java JDK and Maven already installed.

To built SWTImageJ as a *.jar library and Desktop application use [Maven](https://maven.apache.org/) in the SWTImageJ directory with:

`mvn clean verify -Papp`

The Maven command `mvn clean verify -Papp` performs a fresh build of your project, runs all tests, and applies a specific configuration profile named "app"

### Desktop application built

The built will package all binaries, folders, files and SWT/Eclipse dependencies in one executable *.jar.

The built which is automatically created with the above command is located by default in the directory: /app/target

Please also **copy** the following folders and files to the export folder of the created *.jar: **plugins**, **macros**, **luts**, **images**, **about.jpg**, **functions.html**.

## Start SWTImageJ

Change the directory to the directory of the export and then execute the *.jar with:

**Windows and Linux:**

`java -jar SWTImageJ-x.x.x-SNAPSHOT-jar-with-dependencies.jar`

**MacOSX:**

`java -jar -XstartOnFirstThread SWTImageJ-x.x.x-SNAPSHOT-jar-with-dependencies.jar`

**Windows Extra:** (given path to the *.jar with whitespaces has to be quoted): 

`java -jar "C:\my export\SWTImageJ-1.5.0-SNAPSHOT-jar-with-dependencies.jar"`

## In Addition

To integrate more libraries with Maven and the target platform , see: 

https://www.vogella.com/tutorials/EclipseJarToPlugin/article.html
