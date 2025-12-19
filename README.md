<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>E-Commerce Chatbot</title>

<style>
body {
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #6a11cb, #2575fc);
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
}

.chatbot {
  width: 360px;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.3);
  overflow: hidden;
}

.chat-header {
  background: #2575fc;
  color: #fff;
  padding: 15px;
  text-align: center;
  font-size: 18px;
}

.chat-body {
  height: 320px;
  padding: 10px;
  overflow-y: auto;
  background: #f9f9f9;
}

.bot, .user {
  margin: 8px 0;
  padding: 10px;
  max-width: 75%;
  border-radius: 10px;
  font-size: 14px;
}

.bot {
  background: #e0e7ff;
  align-self: flex-start;
}

.user {
  background: #2575fc;
  color: white;
  margin-left: auto;
  text-align: right;
}

.chat-footer {
  display: flex;
  border-top: 1px solid #ddd;
}

.chat-footer input {
  flex: 1;
  padding: 12px;
  border: none;
  outline: none;
}

.chat-footer button {
  background: #2575fc;
  color: white;
  border: none;
  padding: 0 18px;
  cursor: pointer;
}

.chat-footer button:hover {
  background: #1b5fd1;
}
</style>
</head>

<body>

<div class="chatbot">
  <div class="chat-header">🛍️ ShopBot Assistant</div>

  <div class="chat-body" id="chatBody">
    <div class="bot">Hi 👋 Welcome to our store!<br>
      Ask me about products, prices, delivery, or returns.</div>
  </div>

  <div class="chat-footer">
    <input type="text" id="userInput" placeholder="Type a message...">
    <button onclick="sendMessage()">Send</button>
  </div>
</div>

<script>
function sendMessage() {
  let input = document.getElementById("userInput");
  let message = input.value.trim();
  if (message === "") return;

  let chatBody = document.getElementById("chatBody");

  // User message
  let userDiv = document.createElement("div");
  userDiv.className = "user";
  userDiv.innerText = message;
  chatBody.appendChild(userDiv);

  // Bot reply
  let botDiv = document.createElement("div");
  botDiv.className = "bot";

  let msg = message.toLowerCase();

  if (msg.includes("product")) {
    botDiv.innerText = "We sell 👟 Shoes, 👕 T-shirts, 👖 Jeans, and 👜 Accessories.";
  }
  else if (msg.includes("price")) {
    botDiv.innerText = "Our prices start from $20. Which product are you looking for?";
  }
  else if (msg.includes("delivery")) {
    botDiv.innerText = "🚚 Delivery takes 3–5 business days.";
  }
  else if (msg.includes("return")) {
    botDiv.innerText = "🔄 Easy returns within 7 days of delivery.";
  }
  else if (msg.includes("contact")) {
    botDiv.innerText = "📞 You can contact us at support@shop.com";
  }
  else {
    botDiv.innerText = "Sorry 😕 I didn't understand. Try asking about products, prices, or delivery.";
  }

  setTimeout(() => {
    chatBody.appendChild(botDiv);
    chatBody.scrollTop = chatBody.scrollHeight;
  }, 500);

  input.value = "";
  chatBody.scrollTop = chatBody.scrollHeight;
}

// Send message on Enter key
document.getElementById("userInput").addEventListener("keypress", function(e) {
  if (e.key === "Enter") {
    sendMessage();
  }
});
</script>

</body>
</html>
# nasima-chatbot
