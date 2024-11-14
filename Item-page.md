# 1. Local storage

This page gives the user the access to add their item they want to sell as well as describe said item and save it. 

This is also using HTML's local storage functionality so that way when the user logs back into their profile they will have their item and description saved from their last usage.

Most of the functionality is the same as the profile page especially when it came to converting from the html and JavaScript to firebases react functionality.

The user is also able to press a delete button to start over and reset their picture and description.

*Important code snippet for JavaScript*
`// Function to load the image and text from localStorage`
`function loadImageAndText() {`
    `const savedImage = localStorage.getItem('profile_uploadedImage'); // Updated key`
    `const savedText = localStorage.getItem('profile_savedText'); // Updated key`

    `if (savedImage) {`
        `imageDisplay.src = savedImage; // If an image is saved, set it as the image source`
    `}`

    `if (savedText) {`
        `textBox.value = savedText; // If text is saved, set it in the text box`
    `}`
`}`

// Call loadImageAndText on page load to restore the image and text if available
window.onload = loadImageAndText;

*Important code snippet for React*
`const handleImageUpload = (event) => {`
    `const file = event.target.files[0];`

    `if (file && file.type.startsWith('image/')) {`
      `const reader = new FileReader();`

      `reader.onload = (e) => {`
        `setImageSrc(e.target.result); // Display the image`
        `localStorage.setItem('profile_uploadedImage', e.target.result); // Save image to localStorage`
      `};`

      `reader.readAsDataURL(file); // Read file as Data URL`
    `} else {`
      `alert('Please select a valid image file.');`
    `}`
  `};`

  `// Function to handle text input and save it to localStorage`
  `const handleSaveDescription = () => {`
    `localStorage.setItem('profile_savedText', description); // Save text to localStorage`
    `alert('Text saved successfully!');`
  `};`


# 2. Firestore

Firestore was implemented to the item page which now allows for users to have a unique experience and upload their own items. This differs from using local storage due to that having full control of every users item.

` // Allow any authenticated user to read items, but only allow the item owner to write
    match /items/{itemId} {
  		allow read: if request.auth != null;
  		allow write: if request.auth != null && request.auth.uid == request.resource.data.userId; // Only the owner can write
		}
		// Allow authenticated user to read and write their own items
		match /items/{userId} {
  		allow read, write: if request.auth != null && request.auth.uid == userId;
  	}`

## Visual Overhaul

The item page now has an updated look as well as a new identifier. ItemID is being set when the user gives their item the drop down description. This is used in the swiping page to help filter items
![image](https://github.com/user-attachments/assets/9a988ab8-d2a7-4eb7-9bfd-a73effb7759e)
