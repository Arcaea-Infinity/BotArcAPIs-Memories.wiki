## Install node
BotArcAPI needs NodeJS to working correctly

#### Debian 9 or 10
```bash
$ sudo apt update 
$ sudo apt install nodejs npm
```

#### Windows
[Click here](https://nodejs.org) to download latest stable version

You might need to install `node-pre-gyp` to compile the native extensions such as sqlite3 and archash4fall.
```bash
$ npm i -g node-pre-gyp
```

## Compile the project
```bash
$ cd ./botarcapi \
  && npm i \
  && npm i -g typescript \
  && tsc --build .
```

## Start service
```bash
$ npm start
```

## Configs
You could edit `source/corefunc/config.ts` directly or using environment variables via batch or sh scripts.

For example (windows)

``` batch
@echo off
set BOTARCAPI_CONFIG={"SERVER_PORT": 80, "BOTARCAPI_VERSTR": "Hello"}
npm start
pause
```


[Click here](Global-Config) to view all available field
