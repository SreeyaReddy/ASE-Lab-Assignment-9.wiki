# Cloud Based Application

## Objective

Using Node.js Express Framework, the below tasks are achieved.

1. Create a Private REST service that is Mashup of at least two public REST services.
2. Use this private web service in your web/mobile/hybrid application
3. Try to use a different web service and create some good use case
4. Application should have good UI/UX.

The API's which are used for Mash up are 

## Software/Tools Used

Webstorm, Angular JS, Node JS, HTML, CSS, Bootstrap

## API's Used 

### Social Login: Oauth,Google API,Facebook API

### Mash Up: Barcode API ,Face Detection API, Alchemy API

## Application Description

The application is about creating Private REST Service using Mash up of three public services i.e. Alchemy API,Barcode API and Face Detection API. In **server.js** server is created using **http.CreateServer** and listen for requests. Request is came from browser and response is sent back to same browser. In **client.js** start 'html' (**path: '/index.html'**) file is given and the callback response is handled (**var req = http.request(options, callback);**) 

## Web Application Pages

### Login Page:

This is the Login page of the Web Application. This login page two ways of signing in one is if to provide credentials and login and the other is to login using social media accounts like GooglePlus and Facebook.

### Oauth Social Logins:

In the Login Page on clicking Google Plus button, the google login page will pop-up to the user where he has to enter email id and password for successful login.

In the Login Page on clicking Facebook button, the facebook login page will pop-up to the user where he has to enter email id and password for successful login.

### Mashup Application:(Home Page)

Once the user is logged in successfully he will be redirected to home page.

### Barcode Scanner Page:

Barcode scanner functionality has been developed by using Inlite API. Which accepts url of the image having barcode as input and displays the image and data related to the barcode like data, text, type,rotation etc

### Face Detection Page:

Face Detection functionality has been developed by using Face ++ api which takes url of the image as input and detects the number of persons in the image and also gives the information of all the persons present in the image like gender, Age, Race, Smiling value.

### Text to Speech Conversion Page:

Text to Speech conversion functionality is developed by using Alchemy api which takes text as input and converts it into audio. This audio can be played multiple times and also have an option to pause and play it again.