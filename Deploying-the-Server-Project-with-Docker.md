Docker is the simplest method to deploy the system.  It will also allow the number of wildfly instances to be scaled using the new swarm capabilities of docker.

# Setting up Docker Engine for your OS.
1. There are instructions at https://docker.github.io/engine/installation/ you will need 1.12.x or higher

# Building the project.
1. Checkout the repository in to a directory, we will call it `$media`
1. From the repository root, run `./gradlew buildDocker`.
  it will download the build system, and all the dependencies and create two local docker images, `mywms/postgres` and `mywms/wildfly`.
1. change to the config dir. `cd config`
1. start the containers with `docker-compose up`
1. Open a browser to `http://localhost:8080/los-mobile`. and login as *Username:* admin *Password:* admin

# Developing with Eclipse.
1. `cd $media` and then `../gradlew eclipse` will create an eclipse project for the server app.
1. Open eclipse and import each of the sub-projects in `$media/server.app` as an existing project.