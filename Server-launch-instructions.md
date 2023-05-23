## How to run the server in a Docker container?

Create an image:
```
docker build . -t ctb
```

### Version 1 - credentials in a command line

Before starting a container, prepare *hostname*, *database name*, *username* and *password* to the database.<br>
Run the container with command (remember to replace data in quotas):
```
docker run -d -p 8080:8080 \
    -e CTB_DB_NAME='database name' \
    -e CTB_DB_HOST='hostname' \
    -e CTB_DB_USER='username' \
    -e CTB_DB_PWD='password' \
    ctb
```

### Version 2 - credentials in an environment file

Prepare a file ".env" in the main directory with the following structure:
```
CTB_DB_NAME=database name
CTB_DB_HOST=hostname
CTB_DB_USER=username
CTB_DB_PWD=password
```
And start the container with the command:
```
docker run -d -p 8080:8080 --env-file .env ctb
```

### Fast testing 

In both versions of launching on the command line you should see a long hashcode, f.e.: 
```
38c916eace58ab24460e01e07d825fecfd9fbb58d4246e1512bc3ed9e9c5964b
```

For checking if the container is working, execute the command:
```
docker ps
```

On the first column of the list you should see fragment (beginning) of the hashcode, f.e.:
```
CONTAINER ID   IMAGE     COMMAND                  CREATED         STATUS         PORTS                                       NAMES
38c916eace58   ctb       "gunicorn --bind 0.0…"   3 seconds ago   Up 2 seconds   0.0.0.0:8080->8080/tcp, :::8080->8080/tcp   awesome_blackburn
```

As a second step of checking execute the command:
```
docker logs <hashcode>
```
in the example:
```
docker logs 38c916eace58ab24460e01e07d825fecfd9fbb58d4246e1512bc3ed9e9c5964b
```

You should not see any errors, or warning, f.e.:
```
[2023-05-23 05:33:35 +0000] [1] [INFO] Starting gunicorn 20.1.0
[2023-05-23 05:33:35 +0000] [1] [INFO] Listening at: http://0.0.0.0:8080 (1)
[2023-05-23 05:33:35 +0000] [1] [INFO] Using worker: sync
[2023-05-23 05:33:35 +0000] [7] [INFO] Booting worker with pid: 7
INFO: server.schema_validator.SchemaValidator.initialize(): Loading schemas...
INFO: server.schema_validator.SchemaValidator.initialize(): Schemas loaded.
``` 
Warning: Despite invalid credentials to the database makes the program completely inoperable, the container could still running.
In case of any errors or warning, kill the container (the following step), check configuration and try to start it again.


## Killing the container

To shutdown the server, type:
```
docker ps
```
The command shows ids of containers. To kill the container, execute the command:
```
docker kill <id of the container>
```
f.e.:
```
docker kill 3fd7d783ce9a
```

Or just type the following command to kill all containers:
```
docker kill `docker container ls -q`
```

## One-command test (for starting with Version 2)

Whole test (killing old, building and starting the new one) can be done with one command:
```
docker kill `docker container ls -q` ; docker build . -t ctb && docker run -d -p 8080:8080 --env-file .env ctb
```
