
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Heart Belongs To You</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@400;700&family=Playfair+Display:ital,wght@0,400;0,700;1,400&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Playfair Display', serif;
            background: linear-gradient(135deg, #1a0a1a 0%, #2d1b2d 50%, #1a0a1a 100%);
            min-height: 100vh;
            overflow-x: hidden;
            color: #fff;
        }
        
        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            position: relative;
            z-index: 10;
        }
        
        /* Floating Hearts Background */
        .hearts-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            overflow: hidden;
            z-index: 1;
        }
        
        .floating-heart {
            position: absolute;
            color: rgba(255, 105, 180, 0.3);
            animation: float 15s infinite ease-in-out;
            font-size: 24px;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(100vh) rotate(0deg); opacity: 0; }
            10% { opacity: 1; }
            90% { opacity: 1; }
            100% { transform: translateY(-100vh) rotate(720deg); opacity: 0; }
        }
        
        /* Header Section */
        .header {
            text-align: center;
            padding: 40px 20px;
            animation: fadeInDown 1.5s ease-out;
        }
        
        .main-title {
            font-family: 'Dancing Script', cursive;
            font-size: 4em;
            background: linear-gradient(45deg, #ff69b4, #ff1493, #ff69b4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: 0 0 30px rgba(255, 20, 147, 0.3);
            margin-bottom: 10px;
        }
        
        .subtitle {
            font-size: 1.3em;
            color: #ffb6c1;
            font-style: italic;
            letter-spacing: 2px;
        }
        
        /* Interactive Heart */
        .heart-container {
            display: flex;
            justify-content: center;
            margin: 30px 0;
            position: relative;
        }
        
        .big-heart {
            font-size: 120px;
            cursor: pointer;
            transition: all 0.3s ease;
            filter: drop-shadow(0 0 20px rgba(255, 20, 147, 0.6));
            animation: heartbeat 1.5s infinite;
        }
        
        .big-heart:hover {
            transform: scale(1.2);
            filter: drop-shadow(0 0 40px rgba(255, 20, 147, 0.9));
        }
        
        @keyframes heartbeat {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }
        
        @keyframes fadeInDown {
            from { opacity: 0; transform: translateY(-30px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        /* Game Sections */
        .game-section {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 30px;
            margin: 20px 0;
            border: 1px solid rgba(255, 105, 180, 0.2);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
            display: none;
            animation: fadeIn 0.8s ease-out;
        }
        
        .game-section.active {
            display: block;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .section-title {
            font-family: 'Dancing Script', cursive;
            font-size: 2.5em;
            color: #ff69b4;
            text-align: center;
            margin-bottom: 20px;
        }
        
        /* Love Meter */
        .love-meter {
            text-align: center;
            padding: 20px;
        }
        
        .meter-container {
            width: 100%;
            height: 40px;
            background: rgba(0,0,0,0.3);
            border-radius: 20px;
            overflow: hidden;
            margin: 20px 0;
            position: relative;
            border: 2px solid #ff69b4;
        }
        
        .meter-fill {
            height: 100%;
            width: 0%;
            background: linear-gradient(90deg, #ff69b4, #ff1493, #ff0066);
            border-radius: 20px;
            transition: width 0.5s ease;
            position: relative;
            overflow: hidden;
        }
        
        .meter-fill::after {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent);
            animation: shimmer 2s infinite;
        }
        
        @keyframes shimmer {
            100% { left: 100%; }
        }
        
        .meter-text {
            font-size: 1.5em;
            color: #ffb6c1;
            margin-top: 10px;
        }
        
        .love-buttons {
            display: flex;
            gap: 15px;
            justify-content: center;
            flex-wrap: wrap;
            margin-top: 20px;
        }
        
        .btn {
            padding: 12px 30px;
            border: none;
            border-radius: 25px;
            font-family: 'Playfair Display', serif;
            font-size: 1.1em;
            cursor: pointer;
            transition: all 0.3s ease;
            background: linear-gradient(45deg, #ff69b4, #ff1493);
            color: white;
            box-shadow: 0 4px 15px rgba(255, 20, 147, 0.4);
        }
        
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(255, 20, 147, 0.6);
        }
        
        .btn:active {
            transform: translateY(-1px);
        }
        
        /* Memory Card Game */
        .memory-game {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 15px;
            max-width: 400px;
            margin: 0 auto;
        }
        
        .memory-card {
            aspect-ratio: 1;
            background: linear-gradient(135deg, #ff69b4, #ff1493);
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2em;
            cursor: pointer;
            transition: all 0.3s ease;
            transform-style: preserve-3d;
            position: relative;
        }
        
        .memory-card:hover {
            transform: scale(1.05);
        }
        
        .memory-card.flipped {
            background: rgba(255, 255, 255, 0.1);
            border: 2px solid #ff69b4;
        }
        
        .memory-card.matched {
            animation: matchPulse 0.6s ease;
            background: linear-gradient(135deg, #ff1493, #ff0066);
        }
        
        @keyframes matchPulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.2); }
        }
        
        /* Love Letter */
        .letter-container {
            background: rgba(255, 255, 255, 0.95);
            color: #2d1b2d;
            padding: 40px;
            border-radius: 10px;
            position: relative;
            transform: rotate(-1deg);
            box-shadow: 0 10px 40px rgba(0,0,0,0.3);
            margin: 20px 0;
        }
        
        .letter-container::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: repeating-linear-gradient(
                transparent,
                transparent 28px,
                #ffe4e1 28px,
                #ffe4e1 29px
            );
            pointer-events: none;
            opacity: 0.3;
        }
        
        .letter-text {
            font-family: 'Dancing Script', cursive;
            font-size: 1.4em;
            line-height: 2;
            position: relative;
            z-index: 1;
        }
        
        .wax-seal {
            position: absolute;
            bottom: -20px;
            right: 30px;
            width: 60px;
            height: 60px;
            background: radial-gradient(circle at 30% 30%, #ff6b6b, #c92a2a);
            border-radius: 50%;
            box-shadow: 0 4px 10px rgba(0,0,0,0.3);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5em;
            color: white;
            transform: rotate(15deg);
        }
        
        /* Final Surprise */
        .final-surprise {
            text-align: center;
            padding: 40px;
        }
        
        .rose-garden {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin: 30px 0;
            flex-wrap: wrap;
        }
        
        .rose {
            font-size: 4em;
            animation: roseFloat 3s ease-in-out infinite;
            cursor: pointer;
            transition: transform 0.3s;
            filter: drop-shadow(0 5px 15px rgba(255, 0, 0, 0.3));
        }
        
        .rose:hover {
            transform: scale(1.3) rotate(10deg);
        }
        
        .rose:nth-child(2) { animation-delay: 0.5s; }
        .rose:nth-child(3) { animation-delay: 1s; }
        
        @keyframes roseFloat {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }
        
        .hidden-message {
            font-family: 'Dancing Script', cursive;
            font-size: 2em;
            color: #ff69b4;
            margin-top: 20px;
            opacity: 0;
            transition: opacity 1s;
            text-shadow: 0 0 20px rgba(255, 105, 180, 0.5);
        }
        
        .hidden-message.revealed {
            opacity: 1;
        }
        
        /* Responsive */
        @media (max-width: 600px) {
            .main-title { font-size: 2.5em; }
            .memory-game { grid-template-columns: repeat(3, 1fr); }
            .big-heart { font-size: 80px; }
        }
        
        /* Sparkle effect */
        .sparkle {
            position: absolute;
            pointer-events: none;
            animation: sparkleAnim 1s forwards;
            color: #ffd700;
            font-size: 20px;
        }
        
        @keyframes sparkleAnim {
            0% { transform: scale(0) rotate(0deg); opacity: 1; }
            100% { transform: scale(1.5) rotate(180deg); opacity: 0; }
        }
        
        .instruction {
            text-align: center;
            color: #ffb6c1;
            font-style: italic;
            margin: 10px 0;
            font-size: 1.1em;
        }
    </style>
</head>
<body>
    <div class="hearts-bg" id="heartsBg"></div>
    
    <div class="container">
        <!-- Header -->
        <div class="header">
            <h1 class="main-title">Happy Valentine's Day</h1>
            <p class="subtitle">My Love, My Heart, My Everything</p>
            <div class="heart-container">
                <div class="big-heart" onclick="startJourney()">💖</div>
            </div>
            <p class="instruction">Click the heart to begin our journey...</p>
        </div>
        
        <!-- Section 1: Love Meter -->
        <div class="game-section" id="section1">
            <h2 class="section-title">How Much Do You Love Me?</h2>
            <div class="love-meter">
                <div class="meter-container">
                    <div class="meter-fill" id="meterFill"></div>
                </div>
                <div class="meter-text" id="meterText">Click to fill my heart!</div>
                <div class="love-buttons">
                    <button class="btn" onclick="addLove(10)">A Little 💕</button>
                    <button class="btn" onclick="addLove(30)">A Lot 💖</button>
                    <button class="btn" onclick="addLove(60)">To The Moon 🌙</button>
                    <button class="btn" onclick="addLove(100)">Infinity & Beyond! ✨</button>
                </div>
            </div>
        </div>
        
        <!-- Section 2: Memory Match -->
        <div class="game-section" id="section2">
            <h2 class="section-title">Match Our Memories</h2>
            <p class="instruction">Find the matching pairs to unlock the next surprise!</p>
            <div class="memory-game" id="memoryGame"></div>
            <div style="text-align: center; margin-top: 20px;">
                <button class="btn" id="nextBtn2" style="display:none;" onclick="showSection(3)">Continue to Your Letter 💌</button>
            </div>
        </div>
        
        <!-- Section 3: Love Letter -->
        <div class="game-section" id="section3">
            <h2 class="section-title">A Letter From My Heart</h2>
            <div class="letter-container">
                <div class="letter-text" id="letterText"></div>
                <div class="wax-seal">❤️</div>
            </div>
            <div style="text-align: center; margin-top: 30px;">
                <button class="btn" onclick="showSection(4)">Open Your Final Surprise 🎁</button>
            </div>
        </div>
        
        <!-- Section 4: Final Surprise -->
        <div class="game-section" id="section4">
            <div class="final-surprise">
                <h2 class="section-title">You Are My Forever</h2>
                <div class="rose-garden">
                    <div class="rose" onclick="revealMessage(1)">🌹</div>
                    <div class="rose" onclick="revealMessage(2)">🌹</div>
                    <div class="rose" onclick="revealMessage(3)">🌹</div>
                </div>
                <p class="instruction">Click each rose to reveal a secret message...</p>
                <div id="messageContainer"></div>
                <div class="hidden-message" id="finalMessage">
                    I love you more than words can say.<br>
                    Will you be my Valentine?<br>
                    Today, Tomorrow, Always... 💍
                </div>
            </div>
        </div>
    </div>

    <script>
        // Create floating hearts background
        function createFloatingHearts() {
            const container = document.getElementById('heartsBg');
            const hearts = ['💕', '💖', '💗', '💓', '💝', '♥️'];
            
            setInterval(() => {
                const heart = document.createElement('div');
                heart.className = 'floating-heart';
                heart.textContent = hearts[Math.floor(Math.random() * hearts.length)];
                heart.style.left = Math.random() * 100 + '%';
                heart.style.animationDuration = (Math.random() * 10 + 10) + 's';
                heart.style.fontSize = (Math.random() * 20 + 15) + 'px';
                container.appendChild(heart);
                
                setTimeout(() => heart.remove(), 20000);
            }, 1000);
        }
        
        createFloatingHearts();
        
        // Sparkle effect on click
        document.addEventListener('click', (e) => {
            createSparkle(e.pageX, e.pageY);
        });
        
        function createSparkle(x, y) {
            const sparkle = document.createElement('div');
            sparkle.className = 'sparkle';
            sparkle.textContent = '✨';
            sparkle.style.left = x + 'px';
            sparkle.style.top = y + 'px';
            document.body.appendChild(sparkle);
            setTimeout(() => sparkle.remove(), 1000);
        }
        
        // Game Logic
        let currentSection = 0;
        let loveLevel = 0;
        let matchedPairs = 0;
        
        function startJourney() {
            document.querySelector('.header').style.display = 'none';
            showSection(1);
        }
        
        function showSection(n) {
            document.querySelectorAll('.game-section').forEach(s => s.classList.remove('active'));
            document.getElementById('section' + n).classList.add('active');
            currentSection = n;
            
            if (n === 2) initMemoryGame();
            if (n === 3) typeWriter();
        }
        
        // Love Meter
        function addLove(amount) {
            loveLevel = Math.min(loveLevel + amount, 100);
            document.getElementById('meterFill').style.width = loveLevel + '%';
            
            const texts = [
                "Your love is warming my heart...",
                "I can feel your love growing!",
                "My heart is beating faster!",
                "You're filling me with so much love!",
                "MAXIMUM LOVE ACHIEVED! 💖"
            ];
            
            const textIndex = Math.floor(loveLevel / 25);
            document.getElementById('meterText').textContent = texts[Math.min(textIndex, 4)];
            
            if (loveLevel >= 100) {
                setTimeout(() => {
                    document.getElementById('meterText').innerHTML = "My heart is full! Let's continue... 💕";
                    setTimeout(() => showSection(2), 1500);
                }, 500);
            }
        }
        
        // Memory Game
        const emojis = ['💑', '🌹', '💋', '🎵', '🌙', '🏖️'];
        let cards = [];
        let flippedCards = [];
        
        function initMemoryGame() {
            const game = document.getElementById('memoryGame');
            game.innerHTML = '';
            cards = [...emojis, ...emojis].sort(() => Math.random() - 0.5);
            matchedPairs = 0;
            
            cards.forEach((emoji, index) => {
                const card = document.createElement('div');
                card.className = 'memory-card';
                card.dataset.index = index;
                card.dataset.emoji = emoji;
                card.textContent = '❤️';
                card.onclick = () => flipCard(card);
                game.appendChild(card);
            });
        }
        
        function flipCard(card) {
            if (card.classList.contains('flipped') || card.classList.contains('matched') || flippedCards.length >= 2) return;
            
            card.classList.add('flipped');
            card.textContent = card.dataset.emoji;
            flippedCards.push(card);
            
            if (flippedCards.length === 2) {
                setTimeout(checkMatch, 1000);
            }
        }
        
        function checkMatch() {
            const [card1, card2] = flippedCards;
            
            if (card1.dataset.emoji === card2.dataset.emoji) {
                card1.classList.add('matched');
                card2.classList.add('matched');
                matchedPairs++;
                
                if (matchedPairs === emojis.length) {
                    setTimeout(() => {
                        document.getElementById('nextBtn2').style.display = 'inline-block';
                    }, 1000);
                }
            } else {
                card1.classList.remove('flipped');
                card2.classList.remove('flipped');
                card1.textContent = '❤️';
                card2.textContent = '❤️';
            }
            
            flippedCards = [];
        }
        
        // Typewriter Effect for Love Letter
        const letterContent = `My Dearest Love,

Every moment with you feels like a beautiful dream I never want to wake up from. 

You are the first thought in my mind when I wake up, and the last thought before I sleep. Your smile brightens my darkest days, and your laugh is my favorite melody.

I cherish every memory we've created together - from our quiet moments to our grand adventures. You make ordinary moments feel magical just by being there.

Thank you for being my best friend, my partner, my inspiration, and my home. I promise to love you, support you, and make you smile for all the days of my life.

Forever Yours,
raafay ❤️`;
        
        function typeWriter() {
            const element = document.getElementById('letterText');
            element.textContent = '';
            let i = 0;
            
            function type() {
                if (i < letterContent.length) {
                    element.textContent += letterContent.charAt(i);
                    i++;
                    setTimeout(type, 50);
                }
            }
            
            type();
        }
        
        // Final Surprise
        let revealedCount = 0;
        const messages = [
            "You are the most beautiful person I know, inside and out.",
            "I fall in love with you more and more every single day.",
            "You are my today and all of my tomorrows."
        ];
        
        function revealMessage(n) {
            if (document.getElementById('msg' + n)) return;
            
            const container = document.getElementById('messageContainer');
            const msg = document.createElement('div');
            msg.id = 'msg' + n;
            msg.className = 'hidden-message revealed';
            msg.textContent = messages[n-1];
            msg.style.margin = '10px 0';
            container.appendChild(msg);
            
            revealedCount++;
            
            if (revealedCount === 3) {
                setTimeout(() => {
                    document.getElementById('finalMessage').classList.add('revealed');
                }, 1000);
            }
        }
    </script>
</body>
</html>
