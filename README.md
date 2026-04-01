<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>SDS HR Portal</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #1e3c72, #2a5298);
      color: white;
      text-align: center;
      padding-top: 100px;
    }
    .container {
      background: rgba(0,0,0,0.4);
      padding: 40px;
      border-radius: 15px;
      display: inline-block;
      width: 350px;
    }
    .logo {
      font-size: 28px;
      font-weight: bold;
      margin-bottom: 10px;
    }
    .logo span {
      color: orange;
    }
    button {
      padding: 12px 25px;
      font-size: 16px;
      border: none;
      border-radius: 8px;
      background-color: #ffcc00;
      cursor: pointer;
      margin-top: 20px;
    }
    #loader {
      display: none;
      margin-top: 20px;
    }
    .spinner {
      border: 6px solid #f3f3f3;
      border-top: 6px solid #ffcc00;
      border-radius: 50%;
      width: 40px;
      height: 40px;
      animation: spin 1s linear infinite;
      margin: auto;
    }
    @keyframes spin {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }
    #message {
      display: none;
      margin-top: 30px;
      font-size: 26px;
      font-weight: bold;
      color: #00ffcc;
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="logo"><span>S</span>DS HR Portal</div>
    <h2>Work From Home Update</h2>
    <p>Please login to view updated April WFH policy.</p>
    <button onclick="startPrank()">Login to Continue</button>

    <div id="loader">
      <p>Loading official data...</p>
      <div class="spinner"></div>
    </div>

    <div id="message">😂 Happy April Fool's Day! 🎉</div>
  </div>

  <script>
    function startPrank() {
      document.getElementById('loader').style.display = 'block';

      setTimeout(function() {
        document.getElementById('loader').style.display = 'none';
        document.getElementById('message').style.display = 'block';
      }, 3000);
    }
  </script>
</body>
</html>
