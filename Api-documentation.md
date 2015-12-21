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
