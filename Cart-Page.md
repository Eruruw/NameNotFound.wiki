## Overview

### Cart

This cart implementation features are the items are displayed in a column to resemble a mobile app view of the items, a remove all button, and a way to delete a single item. In the cart there is a description of each of the items that the seller put, and there are the item prices as well. On this page there is a payment button to be able to purchase all of the items. A user would be taken to a new page to determine how they would want to pay.

![newcartimage](https://github.com/user-attachments/assets/277a561f-b7a1-479d-984c-18499545a1af)

### Payment Option Page

Once the user presses the proceed to checkout button on the cart page they will then be sent to the payment page. This page is what will be used to determine what type of payment the user would want to use. The options a user canuse are:
* Card
* Venmo
* PayPal
* Pay in Person

![payment](https://github.com/user-attachments/assets/0a164dbb-9027-4eaa-a9e9-60031aabaf73)

Depending on which type of payment method a person chooses that information will be stored and have its own transaction id in the database.

### Card Payment Page

The user right now will insert there name, card number, expiry date, and there cvv connected to the card. Once the user inputs there card info, there information is stored in our database, and encrypted, and each instance of card info stored is added to the database. Once they submit the information, they will be taken to the thank you page, and then they can move back to the swipe page.

![carpayment](https://github.com/user-attachments/assets/40b6802c-91ad-45c8-bbed-b78260a1874e)

### Confirm in Person Page

This page is just a confirmation that for this specific transaction that the user will pay in person, and that will also be stored in the database.

![payinperson](https://github.com/user-attachments/assets/c0dce298-5d12-484d-955e-be39770384f9)




