<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Brainrot Battle TMA</title>
  <script src="https://telegram.org"></script>
  <style>
    :root {
      --bg: #0d0f15;
      --card: #181b26;
      --card-light: #222636;
      --accent: #6c5ce7;
      --text: #ffffff;
      --muted: #8b92a5;
      --common: #95a5a6;
      --rare: #3498db;
      --epic: #9b59b6;
      --mythic: #e74c3c;
      --legend: #f1c40f;
      --star: #f39c12;
      --ton: #0098ea;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; }
    body { background: var(--bg); color: var(--text); padding-bottom: 78px; user-select: none; }

    header {
      display: flex; justify-content: space-between; align-items: center;
      padding: 12px 16px; background: var(--card); border-bottom: 1px solid #262a3b;
      position: sticky; top: 0; z-index: 10;
    }
    .user-info { font-weight: 700; font-size: 15px; display: flex; align-items: center; gap: 6px; }
    .balance-box {
      background: var(--card-light); padding: 6px 12px; border-radius: 20px;
      font-weight: 700; color: #2ecc71; display: flex; align-items: center; gap: 8px;
    }
    .topup-plus {
      background: #2ecc71; color: #000; border: none; border-radius: 50%;
      width: 24px; height: 24px; font-weight: 900; font-size: 16px; cursor: pointer;
      display: flex; align-items: center; justify-content: center;
    }

    .container { padding: 16px; }
    .section { display: none; }
    .section.active { display: block; }
    h2 { font-size: 18px; margin-bottom: 12px; }

    .grid-1 { display: grid; grid-template-columns: 1fr; gap: 10px; }
    .card-row {
      background: var(--card); border-radius: 14px; padding: 14px 16px;
      display: flex; justify-content: space-between; align-items: center;
      border: 1px solid #2a2f42;
    }
    .card-emoji { font-size: 34px; margin-right: 12px; }
    .card-title { font-weight: 700; font-size: 15px; }
    .card-desc { font-size: 12px; color: var(--muted); margin-top: 2px; }

    .btn {
      background: var(--accent); color: #fff; border: none; padding: 10px 14px;
      border-radius: 10px; font-weight: 700; cursor: pointer; transition: 0.15s;
      white-space: nowrap; font-size: 13px;
    }
    .btn:active { transform: scale(0.95); }
    .btn:disabled { opacity: 0.45; cursor: not-allowed; }
    .btn-danger { background: #e74c3c; }
    .btn-star { background: linear-gradient(135deg, #f1c40f, #e67e22); color: #000; }
    .btn-ton { background: var(--ton); color: #fff; }

    .roulette-box {
      background: var(--card); border-radius: 14px; padding: 18px; text-align: center;
      margin-bottom: 16px; border: 2px solid var(--accent); display: none;
    }
    .drop-emoji { font-size: 52px; margin: 8px 0; animation: pop 0.35s ease; }
    @keyframes pop { 0% { transform: scale(0.3); } 100% { transform: scale(1); } }

    .inv-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; }
    .item-card {
      background: var(--card); border-radius: 12px; padding: 12px; text-align: center;
      border-bottom: 4px solid var(--common);
    }
    .item-card.rare { border-color: var(--rare); }
    .item-card.epic { border-color: var(--epic); }
    .item-card.mythic { border-color: var(--mythic); }
    .item-card.legend { border-color: var(--legend); }
    .item-emoji { font-size: 36px; margin-bottom: 6px; }
    .item-name { font-weight: 700; font-size: 14px; }
    .item-val { font-size: 12px; color: #2ecc71; margin: 4px 0 8px; font-weight: 600; }

    .panel { background: var(--card); border-radius: 14px; padding: 16px; margin-bottom: 14px; border: 1px solid #262a3b; }
    select, input {
      width: 100%; padding: 11px 12px; border-radius: 10px; background: var(--card-light);
      color: #fff; border: 1px solid #363d57; margin: 8px 0 12px; font-size: 14px; outline: none;
    }
    .mult-row { display: flex; gap: 8px; margin-bottom: 12px; }
    .mult-btn {
      flex: 1; padding: 10px; background: var(--card-light); border: 1px solid #363d57;
      color: #fff; border-radius: 10px; font-weight: 700; cursor: pointer; font-size: 13px;
    }
    .mult-btn.selected { background: var(--accent); border-color: var(--accent); }
    .mult-btn.selected-ton { background: var(--ton); border-color: var(--ton); }
    .result-log {
      margin-top: 12px; padding: 12px; border-radius: 10px; background: #131620;
      text-align: center; font-weight: 700; min-height: 44px; font-size: 13px;
    }

    .x2-banner {
      background: linear-gradient(135deg, #6c5ce7, #a55eea);
      border-radius: 12px; padding: 12px 14px; margin-bottom: 14px;
      display: flex; justify-content: space-between; align-items: center;
      font-weight: 700; font-size: 13px;
    }
    .packs-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; margin-bottom: 14px; }
    .pack-card {
      background: var(--card); border-radius: 14px; padding: 14px 10px; text-align: center;
      border: 1px solid #2a2f42; position: relative;
    }
    .pack-badge {
      position: absolute; top: -8px; right: 10px; background: #e74c3c; color: #fff;
      font-size: 10px; font-weight: 800; padding: 2px 7px; border-radius: 8px;
    }
    .promo-row { display: flex; gap: 8px; }
    .promo-row input { margin: 0; }

    nav {
      position: fixed; bottom: 0; left: 0; right: 0; background: var(--card);
      display: flex; border-top: 1px solid #262a3b; height: 64px; z-index: 20;
    }
    .nav-btn {
      flex: 1; background: none; border: none; color: var(--muted);
      font-size: 11px; font-weight: 600; display: flex; flex-direction: column;
      align-items: center; justify-content: center; gap: 3px; cursor: pointer;
    }
    .nav-btn.active { color: var(--accent); }
    .nav-icon { font-size: 19px; }
  </style>
</head>
<body>

<header>
  <div class="user-info">🧠 <span id="username">Игрок</span></div>
  <div class="balance-box">
    <span id="balance">500</span> 🪙
    <button class="topup-plus" onclick="openShopTab()" title="Пополнить">+</button>
  </div>
</header>

<div class="container">
  <!-- КЕЙСЫ -->
  <div id="tab-cases" class="section active">
    <h2>📦 Кейсы</h2>
    <div class="roulette-box" id="drop-result">
      <div style="font-size:12px; color:var(--muted)">Тебе выпал:</div>
      <div class="drop-emoji" id="drop-emoji">🗿</div>
      <div id="drop-name" style="font-weight:700; font-size:18px;">Сигма</div>
      <div id="drop-rarity" style="font-size:13px; margin-top:4px;">Common • 60 🪙</div>
    </div>
    <div class="grid-1" id="cases-list"></div>
  </div>

  <!-- ИНВЕНТАРЬ -->
  <div id="tab-inv" class="section">
    <h2>🎒 Инвентарь (<span id="inv-count">0</span>)</h2>
    <div class="inv-grid" id="inv-list"></div>
  </div>

  <!-- АПГРЕЙД -->
  <div id="tab-upgrade" class="section">
    <h2>⚡ Апгрейдер</h2>
    <div class="panel">
      <label style="font-size:13px; color:var(--muted)">Персонаж из инвентаря:</label>
      <select id="upg-select"></select>
      <label style="font-size:13px; color:var(--muted)">Множитель:</label>
      <div class="mult-row">
        <button class="mult-btn selected" onclick="setMult(1.5, 60, this)">x1.5 (60%)</button>
        <button class="mult-btn" onclick="setMult(2, 42, this)">x2 (42%)</button>
        <button class="mult-btn" onclick="setMult(5, 16, this)">x5 (16%)</button>
      </div>
      <button class="btn" style="width:100%" onclick="runUpgrade()">Улучшить</button>
      <div class="result-log" id="upg-log">Выбери предмет и испытай удачу</div>
    </div>
  </div>

  <!-- БАТЛЫ -->
  <div id="tab-battle" class="section">
    <h2>⚔️ Батл 1 на 1</h2>
    <div class="panel">
      <p style="font-size:13px; color:var(--muted); margin-bottom:10px;">
        Поставь персонажа против соперника. Победитель забирает оба предмета!
      </p>
      <select id="battle-select"></select>
      <button class="btn btn-danger" style="width:100%" onclick="runBattle()">В бой!</button>
      <div class="result-log" id="battle-log">Ожидание боя...</div>
    </div>
  </div>

  <!-- ПОПОЛНЕНИЕ -->
  <div id="tab-shop" class="section">
    <h2>💳 Пополнение баланса</h2>

    <div class="x2-banner" id="x2-banner">
      <span>🔥 Первое пополнение — X2 МОНЕТ!</span>
      <span id="x2-status" style="background:#fff; color:#000; padding:2px 8px; border-radius:8px;">АКТИВНО</span>
    </div>

    <div class="mult-row">
      <button class="mult-btn selected" id="pay-stars-btn" onclick="setPayMethod('stars')">⭐️ Telegram Stars</button>
      <button class="mult-btn" id="pay-ton-btn" onclick="setPayMethod('ton')">💎 TON Кошелёк</button>
    </div>

    <div class="packs-grid" id="shop-grid"></div>

    <div class="panel">
      <div style="font-weight:700; font-size:14px; margin-bottom:4px;">✍️ Своя сумма</div>
      <div style="font-size:12px; color:var(--muted);" id="custom-rate-hint">Курс: 1 ⭐️ = 20 🪙</div>
      <input type="number" id="custom-amount" placeholder="Введите количество..." min="1" oninput="updateCustomCalc()">
      <button class="btn btn-star" id="custom-pay-btn" style="width:100%" onclick="buyCustom()">Пополнить</button>
    </div>

    <div class="panel">
      <div style="font-weight:700; font-size:14px; margin-bottom:8px;">🎟 Промокод</div>
      <div class="promo-row">
        <input type="text" id="promo-input" placeholder="Например: BRAIN2026">
        <button class="btn" onclick="applyPromo()">Ввести</button>
      </div>
