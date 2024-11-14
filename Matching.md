## Matching with other users

The matching page has been fully remodeled. Using the sellerID, we can actively view each user who has recently swiped right on our product being sold. From there, we can go back to swiping for items we are looking for or go directly to messaging to discuss prices and negotiate payment methods.
![image](https://github.com/user-attachments/assets/6998d46c-f65a-4c80-be5d-8d2c6ba1bfca)

### Snippet of code

useEffect(() => {
    const fetchLikedUsers = async () => {
      if (currentUser) {
        try {
          const likesSnapshot = await firestore
            .collection('userLikes')
            .where('sellerId', '==', currentUser.uid)
            .get();

          const likedUsersList = likesSnapshot.docs.map(doc => ({
            userId: doc.data().userId,
            itemId: doc.data().itemId,
            likedAt: doc.data().likedAt.toDate(),
          }));
