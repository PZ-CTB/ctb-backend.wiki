## How to run the server from a command-line?

Required system packages: python3.11, python3.11-pip, libsasl2-dev, libldap2-dev, libssl-dev, libpq5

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

