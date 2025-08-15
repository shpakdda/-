// Список бойцов (можно менять)
let fighters = [
  {
    name: "Эйнштейн",
    img: "https://upload.wikimedia.org/wikipedia/commons/thumb/3/3e/Einstein_1921_by_F_Schmutzer.jpg/440px-Einstein_1921_by_F_Schmutzer.jpg"
  },
  {
    name: "Тесла",
    img: "https://upload.wikimedia.org/wikipedia/commons/c/c5/Nikola_Tesla%2C_Bathtub_%2C_1899.jpg"
  },
  {
    name: "Майкл Джексон",
    img: "https://upload.wikimedia.org/wikipedia/commons/6/6d/Michael_Jackson_in_1988.jpg"
  },
  {
    name: "Наполеон",
    img: "https://upload.wikimedia.org/wikipedia/commons/e/ec/Napoleon_1813.jpg"
  },
  {
    name: "Чаплин",
    img: "https://upload.wikimedia.org/wikipedia/commons/4/42/Charlie_Chaplin_1918-crop.jpg"
  },
  {
    name: "Мария Кюри",
    img: "https://upload.wikimedia.org/wikipedia/commons/c/c8/Marie_Curie_c._1920s.jpg"
  }
];
let fighter1, fighter2;
let playerBet = -1;
// Инициализация Firebase
const firebaseConfig = {
  // Вставь свои данные
  apiKey: "AIzaSy...",
  authDomain: "...",
  databaseURL: "https://celeb-fight-arena-default-rtdb.europe-west1.firebasedatabase.app/",
  projectId: "celeb-fight-arena",
  storageBucket: "celeb-fight-arena.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:..."
};

firebase.initializeApp(firebaseConfig);
const db = firebase.database();

// Синхронизация бойцов
function syncFighters() {
  db.ref('fighters').set(fighters);
}

function loadFightersFromFirebase() {
  db.ref('fighters').on('value', (snapshot) => {
    const data = snapshot.val();
    if (data) {
      fighters = data;
      updateFighterList(); // Обновляем админ-панель
    }
  });
}

// Вызови при старте
loadFightersFromFirebase();
// Инициализация
function init() {
  updateFighterList();
}
init();

// Начать бой
function startFight() {
  document.getElementById("menu").style.display = "none";
  document.getElementById("bet").style.display = "block";

  // Выбираем двух случайных бойцов
  const indices = getRandomFighters();
  fighter1 = fighters[indices[0]];
  fighter2 = fighters[indices[1]];

  document.getElementById("fighters").textContent = `${fighter1} vs ${fighter2}`;
  document.getElementById("btn1").textContent = fighter1;
  document.getElementById("btn2").textContent = fighter2;
}

// Случайный выбор двух разных бойцов
function getRandomFighters() {
  const i1 = Math.floor(Math.random() * fighters.length);
  let i2 = Math.floor(Math.random() * fighters.length);
  while (i2 === i1) i2 = Math.floor(Math.random() * fighters.length);
  return [i1, i2];
}

// Ставка
function placeBet(index) {
  playerBet = index;
  document.getElementById("bet").style.display = "none";
  document.getElementById("arena").style.display = "block";
// Отправка ставки
function placeBet(index) {
  playerBet = index;
  const playerName = prompt("Введите ваше имя:") || "Аноним";

  // Отправляем ставку в Firebase
  db.ref('bets').push({
    player: playerName,
    bet: index,
    fighter: index === 0 ? fighter1.name : fighter2.name,
    timestamp: Date.now()
  });

  document.getElementById("bet").style.display = "none";
  document.getElementById("arena").style.display = "block";

  // Анимация
  setTimeout(() => {
    document.getElementById("fighter1").classList.add("active");
    setTimeout(() => {
      document.getElementById("fighter2").classList.add("active");
    }, 500);
  }, 100);

  // Показываем чужие ставки
  showLiveBets();
}

// Показ ставок в реальном времени
function showLiveBets() {
  const resultDiv = document.getElementById("result");
  resultDiv.innerHTML = "<strong>Ставки игроков:</strong><br>";
  resultDiv.style.color = "white";

  db.ref('bets').orderByChild('timestamp').limitToLast(10).on('value', (snapshot) => {
    const bets = snapshot.val();
    resultDiv.innerHTML = "<strong>Ставки игроков:</strong><br>";
    for (let key in bets) {
      const b = bets[key];
      resultDiv.innerHTML += `${b.player} → ${b.fighter}<br>`;
    }
  });
}
  // Отображаем бойцов
  document.getElementById("fighter1").innerHTML = 
  `<img src="${fighter1.img}" alt="${fighter1.name}" class="fighter-img">`;
document.getElementById("fighter2").innerHTML = 
  `<img src="${fighter2.img}" alt="${fighter2.name}" class="fighter-img">`;
  // Через 2 секунды — результат
  setTimeout(calculateResult, 2000);
}
// После выбора ставки — анимация
setTimeout(() => {
  document.getElementById("fighter1").classList.add("active");
  setTimeout(() => {
    document.getElementById("fighter2").classList.add("active");
  }, 500);
}, 100);
// Рандомный результат боя
function calculateResult() {
  const winner = Math.random() < 0.5 ? 0 : 1;
  const winnerName = winner === 0 ? fighter1 : fighter2;
  const resultText = `Победил: ${winnerName}!`;

  if (playerBet === winner) {
    document.getElementById("result").textContent = resultText + " Вы выиграли!";
    document.getElementById("result").style.color = "gold";
  } else {
    document.getElementById("result").textContent = resultText + " Вы проиграли.";
    document.getElementById("result").style.color = "red";
  }
}

// Админ-панель
function openAdmin() {
  document.getElementById("menu").style.display = "none";
  document.getElementById("admin").style.display = "block";
  updateFighterList();
}

function closeAdmin() {
  document.getElementById("admin").style.display = "none";
  document.getElementById("menu").style.display = "block";
}

function addFighter() {
db.ref('fighters').set(fighters);
  const input = document.getElementById("newFighter");
  const name = input.value.trim();
  if (name && !fighters.includes(name)) {
    fighters.push(name);
    input.value = "";
    updateFighterList();
  }
}

function updateFighterList() {
  const list = document.getElementById("fighterList");
  list.innerHTML = "";
  fighters.forEach((f, i) => {
    const li = document.createElement("li");
    li.textContent = f;
    li.style.display = "inline-block";
    li.style.margin = "5px";
    li.style.padding = "5px 10px";
    li.style.background = "#333";
    li.style.borderRadius = "5px";
    li.innerHTML += ` <span style="color:red; cursor:pointer;" onclick="removeFighter(${i})">✕</span>`;
    list.appendChild(li);
  });
}

function removeFighter(index) {
 db.ref('fighters').set(fighters); 
if (fighters.length > 2) {
    fighters.splice(index, 1);
    updateFighterList();
  } else {
    alert("Должно быть минимум 2 бойца!");
  }
}

// Новый бой
function reset() {
  document.getElementById("fighter1").classList.remove("active");
  document.getElementById("fighter2").classList.remove("active");
  // ... остальное
}