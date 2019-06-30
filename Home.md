# Documentation
This little platform is all about managing users and comics. How? Every user gets one list, he/she decides what he/she'll keep track of -- favorites, currently reading, plan to read or anything else. Information about comic is based upon GoodReads, Wikipedia and MyAnimeList.net. We keep track of genres, authors, publishers and few other things for Comics. _See database design scheme below._
The API is protected with JSON Web Token, and users must be logged in, in order to get access to data. So, all routes are protected, except for logging in and registering:


`/api/auth/login`  which expects a json body:

 ```
{ 
   "username" : "lukeSkywalker",
   "password" : "forceIsStrong123!"
 }
``` 

`/api/auth/register`, like this:
 ```
{ 
   "username" : "darth_vader",
   "password" : "DarthVader123!",
   "email" : "darthvader@gmail.com",
   "firstname: "Anakin",
   "lastname: "Skywalker"
 }
```

And that it how you get your access token. Next, you should place the token in Authorization header of all other endpoints you are calling. All Update, Create and Delete routes are only accessible to administrators, and almost all Get routes are accessible by both admins and users.

***

**Read more about my API with examples on:** https://chibi97.github.io/MyComicList-.NET-Core-App/

> Important: all update endpoints have all of their fields optional (despite what you'll see on website above)!
***


## Project Architecture
This project implements Onion architecture (known also like Command Pattern).
* **MyComicList.Domain** - Layer that has definitions of entities stored in a database. Undependent of any technology.
* **MyComicList.DataAccess** - Layer that contains Migrations and DbContext. This is the layer that communicates with a database provider (PostgreSQL).
* **MyComicList.Application** - Business Logic only dependent on Domain. Should database provider be switched, all shall contiune to work due to this clever abstraction.
* **MyComicList.EFCommands** - Concrete implementation of ICommands for Entity Framework Core. This is where all queries are called. Should we decide to use, for example, no-sql database, we'd make NoSQLCommands layer, with its own DataAccess.
* **MyComicList.Shared** - Project with HTTP dll's that is responsible for services, like PasswordService, JWTService.. Both API and MVC use these services for authentication.
* **MyComicList.API** - Application Programming Interface providing data in JSON format, dependent on every layer above mentioned.
* **MyComicList.MVC** - MVC web application served with IIS Express, dependent on every layer above mentioned. 

## Set up
In order to configure this project to work, one file, that is ignored by git, should be added in the root of API project:

secrets.json

```
{
  "Encryption": {
    "key": "random generated key for encryption"
  },
  "Email": {
    "port": 587,
    "host": "smtp.gmail.com",
    "password": "your email password",
    "fromaddress": "your email"
  }
}
```

And the same "secrets.json" file, but containing only "Email" object in the root of MVC project:

```
{
  "Email": {
    "port": 587,
    "host": "smtp.gmail.com",
    "password": "your email password",
    "fromaddress": "your email"
  }
}
```

You'll also need PostgreSQL installed globally on your machine.

Run:
`dotnet ef database update`

And you are all set!

## Technologies
This platform is developed using:
* .NET Core and ASP.NET Core
* Entity Framework Core
* PostgreSQL
* Visual Studio 2019 for Windows
* DataGrip JetBrains
* Git
* Insomnia REST Client

## Database schema
![](https://raw.githubusercontent.com/Chibi97/MyComicList-.NET-Core-App/master/Wiki/database.png)

## Additional information
* Currently in this application one comic can have one picture. But, in order to build a scalable system, I've define one-to-many relationship between Comic and a picture. In the future, comics may easely have more pictures.

* All validation is done with Data Annotations. I have also built my own validators to help me validate lists. You can check them out in `Application/CustomValidators`.

* In order not to repeat code with pagination, I've made Paginate extension method on IQueryable interface. It's quite simple, you can check it in `Application/Helpers`.

* In the same directory, `Application/Helpers`, you can find my custom Mapper. It helps me map DTO into Domain objects. Shoutout to internet community, I wouldn't be able to make it without you all.