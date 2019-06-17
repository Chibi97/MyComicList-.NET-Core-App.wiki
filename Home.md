# Documentation for MyComicList ASP.NET Core API and MVC Web App
This little platform is all about managing users and comics. How? Every user gets one list, he/she decides what he/she'll keep track of -- favorites, currently reading, plan to read or anything else (for now). Information about comic is based upon GoodReads, Wikipedia and MyAnimeList.net. The API is protected with JSON Web Token, and users must be logged in, in order to get access to data. So, all routes are protected, except one:


`/api/auth`  which expects a json body: `{ "username" : "YourUserName" }` (for now)


And that it how you get your access token.


Read more about my API with examples on: LINK

## Project Architecture
This project implements Onion architecture (known also like Command Pattern).
* **MyComicList.Domain** - Layer that has definitions of entities stored in a database. Undependent of any technology.
* **MyComicList.DataAccess** - Layer that contains Migrations and DbContext. This is the layer that communicates with a database provider (PostgreSQL).
* **MyComicList.Application** - Business Logic only dependent on Domain. Should database provider be switched, all shall contiune to work due to this clever abstraction.
* **MyComicList.EFCommands** - Layer highly dependent on Entity Framework Core. This is where all queries are called. Should we decide to use, for example, no-sql database, we'd make NoSQLCommands layer, with its own DataAccess.
* **MyComicList.API** - Application Programming Interface providing data in JSON format, dependent on every layer above mentioned. 
* **MyComicList.Web_MVC** - MVC web application served with IIS Express, dependent on every layer above mentioned. 

