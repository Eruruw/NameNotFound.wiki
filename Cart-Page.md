## Overview

### Cart

This cart implementation features are the items are displayed in a column to resemble a mobile app view of the items, a remove all button, and a way to delete a single item. In the cart there is an image, description of each of the items that the seller put, and there are the item prices as well. On this page there is a payment button to be able to purchase all of the items. On this page there is a button that can be pressed to allow the user to see all of there previous transactions. A user would be taken to a new page to determine how they would want to pay.

![sprint3Cart](https://github.com/user-attachments/assets/cc868622-58d9-464d-a668-fcdb99e89cef)

On this page there is a button that can be pressed to make 

### Transaction Page
This is the transaction page. What it is is a page that the user can see a list of all the transactions that they have made before through the app. Our database, grabs the asscoiated information that the user may need like the transaction id number, and the item with it's associated price.

![sprint3Transaction](https://github.com/user-attachments/assets/b3a8f299-8bc2-4406-ae32-b2c83651eec4)

### Payment Option Page

Once the user presses the proceed to checkout button on the cart page they will then be sent to the payment page. This page is what will be used to determine what type of payment the user would want to use. The options a user canuse are:
* Card
* Venmo
* PayPal
* Pay in Person

![sprint3Checkout](https://github.com/user-attachments/assets/35e36203-8aad-4061-9feb-a108d525fee8)

Depending on which type of payment method a person chooses that information will be stored and have its own transaction id in the database.

### Card Payment Page

The user right now will insert there name, card number, expiry date, and there cvv connected to the card. Once the user inputs there card info, there information is stored in our database, and encrypted, and each instance of card info stored is added to the database. Once they submit the information, they will be taken to the thank you page, and then they can move back to the swipe page.

![sprint3Cardpayment](https://github.com/user-attachments/assets/82581e53-8c74-48a1-8fdb-5fbb36c8a17e)

### Confirm in Person Page

This page is just a confirmation that for this specific transaction that the user will pay in person, and that will also be stored in the database.

![sprint3PayInPerson](https://github.com/user-attachments/assets/990267de-3ab2-471e-936a-0f12f52fc312)



