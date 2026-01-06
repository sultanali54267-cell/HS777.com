# HS777.com
Haidersultan 
<!DOCTYPE html><html>
<head>
    <title>Click Game - Online Ready</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body { font-family: Arial, sans-serif; text-align: center; margin-top: 30px; }
        #box {
            width: 120px;
            height: 120px;
            background: red;
            margin: 20px auto;
            border-radius: 10px;
            cursor: pointer;
            transition: transform 0.1s;
        }
        h2, h3 { margin: 5px; }
        .shop-button, .withdraw-button {
            margin: 10px;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            color: white;
        }
        .shop-button { background-color: #4CAF50; }
        .withdraw-button { background-color: #f44336; }
    </style>
</head>
<body>
    <h1>Click The Box!</h1>
    <h2>Level: <span id="level">1</span></h2>
    <h3>Goal: <span id="goal">20</span> Clicks</h3>
    <h2>Score: <span id="score">0</span></h2>
    <h2>Coins: <span id="coins">0</span></h2><div id="box"></div>

<h2>Buy Coins</h2>
<button class="shop-button" onclick="buyCoins(100,140)">100 PKR → 140 Coins</button>
<button class="shop-button" onclick="buyCoins(500,750)">500 PKR → 750 Coins</button>
<button class="shop-button" onclick="buyCoins(2000,25000)
