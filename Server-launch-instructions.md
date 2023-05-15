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

Prepare a file "env.list" in the main directory with the following structure:
```
CTB_DB_NAME=database name
CTB_DB_HOST=hostname
CTB_DB_USER=username
CTB_DB_PWD=password
```
And start the container with the command:
```
docker run -d -p 8080:8080 --env-file env.list ctb
```

### Fast testing 

Test connection (in your browser): `https://localhost:8080/`.
You should see the following content:
```
Hello, World!
Hello, Database!
```
In any other case, something gone bad.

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
docker kill `docker container ls -q` ; docker build . -t ctb && docker run -d -p 8080:8080 --env-file env.list ctb
```
