## Dependencies
### Backend
The backend is built on quite a few different libraries for node.js. The center of all this is [`child_process`](https://nodejs.org/api/child_process.html) which is the library that lets us execute terminal commands, and recieve their output. This is necessary for executing [`nmap`](https://nmap.org/).

[`Sequelize`](https://sequelize.org/docs/v6/getting-started/) is another core dependency as this enables communications with the database through easily converting typescript into SQL queries for the database. This makes communicating with the MySQL container a breeze. Their documentation is extremely robust, and their tool is extremely easy to use. 

[`xml2js`](https://www.npmjs.com/package/xml2js) is another necessary piece of this puzzle. Either their documentation is lacking, or I'm blind, because it seems to only have one page, and the organization is awful. Theres plenty examples of use, but no well thought out explanations and examples of all the functions available. Most library documentation will have a list of available methods, classes, enums, etc... with pages for each one holding detailed examples for everything.

Not `xml2js`. They seem to think that "No extensive tutorials required because you are a smart developer!" (Kubica, 2012)

I don't really find their documentation very helpful, but I may just be unknowledgable in the area of typescript and javascript. With a poorly structured single page piece of documentation the attitude conveyed with their previously quoted statement feels like an excuse to be unhelpful. Yes I might be a smart developer, but that shouldn't mean that I have to work with sub-par documentation. 

A more minor dependency is [`chalk`](https://github.com/chalk/chalk) `chalk` is used to style the output in our integrated test suite. it was somewhat difficult to get imported into typescript, and I actually had to install `chalk@4` (an older version) because the newer version just wasn't working quite right. I found this in the README on their github.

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

### Frontend

## Running in Dev Mode

## Testing Changes

## Building Frontend and Backend