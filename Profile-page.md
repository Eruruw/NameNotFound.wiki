# Overview

During the writing of the initial profile page there was things that needed to be discovered first. 

The use of HTML's built in local storage was critical in the way I could save the users inputs.

HTML has access to the hosts local storage so that we can call upon the most recent saves and changes to the html. This is being done inside of the JavaScript.

However, once we got moving to getting all of the moving parts into one build, things got tricky. We had to start converting our html and JavaScript to complement what firebase and React were able to do.

So, now the user is able to update their profile page, update their username, and update their preference of buying location and type of items they are looking for. 

*Important code snippet for JavaScript*
// Call loadImageAndText and loadDropdowns on page load to restore the data if available
window.onload = function() {
    loadImageAndText(); // Load the image and text
    loadDropdowns(); // Load dropdown selections
};

*Important code snippet for React*
// Function to load image and text from localStorage
  const loadImageAndText = () => {
    const savedImage = localStorage.getItem('item_uploadedImage');
    const savedText = localStorage.getItem('item_savedText');

    if (savedImage) {
      setImageSrc(savedImage);
    }

    if (savedText) {
      setName(savedText);
    }
  };

  // Function to load dropdown selections from localStorage
  const loadDropdowns = () => {
    const savedDropdown1 = localStorage.getItem('item_dropdown1Selection');
    const savedDropdown2 = localStorage.getItem('item_dropdown2Selection');

    if (savedDropdown1) {
      setLocation(savedDropdown1);
    }

    if (savedDropdown2) {
      setCategory(savedDropdown2);
    }
  };

## User Information

The user information page allows users to change their email, password, and display their current location.

For the location, Google API is hit to return the users live location for item references. This feature allows for users to search for items based on their location and chosen item area.

## Firestore

just like the items page, the profile page now incorporates firestore instead of local storage. This now allows each user unique experiences with their own profile picture  and their own name. Local storage did not allow for this functionality.

`// Only allow each user to read/write their own profile data
    match /profiles/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }`

## New Layout

New layout has been added to more resemble the apps like Tindr. This is mainly for the use of viewer appeal.
![image](https://github.com/user-attachments/assets/e37b2ac0-2c6b-404d-939c-a1a4fea9e8ed)

