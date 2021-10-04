Github Link: https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy

Video Link: https://umsystem.hosted.panopto.com/Panopto/Pages/Sessions/List.aspx#folderID=%22aee61510-dff3-46ef-a2fa-ad9a000ee2ce%22


***


In this ICP6, 
 
We learn introduction to routers, services, HTTP, and RESTful APIs in Angular. We will be using 2 APIs called Foursquare and EDAMAM in our application.

* Foursquare API: 

  Sign-up an account to use API (https://foursquare.com/developers/apps)
  
  Use the client id and client secret for the API request that you make.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/1.PNG)

* EDAMAM API: 

  Sign-up an account to use API (https://developer.edamam.com/edamam-docs-recipe-api)

  Use Recipe Search API
  
  Use the App id and Application Keys for the API request that you make.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/2.PNG)

* To run the application, navigate through the source folder in command prompt and run ng-serve

* Application will open the browser to http://localhost:4200/home where you can view page

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/cmd.PNG)

***
**Task 1**

* Create another application in Angular using EDAMAM API to search and display recipes

* UI displays recipes name, serving size, calories, diet type, and list of ingredients

**Task 2**

* Create an application in Angular using Foursquare API to display nearby restaurants

* UI displays restaurant name, location, and link to map

***

Code: 

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/3.PNG)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/4.PNG)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/5.PNG)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/6.PNG)

Output:

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/7.PNG)

**Routing Module:**

Code:

Using the Routing Module and router link the navigation is done between different pages.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/8.PNG)

**Recipe Search Page:**

HTML elements are looped over the list of data that is received as a response from the endpoint.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/9.PNG)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/10.PNG)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/11.PNG)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/12.PNG)

Output: 

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/13.PNG)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/14.PNG)

The user can navigate directly to the maps on click to view the distance.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/15.PNG)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/16.PNG)

The user can navigate by clicking on the link to view the recipe.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-athungathurthy/blob/main/documentation/17.PNG)

