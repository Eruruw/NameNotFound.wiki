# Overview
This is a simple two-user chat application. It facilitates communication with two users on the platform.

![Screenshot (97)](https://github.com/user-attachments/assets/b421f633-b298-4209-8867-f33b618940b4)

## 1. Real-Time Messaging
- Users can send and receive messages, with the chat window updating in real-time.

## 2. Chat Log Preservation
- The chat log is preserved between usage, so the window can be refreshed or closed without losing message history.

## 3. Multiple Contacts
- Users can add and remove contacts by email, with each chat being tied between the two users.

# Script

Current implementation is done through a web browser's localStorage values. This will be changed to run through FireStore with React scripts.

## 1. Saving Messages

Messages are parsed from the input box and uploaded to Firestore using the user's ID.

```javascript
  const handleSendMessage = async () => {
    if (message.trim() === '' || !selectedContact) return;

    const chatId = [userId, selectedContact.id].sort().join('_');
    const newMessage = {
      text: message,
      sender: userId,
      timestamp: new Date(),
    };

    await firestore.collection('chats').doc(chatId).collection('messages').add(newMessage);
    setMessage('');
  };
```

## 2. Loading Messages

Messages are pulled from Firestore and are determined as either "received" messages or "sent" messages depending on the current userID.

```javascript
  useEffect(() => {
    if (!selectedContact || !userId) return;

    const chatId = [userId, selectedContact.id].sort().join('_');
    const messagesRef = firestore
      .collection('chats')
      .doc(chatId)
      .collection('messages')
      .orderBy('timestamp', 'asc');

    const unsubscribe = messagesRef.onSnapshot(snapshot => {
      const loadedMessages = snapshot.docs.map(doc => doc.data());
      setMessages(loadedMessages);
    });

```

## Loading Profile Picture and Display Name

The other user's profile picture and display name are pulled from a separate collection in the database, with different methods for if the entered prompt is an email address or not.

```javascript
		if (!contactRef.empty) {
          const contactData = contactRef.docs[0].data();
          const contactId = contactRef.docs[0].id;
		
		  const userRef = await firestore
		    .collection('profiles')
		    .doc(contactId)
		    .get();

		  const userData = userRef.data();
		  
		  await firestore
            .collection('users')
            .doc(userId)
            .collection('contacts')
            .doc(contactId)
            .set({
              image: userData.image || 'https://via.placeholder.com/50',
              email: userData.name || contactData.email,
            });

          await firestore
            .collection('users')
            .doc(contactId)
            .collection('contacts')
            .doc(userId)
            .set({
              image: currentUser.photoURL || 'https://via.placeholder.com/50',
              email: currentUser.email,
            });

          setNewContact('');
          setShowAddContact(false);
		}
```

## Input Parsing

Determines if the user's input is an email or display name, then determines which collection to reference when creating a contact.

```javascript
try {
	  const contactQuery = isEmail
        ? firestore.collection('users').where('email', '==', newContact).limit(1)
        : firestore.collection('profiles').where('name', '==', newContact).limit(1);
	  
	  const contactRef = await contactQuery.get();
```