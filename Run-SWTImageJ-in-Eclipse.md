
To start SWTImageJ as an Desktop application simply import the plugin project into Eclipse.

It seems to be important to use the RCP distribution of Eclipse to get the required SWT, JFace... libraries added by default to the Plugins classpath:

[Eclipse IDE for RCP and RAP Developers](https://www.eclipse.org/downloads/packages/release/2024-12/r/eclipse-ide-rcp-and-rap-developers).

Then select the [ImageJ.java](https://github.com/eclipse-swtimagej/SWTImageJ/tree/main/org.eclipse.swt.imagej/src/ij) file (package ij) and execute the action "Run As->Java Application".

In Eclipse the needed SWT and Eclipe libraries should be available automatically.

If you want to start it with another IDE put the required libraries on the Java classpath see [info.txt](https://github.com/eclipse-swtimagej/SWTImageJ/blob/main/org.eclipse.swt.imagej/libs/info.txt) in the folder "libs".