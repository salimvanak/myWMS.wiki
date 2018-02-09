The client is a JavaFx application that can be run as a stand alone application or via Java Web Start.
The default build creates a java webstart distribution directory with an example `jnlp` files.  The same project can be used to launch the client application from the command line.

If you want to deploy using Java Webstart, add the following values to your `~/.gradle/gradle.properties` file.  These properties are only used to sign the resulting jar files.

    keyStoreFile=file('<PATH TO YOUR JAVA KEY STORE>')
    keyStorePassword="<KEYSTORE PASSWORD>"
    keyAlias="<KEY ALIAS>"
    keyPassword="<KEY PASSWORD>"

# Building the client
1. Checkout the repository in to a directory, we will call it `$media
1. From the `$media` execute `./gradlew client.app:build`

# Launching with Java Web Start
1. From the `$media` execute `./gradlew client.app:generateJNLP
1. The build will generate the distribution in the `$media/client.app/build/webstart/` directory.
1. The webstart dir will contain a `MyWMS-client-comp.jnlp` that can be used with the jnlp `<extension>` tag.
1. A sample `MyWMS-client.jnlp` is supplied the `$media\client.app` to help launching the app.

# Developing with eclipse
In order to compile the client application in eclipse you will first need to import the server projects into eclipse.
1. From the `$media` directory execute `./gradlew eclipse`
1. Use the eclispe import feature to import an existing project in the `$media/client.app` dir.