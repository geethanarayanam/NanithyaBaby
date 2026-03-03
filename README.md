<html lang="te">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grand Baby Reveal</title>
    <style>
        body, html { margin: 0; padding: 0; height: 100%; overflow: hidden; background-color: #000; }

        /* Burgundy Curtains */
        .curtain-container {
            position: fixed;
            width: 100%;
            height: 100%;
            display: flex;
            z-index: 10;
        }

        .curtain {
            width: 50%;
            height: 100%;
            background: linear-gradient(to right, #600000, #800000, #4a0000);
            box-shadow: inset 0 0 50px rgba(0,0,0,0.5);
            transition: transform 1.8s cubic-bezier(0.45, 0.05, 0.55, 0.95);
        }

        /* Gold Round Button */
        #revealBtn {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 130px;
            height: 130px;
            border-radius: 50%;
            border: 4px solid #ffd700;
            background: radial-gradient(circle, #f9d976, #f39c12, #d35400);
            color: #fff;
            font-weight: bold;
            font-size: 16px;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.5);
            cursor: pointer;
            z-index: 20;
            box-shadow: 0 0 20px #ffd700, 0 10px 30px rgba(0,0,0,0.5);
            transition: 0.3s;
        }

        #revealBtn:hover { transform: translate(-50%, -50%) scale(1.1); box-shadow: 0 0 40px #ffd700; }

        /* The Reveal Page */
        .reveal-page {
            height: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            background: radial-gradient(circle, #ffffff, #bbdefb); /* Catchy blue background */
            text-align: center;
        }

        .baby-image {
            max-width: 80%;
            max-height: 60vh;
            border: 8px solid white;
            border-radius: 15px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            opacity: 0;
            transform: translateY(30px);
            transition: 1s ease-out 1.5s;
        }

        .telugu-text {
            font-size: 4rem;
            color: #1a237e;
            margin-top: 20px;
            font-weight: bold;
            opacity: 0;
            transition: 1s ease-out 2s;
        }

        /* Animation Classes */
        .open-left { transform: translateX(-100%); }
        .open-right { transform: translateX(100%); }
        .show { opacity: 1; transform: translateY(0); }
        .fade-out { opacity: 0; pointer-events: none; }
    </style>
</head>
<body>

    <button id="revealBtn">PRESS TO<br>REVEAL</button>

    <div class="curtain-container">
        <div class="curtain" id="lCurtain"></div>
        <div class="curtain" id="rCurtain"></div>
    </div>

    <div class="reveal-page">
        <img src="YOUR_IMAGE_LINK_HERE" class="baby-image" id="babyImg">
        <h1 class="telugu-text" id="teluguMsg">మా కన్నయ్య కి స్వాగతం</h1>
    </div>

    <script>
        const btn = document.getElementById('revealBtn');
        const lCurtain = document.getElementById('lCurtain');
        const rCurtain = document.getElementById('rCurtain');
        const babyImg = document.getElementById('babyImg');
        const teluguMsg = document.getElementById('teluguMsg');

        btn.addEventListener('click', () => {
            btn.classList.add('fade-out');
            lCurtain.classList.add('open-left');
            rCurtain.classList.add('open-right');
            babyImg.classList.add('show');
            teluguMsg.classList.add('show');
        });
    </script>
</body>
</html>
