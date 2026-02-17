<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GameMaster Mini App</title>
    <script src="https://telegram.org/js/telegram-web-app.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
        }
        
        body {
            background: var(--tg-theme-bg-color, #1a1a2e);
            color: var(--tg-theme-text-color, #fff);
            min-height: 100vh;
            padding: 16px;
        }
        
        .container {
            max-width: 600px;
            margin: 0 auto;
        }
        
        .header {
            text-align: center;
            margin-bottom: 24px;
            padding: 16px;
            background: var(--tg-theme-secondary-bg-color, #16213e);
            border-radius: 16px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }
        
        .header h1 {
            font-size: 28px;
            margin-bottom: 8px;
            color: var(--tg-theme-button-color, #0f3460);
        }
        
        .stats-card {
            display: flex;
            justify-content: space-around;
            margin: 20px 0;
            padding: 16px;
            background: var(--tg-theme-secondary-bg-color, #16213e);
            border-radius: 16px;
        }
        
        .stat-item {
            text-align: center;
        }
        
        .stat-value {
            font-size: 24px;
            font-weight: bold;
            color: var(--tg-theme-button-color, #0f3460);
        }
        
        .stat-label {
            font-size: 14px;
            opacity: 0.8;
            margin-top: 4px;
        }
        
        .games-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 16px;
            margin: 24px 0;
        }
        
        .game-card {
            background: var(--tg-theme-secondary-bg-color, #16213e);
            border-radius: 16px;
            padding: 20px;
            text-align: center;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
            border: 2px solid transparent;
        }
        
        .game-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 8px 12px rgba(0, 0, 0, 0.2);
            border-color: var(--tg-theme-button-color, #0f3460);
        }
        
        .game-emoji {
            font-size: 48px;
            margin-bottom: 12px;
        }
        
        .game-title {
            font-size: 20px;
            font-weight: bold;
            margin-bottom: 8px;
            color: var(--tg-theme-text-color, #fff);
        }
        
        .game-description {
            font-size: 14px;
            opacity: 0.8;
            margin-bottom: 16px;
        }
        
        .play-button {
            background: var(--tg-theme-button-color, #0f3460);
            color: var(--tg-theme-button-text-color, #fff);
            border: none;
            padding: 12px 24px;
            border-radius: 12px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
            transition: opacity 0.2s;
        }
        
        .play-button:hover {
            opacity: 0.9;
        }
        
        .game-area {
            background: var(--tg-theme-secondary-bg-color, #16213e);
            border-radius: 16px;
            padding: 24px;
            margin: 20px 0;
            text-align: center;
        }
        
        .game-title-large {
            font-size: 32px;
            margin-bottom: 20px;
            color: var(--tg-theme-button-color, #0f3460);
        }
        
        .dice-container {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin: 30px 0;
            flex-wrap: wrap;
        }
        
        .dice {
            width: 100px;
            height: 100px;
            background: white;
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 48px;
            color: #333;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
        }
        
        .rps-buttons {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin: 30px 0;
            flex-wrap: wrap;
        }
        
        .rps-button {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            background: var(--tg-theme-button-color, #0f3460);
            border: none;
            font-size: 40px;
            cursor: pointer;
            transition: transform 0.2s;
            color: white;
        }
        
        .rps-button:hover {
            transform: scale(1.1);
        }
        
        .guess-input {
            width: 200px;
            padding: 15px;
            font-size: 24px;
            text-align: center;
            border: 2px solid var(--tg-theme-button-color, #0f3460);
            border-radius: 12px;
            margin: 20px 0;
            background: var(--tg-theme-bg-color, #1a1a2e);
            color: var(--tg-theme-text-color, #fff);
        }
        
        .result-message {
            font-size: 24px;
            margin: 20px 0;
            padding: 20px;
            border-radius: 12px;
            background: rgba(15, 52, 96, 0.3);
        }
        
        .back-button {
            background: transparent;
            border: 2px solid var(--tg-theme-button-color, #0f3460);
            color: var(--tg-theme-text-color, #fff);
            padding: 12px 24px;
            border-radius: 12px;
            font-size: 16px;
            cursor: pointer;
            margin-top: 20px;
            width: 100%;
        }
        
        .leaderboard {
            margin-top: 30px;
        }
        
        .leaderboard-item {
            display: flex;
            align-items: center;
            padding: 12px;
            margin: 8px 0;
            background: rgba(15, 52, 96, 0.3);
            border-radius: 12px;
        }
        
        .leaderboard-rank {
            width: 40px;
            font-size: 20px;
            font-weight: bold;
        }
        
        .leaderboard-name {
            flex: 1;
            font-size: 16px;
        }
        
        .leaderboard-score {
            font-size: 18px;
            font-weight: bold;
            color: var(--tg-theme-button-color, #0f3460);
        }
        
        .hidden {
            display: none;
        }
    </style>
</head>
<body>
    <div class="container" id="app">
        <!-- Главное меню -->
        <div id="mainMenu">
            <div class="header">
                <h1>🎮 GameMaster</h1>
                <p>Выбери игру и побеждай!</p>
            </div>
            
            <div class="stats-card" id="statsCard">
                <div class="stat-item">
                    <div class="stat-value" id="totalGames">0</div>
                    <div class="stat-label">Игр</div>
                </div>
                <div class="stat-item">
                    <div class="stat-value" id="totalWins">0</div>
                    <div class="stat-label">Побед</div>
                </div>
                <div class="stat-item">
                    <div class="stat-value" id="winRate">0%</div>
                    <div class="stat-label">Винрейт</div>
                </div>
            </div>
            
            <div class="games-grid">
                <div class="game-card" onclick="showGame('guess')">
                    <div class="game-emoji">🎯</div>
                    <div class="game-title">Угадай число</div>
                    <div class="game-description">Угадай число от 1 до 100</div>
                </div>
                
                <div class="game-card" onclick="showGame('rps')">
                    <div class="game-emoji">✂️</div>
                    <div class="game-title">Камень-ножницы-бумага</div>
                    <div class="game-description">Классическая игра</div>
                </div>
                
                <div class="game-card" onclick="showGame('dice')">
                    <div class="game-emoji">🎲</div>
                    <div class="game-title">Кто больше</div>
                    <div class="game-description">Брось кости и победи!</div>
                </div>
            </div>
            
            <div class="leaderboard">
                <h2>🏆 Топ игроков</h2>
                <div id="leaderboard"></div>
            </div>
        </div>
        
        <!-- Игра Угадай число -->
        <div id="guessGame" class="hidden">
            <div class="game-area">
                <div class="game-title-large">🎯 Угадай число</div>
                <div class="result-message" id="guessMessage">Я загадал число от 1 до 100</div>
                <input type="number" id="guessInput" class="guess-input" min="1" max="100" placeholder="Ваш ответ">
                <button class="play-button" onclick="makeGuess()">Проверить</button>
                <button class="back-button" onclick="showMainMenu()">← Назад</button>
            </div>
        </div>
        
        <!-- Игра Камень-ножницы-бумага -->
        <div id="rpsGame" class="hidden">
            <div class="game-area">
                <div class="game-title-large">✂️ Камень-ножницы-бумага</div>
                <div class="rps-buttons">
                    <button class="rps-button" onclick="playRPS('rock')">🪨</button>
                    <button class="rps-button" onclick="playRPS('scissors')">✂️</button>
                    <button class="rps-button" onclick="playRPS('paper')">📄</button>
                </div>
                <div class="result-message" id="rpsMessage">Сделай свой выбор!</div>
                <button class="back-button" onclick="showMainMenu()">← Назад</button>
            </div>
        </div>
        
        <!-- Игра Кто больше кинет кости -->
        <div id="diceGame" class="hidden">
            <div class="game-area">
                <div class="game-title-large">🎲 Кто больше</div>
                <div class="dice-container">
                    <div>
                        <div class="dice" id="userDice">?</div>
                        <div>Ты</div>
                    </div>
                    <div>
                        <div class="dice" id="botDice">?</div>
                        <div>Бот</div>
                    </div>
                </div>
                <div class="difficulty-buttons">
                    <button class="play-button" onclick="playDice('easy')" style="margin: 5px; width: auto;">🎲 Легко</button>
                    <button class="play-button" onclick="playDice('medium')" style="margin: 5px; width: auto;">🎲🎲 Средне</button>
                    <button class="play-button" onclick="playDice('hard')" style="margin: 5px; width: auto;">🎲 Сложно</button>
                </div>
                <div class="result-message" id="diceMessage">Выбери сложность!</div>
                <button class="back-button" onclick="showMainMenu()">← Назад</button>
            </div>
        </div>
    </div>

    <script>
        let tg = window.Telegram.WebApp;
        let userId = null;
        let guessNumber = null;
        let guessAttempts = 0;
        
        // Инициализация
        tg.expand();
        tg.ready();
        
        // Получаем user_id из URL
        const urlParams = new URLSearchParams(window.location.search);
        userId = urlParams.get('user_id');
        
        // Загружаем статистику при запуске
        loadStats();
        
        async function loadStats() {
            try {
                const response = await fetch(`https://your-domain.com/api/stats?user_id=${userId}`);
                const data = await response.json();
                
                if (data.user_stats) {
                    document.getElementById('totalGames').textContent = data.user_stats.total_games || 0;
                    document.getElementById('totalWins').textContent = data.user_stats.total_wins || 0;
                    
                    let winRate = data.user_stats.total_games > 0 
                        ? Math.round(data.user_stats.total_wins / data.user_stats.total_games * 100)
                        : 0;
                    document.getElementById('winRate').textContent = winRate + '%';
                }
                
                if (data.top_players) {
                    displayLeaderboard(data.top_players);
                }
            } catch (error) {
                console.error('Error loading stats:', error);
            }
        }
        
        function displayLeaderboard(players) {
            const leaderboardEl = document.getElementById('leaderboard');
            leaderboardEl.innerHTML = '';
            
            players.forEach((player, index) => {
                const medal = index === 0 ? '🥇' : index === 1 ? '🥈' : index === 2 ? '🥉' : `${index + 1}.`;
                
                const item = document.createElement('div');
                item.className = 'leaderboard-item';
                item.innerHTML = `
                    <div class="leaderboard-rank">${medal}</div>
                    <div class="leaderboard-name">${player.first_name || 'Игрок'}</div>
                    <div class="leaderboard-score">${player.total_wins} 🏆</div>
                `;
                leaderboardEl.appendChild(item);
            });
        }
        
        function showMainMenu() {
            document.getElementById('mainMenu').classList.remove('hidden');
            document.getElementById('guessGame').classList.add('hidden');
            document.getElementById('rpsGame').classList.add('hidden');
            document.getElementById('diceGame').classList.add('hidden');
            loadStats();
        }
        
        function showGame(game) {
            document.getElementById('mainMenu').classList.add('hidden');
            
            if (game === 'guess') {
                document.getElementById('guessGame').classList.remove('hidden');
                startGuessGame();
            } else if (game === 'rps') {
                document.getElementById('rpsGame').classList.remove('hidden');
            } else if (game === 'dice') {
                document.getElementById('diceGame').classList.remove('hidden');
            }
        }
        
        // Игра "Угадай число"
        function startGuessGame() {
            guessNumber = Math.floor(Math.random() * 100) + 1;
            guessAttempts = 0;
            document.getElementById('guessMessage').textContent = 'Я загадал число от 1 до 100';
            document.getElementById('guessInput').value = '';
        }
        
        function makeGuess() {
            const guess = parseInt(document.getElementById('guessInput').value);
            if (isNaN(guess) || guess < 1 || guess > 100) {
                tg.showAlert('Пожалуйста, введите число от 1 до 100!');
                return;
            }
            
            guessAttempts++;
            
            if (guess === guessNumber) {
                document.getElementById('guessMessage').textContent = 
                    `🎉 Поздравляю! Ты угадал число ${guessNumber} за ${guessAttempts} попыток!`;
                saveGameResult('guess', true, guessAttempts);
                setTimeout(() => showMainMenu(), 3000);
            } else if (guess < guessNumber) {
                document.getElementById('guessMessage').textContent = 
                    `📈 Загаданное число больше чем ${guess} (попытка ${guessAttempts})`;
            } else {
                document.getElementById('guessMessage').textContent = 
                    `📉 Загаданное число меньше чем ${guess} (попытка ${guessAttempts})`;
            }
        }
        
        // Игра "Камень-ножницы-бумага"
        function playRPS(userChoice) {
            const choices = ['rock', 'scissors', 'paper'];
            const botChoice = choices[Math.floor(Math.random() * 3)];
            
            const emojis = {
                'rock': '🪨', 'scissors': '✂️', 'paper': '📄'
            };
            
            let result, won;
            
            if (userChoice === botChoice) {
                result = '🤝 Ничья!';
                won = false;
            } else if (
                (userChoice === 'rock' && botChoice === 'scissors') ||
                (userChoice === 'scissors' && botChoice === 'paper') ||
                (userChoice === 'paper' && botChoice === 'rock')
            ) {
                result = '🎉 Ты выиграл!';
                won = true;
            } else {
                result = '😢 Я выиграл!';
                won = false;
            }
            
            document.getElementById('rpsMessage').innerHTML = `
                Ты выбрал: ${emojis[userChoice]}<br>
                Я выбрал: ${emojis[botChoice]}<br><br>
                ${result}
            `;
            
            saveGameResult('rps', won, 0);
        }
        
        // Игра "Кто больше кинет кости"
        function playDice(difficulty) {
            let maxValue = difficulty === 'hard' ? 20 : 6;
            
            const userDice1 = Math.floor(Math.random() * maxValue) + 1;
            const userDice2 = Math.floor(Math.random() * maxValue) + 1;
            const botDice1 = Math.floor(Math.random() * maxValue) + 1;
            const botDice2 = Math.floor(Math.random() * maxValue) + 1;
            
            const userSum = userDice1 + userDice2;
            const botSum = botDice1 + botDice2;
            
            document.getElementById('userDice').textContent = userSum;
            document.getElementById('botDice').textContent = botSum;
            
            let result, won;
            
            if (userSum > botSum) {
                result = '🎉 Ты победил! +1 победа';
                won = true;
            } else if (userSum < botSum) {
                result = '😢 Я победил!';
                won = false;
            } else {
                result = '🤝 Ничья!';
                won = false;
            }
            
            document.getElementById('diceMessage').innerHTML = `
                Твоя сумма: ${userSum}<br>
                Моя сумма: ${botSum}<br><br>
                ${result}
            `;
            
            if (userSum !== botSum) {
                saveGameResult('dice', won, userSum);
            }
        }
        
        async function saveGameResult(gameType, won, score) {
            try {
                const response = await fetch('https://your-domain.com/api/save_game', {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                    },
                    body: JSON.stringify({
                        user_id: userId,
                        game_type: gameType,
                        won: won,
                        score: score
                    })
                });
                
                if (response.ok) {
                    tg.sendData(JSON.stringify({
                        action: 'save_game',
                        game_type: gameType,
                        won: won,
                        score: score
                    }));
                }
            } catch (error) {
                console.error('Error saving game result:', error);
            }
        }
    </script>
</body>
</html>
