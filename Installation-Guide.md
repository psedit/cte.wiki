Thank you for using our editor. In order to get started quickly, you need to follow these steps:
* Download the [source code](https://github.com/psedit/cte/archive/develop.zip)
* Setup client:
  * Install npm:
    * Using apt package manager: `sudo apt install npm`
    * Or directly from the [official website](https://nodejs.org/en/)
  * In `src/client`, run the instructions below.
  * The executable program can be found in  the `build` folder
* Setup server:
  * Ensure you have python version 3.7 or higher installed. Some linux distributions have python 3.6.8 installed. In that case, you can use these [ubuntu instructions](https://linuxize.com/post/how-to-install-python-3-7-on-ubuntu-18-04/).
  * Install [these dependencies](https://github.com/psedit/cte/blob/develop/src/server/requirements.txt)
    * If your python3 is already up-to-date: `pip3 install _pkg_name_`
    * If you had to install python3.7: `python3.7 -m pip install _pkg_name_`
  * Start docker - _Futher instructions to be added_

# Building and running
## Client
```
cd src/client
npm install
npm run build
```
## Server
```
cd cte/src/server/services
./start
```
The server will start the filesystem in `cte/src/server/services/file_root`