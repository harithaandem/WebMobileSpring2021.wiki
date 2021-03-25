# ICP 9

# WEB AND MOBILE PROGRAMMING

## Mobile Computing

## Developing food ordering applications for Android

## Pizza ordering app

1. The main activity should look as below (make suitable changes for the pizza ordering app!). 
2. Add two more options for the toppings. 
3. Create the 'ORDER' and 'SUMMARY' buttons beside each other.
4. When clicked on the 'SUMMARY' button, the summary should display in a new activity in a List View1. 
5. When clicked on the 'GO TO ORDER' button, the screen should navigate back to the order screen.
6. When clicked on the 'ORDER' button, the option to send an email with the summary of the order should be displayed as follows.

## Main Activity Code

This app is developed with all the basic features that would be needed for ordering a Pizza.

* Size of the Pizza
* Toppings
* Type of Crust
* Quantity

I have used Checkboxes, Radio buttons, Increment and decrement buttons for implementing the above mentioned features.

As the size of the page will increase as we are adding many options in the main page, I have added a ScrollView, which will help the user to scroll to the end of the page.

I have used Linear Layout which helped to place the views at correct dimensions on the page.

![](https://user-images.githubusercontent.com/36616708/112411931-a8ac4f00-8ceb-11eb-9932-04ba469f45cb.png)

* Check boxes are used for Toppings, allowing user to select multiple items to their Pizza.
* Each checkbox is assigned with an id and it is used for extracting the user data.

![](https://user-images.githubusercontent.com/36616708/112412007-cd082b80-8ceb-11eb-8359-d47249b165b2.png)

* RadioGroup is used for grouping the radiobuttons. Radio buttons are used for selecting the size and type of crust.
* The user can only select one among them.

![](https://user-images.githubusercontent.com/36616708/112412065-e7420980-8ceb-11eb-9bf5-2d2594d3f296.png)

![](https://user-images.githubusercontent.com/36616708/112412139-ffb22400-8ceb-11eb-98b1-2c9f50c7c25e.png)

* This is the code for Order and View Order Summary buttons, these buttons will help the user to navigate to order summary page and helps the user to place the order.
 
![](https://user-images.githubusercontent.com/36616708/112412190-19ec0200-8cec-11eb-8512-fca04b973ef2.png)

## Java Code

* The functionality for the above mentioned views is written in java methods. Adding event listeners and extracting the data using findViewByID() method is written in the OnCreate() method.

![](https://user-images.githubusercontent.com/36616708/112412248-3720d080-8cec-11eb-8a6d-192c7dd22484.png)

* Based on the user selection the radio checked elements are saved in a string and used for preparing the order.

![](https://user-images.githubusercontent.com/36616708/112412308-50298180-8cec-11eb-9185-27e592854d96.png)

* EmailIntent is used for emailing the order summary for the given mail.

![](https://user-images.githubusercontent.com/36616708/112412368-69323280-8cec-11eb-807c-beb3d769f03a.png)

* The Price for the Pizza is calculated based on the toppings and quantity. This will be added to the base price of the pizza.

![](https://user-images.githubusercontent.com/36616708/112412435-7fd88980-8cec-11eb-8da1-36e528bf45f0.png)

## Order Summary View

* The order summary is wrapped up and shown in this page. It contains a button which helps the user to navigate to the order page to change any preferences.

![](https://user-images.githubusercontent.com/36616708/112412502-9979d100-8cec-11eb-882c-396366c9184b.png)

* Inorder to restore the values of the views in the Main Activity page, finish() method is used instead of changing to the new Intent.

![](https://user-images.githubusercontent.com/36616708/112412601-caf29c80-8cec-11eb-9f78-c220872949f7.png)

## Output: 

![](https://user-images.githubusercontent.com/36616708/112412653-e067c680-8cec-11eb-87ed-13d76611c7a7.png)

![](https://user-images.githubusercontent.com/36616708/112412767-0db47480-8ced-11eb-8072-52e9206696d2.png)

![](https://user-images.githubusercontent.com/36616708/112412820-21f87180-8ced-11eb-9fa7-b81ad26ca534.png)

![](https://user-images.githubusercontent.com/36616708/112412896-405e6d00-8ced-11eb-8f54-067fba081553.png)

![](https://user-images.githubusercontent.com/36616708/112412941-553b0080-8ced-11eb-8bd3-1165771dcf24.png)

The mail is received with the order Summary.

Thank you !!!
