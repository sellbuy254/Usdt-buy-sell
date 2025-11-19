# Usdt-buy-sell
“Gold buy &amp; sell demo site”
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>USDT Buy & Sell Demo</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f2f2f2; margin: 0; padding: 0; }
    header { background: #2c3e50; color: #fff; padding: 20px; text-align: center; position: relative; }
    .nav { position: absolute; top: 20px; left: 20px; }
    .nav button { margin-right: 10px; padding: 8px 12px; background: #fff; color: #2c3e50; border: none; border-radius: 4px; cursor: pointer; }
    .container { padding: 20px; max-width: 600px; margin: auto; background: #fff; border-radius: 8px; margin-top: 20px; }
    input, button { padding: 10px; margin: 5px 0; width: 100%; }
    h2 { color: #2c3e50; }
    .balance { font-size: 18px; margin-bottom: 10px; }
  </style>
</head>
<body>

<header>
  <h1>USDT Buy & Sell</h1>
  <p>Live demo</p>
  <div class="nav">
    <button onclick="showDeposit()">Deposit</button>
    <button onclick="showWithdraw()">Withdraw</button>
  </div>
</header>

<div class="container" id="mainContainer">
  <h2>Wallet</h2>
  <div class="balance">Balance: KES <span id="balance">10000</span></div>
  <div class="balance">USDT Holdings: <span id="usdt">0</span></div>

  <h2>Buy USDT</h2>
  <input type="number" id="buyAmount" placeholder="Enter amount in KES">
  <button onclick="buyUSDT()">Buy USDT</button>

  <h2>Sell USDT</h2>
  <input type="number" id="sellAmount" placeholder="Enter USDT amount to sell">
  <button onclick="sellUSDT()">Sell USDT</button>
</div>

<script>
  let balance = 10000;
  let usdtHoldings = 0;
  const usdToKES = 150; // Example conversion rate
  const minDepositUSD = 10; 

  function updateDisplay() {
    document.getElementById('balance').innerText = balance.toFixed(2);
    document.getElementById('usdt').innerText = usdtHoldings.toFixed(2);
  }

  function deposit() {
    const amount = parseFloat(document.getElementById('depositAmount').value);
    const minDepositKES = minDepositUSD * usdToKES;
    if(amount >= minDepositKES){
      balance += amount;
      alert(`Deposit confirmed! Thank you for sending KES ${amount} to MPESA 0717892068`);
      showMain();
      updateDisplay();
    } else {
      alert(`Minimum deposit is KES ${minDepositKES} (~$${minDepositUSD})`);
    }
  }

  function withdraw() {
    const amount = parseFloat(document.getElementById('withdrawAmount').value);
    if(amount > 0 && amount <= balance){
      balance -= amount;
      alert(`Withdraw request processed for KES ${amount}. Please send via MPESA manually.`);
      showMain();
      updateDisplay();
    } else alert('Invalid amount or insufficient balance');
  }

  function buyUSDT() {
    const amount = parseFloat(document.getElementById('buyAmount').value);
    const usdt = amount / usdToKES;
    if(amount > 0 && amount <= balance){
      balance -= amount;
      usdtHoldings += usdt;
      alert(`Bought ${usdt.toFixed(2)} USDT`);
      updateDisplay();
    } else alert('Invalid amount or insufficient balance');
  }

  function sellUSDT() {
    const usdt = parseFloat(document.getElementById('sellAmount').value);
    const amountKES = usdt * usdToKES;
    if(usdt > 0 && usdt <= usdtHoldings){
      usdtHoldings -= usdt;
      balance += amountKES;
      alert(`Sold ${usdt.toFixed(2)} USDT for KES ${amountKES.toFixed(2)}`);
      updateDisplay();
    } else alert('Invalid amount or insufficient USDT');
  }

  function showDeposit() {
    document.getElementById('mainContainer').innerHTML = `
      <h2>Deposit Funds</h2>
      <p>Send deposit to MPESA number: <strong>0717892068</strong></p>
      <input type="number" id="depositAmount" placeholder="Enter amount you deposited (KES)">
      <button onclick="deposit()">Confirm Deposit</button>
      <button onclick="showMain()">Back</button>
    `;
  }

  function showWithdraw() {
    document.getElementById('mainContainer').innerHTML = `
      <h2>Withdraw Funds</h2>
      <input type="number" id="withdrawAmount" placeholder="Enter amount to withdraw (KES)">
      <button onclick="withdraw()">Confirm Withdraw</button>
      <button onclick="showMain()">Back</button>
    `;
  }

  function showMain() {
    document.getElementById('mainContainer').innerHTML = `
      <h2>Wallet</h2>
      <div class="balance">Balance: KES <span id="balance">${balance.toFixed(2)}</span></div>
      <div class="balance">USDT Holdings: <span id="usdt">${usdtHoldings.toFixed(2)}</span></div>

      <h2>Buy USDT</h2>
      <input type="number" id="buyAmount" placeholder="Enter amount in KES">
      <button onclick="buyUSDT()">Buy USDT</button>

      <h2>Sell USDT</h2>
      <input type="number" id="sellAmount" placeholder="Enter USDT amount to sell">
      <button onclick="sellUSDT()">Sell USDT</button>
    `;
    updateDisplay();
  }

  updateDisplay();
</script>

</body>
</html>
