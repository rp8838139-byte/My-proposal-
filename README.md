# My-proposal-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Love</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: linear-gradient(to bottom, #ffdde1, #ee9ca7);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
            text-align: center;
        }

        .container {
            background: rgba(255, 255, 255, 0.8);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            max-width: 400px;
        }

        h1 { color: #d63384; font-size: 2rem; }
        p { color: #555; font-size: 1.2rem; }

        .btn-container {
            margin-top: 30px;
            display: flex;
            justify-content: center;
            gap: 20px;
        }

        button {
            padding: 10px 25px;
            font-size: 1rem;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: 0.3s;
        }

        #yesBtn { background-color: #ff4d6d; color: white; }
        #noBtn { background-color: #888; color: white; position: relative; }

        .hearts { color: #ff4d6d; font-size: 50px; }

        /* Hidden music player */
        #music { display: none; }
    </style>
</head>
<body>

    <div class="container">
        <div class="hearts">❤️</div>
        <h1 id="question">Will you be mine forever?</h1>
        <p id="subtext">"Main tera ban jaunga..."</p>
        
        <div class="btn-container">
            <button id="yesBtn" onclick="accepted()">Yes</button>
            <button id="noBtn" onmouseover="moveButton()">No</button>
        </div>

        <audio id="bgMusic" loop>
            <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
        </audio>
    </div>

    <script>
        const noBtn = document.getElementById('noBtn');
        const bgMusic = document.getElementById('bgMusic');

        // Play music on first click (browsers block auto-play)
        document.body.addEventListener('click', () => {
            bgMusic.play();
        }, { once: true });

        // Make the "No" button run away
        function moveButton() {
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
            noBtn.style.position = 'absolute';
            noBtn.style.left = x + 'px';
            noBtn.style.top = y + 'px';
        }

        function accepted() {
            document.getElementById('question').innerHTML = "I Knew It! ❤️";
            document.getElementById('subtext').innerHTML = "You've made me the happiest person alive.<br>I love you!";
            document.querySelector('.btn-container').style.display = 'none';
            confetti();
        }
    </script>

</body>
</html>
