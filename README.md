<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Yes or No 💖</title>

  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: system-ui, -apple-system, BlinkMacSystemFont;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
    }

    .container {
      background: white;
      padding: 30px 20px;
      border-radius: 20px;
      text-align: center;
      width: 90%;
      max-width: 360px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.15);
    }

    h2 {
      font-size: 1.6rem;
      margin-bottom: 25px;
    }

    button {
      width: 100%;
      padding: 14px;
      font-size: 1.2rem;
      border-radius: 12px;
      border: none;
      cursor: pointer;
      margin-bottom: 12px;
      transition: transform 0.2s ease;
    }

    .yes-button {
      background: #ff4d6d;
      color: white;
    }

    .no-button {
      background: #adb5bd;
      color: white;
    }

    button:active {
      transform: scale(0.96);
    }
  </style>
</head>

<body>
  <div class="container">
    <h2>Do you like me? 💖</h2>

    <button class="yes-button" onclick="handleYesClick()">Yes</button>
    <button class="no-button" onclick="handleNoClick()">No</button>
  </div>

  <script>
    let messageIndex = 0;

    const messages = [
      "Are you sure? 😢",
      "Really no? 😭",
      "Think again 🥺",
      "Please? 🥹",
      "Okay fine 😔"
    ];

    function handleNoClick() {
      const noButton = document.querySelector('.no-button');
      const yesButton = document.querySelector('.yes-button');

      noButton.textContent = messages[messageIndex];
      messageIndex = (messageIndex + 1) % messages.length;

      const currentSize = parseFloat(
        window.getComputedStyle(yesButton).fontSize
      );
      yesButton.style.fontSize = `${currentSize * 1.25}px`;
    }

    function handleYesClick() {
      window.location.href = "yes_page.html";
    }
  </script>
</body>
</html>
