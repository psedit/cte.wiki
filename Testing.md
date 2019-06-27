# Client
_TBD_

npm packages can be tested automatically. Refer to the particular documentation for more details.

# Server
The whole server can be build and run as a docker image, easing deploying and testing the server architecture.
See the following sections for detailed testing and a short description of multiple server components.
## Running code coverage tests
```bash
cd /path/to/cte/
mkdir -p src/server/file_root/tmp
touch src/server/file_root/{kaas_is_dood,test}.txt
docker build -t psedit . && docker run --mount src=$PWD/src/server/file_root,dst=/file_root,type=bind -itp 12345:12345 psedit test
```
## Non-services
The websocket server can be tested manually by opening two terminals.
In the first terminal, go to `src/server/services` and type `python3 ws_server.py`.
You can send JSON messages directly in the second terminal using `wscat -c 127.0.0.1:12345`.
You can install `wscat` using `npm install wscat`

## Services
All services can be tested manually or with the code coverage tests (see above for code coverage).
Start service: `python3 -m Pyro4.naming -m services _the_service_.py`

## Websocket and Filesystem
A bunch of test scripts is provided in `src/server/test` to test various services. The current total code coverage is 85%.
Most file I/O operations and multiple lock requests are tested as well as error handling with core components like the locking mechanism and piece_table.