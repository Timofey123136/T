# T
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Кот с пулеметом против рыб</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial', sans-serif;
        }
        
        body {
            background: linear-gradient(to bottom, #1a2980, #26d0ce);
            color: #fff;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
            overflow-x: hidden;
        }
        
        header {
            text-align: center;
            margin-bottom: 20px;
            width: 100%;
            max-width: 800px;
        }
        
        h1 {
            font-size: 2.8rem;
            margin-bottom: 10px;
            text-shadow: 3px 3px 0 #ff6b6b;
            color: #ffde7d;
        }
        
        .subtitle {
            font-size: 1.2rem;
            margin-bottom: 20px;
            color: #c8e6c9;
        }
        
        .game-container {
            position: relative;
            width: 100%;
            max-width: 800px;
            margin-bottom: 20px;
        }
        
        #gameCanvas {
            background-color: #0c2461;
            border-radius: 10px;
            border: 5px solid #ff9f43;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            display: block;
            margin: 0 auto;
        }
        
        .stats {
            display: flex;
            justify-content: space-between;
            width: 100%;
            max-width: 800px;
            margin-bottom: 15px;
            background-color: rgba(0, 0, 0, 0.4);
            padding: 15px;
            border-radius: 10px;
            font-size: 1.3rem;
            border: 2px solid #ff9f43;
        }
        
        .stat {
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        
        .stat-value {
            font-weight: bold;
            font-size: 1.8rem;
            color: #ffde7d;
        }
        
        .controls {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 20px;
            flex-wrap: wrap;
            max-width: 800px;
            width: 100%;
        }
        
        button {
            padding: 12px 25px;
            font-size: 1.1rem;
            font-weight: bold;
            background-color: #ff9f43;
            color: #2c2c54;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s;
            min-width: 160px;
            box-shadow: 0 5px 0 #e67e22;
        }
        
        button:hover {
            background-color: #ffaf60;
            transform: translateY(-3px);
        }
        
        button:active {
            transform: translateY(2px);
            box-shadow: 0 2px 0 #e67e22;
        }
        
        #startBtn {
            background-color: #2ecc71;
            box-shadow: 0 5px 0 #27ae60;
        }
        
        #startBtn:hover {
            background-color: #3fe382;
        }
        
        .instructions {
            background-color: rgba(0, 0, 0, 0.4);
            padding: 20px;
            border-radius: 10px;
            max-width: 800px;
            width: 100%;
            margin-top: 20px;
            border: 2px solid #ff9f43;
        }
        
        .instructions h2 {
            color: #ffde7d;
            margin-bottom: 10px;
            text-align: center;
        }
        
        .instructions ul {
            list-style-type: none;
            padding-left: 10px;
        }
        
        .instructions li {
            margin-bottom: 8px;
            padding-left: 25px;
            position: relative;
        }
        
        .instructions li:before {
            content: "🐟";
            position: absolute;
            left: 0;
        }
        
        .instructions li:nth-child(2):before {
            content: "🐱";
        }
        
        .instructions li:nth-child(3):before {
            content: "🎯";
        }
        
        .game-over {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background-color: rgba(0, 0, 0, 0.85);
            padding: 40px;
            border-radius: 15px;
            text-align: center;
            display: none;
            z-index: 10;
            border: 5px solid #ff9f43;
            width: 90%;
            max-width: 500px;
        }
        
        .game-over h2 {
            color: #ff6b6b;
            font-size: 2.5rem;
            margin-bottom: 20px;
        }
        
        .game-over p {
            font-size: 1.5rem;
            margin-bottom: 25px;
            color: #ffde7d;
        }
        
        footer {
            margin-top: 30px;
            text-align: center;
            color: #c8e6c9;
            font-size: 0.9rem;
            width: 100%;
            max-width: 800px;
        }
        
        @media (max-width: 768px) {
            h1 {
                font-size: 2rem;
            }
            
            .stats {
                font-size: 1rem;
            }
            
            .stat-value {
                font-size: 1.4rem;
            }
            
            button {
                min-width: 140px;
                padding: 10px 20px;
            }
            
            #gameCanvas {
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>КОТ С ПУЛЕМЕТОМ</h1>
        <div class="subtitle">Отстреливайся от нападающих рыб!</div>
    </header>
    
    <div class="stats">
        <div class="stat">
            <div>ЖИЗНИ</div>
            <div id="lives" class="stat-value">3</div>
        </div>
        <div class="stat">
            <div>СЧЕТ</div>
            <div id="score" class="stat-value">0</div>
        </div>
        <div class="stat">
            <div>УРОВЕНЬ</div>
            <div id="level" class="stat-value">1</div>
        </div>
        <div class="stat">
            <div>ПАТРОНЫ</div>
            <div id="ammo" class="stat-value">100</div>
        </div>
    </div>
    
    <div class="game-container">
        <canvas id="gameCanvas" width="800" height="500"></canvas>
        
        <div id="gameOverScreen" class="game-over">
            <h2>ИГРА ОКОНЧЕНА!</h2>
            <p>Ваш счет: <span id="finalScore">0</span></p>
            <button id="restartBtn">ИГРАТЬ СНОВА</button>
        </div>
    </div>
    
    <div class="controls">
        <button id="startBtn">СТАРТ ИГРЫ</button>
        <button id="pauseBtn">ПАУЗА</button>
        <button id="muteBtn">ВКЛ/ВЫКЛ ЗВУК</button>
    </div>
    
    <div class="instructions">
        <h2>Как играть:</h2>
        <ul>
            <li>Двигайте мышкой, чтобы наводить пулемет кота</li>
            <li>Нажимайте ЛКМ для стрельбы по рыбам</li>
            <li>Уклоняйтесь от рыб, если они добираются до кота</li>
            <li>Собирайте бонусы для пополнения патронов и жизней</li>
            <li>Каждые 500 очков повышается уровень сложности</li>
        </ul>
    </div>
    
    <footer>
        Игра создана с использованием HTML5 Canvas, CSS и JavaScript
    </footer>

    <script>
        // Элементы игры
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const startBtn = document.getElementById('startBtn');
        const pauseBtn = document.getElementById('pauseBtn');
        const restartBtn = document.getElementById('restartBtn');
        const muteBtn = document.getElementById('muteBtn');
        const gameOverScreen = document.getElementById('gameOverScreen');
        const livesElement = document.getElementById('lives');
        const scoreElement = document.getElementById('score');
        const levelElement = document.getElementById('level');
        const ammoElement = document.getElementById('ammo');
        const finalScoreElement = document.getElementById('finalScore');
        
        // Игровые переменные
        let gameRunning = false;
        let gamePaused = false;
        let muted = false;
        let score = 0;
        let lives = 3;
        let level = 1;
        let ammo = 100;
        let animationId;
        let lastTime = 0;
        
        // Звуковые эффекты
        const sounds = {
            shoot: new Audio('data:audio/wav;base64,UklGRigAAABXQVZFZm10IBIAAAABAAEAQB8AAEAfAAABAAgAZGF0YQ'),
            explosion: new Audio('data:audio/wav;base64,UklGRigAAABXQVZFZm10IBIAAAABAAEAQB8AAEAfAAABAAgAZGF0YQ'),
            bonus: new Audio('data:audio/wav;base64,UklGRigAAABXQVZFZm10IBIAAAABAAEAQB8AAEAfAAABAAgAZGF0YQ'),
            hit: new Audio('data:audio/wav;base64,UklGRigAAABXQVZFZm10IBIAAAABAAEAQB8AAEAfAAABAAgAZGF0YQ')
        };
        
        // Создаем простые звуки (в реальной игре здесь были бы настоящие звуковые файлы)
        function initSounds() {
            // Заглушка для звуков, так как мы не используем реальные файлы
            // В реальной игре здесь была бы загрузка звуковых файлов
        }
        
        // Игровые объекты
        const cat = {
            x: canvas.width / 2,
            y: canvas.height - 100,
            width: 100,
            height: 80,
            angle: 0,
            draw() {
                // Тело кота
                ctx.save();
                ctx.translate(this.x, this.y);
                ctx.rotate(this.angle);
                
                // Тело кота
                ctx.fillStyle = '#FFA726';
                ctx.beginPath();
                ctx.ellipse(0, 0, this.width/2, this.height/2, 0, 0, Math.PI * 2);
                ctx.fill();
                
                // Уши кота
                ctx.fillStyle = '#FFA726';
                ctx.beginPath();
                ctx.moveTo(-25, -35);
                ctx.lineTo(-40, -60);
                ctx.lineTo(-10, -45);
                ctx.fill();
                
                ctx.beginPath();
                ctx.moveTo(25, -35);
                ctx.lineTo(40, -60);
                ctx.lineTo(10, -45);
                ctx.fill();
                
                // Глаза кота
                ctx.fillStyle = '#1E88E5';
                ctx.beginPath();
                ctx.arc(-20, -10, 8, 0, Math.PI * 2);
                ctx.fill();
                
                ctx.beginPath();
                ctx.arc(20, -10, 8, 0, Math.PI * 2);
                ctx.fill();
                
                // Зрачки
                ctx.fillStyle = '#000';
                ctx.beginPath();
                ctx.arc(-20, -10, 3, 0, Math.PI * 2);
                ctx.fill();
                
                ctx.beginPath();
                ctx.arc(20, -10, 3, 0, Math.PI * 2);
                ctx.fill();
                
                // Нос
                ctx.fillStyle = '#E91E63';
                ctx.beginPath();
                ctx.arc(0, 5, 5, 0, Math.PI * 2);
                ctx.fill();
                
                // Усы
                ctx.strokeStyle = '#FFF';
                ctx.lineWidth = 2;
                
                // Левые усы
                ctx.beginPath();
                ctx.moveTo(-5, 5);
                ctx.lineTo(-35, 0);
                ctx.stroke();
                
                ctx.beginPath();
                ctx.moveTo(-5, 10);
                ctx.lineTo(-35, 10);
                ctx.stroke();
                
                ctx.beginPath();
                ctx.moveTo(-5, 15);
                ctx.lineTo(-35, 20);
                ctx.stroke();
                
                // Правые усы
                ctx.beginPath();
                ctx.moveTo(5, 5);
                ctx.lineTo(35, 0);
                ctx.stroke();
                
                ctx.beginPath();
                ctx.moveTo(5, 10);
                ctx.lineTo(35, 10);
                ctx.stroke();
                
                ctx.beginPath();
                ctx.moveTo(5, 15);
                ctx.lineTo(35, 20);
                ctx.stroke();
                
                // Пулемет
                ctx.fillStyle = '#795548';
                ctx.fillRect(0, 10, 60, 15);
                ctx.fillRect(50, 5, 10, 25);
                
                ctx.restore();
            },
            update(mouseX, mouseY) {
                // Обновляем угол поворота кота в сторону мыши
                const dx = mouseX - this.x;
                const dy = mouseY - this.y;
                this.angle = Math.atan2(dy, dx);
            }
        };
        
        // Массивы для пуль, рыб и бонусов
        let bullets = [];
        let fish = [];
        let bonuses = [];
        let explosions = [];
        
        // Класс пули
        class Bullet {
            constructor(x, y, angle) {
                this.x = x;
                this.y = y;
                this.speed = 12;
                this.radius = 5;
                this.dx = Math.cos(angle) * this.speed;
                this.dy = Math.sin(angle) * this.speed;
                this.color = '#FFEB3B';
            }
            
            update() {
                this.x += this.dx;
                this.y += this.dy;
            }
            
            draw() {
                ctx.fillStyle = this.color;
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2);
                ctx.fill();
                
                // Эффект пламени от выстрела
                ctx.fillStyle = '#FF9800';
                ctx.beginPath();
                ctx.arc(this.x - this.dx/2, this.y - this.dy/2, this.radius * 0.7, 0, Math.PI * 2);
                ctx.fill();
            }
            
            isOutOfBounds() {
                return this.x < 0 || this.x > canvas.width || this.y < 0 || this.y > canvas.height;
            }
        }
        
        // Класс рыбы
        class Fish {
            constructor() {
                this.radius = 20 + Math.random() * 15;
                this.speed = 1 + Math.random() * 2 + level * 0.2;
                
                // Рыба появляется с одной из сторон экрана
                if (Math.random() > 0.5) {
                    this.x = Math.random() > 0.5 ? -this.radius : canvas.width + this.radius;
                    this.y = Math.random() * canvas.height;
                } else {
                    this.x = Math.random() * canvas.width;
                    this.y = -this.radius;
                }
                
                // Направление движения к коту
                const dx = cat.x - this.x;
                const dy = cat.y - this.y;
                const distance = Math.sqrt(dx * dx + dy * dy);
                this.dx = dx / distance * this.speed;
                this.dy = dy / distance * this.speed;
                
                // Цвет рыбы
                this.color = `hsl(${Math.random() * 60 + 180}, 80%, 50%)`;
                
                // Анимация плавников
                this.finAngle = 0;
                this.finSpeed = 0.1 + Math.random() * 0.1;
            }
            
            update() {
                this.x += this.dx;
                this.y += this.dy;
                
                // Анимация плавников
                this.finAngle += this.finSpeed;
            }
            
            draw() {
                ctx.save();
                ctx.translate(this.x, this.y);
                
                // Тело рыбы
                ctx.fillStyle = this.color;
                ctx.beginPath();
                ctx.ellipse(0, 0, this.radius, this.radius/1.5, 0, 0, Math.PI * 2);
                ctx.fill();
                
                // Хвост
                ctx.fillStyle = this.color;
                ctx.beginPath();
                ctx.moveTo(-this.radius, 0);
                ctx.lineTo(-this.radius - 15, -this.radius/2);
                ctx.lineTo(-this.radius - 15, this.radius/2);
                ctx.closePath();
                ctx.fill();
                
                // Плавник
                ctx.fillStyle = `hsl(${Math.random() * 60 + 180}, 90%, 60%)`;
                ctx.beginPath();
                ctx.ellipse(0, -this.radius/1.5, this.radius/2, this.radius/4, Math.sin(this.finAngle) * 0.5, 0, Math.PI * 2);
                ctx.fill();
                
                // Глаз
                ctx.fillStyle = '#000';
                ctx.beginPath();
                ctx.arc(this.radius/2, -this.radius/4, 3, 0, Math.PI * 2);
                ctx.fill();
                
                ctx.restore();
            }
            
            isOutOfBounds() {
                return this.x < -50 || this.x > canvas.width + 50 || this.y < -50 || this.y > canvas.height + 50;
            }
        }
        
        // Класс бонуса
        class Bonus {
            constructor(x, y) {
                this.x = x;
                this.y = y;
                this.radius = 15;
                this.type = Math.floor(Math.random() * 3); // 0 - патроны, 1 - жизни, 2 - очки
                this.colors = ['#4CAF50', '#F44336', '#FFC107'];
                this.symbols = ['🔋', '❤️', '⭐'];
                this.speed = 2;
                this.dy = this.speed;
            }
            
            update() {
                this.y += this.dy;
            }
            
            draw() {
                ctx.save();
                ctx.translate(this.x, this.y);
                
                // Внешний круг
                ctx.fillStyle = this.colors[this.type];
                ctx.beginPath();
                ctx.arc(0, 0, this.radius, 0, Math.PI * 2);
                ctx.fill();
                
                // Внутренний круг
                ctx.fillStyle = '#FFF';
                ctx.beginPath();
                ctx.arc(0, 0, this.radius * 0.7, 0, Math.PI * 2);
                ctx.fill();
                
                // Символ бонуса
                ctx.font = `${this.radius * 1.2}px Arial`;
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillStyle = this.colors[this.type];
                ctx.fillText(this.symbols[this.type], 0, 0);
                
                ctx.restore();
            }
            
            isOutOfBounds() {
                return this.y > canvas.height + this.radius;
            }
        }
        
        // Класс взрыва
        class Explosion {
            constructor(x, y) {
                this.x = x;
                this.y = y;
                this.radius = 5;
                this.maxRadius = 30;
                this.growthSpeed = 2;
                this.alpha = 1;
                this.fadeSpeed = 0.05;
            }
            
            update() {
                this.radius += this.growthSpeed;
                this.alpha -= this.fadeSpeed;
                
                return this.alpha > 0;
            }
            
            draw() {
                ctx.save();
                ctx.globalAlpha = this.alpha;
                
                // Взрыв
                ctx.fillStyle = '#FF9800';
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2);
                ctx.fill();
                
                // Внутренний взрыв
                ctx.fillStyle = '#FFEB3B';
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.radius * 0.7, 0, Math.PI * 2);
                ctx.fill();
                
                ctx.restore();
            }
        }
        
        // Инициализация игры
        function initGame() {
            score = 0;
            lives = 3;
            level = 1;
            ammo = 100;
            
            bullets = [];
            fish = [];
            bonuses = [];
            explosions = [];
            
            updateUI();
            gameOverScreen.style.display = 'none';
        }
        
        // Обновление интерфейса
        function updateUI() {
            livesElement.textContent = lives;
            scoreElement.textContent = score;
            levelElement.textContent = level;
            ammoElement.textContent = ammo;
        }
        
        // Обработка выстрела
        function shoot(mouseX, mouseY) {
            if (ammo <= 0 || !gameRunning || gamePaused) return;
            
            // Создание пули
            const angle = Math.atan2(mouseY - cat.y, mouseX - cat.x);
            bullets.push(new Bullet(cat.x, cat.y, angle));
            
            // Расход патронов
            ammo--;
            updateUI();
            
            // Звук выстрела
            if (!muted) {
                playSound('shoot');
            }
        }
        
        // Воспроизведение звука
        function playSound(soundName) {
            if (sounds[soundName]) {
                sounds[soundName].currentTime = 0;
                sounds[soundName].play().catch(e => console.log("Звук не может быть воспроизведен:", e));
            }
        }
        
        // Создание рыб
        function spawnFish() {
            // Количество рыб зависит от уровня
            const maxFish = 5 + level * 2;
            
            if (fish.length < maxFish && Math.random() < 0.05) {
                fish.push(new Fish());
            }
        }
        
        // Создание бонусов
        function spawnBonus(x, y) {
            if (Math.random() < 0.3) { // 30% шанс появления бонуса
                bonuses.push(new Bonus(x, y));
            }
        }
        
        // Проверка столкновений
        function checkCollisions() {
            // Проверка столкновений пуль с рыбами
            for (let i = bullets.length - 1; i >= 0; i--) {
                for (let j = fish.length - 1; j >= 0; j--) {
                    const dx = bullets[i].x - fish[j].x;
                    const dy = bullets[i].y - fish[j].y;
                    const distance = Math.sqrt(dx * dx + dy * dy);
                    
                    if (distance < bullets[i].radius + fish[j].radius) {
                        // Уничтожение рыбы
                        explosions.push(new Explosion(fish[j].x, fish[j].y));
                        spawnBonus(fish[j].x, fish[j].y);
                        fish.splice(j, 1);
                        bullets.splice(i, 1);
                        
                        // Увеличение счета
                        score += 10 * level;
                        
                        // Проверка уровня
                        if (score >= level * 500) {
                            level++;
                        }
                        
                        updateUI();
                        
                        // Звук взрыва
                        if (!muted) {
                            playSound('explosion');
                        }
                        
                        break;
                    }
                }
            }
            
            // Проверка столкновений кота с рыбами
            for (let i = fish.length - 1; i >= 0; i--) {
                const dx = cat.x - fish[i].x;
                const dy = cat.y - fish[i].y;
                const distance = Math.sqrt(dx * dx + dy * dy);
                
                if (distance < cat.width/2 + fish[i].radius) {
                    // Кот получает урон
                    explosions.push(new Explosion(fish[i].x, fish[i].y));
                    fish.splice(i, 1);
                    lives--;
                    updateUI();
                    
                    // Звук попадания
                    if (!muted) {
                        playSound('hit');
                    }
                    
                    // Проверка конца игры
                    if (lives <= 0) {
                        endGame();
                    }
                }
            }
            
            // Проверка столкновений кота с бонусами
            for (let i = bonuses.length - 1; i >= 0; i--) {
                const dx = cat.x - bonuses[i].x;
                const dy = cat.y - bonuses[i].y;
                const distance = Math.sqrt(dx * dx + dy * dy);
                
                if (distance < cat.width/2 + bonuses[i].radius) {
                    // Активация бонуса
                    const bonus = bonuses[i];
                    
                    switch(bonus.type) {
                        case 0: // Патроны
                            ammo += 30;
                            break;
                        case 1: // Жизни
                            lives = Math.min(lives + 1, 5);
                            break;
                        case 2: // Очки
                            score += 100;
                            break;
                    }
                    
                    bonuses.splice(i, 1);
                    updateUI();
                    
                    // Звук бонуса
                    if (!muted) {
                        playSound('bonus');
                    }
                }
            }
        }
        
        // Обновление игры
        function updateGame() {
            // Удаление вышедших за границы пуль
            bullets = bullets.filter(bullet => !bullet.isOutOfBounds());
            
            // Удаление вышедших за границы рыб
            fish = fish.filter(fish => !fish.isOutOfBounds());
            
            // Удаление вышедших за границы бонусов
            bonuses = bonuses.filter(bonus => !bonus.isOutOfBounds());
            
            // Обновление взрывов
            explosions = explosions.filter(explosion => explosion.update());
            
            // Обновление пуль
            bullets.forEach(bullet => bullet.update());
            
            // Обновление рыб
            fish.forEach(fish => fish.update());
            
            // Обновление бонусов
            bonuses.forEach(bonus => bonus.update());
            
            // Создание новых рыб
            spawnFish();
            
            // Проверка столкновений
            checkCollisions();
        }
        
        // Отрисовка игры
        function drawGame() {
            // Очистка холста
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            // Фон с водными волнами
            drawBackground();
            
            // Отрисовка бонусов
            bonuses.forEach(bonus => bonus.draw());
            
            // Отрисовка взрывов
            explosions.forEach(explosion => explosion.draw());
            
            // Отрисовка пуль
            bullets.forEach(bullet => bullet.draw());
            
            // Отрисовка рыб
            fish.forEach(fish => fish.draw());
            
            // Отрисовка кота
            cat.draw();
            
            // Отрисовка информации о паузе
            if (gamePaused) {
                ctx.fillStyle = 'rgba(0, 0, 0, 0.7)';
                ctx.fillRect(0, 0, canvas.width, canvas.height);
                
                ctx.font = '60px Arial';
                ctx.fillStyle = '#FF9800';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillText('ПАУЗА', canvas.width / 2, canvas.height / 2);
            }
        }
        
        // Отрисовка фона
        function drawBackground() {
            // Градиентное небо
            const gradient = ctx.createLinearGradient(0, 0, 0, canvas.height);
            gradient.addColorStop(0, '#1a2980');
            gradient.addColorStop(1, '#26d0ce');
            ctx.fillStyle = gradient;
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            // Волны
            ctx.strokeStyle = 'rgba(255, 255, 255, 0.1)';
            ctx.lineWidth = 2;
            
            for (let i = 0; i < 5; i++) {
                ctx.beginPath();
                const y = canvas.height - 50 + i * 15;
                for (let x = 0; x < canvas.width; x += 10) {
                    const waveHeight = Math.sin(x * 0.02 + Date.now() * 0.001 + i) * 5;
                    ctx.lineTo(x, y + waveHeight);
                }
                ctx.stroke();
            }
            
            // Пузыри
            ctx.fillStyle = 'rgba(255, 255, 255, 0.2)';
            for (let i = 0; i < 10; i++) {
                const x = (Date.now() * 0.05 + i * 100) % canvas.width;
                const y = (canvas.height - 100 + Math.sin(Date.now() * 0.001 + i) * 20) % canvas.height;
                const radius = 2 + Math.sin(Date.now() * 0.001 + i) * 2;
                
                ctx.beginPath();
                ctx.arc(x, y, radius, 0, Math.PI * 2);
                ctx.fill();
            }
        }
        
        // Основной игровой цикл
        function gameLoop(timestamp) {
            if (!gameRunning) return;
            
            const deltaTime = timestamp - lastTime;
            lastTime = timestamp;
            
            if (!gamePaused) {
                updateGame();
            }
            
            drawGame();
            
            animationId = requestAnimationFrame(gameLoop);
        }
        
        // Завершение игры
        function endGame() {
            gameRunning = false;
            finalScoreElement.textContent = score;
            gameOverScreen.style.display = 'block';
            cancelAnimationFrame(animationId);
        }
        
        // Обработчики событий
        canvas.addEventListener('mousemove', (e) => {
            const rect = canvas.getBoundingClientRect();
            const mouseX = e.clientX - rect.left;
            const mouseY = e.clientY - rect.top;
            
            cat.update(mouseX, mouseY);
        });
        
        canvas.addEventListener('click', (e) => {
            if (!gameRunning || gamePaused) return;
            
            const rect = canvas.getBoundingClientRect();
            const mouseX = e.clientX - rect.left;
            const mouseY = e.clientY - rect.top;
            
            shoot(mouseX, mouseY);
        });
        
        startBtn.addEventListener('click', () => {
            if (!gameRunning) {
                initGame();
                gameRunning = true;
                gamePaused = false;
                lastTime = performance.now();
                animationId = requestAnimationFrame(gameLoop);
                startBtn.textContent = 'РЕСТАРТ';
            } else {
                initGame();
            }
        });
        
        pauseBtn.addEventListener('click', () => {
            if (!gameRunning) return;
            
            gamePaused = !gamePaused;
            pauseBtn.textContent = gamePaused ? 'ПРОДОЛЖИТЬ' : 'ПАУЗА';
        });
        
        restartBtn.addEventListener('click', () => {
            initGame();
            gameRunning = true;
            gamePaused = false;
            gameOverScreen.style.display = 'none';
            lastTime = performance.now();
            animationId = requestAnimationFrame(gameLoop);
            startBtn.textContent = 'РЕСТАРТ';
            pauseBtn.textContent = 'ПАУЗА';
        });
        
        muteBtn.addEventListener('click', () => {
            muted = !muted;
            muteBtn.textContent = muted ? 'ВКЛ ЗВУК' : 'ВЫКЛ ЗВУК';
        });
        
        // Запуск игры при загрузке страницы
        window.addEventListener('load', () => {
            initSounds();
            cat.draw();
        });
    </script>
</body>
</html>
