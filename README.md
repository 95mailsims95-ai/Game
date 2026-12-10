<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Апгрейдер</title>
<style>
  body { background: #12151c; color: #fff; font-family: sans-serif; margin: 0; padding: 12px; }
  .top { background: #1e2330; padding: 12px; border-radius: 10px; font-size: 18px; font-weight: bold; color: #4caf50; }
  .box { background: #1e2330; padding: 12px; border-radius: 10px; margin-top: 12px; text-align: center; }
  .slots { display: flex; justify-content: space-between; align-items: center; gap: 8px; margin: 10px 0; }
  .slot { flex: 1; background: #141821; padding: 12px 5px; border-radius: 8px; border: 1px dashed #3a445c; font-size: 13px; }
  .chance { font-size: 22px; font-weight: bold; color: #ff9800; margin: 10px 0; }
  button { background: #ff9800; color: #000; border: 0; padding: 10px 16px; border-radius: 8px; font-weight: bold; cursor: pointer; width: 100%; }
  .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 10px; }
  .card { background: #262d3d; padding: 10px; border-radius: 8px; text-align: center; font-size: 13px; }
  .btn-sm { background: #364156; color: #fff; padding: 6px; margin-top: 6px; font-size: 12px; }
</style>
</head>
<body>

<div class="top">Баланс: $<span id="bal">5.00</span></div>

<div class="box">
  <b>⚡ АПГРЕЙДЕР</b>
  <div class="slots">
    <div class="slot" id="mySlot">Выбери свой скин</div>
    <div>➡️</div>
    <div class="slot" id="targetSlot">Выбери цель</div>
  </div>
  <div class="chance" id="chanceText">Шанс: 0%</div>
  <button onclick="runUpgrade()">УЛУЧШИТЬ</button>
</div>

<div class="box">
  <b>🎒 Мой инвентарь</b>
  <div class="grid" id="invList"></div>
</div>

<div class="box">
  <b>🛒 Магазин / Выбор цели</b>
  <div class="grid" id="shopList"></div>
</div>

<script>
const ITEMS = [
  { id: 0, name: '🔫 G22 Nest', price: 1.50 },
  { id: 1, name: '🔫 Deagle Dragon', price: 4.50 },
  { id: 2, name: '🔥 AKR Necro', price: 15.00 },
  { id: 3, name: '🎯 AWM Sport', price: 35.00 },
  { id: 4, name: '🔪 M9 Bayonet', price: 75.00 },
  { id: 5, name: '🗡️ Karambit Gold', price: 140.00 }
];

let state = JSON.parse(localStorage.getItem('upg_save')) || { bal: 5.00, inv: [0] };
let myIndex = null;
let targetId = null;

function save() {
  localStorage.setItem('upg_save', JSON.stringify(state));
  render();
}

function buy(id) {
  let item = ITEMS[id];
  if (state.bal < item.price) return alert('Не хватает денег!');
  state.bal = +(state.bal - item.price).toFixed(2);
  state.inv.push(id);
  save();
}

function getChance() {
  if (myIndex === null || targetId === null) return 0;
  let p1 = ITEMS[state.inv[myIndex]].price;
  let p2 = ITEMS[targetId].price;
  if (p2 <= p1) return 0;
  return Math.min(80, Math.max(5, ((p1 / p2) * 85).toFixed(1)));
}

function runUpgrade() {
  let chance = parseFloat(getChance());
  if (chance <= 0) return alert('Выбери свой скин и более дорогую цель!');
  state.inv.splice(myIndex, 1);
  myIndex = null;
  if (Math.random() * 100 <= chance) {
    state.inv.push(targetId);
    alert('✅ Успешно! Получен новый скин!');
  } else {
    alert('❌ Неудача! Скин сгорел.');
  }
  save();
}

function render() {
  bal.innerText = state.bal.toFixed(2);
  mySlot.innerHTML = myIndex !== null ? `${ITEMS[state.inv[myIndex]].name}<br>$${ITEMS[state.inv[myIndex]].price}` : 'Выбери свой скин';
  targetSlot.innerHTML = targetId !== null ? `${ITEMS[targetId].name}<br>$${ITEMS[targetId].price}` : 'Выбери цель';
  chanceText.innerText = `Шанс: ${getChance()}%`;

  invList.innerHTML = state.inv.length ? state.inv.map((id, idx) => `
    <div class="card">
      ${ITEMS[id].name}<br><b>$${ITEMS[id].price}</b>
      <button class="btn-sm" onclick="myIndex=${idx};render()">В слот</button>
    </div>
  `).join('') : '<div style="grid-column:1/3;color:#888">Пусто. Купи скин ниже</div>';

  shopList.innerHTML = ITEMS.map(item => `
    <div class="card">
      ${item.name}<br><b>$${item.price}</b>
      <button class="btn-sm" onclick="targetId=${item.id};render()">Как цель</button>
      <button class="btn-sm" style="background:#2e7d32" onclick="buy(${item.id})">Купить</button>
    </div>
  `).join('');
}

render();
</script>
</body>
</html>
