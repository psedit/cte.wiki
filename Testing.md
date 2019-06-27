# Client
_TBD_

npm packages can be tested automatically. Refer to the particular documentation for more details.

# Server
The whole server can be built and run as a docker image, easing deploying and testing the server architecture.
See the following sections for detailed testing and a short description of multiple server components.
## Running automatic tests
The server mainly uses the `pytest` framework to run its tests. Additionally, some tests are provided which run stand-alone and test the server by connecting to it as a websocket client.

To run all of these tests, the Docker image (as built using the instructions in the [[installation guide|Installation Guide]]) can be used. The tests require some sample files in the file root,however, so some prep needs to be done. The process is shown below.
```bash
cd /path/to/cte/
mkdir -p src/server/file_root/tmp
touch src/server/file_root/{kaas_is_dood,test}.txt
docker build -t psedit . && docker run --mount src=$PWD/src/server/file_root,dst=/file_root,type=bind -it psedit test
```
## Websocket-based testing
The websocket server can be tested manually by opening two terminals.
In the first terminal, go to `src/server/services` and type `python3 ws_server.py`.
You can send JSON messages directly in the second terminal using `wscat -c 127.0.0.1:12345`.
You can install `wscat` using `npm install wscat`

## Intra-service tests
All services can be tested manually or with the code coverage tests (see above for code coverage).

When starting services, a particular order needs to be followed. Firstly, the Pyro nameserver must be started, using `pyro4-ns` or `python3 -m Pyro4.naming.` Then, the individual services can be started, starting with the logger and message bus and continuing with other services.

To start a particular service, `python3 -m services service_name` can be used. The service name, in this context, is simply the service's filename, without the `.py` extension.

It is, however, much simpler to simply start the entire server using the launcher script. Simply run `./launcher.sh start`, and Pyro's nameserver and the services will be automatically started.

## Websocket and Filesystem
A bunch of test scripts is provided in `src/server/test` to test various services. The current total code coverage is 85%.
Most file I/O operations and multiple lock requests are tested as well as error handling with core components like the locking mechanism and piece_table.