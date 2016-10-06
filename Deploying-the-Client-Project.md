The client is a JavaFx application that can be run as a stand alone application or via Java Web Start.
The default build create a java webstart distribution directory with example `jnlp` files.  The same project can be used to launch the client application form the command line.

#Building the client
1. Checkout the repository in to a directory, we will call it `$media`
1. From the `$media` execute `./gradlew client.app:generateJNLP
1. The build will generate the distribution in the `$media/client.app/build/webstart/` directory.
1. The webstart dir will contain a `MyWMS-client-comp.jnlp` that can be used with the jnlp `<extension>` tag.
1. A sample `MyWMS-client.jnlp` is supplied the `$media\client.app` to help launching the app.