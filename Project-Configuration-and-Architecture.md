## Dependencies
### Backend
The backend is built on quite a few different libraries for node.js. The center of all this is `child_process` which is the library that lets us execute terminal commands, and recieve their output. This is necessary for executing `nmap`.

Sequelize is another core dependency as this enables communications with the database through easily converting typescript into SQL queries for the database. This makes communicating with the MySQL container a breeze.

 The full package.json for the backend is below

```json
{
  "name": "backend",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "build": "tsc",
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "ts-node src/index.ts"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "description": "",
  "dependencies": {
    "chalk": "^4.1.2",
    "cors": "^2.8.5",
    "dotenv": "^16.4.7",
    "express": "^4.21.2",
    "mysql2": "^3.14.0",
    "node-libnmap": "^0.2.15",
    "sequelize": "^6.37.6",
    "xml2js": "^0.6.2"
  },
  "devDependencies": {
    "@types/cors": "^2.8.17",
    "@types/express": "^5.0.1",
    "@types/node": "^22.13.11",
    "@types/xml2js": "^0.4.14",
    "ts-node": "^10.9.2",
    "typescript": "^5.8.3"
  }
}
```