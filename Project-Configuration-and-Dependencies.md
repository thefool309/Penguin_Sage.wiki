# Dependencies
## Backend
The backend is built on quite a few different libraries for node.js. The center of all this is [`child_process`](https://nodejs.org/api/child_process.html) which is the library that lets us execute terminal commands, and recieve their output. This is necessary for executing [`nmap`](https://nmap.org/).

[`Sequelize`](https://sequelize.org/docs/v6/getting-started/) is another core dependency as this enables communications with the database through easily converting typescript into SQL queries for the database. This makes communicating with the MySQL container a breeze. Their documentation is extremely robust, and their tool is extremely easy to use. 

[`xml2js`](https://www.npmjs.com/package/xml2js) is another necessary piece of this puzzle. Either their documentation is lacking, or I'm blind, because it seems to only have one page, and the organization is awful.

Not `xml2js`. They seem to think that

*"No extensive tutorials required because you are a smart developer!"* (Kubica, 2012)

I don't really find their documentation very helpful, but I may just be unknowledgable in the area of typescript and javascript. Being a C based programmer some of the regular things in javascript and typescript I haven't handled often.

 That being said the single page structure and the tone  of the quoted statement come across as dismissive rather than supportive. Being a capable developer shouldn’t mean having to compensate for unclear or poorly structured documentation. 

A more minor dependency is [`chalk`](https://github.com/chalk/chalk) which is used to style the output in our integrated test suite. it was somewhat difficult to get imported into typescript, and I actually had to install `chalk@4` (an older version) because the newer version just wasn't working quite right. I found this in the README on their github.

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

## Frontend

# Directory Structure
I've chosen to represent the directory structures through diagrams. In this case I feel a picture is worth a thousand words, although I don't want to add too many pictures to the documentation.

![a diagram of the directory structure](./img/pi_Sage-Directory-Structure.png)

# Backend Overview
 ## services

 ```ts
 runNmap(target: string | undefined): Promise<string>
 ``` 

 this function does what the name implies and runs nmap with the arguments specified in the function. I will modify this later and build a wrapper function to handle various arguments decided by options on the frontend

 ```ts
 parseAndSaveScan(filePath: string): Promise<null | any>
 ```
 Helper function for `runNmap` This function parses in the scan data and converts it to json making use of xml2js. It then passes the data back to `runNmap`
 
  ## Routes
 ### `nMapRouter`  
 mapped to the main backend's router at `/scan`. In the future it will hold subdomains for various scan options, which will be decided by options selected by the user on the frontend. you can test the endpoint using the following command

   `curl http://{your_devices_ip}:3000/scan`

 ## Models
 ### `ExampleUser`  
 Solely made for example and testing purposes. A very simple data structure with a primary key(id) and two secondary keys other columns (fullname, email). below I have included the `init()` function for this model, and the other models that will be used.
  ```ts
  User.init(
    {
      id: {
        type: DataTypes.INTEGER.UNSIGNED, // An unsigned integer.
        autoIncrement: true,                
        primaryKey: true,  
                       // Primary key of the table.
      },
      name: {
        type: new DataTypes.STRING(128),    // String with a max length of 128.
        allowNull: false,                   // Cannot be null.
      },
      email: {
        type: new DataTypes.STRING(128),
        allowNull: true,
        unique: true,                       // Must be unique.
      },
    },
    {
      initialAutoIncrement: "100",
      tableName: 'users',   // Name of the table in the database.
      sequelize,            // Passing the Sequelize instance.
    }
  );
```
### `Scan`  
Scan also has a one to many relationship with the "Host" model. every host has one scan and every scan has many hosts. This data will come from the runstats element in the xml output from nmap.
```ts
Scan.init(
    {
        id:{
            type: DataTypes.INTEGER.UNSIGNED,
            autoIncrement: true,
            primaryKey: true
        },
        date:{
            type: DataTypes.DATE,
            defaultValue: DataTypes.NOW,
            allowNull: true
        },
        status:{
            type: DataTypes.STRING,
            allowNull: true
        },
        scanResults:{
            type: DataTypes.JSON,
            allowNull: false

        },
        duration:{
            type: DataTypes.FLOAT.UNSIGNED,
            allowNull: false
        },
        hostCount:{
            type: DataTypes.INTEGER.UNSIGNED,
            allowNull: false
        },
        hostUp:{
            type: DataTypes.INTEGER.UNSIGNED,
            allowNull: false
        },
        hostDown:{
            type: DataTypes.INTEGER.UNSIGNED,
            allowNull: false
        }
    },
    {
        sequelize,
        tableName: 'scan-results',
        timestamps: true
    }
)
```
### `Host`
This is the Host in its current state. I may modify it to align with the XML data further in the coming few days. it has a many to one relationship with Scan and a one to many relationship with port. For every one host there will be many ports.
```ts
Host.init(
    {
        id: {
            type: DataTypes.INTEGER.UNSIGNED,
            autoIncrement: true,
            primaryKey: true
            
        },
        ip: {
            type: DataTypes.STRING(45),
            allowNull: false
        },
        status: {
            type: DataTypes.STRING(32), 
            allowNull: false
        },
        ports: {
            type: DataTypes.JSON,
            allowNull: false
        },
        scanId: {
            type: DataTypes.INTEGER.UNSIGNED,
            allowNull: false
        }
    },
    {
        sequelize,
        tableName: 'Hosts',
        timestamps: true
    }
);
```
### `Port`
This is the Port in its current state. I may modify this one as well in the coming few days. it has a many to one relationship with host. for each port there will only be one host. There is also a unique index between the hostId and portNumber, so there isn't more than one of each port to each host.
```ts
Port.init(
    {
        id: {
            type: DataTypes.INTEGER.UNSIGNED,
            primaryKey: true,
            autoIncrement: true
        },
        portNumber: {
            allowNull: false,
            type: DataTypes.INTEGER.UNSIGNED
        },
        protocol: {
            type: DataTypes.STRING,
            allowNull: false
        },
        state: {
            type: DataTypes.STRING,
            allowNull: false
        },
        hostId: {
            type: DataTypes.INTEGER.UNSIGNED,
            allowNull: false
        },
        serviceName: {
            type: DataTypes.STRING,
            allowNull: true
        },
        extraInfo: {
            type: DataTypes.STRING,
            allowNull:true
        }
        
    },
    {
        sequelize,
        tableName: 'ports',
        indexes: [
            {
              unique: true,
              fields: ['hostId', 'portNumber']
            }
          ]
    }
)
```
# Frontend Overview
