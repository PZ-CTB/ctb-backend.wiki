## How to run the server from a command-line?

Required system packages: python3.11, python3.11-pip, libsasl2-dev, libldap2-dev, libssl-dev, libpq5

### Installing python packages

Go to the main directory of the project.

Install the python requirements with the command:
```
python3.11 -m pip install -r src/server/requirements.txt 
```

### Starting the server

#### Set the environment

Fill and execute the following commands to set the environment variables:
```
export CTB_DB_NAME="database_name"
export CTB_DB_USER="database_user"
export CTB_DB_PWD="database_password"
export CTB_DB_HOST="database_host"
```

#### Start the server

Fill and execute the following command:
```
python3.11 -m gunicorn --bind [IP]:[PORT] "src.server.main:create_app()"
```
For example:
```
python3.11 -m gunicorn --bind 0.0.0.0:8080 "src.server.main:create_app()"
```

#### Check if the server works correctly:

##### Check with logs

Check logs on console. You should not see any errors, or warning, f.e.:
```
[2023-05-23 10:41:30 +0200] [2137] [INFO] Starting gunicorn 20.1.0
[2023-05-23 10:41:30 +0200] [2137] [INFO] Listening at: http://0.0.0.0:8080 (2137)
[2023-05-23 10:41:30 +0200] [2137] [INFO] Using worker: sync
[2023-05-23 10:41:30 +0200] [2137] [INFO] Booting worker with pid: 2138
INFO: server.schema_validator.SchemaValidator.initialize(): Loading schemas...
INFO: server.schema_validator.SchemaValidator.initialize(): Schemas loaded.
``` 
Warning: Despite invalid credentials to the database makes the program completely inoperable, the container could still running.
In case of any errors or warning, kill the container (the following step), check configuration and try to start it again.

##### Check with a browser
Go to the page:
```
http://localhost:8080/
```

If the server works correctly you should see:
```
Hello, World!
```
