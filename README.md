
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Valentine</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=EB+Garamond:ital@0;1&display=swap" rel="stylesheet">
    <style>
        :root {
            --burgundy: #630d16;
            --cream: #f9f4e8;
            --text-dark: #3d0a0f;
        }

        body, html {
            margin: 0; padding: 0;
            background-color: #1a0508;
            font-family: 'EB Garamond', serif;
            color: var(--text-dark);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* Common Lace Card Style */
        .card {
            width: 90%;
            max-width: 500px;
            background: var(--cream);
            padding: 40px 20px;
            border: 12px solid var(--burgundy);
            outline: 4px solid var(--cream);
            position: relative;
            text-align: center;
            box-shadow: 0 20px 50px rgba(0,0,0,0.6);
            display: none;
        }

        h1, h2 { font-family: 'Playfair Display', serif; color: var(--burgundy); }

        /* Stage 1: The Heart Choices */
        .heart-grid {
            display: flex;
            justify-content: space-around;
            margin-top: 30px;
        }

        .heart-btn {
            width: 80px;
            cursor: pointer;
            transition: transform 0.3s;
        }

        .heart-btn:hover { transform: scale(1.2); }

        /* Stage 2 & 4: Lists */
        .list-text { font-size: 1.2rem; line-height: 2; margin-top: 20px; text-align: left; padding: 0 20px; }

        /* Stage 5: The Letter */
        .letter-scroll {
            max-height: 60vh;
            overflow-y: auto;
            padding: 20px;
            text-align: justify;
            font-size: 1.05rem;
            line-height: 1.6;
            border-top: 1px solid var(--burgundy);
        }

        button {
            background: var(--burgundy);
            color: white;
            border: none;
            padding: 10px 25px;
            font-family: 'Playfair Display', serif;
            cursor: pointer;
            margin-top: 20px;
        }
    </style>
</head>
<body>

    <div id="reasons-why" class="card" style="display: block;">
        <h2>3 Reasons Why I Love You</h2>
        <div class="list-text">
            1. You are my safe harbor. <br>
            2. You make me better every day. <br>
            3. You are my truest best friend.
        </div>
        <button onclick="next('reasons-why', 'heart-choice-1')">Continue</button>
    </div>

    <div id="heart-choice-1" class="card">
        <h2>Every moment with you is my favorite memory.</h2>
        <p><i>Choose one</i></p>
        <div class="heart-grid">
            <img src="https://img.icons8.com/ios-filled/100/630d16/like--v1.png" class="heart-btn" onclick="next('heart-choice-1', 'things-about')">
            <img src="https://img.icons8.com/ios-filled/100/630d16/like--v1.png" class="heart-btn" onclick="next('heart-choice-1', 'things-about')">
            <img src="https://img.icons8.com/ios-filled/100/630d16/like--v1.png" class="heart-btn" onclick="next('heart-choice-1', 'things-about')">
        </div>
    </div>

    <div id="things-about" class="card">
        <h2>3 Things I Love About You</h2>
        <div class="list-text">
            1. The unique way you see the world. <br>
            2. Your comforting, warm presence. <br>
            3. The passion in your eyes.
        </div>
        <button onclick="next('things-about', 'heart-choice-2')">Continue</button>
    </div>

    <div id="heart-choice-2" class="card">
        <h2>Before we go on, take a moment...</h2>
        <p><i>Choose one</i></p>
        <div class="heart-grid">
            <img src="https://img.icons8.com/ios-filled/100/630d16/like--v1.png" class="heart-btn" onclick="next('heart-choice-2', 'final-letter')">
            <img src="https://img.icons8.com/ios-filled/100/630d16/like--v1.png" class="heart-btn" onclick="next('heart-choice-2', 'final-letter')">
            <img src="https://img.icons8.com/ios-filled/100/630d16/like--v1.png" class="heart-btn" onclick="next('heart-choice-2', 'final-letter')">
        </div>
    </div>

    <div id="final-letter" class="card">
        <h2 style="font-size: 1.5rem;">My Love,</h2>
        <div class="letter-scroll">
            <p>I’ve been thinking about you a lot lately, about how you walked into my life in the most unexpected way and somehow made everything feel lighter...</p>
            <p>Thank you for choosing me every day, even on the days when I’m not at my best. Thank you for being patient when I’m moody, tired, or quiet...</p>
            <p>I admire your strength, even when you don’t see it in yourself. I love you for who you are, for the effort you give, for the heart you carry...</p>
            <p>I’m grateful that out of all the people in this world, I get to walk this part of life with you.</p>
            <p style="text-align: right;"><b>Always yours 🤍</b></p>
        </div>
        <p style="font-size: 0.8rem; margin-top: 15px;">🎵 Currently Playing: Fallen - Lola Amour</p>
    </div>

    <script>
        function next(currentId, nextId) {
            document.getElementById(currentId).style.display = 'none';
            document.getElementById(nextId).style.display = 'block';
        }
    </script>
</body>
</html>
