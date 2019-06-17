# Documentation for MyComicList ASP.NET Core API and MVC Web App
This little platform is all about managing users and comics. How? Every user gets one list, he/she decides what he/she'll keep track of -- favorites, currently reading, plan to read or anything else (for now). Information about comic is based upon GoodReads, Wikipedia and MyAnimeList.net. Our API is protected with JSON Web Token, and users must be logged in, in order to get access to data. So, all routes are protected, except one:


`/api/auth`  which expects a json body: `{ "username" : "YourUserName" }` (for now)


And that it how you get your access token.


Read more about our API with examples on: LINK

***
## Project Architecture