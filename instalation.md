# How to install in a Ubuntu system

Clone [TerraMA2](https://github.com/TerraMA2/terrama2.git) or download the latest [release](https://github.com/TerraMA2/terrama2/releases) to your `terrama2-src` folder

## Dependencies

### Terralib
  Download [Terralib 5.2.1](http://www.dpi.inpe.br/terralib5/wiki/doku.php?id=wiki:downloads),
  unpack the `.tar.gz` package and run the `install.sh`.
  ```bash
  ./install.sh
  ```

  It will install the Terralib and it's dependencies to `/opt/terralib`.

### VMime
  Download [VMime 0.9.2](https://github.com/kisli/vmime/archive/v0.9.2.tar.gz) to `terrama2-src/packages/debian-package/` and run the commands:
  ```bash
  cd ...terrama2-src/packages/debian-package/
  ./deb-vmime.sh
  sudo dpkg -i terrama2-vmime_1.0.0_amd64.deb
  sudo apt install -f
  ```

### NodeJs
  The [NodeJs](https://nodejs.org/) can be installed with the commands:

  ```bash
  curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
  sudo apt-get install -y nodejs
  ```

### Apt dependencies
  Most dependencies can be installed from the **Ubuntu** repositories with the command:

  - **Ubuntu 14.04**
  ```bash
  sudo apt-get install cmake build-essential libcurl3-dev libpython2.7-dev libquazip0-dev libproj-dev libgeos++-dev libxerces-c-dev screen postgresql-9.3-postgis-2.1
  ```

  - **Ubuntu 16.04**
  ```bash
  sudo apt-get install cmake build-essential libcurl3-dev libpython2.7-dev libquazip-dev libproj-dev libgeos++-dev libxerces-c-dev screen postgresql-9.5-postgis-2.2
  ```

### GMock (Optional)

ToDo

## Compiling

To compile the **TerraMA2** create a `terrama2-build` folder and execute the commands:
```bash
cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE:STRING="Release" -DCMAKE_INSTALL_PREFIX:PATH="/opt/terrama2/4.0.0/" -DCMAKE_PREFIX_PATH:PATH="/opt/terralib/5.2.1/;/opt/terralib/5.2.1/3rdparty" ...terrama2-src/build/cmake
make -j 4
sudo make install
```

## Configuring

### Postgres
Configure the `postgres` password with the commands:
```sql
sudo -u postgres psql
ALTER USER postgres WITH PASSWORD '<password>';
\q
```

### TerraMA2 configure file
In the file `...terrama2-src/webapp/config/config.terrama2` you should set:
  - The `postgres` user and password.
  - The `defaultFilePath` of the data folder.

## Web application
To install the global dependencies:
```bash
sudo npm install -g bower
sudo npm install -g grunt
```

### Web components
Intal the dependencies of some of the web components with the commands:
```bash
...terrama2-src/webcomponents
npm install
grunt
```

### Administration interface
To install the dependencies of the administration interface:
```bash
cd ...terrama2-src/webapp
npm install
bower install
grunt
```

### Web monitor
To install the dependencies of the web monitor:
```bash
cd ...terrama2-src/webmonitor
npm install
bower install
```
