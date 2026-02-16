<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Cat-Man: Ghost Dogs</title>
    <style>
        body { background: #0a0a0a; color: #ffcc00; display: flex; flex-direction: column; align-items: center; font-family: sans-serif; margin: 0; overflow: hidden; touch-action: none; }
        #game { background: #0e1a0e; border: 4px solid #333; width: 320px; height: 320px; display: none; margin-top: 10px; border-radius: 12px; }
        .ui { margin-top: 10px; font-size: 18px; font-weight: bold; width: 90%; display: flex; justify-content: space-between; }
        #startBtn { margin-top: 100px; padding: 20px 40px; background: #28a745; color: white; font-size: 24px; border-radius: 15px; border: none; cursor: pointer; }
        .controls-container { display: flex; justify-content: space-between; align-items: center; width: 95%; max-width: 450px; padding: 15px; margin-top: 15px; }
        .d-pad-base { background: rgba(255, 255, 255, 0.05); padding: 10px; border-radius: 50%; display: grid; grid-template-areas: ". up ." "left . right" ". down ."; gap: 8px; }
        .btn { width: 55px; height: 55px; background: #222; color: #888; display: flex; align-items: center; justify-content: center; border-radius: 50%; font-size: 24px; border: 2px solid #444; }
        .btn:active { background: #444; color: #fff; border-color: #ffcc00; }
        #up { grid-area: up; } #down { grid-area: down; } #left { grid-area: left; } #right { grid-area: right; }
        #jump { width: 85px; height: 85px; background: #440000; border: 3px solid #ff4444; border-radius: 50%; font-size: 16px; font-weight: bold; color: #ff4444; }
    </style>
</head>
<body>
    <div class="ui">
        <div>LVL: <span id="lvl">1</span></div>
        <div style="color:#ff4444;"><span id="lives">❤️❤️❤️</span></div>
        <div>YARN: <span id="cnt">0</span></div>
    </div>
    <button id="startBtn">START GAME</button>
    <canvas id="game" width="400" height="400"></canvas>

    <div class="controls-container">
        <div class="d-pad-base">
            <div class="btn" id="up">↑</div><div class="btn" id="left">←</div><div class="btn" id="right">→</div><div class="btn" id="down">↓</div>
        </div>
        <div class="action-base"><div class="btn" id="jump">JUMP</div></div>
    </div>

    <script>
        const canvas = document.getElementById('game');
        const ctx = canvas.getContext('2d');
        const startBtn = document.getElementById('startBtn');
        let level = 1, lives = 3, yarn = [], powerTimer = 0, running = false, frame = 0, invinc = 0;
        let cat = { x: 1, y: 1, dx: 0, dy: 0, nextDx: 0, nextDy: 0 };
        let dogs = [];
        let maze = [];
        let gameInterval;

        const breedProfiles = [
            { body: "#C19A6B", ears: "#8B4513", type: "floppy" },
            { body: "#444444", ears: "#1a1a1a", type: "floppy" },
            { body: "#D2B48C", ears: "#A0522D", type: "pointy" },
            { body: "#999999", ears: "#4d4d4d", type: "pointy" }
        ];

        function drawDog(d) {
            // If recently eaten, flash like a ghost
            if (d.eatenTimer > 0 && frame % 4 < 2) return;
            
            const px = d.x * 40 + 20, py = d.y * 40 + 20;
            const cycle = frame * 0.6;
            const legMove = Math.sin(cycle) * 10;
            const bob = Math.abs(Math.cos(cycle)) * 3;
            
            let color = d.profile.body;
            if (powerTimer > 0) color = (powerTimer < 15 && frame % 4 < 2) ? "white" : "#2222ff";
            if (d.eatenTimer > 0) color = "rgba(255,255,255,0.3)"; // Ghostly translucent when retreating

            ctx.save();
            ctx.translate(px, py - bob);
            if (d.dx < 0) ctx.scale(-1, 1);
            ctx.fillStyle = color;
            ctx.fillRect(-11 + legMove * 0.5, 5, 5, 8); ctx.fillRect(-4 - legMove * 0.5, 5, 5, 8);
            ctx.fillRect(4 - legMove * 0.5, 5, 5, 8); ctx.fillRect(11 + legMove * 0.5, 5, 5, 8);
            ctx.beginPath(); ctx.ellipse(0, 0, 16, 11, 0, 0, Math.PI * 2); ctx.fill();
            ctx.translate(14, -6);
            ctx.beginPath(); ctx.ellipse(0, 0, 12, 10, 0, 0, Math.PI * 2); ctx.fill();
            
            ctx.fillStyle = (powerTimer > 0) ? "#fff" : d.profile.ears;
            if (d.profile.type === "floppy") ctx.beginPath(), ctx.ellipse(-6, 2, 5, 11, 0.2, 0, Math.PI * 2), ctx.fill();
            else ctx.beginPath(), ctx.moveTo(-6, -6), ctx.lineTo(-2, -18), ctx.lineTo(4, -6), ctx.fill();
            
            ctx.fillStyle = "white"; ctx.beginPath(); ctx.arc(4, -2, 2.5, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = "black"; ctx.beginPath(); ctx.arc(5, -2, 1.5, 0, Math.PI * 2); ctx.fill();
            ctx.restore();
        }

        function drawCat(x, y, dx, dy, isPowered, isInvinc) {
            if (isInvinc && frame % 4 < 2) return;
            const px = x * 40 + 20, py = y * 40 + 20;
            const cycle = (dx !== 0 || dy !== 0) ? frame * 0.6 : 0;
            const legMove = Math.sin(cycle) * 10;
            const bob = Math.abs(Math.cos(cycle)) * 4;
            const color = isPowered ? "#ffd700" : "#ff8c00";
            ctx.save();
            ctx.translate(px, py - bob);
            if (dx < 0) ctx.scale(-1, 1);
            ctx.strokeStyle = color; ctx.lineWidth = 3;
            ctx.beginPath(); ctx.moveTo(-10, 2); ctx.quadraticCurveTo(-20, -15, -10, -20); ctx.stroke();
            ctx.fillStyle = color;
            ctx.fillRect(-10 + legMove * 0.5, 5, 3, 8); ctx.fillRect(-5 - legMove * 0.5, 5, 3, 8);
            ctx.fillRect(5 - legMove * 0.5, 5, 3, 8); ctx.fillRect(10 + legMove * 0.5, 5, 3, 8);
            ctx.beginPath(); ctx.ellipse(0, 0, 13, 8, 0, 0, Math.PI * 2); ctx.fill();
            ctx.translate(12, -8); ctx.beginPath(); ctx.arc(0, 0, 9, 0, Math.PI * 2); ctx.fill();
            ctx.beginPath(); ctx.moveTo(-6, -6); ctx.lineTo(-2, -15); ctx.lineTo(2, -6); ctx.fill();
            ctx.beginPath(); ctx.moveTo(2, -6); ctx.lineTo(6, -15); ctx.lineTo(10, -6); ctx.fill();
            ctx.restore();
        }

        function initLevel() {
            maze = [[1,1,1,1,1,1,1,1,1,1],[1,0,0,0,1,0,0,0,2,1],[1,0,1,0,1,0,1,1,0,1],[1,0,1,0,0,0,0,1,0,1],[1,0,0,0,1,0,0,0,0,1],[1,0,1,0,1,1,1,1,0,1],[1,0,1,0,0,0,0,0,0,1],[1,0,1,1,1,1,0,1,0,1],[1,0,0,2,0,0,0,0,0,1],[1,1,1,1,1,1,1,1,1,1]];
            yarn = [];
            maze.forEach((r, y) => r.forEach((c, x) => { if (c===0||c===2) yarn.push({x, y, type: c===2?'🐟':'🧶'}); }));
            dogs = [];
            let dogCount = Math.min(4, level);
            for(let i=0; i<dogCount; i++) {
                dogs.push({x:8-i, y:8, dx:-1, dy:0, profile: breedProfiles[i % breedProfiles.length], eatenTimer: 0});
            }
            cat.x = 1; cat.y = 1; cat.dx = 0; cat.dy = 0; cat.nextDx = 0; cat.nextDy = 0;
            if (gameInterval) clearInterval(gameInterval);
            gameInterval = setInterval(update, Math.max(140, 300 - (level * 40)));
        }

        function update() {
            if (!running) return;
            frame++; if (invinc > 0) invinc--; if (powerTimer > 0) powerTimer--;

            if (cat.nextDx !== 0 || cat.nextDy !== 0) {
                let tx = cat.x + cat.nextDx, ty = cat.y + cat.nextDy;
                if (maze[ty] && maze[ty][tx] !== 1) { cat.dx = cat.nextDx; cat.dy = cat.nextDy; cat.nextDx = 0; cat.nextDy = 0; }
            }
            let nx = cat.x + cat.dx, ny = cat.y + cat.dy;
            if (maze[ny] && maze[ny][nx] !== 1) { cat.x = nx; cat.y = ny; }

            yarn = yarn.filter(y => { if (y.x === cat.x && y.y === cat.y) { if (y.type === '🐟') powerTimer = 60; return false; } return true; });
            
            if (frame % 2 === 0) {
                dogs.forEach(d => {
                    if (d.eatenTimer > 0) {
                        d.eatenTimer--;
                        if (d.eatenTimer === 0) { d.x = 8; d.y = 8; } // Finish retreat
                        return;
                    }

                    let dirs = [{x:1,y:0},{x:-1,y:0},{x:0,y:1},{x:0,y:-1}].filter(dir => maze[d.y+dir.y][d.x+dir.x] !== 1);
                    let aggression = powerTimer > 0 ? 0 : Math.min(0.8, level * 0.2); 
                    
                    if (Math.random() < aggression) {
                        dirs.sort((a, b) => (Math.abs((d.x+a.x)-cat.x) + Math.abs((d.y+a.y)-cat.y)) - (Math.abs((d.x+b.x)-cat.x) + Math.abs((d.y+b.y)-cat.y)));
                    }
                    let p = dirs[0];
                    if (Math.random() > aggression) p = dirs[Math.floor(Math.random()*dirs.length)];
                    if(p) { d.dx = p.x; d.dy = p.y; d.x += p.x; d.y += p.y; }

                    if (d.x === cat.x && d.y === cat.y) {
                        if (powerTimer > 0) { d.eatenTimer = 15; } // Flash and retreat
                        else if (invinc === 0) { lives--; invinc = 30; cat.x = 1; cat.y = 1; if (lives <= 0) location.reload(); }
                    }
                });
            }
            if (yarn.filter(y => y.type === '🧶').length === 0) { level++; initLevel(); }
            
            ctx.clearRect(0, 0, 400, 400);
            maze.forEach((row, y) => row.forEach((cell, x) => { 
                if (cell === 1) {
                    ctx.fillStyle = ["#5d3a1a", "#7a1a1a", "#2a2a2a"][(level-1)%3];
                    ctx.fillRect(x*40, y*40, 40, 40);
                }
            }));
            yarn.forEach(y => { 
                ctx.save(); ctx.translate(y.x*40+20, y.y*40+25);
                ctx.font = y.type === '🧶' ? "12px Arial" : "20px Arial";
                ctx.textAlign = "center"; ctx.fillText(y.type, 0, 0); ctx.restore();
            });

            drawCat(cat.x, cat.y, cat.dx, cat.dy, powerTimer > 0, invinc > 0);
            dogs.forEach(d => drawDog(d));
            document.getElementById('lives').innerText = "❤️".repeat(lives);
            document.getElementById('cnt').innerText = yarn.filter(y=>y.type==='🧶').length;
            document.getElementById('lvl').innerText = level;
        }

        const ctrl = (id, x, y, j = false) => {
            document.getElementById(id).addEventListener('touchstart', (e) => {
                e.preventDefault(); if (j) { let jx = cat.x + cat.dx * 2, jy = cat.y + cat.dy * 2; if (maze[jy] && maze[jy][jx] !== 1) { cat.x = jx; cat.y = jy; } } else { cat.nextDx = x; cat.nextDy = y; }
            });
        };
        ctrl('up', 0, -1); ctrl('down', 0, 1); ctrl('left', -1, 0); ctrl('right', 1, 0); ctrl('jump', 0, 0, true);
        startBtn.onclick = () => { running = true; startBtn.style.display = "none"; canvas.style.display = "block"; initLevel(); };
    </script>
</body>
</html>

