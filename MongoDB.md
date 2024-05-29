# start up
in mongosh  short for MongoDB Shell

## commands
show dbs 
use <db>
db.<collection>.find()
Well, in order to read data, we must first query the database. Querying is the process by which we request data from the database. The most common way to query data in MongoDB is to use the .find() method.
includes
db.auto_makers.find({ country: "Japan" });

> `{
>   maker: "Honda",
>   country: "Japan",
>   models: [
>     { name: "Accord" },
>     { name: "Civic" },
>     { name: "Pilot },
>     …
>   ]
> },`

> `{
>   maker: "Toyota",
>   country: "Japan",
>   models: [
>     { name: "4Runner" },
>     { name: "Corolla" },
>     { name: "Rav4" },
>     …
>   ]
> }`

 admin, config, and local