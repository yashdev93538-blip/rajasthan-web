<!DOCTYPE html>
<html>
<head>
  <title>Rajasthan Study App</title>
  <style>
    body {
      font-family: Arial;
      margin: 0;
      background: #f4f4f4;
    }
    header {
      background: #ff6b00;
      color: white;
      padding: 15px;
      text-align: center;
    }
    .container {
      padding: 20px;
    }
    button {
      display: block;
      width: 100%;
      margin: 10px 0;
      padding: 15px;
      font-size: 16px;
      background: #333;
      color: white;
      border: none;
      border-radius: 8px;
    }
    .content {
      margin-top: 20px;
      background: white;
      padding: 15px;
      border-radius: 10px;
    }
  </style>
</head>

<body>

<header>
  <h2>Rajasthan Study App</h2>
</header>

<div class="container">
  
  <button onclick="showContent('history')">📚 History</button>
  <button onclick="showContent('geography')">🌍 Geography</button>
  <button onclick="showContent('culture')">🎭 Culture</button>
  <button onclick="showContent('quiz')">🧠 Quiz</button>

  <div id="content" class="content">
    <p>Select a topic above 👆</p>
  </div>

</div>

<script>

function showContent(type) {
  let content = document.getElementById("content");

  if (type === "history") {
    content.innerHTML = `
      <h3>History</h3>
      <p>Rajasthan ka itihaas Rajput kal, Mughal samay aur British period se juda hai.</p>
    `;
  }

  else if (type === "geography") {
    content.innerHTML = `
      <h3>Geography</h3>
      <p>Rajasthan mein Thar Desert, Luni river aur garam climate milta hai.</p>
    `;
  }

  else if (type === "culture") {
    content.innerHTML = `
      <h3>Culture</h3>
      <p>Ghoomar, Kalbeliya dance aur Gangaur festival famous hain.</p>
    `;
  }

  else if (type === "quiz") {
    content.innerHTML = `
      <h3>Quiz</h3>
      <p>Q: Rajasthan ka sabse bada desert kaunsa hai?</p>
      <button onclick="alert('Correct! Thar Desert')">Thar Desert</button>
      <button onclick="alert('Wrong!')">Sahara</button>
    `;
  }
}

</script>

</body>
</html>
