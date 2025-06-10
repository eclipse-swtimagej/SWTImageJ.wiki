## Compile Java Plugins

The compilation of plugins is supported. The default ImageJ plugin templates ("Plugins->New->Plugin XXX") were ported to SWT.

In the plugins folder itself a two class template is available, too, where the dependent canvas class can directly opened and edited with the [Eclipse WindowBuilder](https://eclipse.dev/windowbuilder/) (SWTComposite.java). Use the action ["Plugins->Compile And Run..."](https://imagej.net/ij/docs/guide/146-31.html#toc-Subsection-31.5) and compile the main class (Plugin_Shell.java) for the composite in the plugins folder of SwtImageJ (the plugins folder is on the ImageJ classpath).

As known from ImageJ newly compiled plugins can be loaded dynamically with the menu ["Help->Refresh Menus"](https://imagej.net/ij/docs/guide/146-33.html).

## IJPluginWindowBuilderExample

A simple example has been added to create Graphical User Interfaces easily with the [WindowBuilder](https://eclipse.dev/windowbuilder/) plugin of Eclipse. The SWTComposite class can be opened and edited with the WindowBuilder plugin. To compile the plugin the SWTImage jar has to be added to the classpath (simply built and add org.eclipse.swt.imagej-x.x.x-SNAPSHOT.jar to the Java classpath). Copy the compiled plugin classes to the plugins folder of SWTImageJ thus it can be loaded as a plugin and extend the Plugins menu.