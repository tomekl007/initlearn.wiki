check if user is logged in: https://initlearn.herokuapp.com/isLoggedIn <br>

<br>
**Send request to post new data for user :** 
<br>
**POST**
https://initlearn.herokuapp.com/users/tomekl007@gmail.com/hourRate <br>
with body :
> 
{
  "hourRate" : 4
}
<br> content-type : "application/json"

<br>
for links :  <br>
**POST** 
https://initlearn.herokuapp.com/users/tomekl007@gmail.com/links <br>
with body :  <br>
> 
{
links : ["a","b"] 
}

<br>
for other properties link : screenhero, hourRate, skills, .... same pattern : **POST** with content type and body

<br>
**To bulk update a teacher** : <br>
POST : https://initlearn.herokuapp.com/users/kasia@gmail.com/teacher/data <br>
>
{
     "hourRate": 55, <br>
     "screenHero" : "kasiaP_hero", <br>
     "linkedIn" : "kasia.linkedin.pl", <br>
     "skills" : ["dancing", "teaching"], <br>
     "links" : ["https://github.com/tomekl007/initlearn/wiki/Api-documentation"], <br>
     "bio" : "rookie programmer", <br>
     "img" : "http://www.debrarobsonldn.co.uk/siteimages/large/model-treatment.jpg" <br>
}

<br>
Add user to teacher group : <br>
**POST** : https://initlearn.herokuapp.com/users/email@gmail.com/teachers <br>
will add user with email@gmail.com to group teachers

<br>
Search users by skill : <br>
**GET** https://initlearn.herokuapp.com/users/search?skill=java

<br>
**Pagination** by page and size : <br>


**CREATE NEW ACCOUNT** :  <br>
**POST** : https://initlearn.herokuapp.com/registerAccount <br>, json
>
{
 "email" : "ale-to-jest-dobre@gmail.com", <br>
 "password" : "1qaz@W89, <br>
 "givenName" : "ALE TO JEST", <br>
 "surname" : "DOBRE" <br>
}

<br>
**To update user account with data** :  <br>
**POST** : users/{email:.+}/data <br> 
substitute {email:.+} with email of user that you want change data for : <br>
>
{ <br>
     "hourRate": 55, <Br>
     "screenHero" : "kasiaP_hero", <br>
     "linkedIn" : "kasia.linkedin.pl", <br>
     "skills" : ["dancing", "teaching"], <br>
     "links" : ["https://github.com/tomekl007/initlearn/wiki/Api-documentation"], <br>
     "bio" : "rookie programmer", <br>
     "img" : "http://www.debrarobsonldn.co.uk/siteimages/large/model-treatment.jpg" <br>
}

<Br>
<br>
**To add user to teachers group:** <Br>
POST, application/json <br>
POST: https://initlearn.herokuapp.com/users/{email}/teachers <br>
{email} - substitute with email of user that you want to add to teachers group <br>

<Br>
**To add skills to user :** <br>
POST, application/json <br>
https://initlearn.herokuapp.com/users/tomekl007@gmail.com/skills <br>
>
{ <Br>
     "skills" : ["JaVa", "sCala", "Spring"] <br>
} <Br>

<br>

<br>
**add img** <Br>
POST, application/json <br>
POST : https://initlearn.herokuapp.com/users/test2@poczta.pl/img <Br>
>
{ <br>
     "link" : "http://www.sparklepix.com/wp-content/uploads/2013/06/Model-hair-styles-16.jpg" <br>
} <br>


<br>
**bio** <br>
POST, application/json <br>
https://initlearn.herokuapp.com/users/gocha@poczta.pl/bio <br>
> 
{ <br>
  "bio": "lovely programmer" <Br>
} <Br>

<Br>
**links:** <Br>
POST, application/json <br>
https://initlearn.herokuapp.com/users/gocha@poczta.pl/links <Br>
>
{ <br>
  "links": ["http://www.livescore.com/", "http://stackoverflow.com/questions/9114503/json-for-list-of-int"] <br>
} <br>

**Screnhero:** <br>
POST, application/json <br>
https://initlearn.herokuapp.com/users/gocha@poczta.pl/screenhero <Br>
>
{ <br>
  "nick" : "gosia2" <br>
} <br>

<br>
**hour rate** <br>
POST, application/json <br>
https://initlearn.herokuapp.com/users/tomekl007@gmail.com/hourRate <Br>
>
{ <br>
  "hourRate" : 4 <Br>
} <br>

------------------------------------------------------------------------------------------------------------------------ <br>
**Messages** : <br>
Send message to user with email@post.com <br>
POST /msg with body : <br>
>
{ <Br>
  "text":"this is message ! ", <Br>
  "emailTo":"email@post.com" <br>
} <br>

<br>
**To retrieve all messages for currently logged in user, in conversation with other user** <br>
GET to /msg/{email} endpoint <br>
for example: <br>
https://initlearn.herokuapp.com/msg/tomekl007@gmail.com <br>
will return all messages with tomekl007@gmail.com for currently logged in user
