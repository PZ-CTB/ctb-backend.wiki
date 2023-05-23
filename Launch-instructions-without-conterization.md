## How to run the server in a Docker container?

Required system packages: python3.11, python3.11-pip

### Installing python packages

Go to the main directory of the project.
Install the python requirements with the command:
```
python3.11 -m pip install -r src/server/requirements.txt 
```

### Starting the server

Fill and execute the following command:
```
python3.11 -m gunicorn --bind [IP]:[PORT] src.server.main:create_app()
```
For example:
```
python3.11 -m gunicorn --bind 0.0.0.0:8080 src.server.main:create_app()
```

