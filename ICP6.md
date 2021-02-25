# ICP6

# WEB AND MOBILE PROGRAMMING


## Introduction:

This ICP is based on Angular Routing and Restful APIs.

## API Endpoint:

I have created applications on Four Square and EDAMAM API for place and recipe data.

### Steps to create an Application:

* Create an Account using https://foursquare.com/ 
* Login to the Account and create an application for the place search.
* Refer to https://developer.foursquare.com/docs/api/venues/search documentation and pass the query parameters as required.
* Use the client id and client secret for the API request that you make.

![](https://user-images.githubusercontent.com/36616708/109100301-3e9f8a80-76ea-11eb-98d0-79403f7f773c.png)

![](https://user-images.githubusercontent.com/36616708/109100309-42331180-76ea-11eb-9112-f2e33fdada1b.png)

![](https://user-images.githubusercontent.com/36616708/109100322-452e0200-76ea-11eb-8382-a5a85763ca4b.png)

* Create an Account using https://developer.edamam.com/ 
* Login to the Account and create an application for the Recipe search.
* Refer to https://developer.edamam.com/admin/applications documentation and pass the query parameters as required.
* Use the App id and Application Keys for the API request that you make.

![](https://user-images.githubusercontent.com/36616708/109100606-e0bf7280-76ea-11eb-8b33-7554fb9f1b75.png)

![](https://user-images.githubusercontent.com/36616708/109100608-e1580900-76ea-11eb-95f1-cf9f2dfa03ea.png)

![](https://user-images.githubusercontent.com/36616708/109100610-e1580900-76ea-11eb-8fc2-1321369f25a9.png)

## TASK: Create a Recipe and restaurant Search application

* I have implemented routing in this task and created 3 menu options and the page gets routed based on the selection.
* Angular provides the Routing module which is very efficient.
* Using the HttpClient, I have mage get request call to get the data based on the user request.
* The user can use the text-boxes to search the recipe and restaurant, these inputs are passed as query parameters to fetch the data.
* The user can also subscribe to the newsletter from the home page.

## Code:

### Home Page:

![](https://user-images.githubusercontent.com/36616708/109101503-70b1ec00-76ec-11eb-961e-581c2d2d1e53.png)

![](https://user-images.githubusercontent.com/36616708/109101553-89ba9d00-76ec-11eb-9b97-7d27b1e70992.png)

## OUTPUT For Home Page:

The user can subscribe to receive notifications on a new recipe added.

![](https://user-images.githubusercontent.com/36616708/109101639-b8387800-76ec-11eb-84f4-0c1140fcaa88.png)

![](https://user-images.githubusercontent.com/36616708/109101641-b8387800-76ec-11eb-95dd-3c06b88fe4f4.png)

## Routing Module:

### Code:

Using the Routing Module and router link the navigation is done between different pages.

![](https://user-images.githubusercontent.com/36616708/109101731-e6b65300-76ec-11eb-9cf3-afa780c1ba0d.png)

### Recipe Search page:

HTML elements are looped over the list of data that is received as a response from the endpoint.

![](https://user-images.githubusercontent.com/36616708/109101770-ffbf0400-76ec-11eb-8cef-257d1a267ec5.png)

![](https://user-images.githubusercontent.com/36616708/109101779-0483b800-76ed-11eb-8cf5-9da84c8cfdeb.png)

![](https://user-images.githubusercontent.com/36616708/109101783-077ea880-76ed-11eb-95ff-62e09b76a555.png)

Using the HttpClient service, I made a call using the client is and the secret to the endpoint, and the response is stored in a variable.
This variable is bonded to HTML elements using ngFor, I have generated the list of recipes and places.

![](https://user-images.githubusercontent.com/36616708/109101793-0e0d2000-76ed-11eb-898b-654c5e7b9fb0.png)

## OUTPUT:

![](https://user-images.githubusercontent.com/36616708/109101963-60e6d780-76ed-11eb-9d8e-cc401fbe2630.png)

![](https://user-images.githubusercontent.com/36616708/109101967-617f6e00-76ed-11eb-9b9e-5386031c5fed.png)

The user can navigate directly to the maps on click to view the distance.

![](https://user-images.githubusercontent.com/36616708/109101968-617f6e00-76ed-11eb-95ab-a716fff4141e.png)

The user can navigate by clicking on the link to view the recipe.

![](https://user-images.githubusercontent.com/36616708/109101970-62180480-76ed-11eb-8aa3-1a1637a70d4e.png)

## Contact page:

![](https://user-images.githubusercontent.com/36616708/109102048-9e4b6500-76ed-11eb-92d7-5ea169da51af.png)

### OUTPUT:

![](https://user-images.githubusercontent.com/36616708/109102074-ac00ea80-76ed-11eb-9cc5-0867882511a1.png)


Thank you,
Haritha Andem
