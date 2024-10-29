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