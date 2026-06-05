# Anu-forgive-me
    ❤️ A special website made with love for Sweetu.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Sweetu ❤️</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            background: linear-gradient(135deg, #ff758c, #ff7eb3);
            color: white;
            overflow: hidden;
            position: relative;
        }

        /* Falling hearts animation */
        .heart-container {
            position: fixed;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            pointer-events: none;
            overflow: hidden;
        }

        .heart {
            position: absolute;
            font-size: 2rem;
            animation: fall linear infinite;
            opacity: 0.7;
        }

        @keyframes fall {
            to {
                transform: translateY(100vh) rotate(360deg);
                opacity: 0;
            }
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }

        .page {
            display: none;
            z-index: 10;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.9); }
            to { opacity: 1; transform: scale(1); }
        }

        .active {
            display: block;
        }

        .container {
            background: rgba(0, 0, 0, 0.2);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
            backdrop-filter: blur(10px);
            max-width: 600px;
        }

        h1 {
            font-size: 2.5rem;
            margin-bottom: 30px;
            line-height: 1.5;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
            animation: pulse 2s infinite;
        }

        button {
            padding: 12px 25px;
            margin: 10px;
            border: none;
            border-radius: 30px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        button:hover {
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
        }

        button:active {
            transform: scale(0.98);
        }

        .yes {
            background: linear-gradient(135deg, #4CAF50, #45a049);
            color: white;
        }

        .no {
            background: linear-gradient(135deg, #f44336, #da190b);
            color: white;
        }

        .btn-group {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 15px;
        }

        #buttons {
            margin-top: 30px;
        }

        .click-btn {
            background: linear-gradient(135deg, #ff1493, #ff69b4);
            color: white;
            padding: 15px 35px;
            font-size: 20px;
        }

        .click-btn:hover {
            background: linear-gradient(135deg, #ff69b4, #ff1493);
        }

        .message-text {
            animation: fadeIn 0.8s ease-in;
        }

        /* Sparkle effect */
        @keyframes sparkle {
            0% { opacity: 0; }
            50% { opacity: 1; }
            100% { opacity: 0; }
        }

        .sparkle {
            position: absolute;
            pointer-events: none;
            animation: sparkle 0.6s ease-out forwards;
        }

        /* Music toggle button */
        .music-toggle {
            position: fixed;
            bottom: 20px;
            right: 20px;
            padding: 10px 15px;
            background: rgba(255, 255, 255, 0.2);
            border: 2px solid white;
            border-radius: 50px;
            color: white;
            cursor: pointer;
            font-size: 14px;
            z-index: 100;
            transition: all 0.3s ease;
        }

        .music-toggle:hover {
            background: rgba(255, 255, 255, 0.4);
            transform: scale(1.1);
        }

        /* Responsive design */
        @media (max-width: 600px) {
            .container {
                padding: 20px;
            }

            h1 {
                font-size: 1.8rem;
            }

            button {
                padding: 10px 20px;
                font-size: 16px;
            }

            .btn-group {
                flex-direction: column;
            }

            .music-toggle {
                bottom: 10px;
                right: 10px;
                padding: 8px 12px;
                font-size: 12px;
            }
        }
    </style>
</head>
<body>

    <!-- Falling hearts -->
    <div class="heart-container" id="heartContainer"></div>

    <!-- Page 1: Start -->
    <div id="page1" class="page active">
        <div class="container">
            <h1>❤️ Click Here ❤️</h1>
            <button class="click-btn" onclick="startLove()">Click Here</button>
        </div>
    </div>

    <!-- Page 2: The Question -->
    <div id="page2" class="page">
        <div class="container">
            <h1 id="message" class="message-text">
                You are very special to me ❤️<br>
                I really love you Sweetu 🥺<br><br>
                Will you forgive me?
            </h1>

            <div id="buttons" class="btn-group">
                <button class="yes" onclick="yesClicked()">Yes</button>
                <button class="no" onclick="noClicked()">No</button>
            </div>
        </div>
    </div>

    <!-- Music toggle button -->
    <button class="music-toggle" onclick="toggleMusic()" id="musicBtn">🔊 Music On</button>

    <!-- Background music -->
    <audio id="bgMusic" loop volume="0.3">
        <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
    </audio>

    <script>
        let step = 0;
        let isPlaying = false;

        // Create falling hearts
        function createHeart() {
            const heart = document.createElement('div');
            heart.innerHTML = '❤️';
            heart.className = 'heart';
            heart.style.left = Math.random() * 100 + '%';
            heart.style.animationDuration = (Math.random() * 3 + 4) + 's';
            heart.style.animationDelay = Math.random() * 0.5 + 's';
            document.getElementById('heartContainer').appendChild(heart);

            setTimeout(() => heart.remove(), 7000);
        }

        // Create hearts every 300ms
        setInterval(createHeart, 300);

        // Start the love confession
        function startLove() {
            document.getElementById("page1").classList.remove("active");
            document.getElementById("page2").classList.add("active");
            createSparkles(event);
        }

        // Handle "No" button clicks
        function noClicked() {
            const msg = document.getElementById("message");
            const buttons = document.getElementById("buttons");

            if (step === 0) {
                msg.innerHTML = "🥺 Please Anu, please forgive me ❤️";
                step++;
            }
            else if (step === 1) {
                msg.innerHTML = "❤️ I really love you, please na Sweetu, forgive me 🥺❤️";
                buttons.innerHTML = `
                    <button class="yes" onclick="yesClicked()">Yes</button>
                    <button class="yes" onclick="yesClicked()">Yes</button>
                `;
                step++;
            }
            else if (step === 2) {
                msg.innerHTML = "You have to say yes! 😭❤️";
                buttons.innerHTML = `
                    <button class="yes" onclick="yesClicked()">Yes</button>
                    <button class="yes" onclick="yesClicked()">Yes</button>
                    <button class="yes" onclick="yesClicked()">Yes</button>
                `;
                step++;
            }
        }

        // Handle "Yes" button clicks
        function yesClicked() {
            document.getElementById("message").innerHTML =
                "❤️ Yay! Thank you Sweetu ❤️<br><br>I love you so much 🥰<br><br>💕 You mean the world to me 💕";
            document.getElementById("buttons").style.display = "none";
            
            // Trigger celebration
            celebrate();
            createSparkles(event);
        }

        // Toggle music
        function toggleMusic() {
            const audio = document.getElementById('bgMusic');
            const btn = document.getElementById('musicBtn');
            
            if (isPlaying) {
                audio.pause();
                btn.textContent = '🔇 Music Off';
                isPlaying = false;
            } else {
                audio.play().catch(err => console.log('Audio play failed:', err));
                btn.textContent = '🔊 Music On';
                isPlaying = true;
            }
        }

        // Create sparkle effect
        function createSparkles(e) {
            if (e && e.clientX) {
                for (let i = 0; i < 10; i++) {
                    const sparkle = document.createElement('div');
                    sparkle.className = 'sparkle';
                    sparkle.innerHTML = '✨';
                    sparkle.style.left = e.clientX + 'px';
                    sparkle.style.top = e.clientY + 'px';
                    sparkle.style.fontSize = Math.random() * 1.5 + 'rem';
                    sparkle.style.transform = `translate(${Math.random() * 100 - 50}px, ${Math.random() * 100 - 50}px)`;
                    document.body.appendChild(sparkle);

                    setTimeout(() => sparkle.remove(), 600);
                }
            }
        }

        // Celebrate with multiple hearts
        function celebrate() {
            for (let i = 0; i < 30; i++) {
                setTimeout(() => createHeart(), i * 50);
            }
        }

        // Add click anywhere to create sparkles
        document.addEventListener('click', (e) => {
            if (Math.random() > 0.7 && e.target.id !== 'musicBtn') {
                createSparkles(e);
            }
        });
    </script>

</body>
</html>
