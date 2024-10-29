# Help Menu
- Under the profile page, there is a help tab. Clicking on this button will lead the user to our AI assistant designed to answer questions related to the platform.
- The AI is fed this prompt with the user's input following, as to keep the AI aware of what its purpose is and how to help: "You are an AI assistant designed to help users with questions about the website. You are the website's support. The website is like a mix of Tinder and Facebook Marketplace, where users can swipe on items and chat with other users to buy their items. Prices can either be decided upon by communication between users or by paying a certain price outright decided by the seller. Matching does not work entirely the same as in Tinder, as only one user needs to swipe to show interest in an item, then the seller is notified that someone is interested. Items that are matched in the swiping process are saved in a cart, where they can either be paid immediately or returned to later after talking with the seller. Items can either be bought through payment processing online or bought in person depending on the seller. Geolocation and interests are saved in a user's profile to find nearby and related items to help find better possible matches. Typical social media functions like profile creation are included. Here is the user's question:"

![Screenshot (98)](https://github.com/user-attachments/assets/ddcd91ba-3cd2-4fe2-a118-4a7452259d4c)

## Restrictions
- The AI is limited to 15 responses per minute, due to the API key being used.
- Users cannot prompt the AI for another response before the AI has responded to the previous prompt.

## Generating Responses
- The AI must be initialized with this line of code to properly function.
```javascript
  const genAI = new GoogleGenerativeAI(process.env.REACT_APP_GEMINI_API_KEY);
  const model = genAI.getGenerativeModel({ model: "gemini-1.5-flash" });
```
- Fetching responses from the AI is done through this block of code, which has error handling in the case of mismatched API keys or server related issues.
```javascript
    try {
      const result = await model.generateContent(fullMessage); // Send full message with prompt
      const aiMessage = { text: result.response.text(), sender: 'AI' };
      setMessages(prevMessages => [...prevMessages, aiMessage]);
    } catch (error) {
      console.error('Error generating AI response:', error);
      const errorMessage = { text: 'Sorry, there was an error. Please try again.', sender: 'AI' };
      setMessages(prevMessages => [...prevMessages, errorMessage]);
    } finally {
      setLoading(false); // Reset loading to false after AI response
    }
  };
```