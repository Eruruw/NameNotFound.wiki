# Overview

Like tindr, our webpage incorporates swiping to determine if you want or do not want the item. 
![image](https://github.com/user-attachments/assets/4527463f-4480-4da5-ac54-b76b1cd8097d)

# dislike and like

use the dislike or like button to add items to your cart or ignore the item.

# view seller profile and picture scroll

this allows the user looking through the items to view who is selling the item. this utilizes firestores rules as well as routing to a specific sellerID. there is also a way to scroll through multiple pictures of the item if the seller has given more than one picture.
![image](https://github.com/user-attachments/assets/f9966ba9-0e1c-4c6b-a327-4d477de75cdb)


# undo

this button allows the user to go back in case they maybe swiped too fast and wanted the previous item

` const handleUndo = () => {
    if (lastAction && lastAction.type === 'like') {
      
      firestore.collection('userLikes')
        .where("userId", "==", currentUser.uid)
        .where("itemId", "==", lastAction.item.id)
        .get()
        .then((querySnapshot) => {
          querySnapshot.forEach((doc) => {
            doc.ref.delete(); 
          });
        })
        .catch(error => {
          console.error("Error undoing like in Firestore:", error);
        });
    }
    setIndex((prevIndex) => (prevIndex - 1 + items.length) % items.length);
    setImageIndex(0);
    setLastAction(null);
  };`




