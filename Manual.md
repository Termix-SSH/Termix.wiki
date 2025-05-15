Required Packages
* NPM
* NodeJS

Clone the repo then run the following commands:
```sh
npm install
npm run build
```
to build the project, I recommend running the website via nginx via the nginx config in the docker directory. or:
```sh
npm run start
```
to run without building (not recommended). To start the connection websocket, go to the "src/backend" directory and run the following commands:
```sh
node ssh.cjs
node database.cjs
```
This will start the websockets on port 8081 and 8082.