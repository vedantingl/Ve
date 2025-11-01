<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday, Sis! Blow the Candle! 🎂</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@400;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(-45deg, #ffeef8, #f8d7ff, #d9f7be, #fff1eb);
            background-size: 400% 400%;
            animation: gradientBG 12s ease infinite;
            height: 100vh;
            overflow: hidden;
            color: #333;
            text-align: center;
            position: relative;
        }

        @keyframes gradientBG {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            padding: 20px;
            position: relative;
            z-index: 10;
        }

        /* Candle Scene */
        .candle-scene {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            position: absolute;
            top: 0; left: 0; right: 0; bottom: 0;
            z-index: 100;
            background: rgba(0,0,0,0.3);
            transition: opacity 1.5s ease;
        }

        .candle {
            width: 60px;
            height: 120px;
            background: #fff0f5;
            border-radius: 10px 10px 5px 5px;
            position: relative;
            box-shadow: 0 10px 20px rgba(255,182,193,0.4);
            animation: flicker 1.5s infinite alternate;
        }

        .flame {
            width: 20px;
            height: 30px;
            background: radial-gradient(circle at bottom, #ff6b6b, #ff1744, #ff9800);
            border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
            position: absolute;
            top: -15px;
            left: 50%;
            transform: translateX(-50%);
            cursor: pointer;
            box-shadow: 0 0 15px #ff1744, 0 0 30px #ff9800;
            animation: flameGlow 0.8s infinite alternate;
        }

        @keyframes flameGlow {
            from { transform: translateX(-50%) scale(1); }
            to { transform: translateX(-50%) scale(1.1); }
        }

        @keyframes flicker {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(0.98); }
        }

        .smoke {
            position: absolute;
            width: 8px;
            height: 8px;
            background: rgba(255,255,255,0.7);
            border-radius: 50%;
            opacity: 0;
            animation: smokeRise 2s ease-out forwards;
        }

        @keyframes smokeRise {
            0% { transform: translateY(0) scale(1); opacity: 0.7; }
            100% { transform: translateY(-150px) scale(3); opacity: 0; }
        }

        .blow-text {
            margin-top: 30px;
            font-family: 'Dancing Script', cursive;
            font-size: 2rem;
            color: #ff69b4;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        /* Main Message (Hidden at Start) */
        .main-content {
            opacity: 0;
            transform: scale(0.8);
            transition: all 1.5s ease;
            padding: 40px 20px;
        }

        .main-content.show {
            opacity: 1;
            transform: scale(1);
        }

        h1 {
            font-family: 'Dancing Script', cursive;
            font-size: 4.5rem;
            color: #d81b60;
            text-shadow: 0 0 15px rgba(216,27,96,0.5);
            margin-bottom: 20px;
        }

        .message {
            font-size: 1.4rem;
            line-height: 1.8;
            background: rgba(255,255,255,0.7);
            padding: 30px;
            border-radius: 25px;
            backdrop-filter: blur(12px);
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            margin: 30px 0;
            color: #444;
        }

        .heart {
            color: #e91e63;
            font-size: 2rem;
            display: inline-block;
            animation: heartbeat 1.5s infinite;
        }

        @keyframes heartbeat {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.3); }
        }

        .stars {
            position: absolute;
            width: 4px;
            height: 4px;
            background: #ffd700;
            border-radius: 50%;
            box-shadow: 0 0 10px #ffd700;
            animation: twinkle 2s infinite;
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0.3; }
            50% { opacity: 1; }
        }

        .balloon {
            position: absolute;
            font-size: 2.5rem;
            animation: float 8s ease-in-out infinite;
            opacity: 0.9;
        }

        @keyframes float {
            0% { transform: translateY(100vh) rotate(0deg); }
            100% { transform: translateY(-100px) rotate(15deg); }
        }

        .confetti {
            position: absolute;
            width: 10px;
            height: 10px;
            background: #ff1744;
            animation: confettiFall 3s linear infinite;
        }

        @keyframes confettiFall {
            0% { transform: translateY(-100px) rotate(0deg); opacity: 1; }
            100% { transform: translateY(100vh) rotate(720deg); opacity: 0; }
        }

        footer {
            margin-top: 40px;
            font-size: 1.1rem;
            color: #ff69b4;
            font-weight: 600;
        }
    </style>
