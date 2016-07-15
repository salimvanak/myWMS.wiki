#Setting up PostgreSQL
1. Install PostgreSQL 9.x or higher.
1. Create a new role named 'jboss' with password 'jboss'
    `createuser jboss -w`
1. Create a new database named 'los_reference' with owner 'jboss'
    `createdb los_reference -O jboss`

#Setting up WildFly Application Server.
1. Install the latest Java SE JDK from `http://www.oracle.com/technetwork/java/javase/overview/index.html`
**You will need the full JDK not just the JRE**
1. Download WildFly AS from `http://download.jboss.org/wildfly/8.2.0.Final/wildfly-8.2.0.Final.tar.gz`
2. Unpack wildfly server in to a directory, we will call it `$wildfly`.

#Building the project.
1. Checkout the repository in to a directory, we will call it `$media`
1. `cp $media/config/wildfly­8­-2/standalone/configuration/standalone.xml $wildfly/standalone/configuration`
1. `cp $media/config/wildfly­8­-2/standalone/deployments/* $wildfly/standalone/deployments/`
1. From the repository root, run `./gradlew createSchema` this will create an empty database.
1. `psql -d los_reference -f $media/server.app/database/initdata-postgres.sql` to populate it with the initial data.
1. From the repository root, run `./gradlew assemble`
  it will download the build system, and all the dependencies and create a ear archive in the `build/libs/` folder.
1. `cp $media/build/libs/los_reference.ear $wildfly/standalone/deployments/deployments/`
1. Start WildFly in standalone mode `$wildfly/bin/standalone.sh`
1. Open a browser to `http://localhost:8080/los-mobile`. and login as *Username:* admin *Password:* admin

#Developing with Eclipse.
1. `cd $media/server.app` and then `../gradlew eclipse` will create an eclipse project for the server app.
1. Open eclipse and import it as an existing project.