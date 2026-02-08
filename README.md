<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Lovie 💌</title>
    <style>
        /* --- UNIFIED MAGICAL NIGHT BACKGROUND --- */
        :root {
            --dark-color: #000;
            --blue-rose-main: #4facfe;
            --blue-rose-deep: #003366;
            --blue-rose-light: #a6d9ff;
            --primary-color: #ff4d6d;
            --envelope-color: #ffb1c1;
            --envelope-dark: #ff8fa3;
        }

        body {
            margin: 0; padding: 0;
            background-color: var(--dark-color);
            background-image: 
                radial-gradient(ellipse at top, transparent 0%, var(--dark-color)), 
                radial-gradient(ellipse at bottom, var(--dark-color), rgba(0, 150, 255, 0.2)), 
                repeating-linear-gradient(220deg, black 0px, black 19px, transparent 19px, transparent 22px), 
                repeating-linear-gradient(189deg, black 0px, black 19px, transparent 19px, transparent 22px), 
                repeating-linear-gradient(148deg, black 0px, black 19px, transparent 19px, transparent 22px), 
                linear-gradient(90deg, #00d2ff, #f0f0f0);
            font-family: 'Comic Sans MS', 'Arial', sans-serif;
            display: flex; justify-content: center; align-items: center;
            height: 100vh; overflow: hidden; position: relative;
            user-select: none;
        }

        body::after {
            content: ''; position: absolute; bottom: 0; left: 50%; transform: translateX(-50%);
            width: 80%; height: 25vh; background: radial-gradient(ellipse at bottom, rgba(0, 178, 255, 0.3), transparent 70%);
            filter: blur(5vmin); pointer-events: none;
        }

        .sparkle { position: absolute; background: white; border-radius: 50%; opacity: 0.8; z-index: 2; animation: twinkle var(--duration) ease-in-out infinite; }
        @keyframes twinkle { 0%, 100% { transform: scale(0); opacity: 0; } 50% { transform: scale(1); opacity: 1; } }

        .screen {
            display: none; flex-direction: column; align-items: center; text-align: center;
            width: 85%; max-width: 400px; z-index: 10;
            background: rgba(0, 0, 0, 0.4); backdrop-filter: blur(15px);
            padding: 35px; border-radius: 40px; border: 1px solid rgba(79, 172, 254, 0.3);
            box-shadow: 0 20px 45px rgba(0,0,0,0.5);
        }

        .active { display: flex; animation: slideUp 0.6s ease-out; }
        @keyframes slideUp { from { opacity: 0; transform: translateY(40px); } to { opacity: 1; transform: translateY(0); } }

        h1 { color: var(--blue-rose-light); font-size: 24px; margin-bottom: 20px; text-shadow: 0 0 10px var(--blue-rose-main); }
        .btn-container { position: relative; display: flex; justify-content: center; align-items: center; gap: 20px; width: 100%; min-height: 200px; }
        
        button { 
            padding: 14px 35px; font-size: 18px; cursor: pointer; border-radius: 50px; border: none; 
            font-weight: bold; box-shadow: 0 10px 20px rgba(0,0,0,0.3); 
            transition: transform 0.1s ease; touch-action: manipulation;
        }

        #yesBtn, #yesBtn2, .primary-btn { background: var(--blue-rose-main); color: white; z-index: 100; }
        #noBtn, #noBtn2 { background: transparent; color: white; border: 2px solid white; position: relative; z-index: 50; }

        /* --- FLOWERS (STEP 3) --- */
        #step3-container {
            display: none; align-items: flex-end; justify-content: center; 
            position: fixed; top: 0; left: 0; width: 100vw; height: 100vh;
            overflow: hidden; perspective: 1000px; z-index: 1000;
        }
        .message { position: absolute; top: 15%; left: 50%; transform: translateX(-50%); color: var(--blue-rose-light); font-size: 5vmin; letter-spacing: 0.5vmin; text-shadow: 0 0 2vmin var(--blue-rose-main); opacity: 0; animation: fade-in-message 3s forwards; animation-delay: 5s; text-align: center; z-index: 100; }
        .flowers { position: relative; transform: scale(0.8); display: flex; justify-content: center; align-items: flex-end; margin-bottom: 5vmin; animation: bouquet-sway 6s ease-in-out infinite; }
        .flower { position: absolute; bottom: 0; left: 50%; transform-origin: bottom center; z-index: 10; --fl-speed: 0.8s; }
        .flower--1 { transform: translateX(-50%) rotate(0deg); z-index: 15; }
        .flower--2 { transform: translateX(-50%) rotate(15deg); }
        .flower--3 { transform: translateX(-50%) rotate(-15deg); }
        .flower--4 { transform: translateX(-50%) rotate(35deg); }
        .flower--5 { transform: translateX(-50%) rotate(-35deg); }
        .flower__line { width: 1.5vmin; background-image: linear-gradient(to top, #001a1a, #0d3b40, #14757a); box-shadow: inset 0 0 2px rgba(0,0,0,0.5); animation: grow-flower-tree 4s backwards; position: relative; }
        .flower--1 .flower__line { height: 75vmin; animation-delay: 0.3s; }
        .flower--2 .flower__line { height: 65vmin; animation-delay: 0.5s; }
        .flower--3 .flower__line { height: 68vmin; animation-delay: 0.7s; }
        .flower--4 .flower__line { height: 50vmin; animation-delay: 0.9s; }
        .flower--5 .flower__line { height: 53vmin; animation-delay: 1.1s; }
        .flower__line__leaf { position: absolute; transform-origin: bottom center; z-index: 19; --w: 7vmin; --h: calc(var(--w) + 2vmin); width: var(--w); height: var(--h); border-top-right-radius: var(--h); border-bottom-left-radius: var(--h); background-image: linear-gradient(to top, rgba(0, 130, 255, 0.3), var(--blue-rose-main)); }
        .flower__line__leaf--1 { top: 20%; left: 80%; animation: blooming-leaf-right var(--fl-speed) 1.6s backwards; }
        .flower__line__leaf--2 { top: 40%; left: -80%; animation: blooming-leaf-left var(--fl-speed) 1.4s backwards; transform: scaleX(-1); }
        .flower__leafs { position: absolute; top: 0; left: 50%; transform: translate(-50%, -100%); animation: blooming-flower 2s 1.5s backwards; }
        .flower__leaf { position: absolute; bottom: 0; left: 50%; width: 9vmin; height: 12vmin; border-radius: 51% 49% 47% 53%/44% 45% 55% 69%; background-image: linear-gradient(to top, var(--blue-rose-deep), var(--blue-rose-main)); transform-origin: bottom center; opacity: 0.9; box-shadow: inset 0 0 2vmin rgba(255, 255, 255, 0.4), 0 0 1vmin rgba(0, 162, 255, 0.5); animation: petal-glow 4s infinite ease-in-out; }
        .flower__leaf--1 { transform: translate(-10%, 1%) rotateY(40deg) rotateX(-50deg); }
        .flower__leaf--2 { transform: translate(-50%, -4%) rotateX(40deg); }
        .flower__leaf--3 { transform: translate(-90%, 0%) rotateY(45deg) rotateX(50deg); }
        .flower__leaf--4 { width: 8vmin; height: 8vmin; transform-origin: bottom left; border-radius: 4vmin 10vmin 4vmin 4vmin; transform: translate(0%, 18%) rotateX(70deg) rotate(-43deg); background-image: linear-gradient(to top, #0077ff, var(--blue-rose-light)); z-index: 1; opacity: 0.8; }
        .flower__white-circle { position: absolute; left: 50%; top: -2vmin; transform: translateX(-50%); width: 9vmin; height: 4vmin; border-radius: 50%; background-color: #fff; filter: blur(0.5vmin); animation: pulse 3s infinite ease-in-out; box-shadow: 0 0 3vmin #fff, 0 0 6vmin var(--blue-rose-main); }
        .firefly { position: absolute; background: #fffb00; border-radius: 50%; filter: blur(0.2vmin); box-shadow: 0 0 1.5vmin #fffb00; animation: romantic-drift var(--d) infinite linear; opacity: 0; }
        
        @keyframes fade-in-message { to { opacity: 1; top: 12%; } }
        @keyframes bouquet-sway { 0%, 100% { transform: scale(0.8) rotate(-2deg); } 50% { transform: scale(0.8) rotate(2deg); } }
        @keyframes petal-glow { 0%, 100% { filter: brightness(1); } 50% { filter: brightness(1.3); } }
        @keyframes romantic-drift { 0% { transform: translateY(0) translateX(0); opacity: 0; } 20% { opacity: 0.8; } 100% { transform: translateY(calc(var(--y) * -1vmin)) translateX(calc(var(--x) * 1vmin)); opacity: 0; } }
        @keyframes grow-flower-tree { 0% { height: 0; } }
        @keyframes blooming-flower { 0% { transform: translate(-50%, -100%) scale(0); } }
        @keyframes blooming-leaf-right { 0% { transform: rotate(70deg) scale(0); } }
        @keyframes blooming-leaf-left { 0% { transform: rotate(-70deg) scale(0); } }
        @keyframes pulse { 0%, 100% { transform: translateX(-50%) scale(1); opacity: 0.8; } 50% { transform: translateX(-50%) scale(1.1); opacity: 1; } }

        /* --- LETTER (STEP 4) --- */
        .envelope-container { position: relative; width: 280px; height: 180px; cursor: pointer; margin-top: 40px; perspective: 1000px; }
        .envelope-back { position: absolute; width: 100%; height: 100%; background: var(--envelope-color); border-radius: 0 0 15px 15px; z-index: 1; }
        .lid { position: absolute; width: 0; height: 0; border-top: 100px solid var(--envelope-dark); border-left: 140px solid transparent; border-right: 140px solid transparent; top: 0; left: 0; transform-origin: top; transition: transform 0.6s ease; z-index: 10; }
        .envelope-front { position: absolute; width: 0; height: 0; border-right: 140px solid var(--envelope-color); border-bottom: 90px solid var(--envelope-dark); border-left: 140px solid var(--envelope-color); bottom: 0; z-index: 9; border-radius: 0 0 15px 15px; }
        .paper { position: absolute; width: 250px; height: 160px; background: white; left: 15px; top: 15px; opacity: 0; z-index: 2; transition: transform 0.8s ease-in-out, height 0.8s ease-in-out, opacity 0.3s; padding: 25px; box-sizing: border-box; border-radius: 10px; overflow: hidden; }
        .envelope-container.open .lid { transform: rotateX(180deg); z-index: 1; }
        .envelope-container.open .paper { opacity: 1; transform: translateY(-240px); height: 420px; z-index: 100; box-shadow: 0 10px 30px rgba(0,0,0,0.1); }
        .paper-content { font-family: 'Georgia', serif; font-size: 13px; color: #333; line-height: 1.6; overflow-y: auto; height: 100%; text-align: left; }
        .heart-seal { position: absolute; top: 70px; left: 50%; transform: translateX(-50%); font-size: 38px; z-index: 11; transition: 0.3s; }
        .open .heart-seal { opacity: 0; transform: translateX(-50%) scale(0); }

        #planBtn { display: none; margin-top: 20px; }
    </style>
</head>
<body class="not-loaded">

    <audio id="bgMusic" loop>
        <source src="https://www.bensound.com/bensound-music/bensound-love.mp3" type="audio/mpeg">
    </audio>

    <div id="decorations"></div>

    <div id="step1" class="screen active">
        <h1>hello my lovie</h1>
        <button class="primary-btn" onclick="goToStep(2)">yes pogi?</button>
    </div>

    <div id="step2" class="screen">
        <h1>Will you go on a date with me? ✨</h1>
        <div class="btn-container">
            <button id="yesBtn" onclick="goToStep(3)">YES!</button>
            <button id="noBtn" onmouseover="handleInteraction('noBtn', 'yesBtn')" onclick="handleInteraction('noBtn', 'yesBtn')">NO 🥺</button>
        </div>
    </div>

    <div id="step3-container">
        <div class="message">For You<br><span style="font-size: 2.5vmin; letter-spacing: 0.2vmin;">A magical night blooms...</span></div>
        <div class="flowers">
            <div class="flower flower--1"><div class="flower__leafs"><div class="flower__leaf flower__leaf--1"></div><div class="flower__leaf flower__leaf--2"></div><div class="flower__leaf flower__leaf--3"></div><div class="flower__leaf flower__leaf--4"></div><div class="flower__white-circle"></div></div><div class="flower__line"><div class="flower__line__leaf flower__line__leaf--1"></div><div class="flower__line__leaf flower__line__leaf--2"></div></div></div>
            <div class="flower flower--2"><div class="flower__leafs"><div class="flower__leaf flower__leaf--1"></div><div class="flower__leaf flower__leaf--2"></div><div class="flower__leaf flower__leaf--3"></div><div class="flower__leaf flower__leaf--4"></div><div class="flower__white-circle"></div></div><div class="flower__line"><div class="flower__line__leaf flower__line__leaf--1"></div><div class="flower__line__leaf flower__line__leaf--2"></div></div></div>
            <div class="flower flower--3"><div class="flower__leafs"><div class="flower__leaf flower__leaf--1"></div><div class="flower__leaf flower__leaf--2"></div><div class="flower__leaf flower__leaf--3"></div><div class="flower__leaf flower__leaf--4"></div><div class="flower__white-circle"></div></div><div class="flower__line"><div class="flower__line__leaf flower__line__leaf--1"></div><div class="flower__line__leaf flower__line__leaf--2"></div></div></div>
            <div class="flower flower--4"><div class="flower__leafs"><div class="flower__leaf flower__leaf--1"></div><div class="flower__leaf flower__leaf--2"></div><div class="flower__leaf flower__leaf--3"></div><div class="flower__leaf flower__leaf--4"></div><div class="flower__white-circle"></div></div><div class="flower__line"><div class="flower__line__leaf flower__line__leaf--1"></div></div></div>
            <div class="flower flower--5"><div class="flower__leafs"><div class="flower__leaf flower__leaf--1"></div><div class="flower__leaf flower__leaf--2"></div><div class="flower__leaf flower__leaf--3"></div><div class="flower__leaf flower__leaf--4"></div><div class="flower__white-circle"></div></div><div class="flower__line"><div class="flower__line__leaf flower__line__leaf--1"></div></div></div>
            <div class="firefly" style="left: -15vmin; bottom: 5vmin; --x: 20; --y: 60; --d: 8s; width: 1.1vmin; height: 1.1vmin;"></div>
            <div class="firefly" style="left: 25vmin; bottom: 10vmin; --x: -25; --y: 50; --d: 10s; width: 0.8vmin; height: 0.8vmin;"></div>
            <div class="firefly" style="left: 5vmin; bottom: 20vmin; --x: 15; --y: 40; --d: 7s; width: 1.3vmin; height: 1.3vmin;"></div>
            <div class="firefly" style="left: -35vmin; bottom: 15vmin; --x: 30; --y: 65; --d: 9s; width: 0.9vmin; height: 0.9vmin;"></div>
        </div>
        <button onclick="goToStep(4)" style="position:absolute; bottom:20px; z-index:2000; background:var(--blue-rose-main); color:white;">Read my letter 💌</button>
    </div>

    <div id="step4" class="screen">
        <h1 style="font-size: 22px;">For My Lovie 💖</h1>
        <div class="envelope-container" id="env" onclick="openLetter()">
            <div class="heart-seal">💙</div>
            <div class="lid"></div>
            <div class="envelope-back"></div>
            <div class="envelope-front"></div>
            <div class="paper">
                <div class="paper-content">
                    <h3 style="text-align:center; color: var(--primary-color); margin-top:0;">Hi Lovie! 👋</h3>
                    <p>
                        Hello, my beautiful lovie. Thank you for making my life colorful, just like your mood swings HEHEHE. You know I love you, and I’ll never get tired of saying it, even if you do get bored with hearing it.<br><br>
                        LDR? Nah, it’s nothing when you’re the one I’m fighting for. It’s always worth it, lovie, because it’s you. After this long-distance phase, everything we’ve been through will be worth it, and we’ll finally be together—until you get tired of seeing my face.<br><br>
                        I’m so sorry, lovie, when I forget our monthsary and when I can’t do anything or give you something. I know we can’t always celebrate our occasions and monthsaries while we’re far from each other. But please let me make it up to you when we finally meet and spend time together—I promise I will.<br><br>
                        I miss you so much, and I will always love you, my lovie.<br><br>
                        <strong>-your lovie, rainier</strong>
                    </p>
                </div>
            </div>
        </div>
        <button id="planBtn" class="primary-btn" onclick="goToStep(5)">for our plan</button>
        <p id="tapPrompt" style="margin-top: 60px; font-size: 14px; color: var(--blue-rose-light); font-weight: bold;">(Tap to open the letter)</p>
    </div>

    <div id="step5" class="screen">
        <h1 style="font-size: 20px; line-height: 1.5;">Oh, I’ve got plans for when you come home to me 😉,<br>just tell me in advance</h1>
        <p style="color: var(--blue-rose-light); font-style: italic; margin-bottom: 10px;">it's a secret</p>
        <h1 style="color: var(--primary-color); font-size: 26px;">I love you my lovieee</h1>
        
        <div class="btn-container">
            <button id="yesBtn2" onclick="alert('I love you more, lovie! ❤️')">Iloveyoutoooo</button>
            <button id="noBtn2" onmouseover="handleInteraction('noBtn2', 'yesBtn2')" onclick="handleInteraction('noBtn2', 'yesBtn2')">I hate you</button>
        </div>
    </div>

    <script>
        const decor = document.getElementById('decorations');
        for(let i=0; i<30; i++) {
            const s = document.createElement('div');
            s.className = 'sparkle';
            s.style.left = Math.random() * 100 + 'vw';
            s.style.top = Math.random() * 100 + 'vh';
            s.style.width = s.style.height = Math.random() * 4 + 2 + 'px';
            s.style.setProperty('--duration', Math.random() * 3 + 2 + 's');
            decor.appendChild(s);
        }

        let scales = { yesBtn: 1, noBtn: 1, yesBtn2: 1, noBtn2: 1 };

        function handleInteraction(noId, yesId) {
            const noBtn = document.getElementById(noId);
            const yesBtn = document.getElementById(yesId);
            const x = Math.floor(Math.random() * 160 - 80);
            const y = Math.floor(Math.random() * 160 - 80);
            
            scales[noId] = Math.max(0.2, scales[noId] - 0.1); 
            scales[yesId] += 0.2;
            
            noBtn.style.transform = `translate(${x}px, ${y}px) scale(${scales[noId]})`;
            yesBtn.style.transform = `scale(${scales[yesId]})`;
        }

        function openLetter() {
            document.getElementById('env').classList.add('open');
            document.getElementById('planBtn').style.display = 'block';
            document.getElementById('tapPrompt').style.display = 'none';
        }

        function goToStep(s) {
            // PLAY MUSIC ON FIRST INTERACTION
            const music = document.getElementById('bgMusic');
            if (music && music.paused) {
                music.volume = 0.5; // Set volume to 50%
                music.play().catch(e => console.log("Music play blocked by browser."));
            }

            document.querySelectorAll('.screen').forEach(scr => scr.style.display = 'none');
            document.getElementById('step3-container').style.display = 'none';

            if(s === 3) {
                document.getElementById('step3-container').style.display = 'flex';
                document.body.classList.remove("not-loaded");
            } else {
                const target = document.getElementById('step' + s);
                if(target) {
                    target.style.display = 'flex';
                    target.classList.add('active');
                }
            }
        }
    </script>
</body>
</html>
