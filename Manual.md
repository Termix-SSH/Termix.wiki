Required Packages
* NPM
* NodeJS

Clone the repo then run the following commands.
```sh
npm install
npm run build
```
to build the project, I recommend running the website via nginx via the nginx config in the docker directory. or
```sh
npm run start
```
to run without building (not recommended). To start the connection websocket, go to the "src/backend" directory and run the following cmd
```sh
node server.cjs
```
This will start the websocket on port 8081. Changes are required to the App.jsx to allow for connection via port instead of appending /ws to the address. This is fixed if you run it via nginx via the nginx.conf in the docker directory.