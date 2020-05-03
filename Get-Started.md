## Install node
BotArcAPI needs NodeJS to working correctly

#### Debian 9 or 10
```bash
$ sudo apt update 
$ sudo apt install nodejs npm
```

#### Windows
[Click here](https://nodejs.org) to download latest stable version

Maybe you need install `node-pre-gyp` to install sqlite3 and sqlite-async node module
```bash
$ npm i -g node-pre-gyp
```

## Compile the project
```bash
$ cd ./botarcapi \
  && npm i \
  && npm i -g typescript \
  && tsc --build tsconfig.json
```

## Start service
```bash
$ npm start
```

## Configs
You could edit `source/corefunc/config.ts` directly

[Click here](Global-Config) to view all available field



