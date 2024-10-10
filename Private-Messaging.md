# Overview
This is a simple two-user chat application. It facilitates communication with two users on the platform.

![Screenshot (95)](https://github.com/user-attachments/assets/b6cbd5ba-1ea7-4a04-9319-75b30c236bdc)

![Screenshot (96)](https://github.com/user-attachments/assets/01475392-6d5e-4f81-bc8f-8f71f2c052d1)

## 1. Real-Time Messaging
- Users can send and receive messages, with the chat window updating in real-time.

## 2. Chat Log Preservation
- The chat log is preserved between usage, so the window can be refreshed or closed without losing message history.
- The chat history is limited to the last 200 messages.

## 3. Input Restriction
- Messages are restricted to a maximum length of 200 characters to prevent overly long messages.

# Script

Current implementation is done through a web browser's localStorage values. This will be changed to run through FireStore with React scripts.

## 1. Saving Messages

Messages are parsed from the input box and checked for length before saving to localStorage.

```javascript
    function saveMessage(message) {
        const messages = JSON.parse(localStorage.getItem('chatMessages')) || [];
        messages.push(message);

        if (messages.length > 200) {
            messages.shift();
        }

        localStorage.setItem('chatMessages', JSON.stringify(messages));
    }
```

## 2. Loading Messages

Messages are pulled from localStorage and are determined as either "received" messages or "sent" messages depending on the current userID.

```javascript
	function loadMessages() {
		chatWindow.innerHTML = '';
		try {
			const messages = JSON.parse(localStorage.getItem('chatMessages')) || [];

			const fragment = document.createDocumentFragment();

			messages.forEach(message => {
				const newMessage = document.createElement('div');
				newMessage.classList.add('message', message.sender === userId ? 'received' : 'sent');
				newMessage.textContent = message.text;
				fragment.appendChild(newMessage);
			});

			chatWindow.appendChild(fragment);
			chatWindow.scrollTop = chatWindow.scrollHeight;
		} catch (error) {
			console.error('Failed to load messages:', error);
		}
	}
```

## 3. Displaying Messages

Messages are displayed at the top of the chat window, with the message being either "received" or "sent" determining the location.

```javascript
    function displayMessage(message) {
        const newMessage = document.createElement('div');
        newMessage.classList.add('message', message.sender === userId ? 'received' : 'sent');
        newMessage.textContent = message.text;
        chatWindow.appendChild(newMessage);
    }
```