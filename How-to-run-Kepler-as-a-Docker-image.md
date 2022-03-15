This guide will cover how to run Kepler as a Docker image. 

* First you need to download docker (https://docs.docker.com/get-docker/). 

> Installing on a server? You need to make sure you also got Docker Compose installed https://docs.docker.com/compose/install/. Docker Compose is included in the desktop versions of Docker, so be aware if you are installing Docker on a linux server you will need to install this separately. 

After you have installed Docker and Docker Compose you need to clone the repository.

Open a terminal and write `git clone https://github.com/Webbanditten/Kepler` or use the Github for Desktop client.

Next navigate to the "docker" folder `cd docker` and edit the `server.ini` with your database credentials.

Now all you need to do is run `docker-compose up -d` this will start the server. 

If you want to see the logs you can run `docker logs kepler_server`.