<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Harvest Valley Web</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #2c3e50;
            color: white;
            display: flex;
            flex-direction: column;
            align-items: center;
            margin: 0;
            padding: 20px;
            user-select: none;
        }
        h1 { margin: 0 0 10px 0; color: #f1c40f; text-shadow: 2px 2px #000; }
        #hud {
            display: flex;
            gap: 20px;
            background: #34495e;
            padding: 10px 25px;
            border-radius: 10px;
            margin-bottom: 15px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.3);
            font-weight: bold;
        }
        .stat { display: flex; align-items: center; gap: 5px; }
        #game-container {
            position: relative;
            border: 6px solid #8e44ad;
            border-radius: 8px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.5);
        }
        canvas { display: block; background-color: #7bed9f; cursor: pointer; }
        #toolbar {
            display: flex;
            gap: 10px;
            margin-top: 15px;
            flex-wrap: wrap;
            justify-content: center;
        }
        button {
            padding: 10px 15px;
            font-size: 14px;
            font-weight: bold;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            background: #ecf0f1;
            color: #2c3e50;
            transition: transform 0.1s, background 0.2s;
        }
        button:hover { background: #bdc3c7; }
        button.active {
            background: #f39c12;
            color: white;
            transform: scale(1.05);
            box-shadow: 0 0 10px rgba(243, 156, 18, 0.7);
        }
        #shop {
            margin-top: 15px;
            background: #34495e;
            padding: 15px;
            border-radius: 10px;
            display: flex;
            gap: 15px;
            align-items: center;
        }
        .btn-sleep { background: #9b59b6; color: white; }
        .btn-sleep:hover { background: #8e44ad; }
        .btn-sell { background: #2ecc71; color: white; }
        .btn-sell:hover { background: #27ae60; }
        #log { margin-top: 10px; color: #f1c40f; font-size: 14px; height: 20px; }
    </style>
</head>
<body>

    <h1>🌻 Harvest Valley</h1>

    <div id="hud">
        <div class="stat">📅 Hari: <span id="day">1</span></div>
        <div class="stat">💰 Emas: <span id="gold">100</span>G</div>
        <div class="stat">⚡ Energi: <span id="energy">100</span>/100</div>
        <div class="stat">🌱 Bibit Lobak: <span id="seeds-turnip">3</span></div>
        <div class="stat">🌽 Bibit Jagung: <span id="seeds-corn">0</span></div>
        <div class="stat">🧺 Panen: <span id="inventory">0</span></div>
    </div>

    <div id="game-container">
        <canvas id="farmCanvas" width="600" height="400"></canvas>
    </div>

    <div id="log">Klik petak tanah untuk menggunakan alat yang dipilih!</div>

    <div id="toolbar">
        <button id="tool-hoe" class="active" onclick="selectTool('hoe')">⛏️ Cangkul</button>
        <button id="tool-water" onclick="selectTool('water')">💧 Siram</button>
        <button id="tool-turnip" onclick="selectTool('turnip')">🌱 Tanam Lobak</button>
        <button id="tool-corn" onclick="selectTool('corn')">🌽 Tanam Jagung</button>
        <button id="tool-harvest" onclick="selectTool('harvest')">🌾 Panen</button>
        <button class="btn-sleep" onclick="sleep()">🛌 Tidur (Ganti Hari)</button>
    </div>

    <div id="shop">
        <span>🏪 <b>Toko Desa:</b></span>
        <button onclick="buySeed('turnip', 20)">Beli Bibit Lobak (20G)</button>
        <button onclick="buySeed('corn', 50)">Beli Bibit Jagung (50G)</button>
        <button class="btn-sell" onclick="sellAll()">💰 Jual Semua Panen</button>
    </div>

    <script>
        const canvas = document.getElementById('farmCanvas');
        const ctx = canvas.getContext('2d');
        const TILE_SIZE = 50;
        const COLS = canvas.width / TILE_SIZE;
        const ROWS = canvas.height / TILE_SIZE;

        // State Game (Muat dari penyimpanan lokal jika ada)
        let state = JSON.parse(localStorage.getItem('harvestSave')) || {
            day: 1,
            gold: 100,
            energy: 100,
            seeds: { turnip: 3, corn: 0 },
            harvested: { turnip: 0, corn: 0 },
            grid: Array.from({ length: ROWS }, () => 
                Array.from({ length: COLS }, () => ({
                    tilled: false,
                    watered: false,
                    crop: null, // 'turnip' atau 'corn'
                    growth: 0   // 0 = bibit, 1 = tumbuh, 2 = siap panen
                }))
            )
        };

        let currentTool = 'hoe';

        function saveGame() {
            localStorage.setItem('harvestSave', JSON.stringify(state));
        }

        function log(msg) {
            document.getElementById('log').innerText = msg;
        }

        function updateHUD() {
            document.getElementById('day').innerText = state.day;
            document.getElementById('gold').innerText = state.gold;
            document.getElementById('energy').innerText = state.energy;
            document.getElementById('seeds-turnip').innerText = state.seeds.turnip;
            document.getElementById('seeds-corn').innerText = state.seeds.corn;
            document.getElementById('inventory').innerText = state.harvested.turnip + state.harvested.corn;
        }

        function selectTool(tool) {
            currentTool = tool;
            document.querySelectorAll('#toolbar button').forEach(btn => btn.classList.remove('active'));
            const activeBtn = document.getElementById('tool-' + tool);
            if (activeBtn) activeBtn.classList.add('active');
        }

        // Interaksi Klik Lahan
        canvas.addEventListener('click', (e) => {
            const rect = canvas.getBoundingClientRect();
            const col = Math.floor((e.clientX - rect.left) / TILE_SIZE);
            const row = Math.floor((e.clientY - rect.top) / TILE_SIZE);
            const tile = state.grid[row][col];

            if (currentTool === 'hoe') {
                if (state.energy < 5) return log("Energi habis! Tidurlah untuk memulihkan energi.");
                if (!tile.tilled) {
                    tile.tilled = true;
                    state.energy -= 5;
                    log("Tanah berhasil dicangkul.");
                }
            } 
            else if (currentTool === 'water') {
                if (state.energy < 3) return log("Energi habis!");
                if (tile.tilled && !tile.watered) {
                    tile.watered = true;
                    state.energy -= 3;
                    log("Tanah disiram.");
                }
            } 
            else if (currentTool === 'turnip' || currentTool === 'corn') {
                if (!tile.tilled) return log("Cangkul tanah terlebih dahulu!");
                if (tile.crop) return log("Sudah ada tanaman di petak ini.");
                if (state.seeds[currentTool] <= 0) return log("Bibit habis! Beli di Toko Desa.");
                
                tile.crop = currentTool;
                tile.growth = 0;
                state.seeds[currentTool]--;
                log(`Menanam bibit ${currentTool === 'turnip' ? 'Lobak' : 'Jagung'}.`);
            } 
            else if (currentTool === 'harvest') {
                const maxGrowth = tile.crop === 'turnip' ? 2 : 3;
                if (tile.crop && tile.growth >= maxGrowth) {
                    state.harvested[tile.crop]++;
                    log(`Memanen 1 ${tile.crop === 'turnip' ? 'Lobak' : 'Jagung'}!`);
                    tile.crop = null;
                    tile.growth = 0;
                } else {
                    log("Belum ada tanaman yang siap panen di sini.");
                }
            }

            updateHUD();
            draw();
            saveGame();
        });

        // Ganti Hari (Tidur)
        function sleep() {
            state.day++;
            state.energy = 100;

            for (let r = 0; r < ROWS; r++) {
                for (let c = 0; c < COLS; c++) {
                    let tile = state.grid[r][c];
                    if (tile.crop && tile.watered) {
                        tile.growth++;
                    }
                    tile.watered = false; // Tanah kering kembali keesokan harinya
                }
            }
            log(`Selamat pagi! Hari ke-${state.day}. Tanaman yang disiram kemarin telah tumbuh.`);
            updateHUD();
            draw();
            saveGame();
        }

        // Fitur Toko
        function buySeed(type, price) {
            if (state.gold >= price) {
                state.gold -= price;
                state.seeds[type]++;
                log(`Membeli 1 bibit ${type === 'turnip' ? 'Lobak' : 'Jagung'}.`);
                updateHUD();
                saveGame();
            } else {
                log("Emas tidak cukup!");
            }
        }

        function sellAll() {
            const total = (state.harvested.turnip * 45) + (state.harvested.corn * 110);
            if (total === 0) return log("Tidak ada hasil panen untuk dijual.");
            
            state.gold += total;
            state.harvested.turnip = 0;
            state.harvested.corn = 0;
            log(`Semua panen terjual seharga ${total}G!`);
            updateHUD();
            saveGame();
        }

        // Render Grafis
        function draw() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            for (let r = 0; r < ROWS; r++) {
                for (let c = 0; c < COLS; c++) {
                    const x = c * TILE_SIZE;
                    const y = r * TILE_SIZE;
                    const tile = state.grid[r][c];

                    // Warna Dasar Rumput / Tanah
                    if (!tile.tilled) {
                        ctx.fillStyle = (r + c) % 2 === 0 ? '#7bed9f' : '#70a1ff33';
                        ctx.fillStyle = '#2ed573';
                    } else {
                        ctx.fillStyle = tile.watered ? '#573b26' : '#a47148';
                    }
                    ctx.fillRect(x, y, TILE_SIZE, TILE_SIZE);

                    // Garis Petak
                    ctx.strokeStyle = 'rgba(0,0,0,0.15)';
                    ctx.strokeRect(x, y, TILE_SIZE, TILE_SIZE);

                    // Gambar Tanaman
                    if (tile.crop) {
                        ctx.font = '28px Arial';
                        ctx.textAlign = 'center';
                        ctx.textBaseline = 'middle';
                        let emoji = '🌱';

                        if (tile.crop === 'turnip') {
                            if (tile.growth === 1) emoji = '🌿';
                            if (tile.growth >= 2) emoji = '🥬';
                        } else if (tile.crop === 'corn') {
                            if (tile.growth === 1) emoji = '🌿';
                            if (tile.growth === 2) emoji = '🌾';
                            if (tile.growth >= 3) emoji = '🌽';
                        }
                        ctx.fillText(emoji, x + TILE_SIZE / 2, y + TILE_SIZE / 2);
                    }
                }
            }
        }

        // Inisialisasi
        updateHUD();
        draw();
    </script>
</body>
</html>