</head>
<body>

    <!-- Candle Scene -->
    <div class="candle-scene" id="candleScene">
        <div class="candle">
            <div class="flame" id="flame"></div>
        </div>
        <p class="blow-text">Tap or Click to Blow the Candle! 🎂</p>
    </div>

    <!-- Main Content (Hidden Until Blown) -->
    <div class="container">
        <div class="main-content" id="mainContent">
            <h1>Happy Birthday, Sis! ✨</h1>
            
            <div class="message">
                <p>To my incredible sister,</p>
                <p>You're not just my sibling — you're my best friend, my partner-in-crime, and the one who makes every day brighter. 🌟</p>
                <p>Today, I wish you a year filled with laughter that never ends, dreams that soar high, and love that wraps around you like a warm hug.</p>
                <p class="heart">❤️</p>
                <p>Thank you for being the strongest, kindest, and most beautiful soul I know.<br>May your day be as sweet and magical as you are!</p>
                <p><strong>Forever your little/big bro/sis,</strong><br>[Your Name]</p>
            </div>

            <footer>Made with endless love, just for you. 🎈</footer>
        </div>
    </div>

    <script>
        const flame = document.getElementById('flame');
        const candleScene = document.getElementById('candleScene');
        const mainContent = document.getElementById('mainContent');

        flame.addEventListener('click', blowCandle);
        flame.addEventListener('touchstart', blowCandle);

        function blowCandle() {
            // Create smoke
            for (let i = 0; i < 15; i++) {
                setTimeout(() => {
                    const smoke = document.createElement('div');
                    smoke.classList.add('smoke');
                    smoke.style.left = (45 + Math.random() * 10) + '%';
                    smoke.style.top = '38%';
                    smoke.style.animationDelay = (i * 0.1) + 's';
                    document.body.appendChild(smoke);
                    setTimeout(() => smoke.remove(), 3000);
                }, i * 100);
            }

            // Hide flame & scene
            setTimeout(() => {
                flame.style.opacity = '0';
                candleScene.style.opacity = '0';
                setTimeout(() => {
                    candleScene.style.display = 'none';
                    mainContent.classList.add('show');
                    startCelebration();
                }, 1500);
            }, 800);
        }

        function startCelebration() {
            // Confetti
            setInterval(() => {
                const confetti = document.createElement('div');
                confetti.classList.add('confetti');
                confetti.style.left = Math.random() * 100 + 'vw';
                confetti.style.backgroundColor = ['#ff1744', '#ff9800', '#4caf50', '#2196f3', '#e91e63'][Math.floor(Math.random() * 5)];
                confetti.style.animationDuration = (Math.random() * 2 + 2) + 's';
                document.body.appendChild(confetti);
                setTimeout(() => confetti.remove(), 5000);
            }, 200);

            // Balloons
            const balloons = ['🎈', '🎉', '🎀', '🌸', '✨'];
            for (let i = 0; i < 8; i++) {
                setTimeout(() => {
                    const balloon = document.createElement('div');
                    balloon.classList.add('balloon');
                    balloon.textContent = balloons[Math.floor(Math.random() * balloons.length)];
                    balloon.style.left = Math.random() * 100 + 'vw';
                    balloon.style.animationDelay = Math.random() * 2 + 's';
                    balloon.style.animationDuration = (8 + Math.random() * 4) + 's';
                    document.body.appendChild(balloon);
                    setTimeout(() => balloon.remove(), 15000);
                }, i * 800);
            }

            // Stars
            for (let i = 0; i < 30; i++) {
                const star = document.createElement('div');
                star.classList.add('stars');
                star.style.left = Math.random() * 100 + 'vw';
                star.style.top = Math.random() * 100 + 'vh';
                star.style.animationDelay = Math.random() * 2 + 's';
                document.body.appendChild(star);
            }
        }
    </script>

</body>
</html>
