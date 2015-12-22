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
     "screenHero" : "kasiaP_hero",
     "linkedIn" : "kasia.linkedin.pl",
     "skills" : ["dancing", "teaching"],
     "links" : ["https://github.com/tomekl007/initlearn/wiki/Api-documentation"],
     "bio" : "rookie programmer",
     "img" : "http://www.debrarobsonldn.co.uk/siteimages/large/model-treatment.jpg"
}

