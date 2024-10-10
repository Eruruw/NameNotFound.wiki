# Overview

For authentication, a combination of React framework and Google Firebase was used to authenticate users. A Firebase project was created, and in tandem with React, a user can log in and/or sign up to utilize the web app.

One is greeted with the log in page, which ask for an email and password. This email and password is being stored in Google Firebase, while the passwords are being encrypted at rest. The image below shows an example user within Firebase.

![image](https://github.com/user-attachments/assets/ff469e58-6653-4086-b73f-3d7bb58c9c75)

## Google Firebase

In order to connect to Firebase in ones React app, Firebase provides a boilerplate code outline for easy integration. The image below displays the Firebase.js file that initializes Firebase and allows it to be used throughout the app.

![image](https://github.com/user-attachments/assets/69749bf2-f0d9-491e-aa31-8cf998ba52eb)

## Log In Page

On the login page, there is also hyperlinks for signing up, or creating an account, and a link for if a user has forgotten their password. 

## Sign Up Page

For the sign up page, one will be prompted for an email, password, and password confirmation. There are checks for valid email, password length, and matching passwords to mitigate incorrect user information. 

## Forgot Password

For the forgot password functionality, this utilizes Google Firebase to send an update password email to an email of choice to reset the users password. This is all updated and handled through Firebase.

## Authenticated Users

Once a user has created an account, he/she will be redirected to the login page and will be authenticated.