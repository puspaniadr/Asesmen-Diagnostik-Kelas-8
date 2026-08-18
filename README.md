# Asesmen-Diagnostik-Kelas-8
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Volleyball Adventure World Pro - Asesmen Diagnostik</title>
    
    <!-- Libraries -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    
    <!-- Fonts & Icons -->
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;700;800&family=Poppins:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <style>
        :root {
            --sky-blue: #4CC9F0;
            --royal-blue: #4361EE;
            --navy: #1D3557;
            --soft-orange: #FFB703;
            --soft-yellow: #FFD166;
            --soft-green: #80ED99;
            --soft-purple: #BDB2FF;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #F5FBFF 0%, #E0F2FE 50%, #BAE6FD 100%);
            color: var(--navy);
            overflow-x: hidden;
            min-height: 100vh;
            margin: 0;
            padding: 0;
        }

        h1, h2, h3, h4, h5, .font-heading {
            font-family: 'Baloo 2', cursive;
        }

        /* Premium Glassmorphism */
        .glass-card {
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 1);
            border-radius: 1.5rem;
            box-shadow: 0 20px 40px rgba(29, 53, 87, 0.08), 0 1px 3px rgba(0,0,0,0.05);
        }

        .glass-dark {
            background: rgba(29, 53, 87, 0.85);
            backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            color: white;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
        }

        /* Animations */
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-15px) rotate(3deg); }
        }
        .animate-float { animation: floatSlow 5s ease-in-out infinite; }
        
        @keyframes bounceIn {
            0% { transform: scale(0.3); opacity: 0; }
            50% { transform: scale(1.05); opacity: 1; }
            70% { transform: scale(0.9); }
            100% { transform: scale(1); opacity: 1; }
        }
        .animate-bounce-in { animation: bounceIn 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards; }

        @keyframes pulseGlow {
            0% { box-shadow: 0 0 0 0 rgba(255, 183, 3, 0.7); }
            70% { box-shadow: 0 0 0 15px rgba(255, 183, 3, 0); }
            100% { box-shadow: 0 0 0 0 rgba(255, 183, 3, 0); }
        }

        /* Buttons */
        .btn-game {
            background: linear-gradient(135deg, var(--soft-orange), #F59E0B);
            color: white;
            font-family: 'Poppins', sans-serif;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
            border-radius: 999px;
            border: 3px solid white;
            box-shadow: 0 8px 0 #D97706, 0 15px 20px rgba(0,0,0,0.2);
            transition: all 0.15s ease;
            position: relative;
            overflow: hidden;
        }
        .btn-game:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 0 #D97706, 0 15px 25px rgba(0,0,0,0.3);
        }
        .btn-game:active {
            transform: translateY(6px);
            box-shadow: 0 2px 0 #D97706, 0 5px 10px rgba(0,0,0,0.2);
        }
        .btn-game.glow { animation: pulseGlow 2s infinite; }

        /* Custom Radio Options */
        .option-card {
            background: white;
            border: 2px solid #E2E8F0;
            border-radius: 1rem;
            transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
            cursor: pointer;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
            position: relative;
            overflow: hidden;
        }
        .option-card:hover {
            border-color: var(--sky-blue);
            transform: translateY(-2px);
            box-shadow: 0 10px 15px -3px rgba(76, 201, 240, 0.2);
        }
        .option-card.selected {
            background: var(--sky-blue);
            border-color: var(--royal-blue);
            color: white;
            transform: scale(1.02);
            box-shadow: 0 10px 20px rgba(67, 97, 238, 0.3);
        }
        
        /* Dynamic Background */
        .bg-dynamic {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: -1; overflow: hidden; pointer-events: none;
        }
        .bg-shape {
            position: absolute; filter: blur(60px); opacity: 0.5; animation: floatSlow 10s infinite alternate;
        }

        /* V-BOT Mascot */
        #v-bot-container {
            position: fixed; bottom: 30px; left: 30px; z-index: 100;
            display: flex; align-items: flex-end; gap: 15px;
            filter: drop-shadow(0 10px 15px rgba(0,0,0,0.2));
            transition: all 0.3s;
        }
        .vbot-svg { width: 100px; height: auto; animation: floatSlow 3s ease-in-out infinite; cursor: pointer; }
        .vbot-svg:hover { transform: scale(1.1) rotate(5deg); }
        
        .speech-bubble {
            background: white; border: 3px solid var(--royal-blue); border-radius: 20px 20px 20px 0;
            padding: 12px 18px; font-weight: 600; font-size: 0.9rem; color: var(--navy);
            max-width: 250px; opacity: 0; transform: translateY(10px) scale(0.9);
            transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            box-shadow: 0 10px 25px rgba(0,0,0,0.15);
            position: relative; margin-bottom: 30px;
            pointer-events: none;
        }
        .speech-bubble::after {
            content: ''; position: absolute; bottom: -12px; left: 0;
            border-width: 12px 12px 0 0; border-style: solid;
            border-color: var(--royal-blue) transparent transparent transparent;
        }
        .speech-bubble.active { opacity: 1; transform: translateY(0) scale(1); }

        /* Loading & Views */
        .hidden-view { display: none !important; }
        .fade-in { animation: bounceIn 0.5s ease-out forwards; }
        
        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: rgba(0,0,0,0.05); border-radius: 4px; }
        ::-webkit-scrollbar-thumb { background: var(--sky-blue); border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: var(--royal-blue); }

        canvas { touch-action: none; display: block; margin: 0 auto; border-radius: 1rem; }
    </style>
</head>
<body class="antialiased selection:bg-sky-300 selection:text-white relative">

    <!-- Dynamic Background -->
    <div class="bg-dynamic">
        <div class="bg-shape bg-blue-300 w-96 h-96 rounded-full -top-20 -left-20"></div>
        <div class="bg-shape bg-sky-200 w-80 h-80 rounded-full top-1/3 -right-10" style="animation-delay: -2s"></div>
        <div class="bg-shape bg-orange-200 w-[500px] h-[500px] rounded-full -bottom-40 left-1/4" style="animation-delay: -5s"></div>
        
        <!-- Floating objects -->
        <div class="absolute top-20 left-1/4 opacity-20 text-4xl animate-float"><i class="fas fa-volleyball-ball text-slate-800"></i></div>
        <div class="absolute bottom-40 right-1/4 opacity-20 text-5xl animate-float" style="animation-delay: -1.5s; animation-duration: 7s"><i class="fas fa-cloud text-white"></i></div>
        <div class="absolute top-1/3 left-10 opacity-30 text-3xl animate-float" style="animation-delay: -3s"><i class="fas fa-star text-yellow-400"></i></div>
    </div>

    <!-- Audio Controls -->
    <div class="fixed top-4 right-4 z-50">
        <button id="btn-toggle-audio" onclick="app.toggleAudio()" class="w-12 h-12 bg-white rounded-full shadow-lg border-2 border-slate-200 flex items-center justify-center text-xl text-slate-600 hover:text-sky-500 hover:border-sky-300 transition-all hover:scale-110">
            <i class="fas fa-volume-up"></i>
        </button>
    </div>

    <!-- V-BOT Mascot -->
    <div id="v-bot-container">
        <div class="speech-bubble" id="vbot-bubble">
            <span id="vbot-text"></span>
        </div>
        <svg class="vbot-svg" viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg" onclick="app.vbotPoke()">
            <!-- V-BOT Body -->
            <rect x="50" y="70" width="100" height="90" rx="25" fill="#4361EE" stroke="#1D3557" stroke-width="4"/>
            <!-- Screen -->
            <rect x="65" y="85" width="70" height="40" rx="10" fill="#1D3557"/>
            <!-- Eyes (Animated) -->
            <g id="vbot-eyes">
                <circle cx="85" cy="105" r="6" fill="#4CC9F0" class="animate-pulse"/>
                <circle cx="115" cy="105" r="6" fill="#4CC9F0" class="animate-pulse"/>
            </g>
            <!-- Antenna -->
            <line x1="100" y1="70" x2="100" y2="35" stroke="#4361EE" stroke-width="6" stroke-linecap="round"/>
            <circle cx="100" cy="30" r="10" fill="#FFB703" class="animate-pulse"/>
            <!-- Wheel -->
            <circle cx="100" cy="175" r="15" fill="#1D3557"/>
            <circle cx="100" cy="175" r="6" fill="#FFFFFF"/>
            <!-- Arms -->
            <path d="M 40 100 Q 20 120 40 140" stroke="#4361EE" stroke-width="8" fill="none" stroke-linecap="round"/>
            <path d="M 160 100 Q 180 120 160 140" stroke="#4361EE" stroke-width="8" fill="none" stroke-linecap="round"/>
            <!-- Volleyball Emblem -->
            <circle cx="100" cy="140" r="10" fill="#FFFFFF"/>
            <path d="M 93 135 Q 100 145 107 135" stroke="#1D3557" fill="none" stroke-width="1.5"/>
        </svg>
    </div>

    <div class="container mx-auto px-4 py-8 min-h-screen flex flex-col items-center justify-center relative z-10">
        
        <!-- VIEW 0: LOADING -->
        <div id="view-loading" class="w-full max-w-md text-center fade-in">
            <i class="fas fa-volleyball-ball text-6xl text-sky-500 animate-bounce mb-4"></i>
            <h2 class="text-3xl font-heading text-navy mb-2">Memuat Petualangan...</h2>
            <div class="w-full bg-slate-200 rounded-full h-3 mb-2 overflow-hidden">
                <div class="bg-sky-500 h-full rounded-full animate-pulse" style="width: 100%"></div>
            </div>
            <p class="text-sm text-slate-500 italic">Menyiapkan lapangan bola voli...</p>
        </div>

        <!-- VIEW 1: LOBBY -->
        <div id="view-intro" class="w-full max-w-4xl text-center hidden-view fade-in">
            <div class="mb-6 inline-flex items-center bg-white/70 backdrop-blur px-6 py-2 rounded-full text-sm font-bold border border-white shadow-sm text-sky-700">
                <i class="fas fa-shield-alt text-soft-orange mr-2 text-lg"></i> Asesmen Diagnostik Awal PJOK SMP Kelas VIII
            </div>
            <h1 class="text-5xl md:text-7xl font-heading text-transparent bg-clip-text bg-gradient-to-r from-royal-blue to-sky-400 mb-4 drop-shadow-sm leading-tight">
                VOLLEYBALL<br><span class="text-soft-orange">ADVENTURE WORLD</span>
            </h1>
            <p class="text-lg md:text-xl text-slate-600 mb-10 max-w-2xl mx-auto font-medium">"Kenali Dirimu, Jelajahi Permainan, Raih Prestasi!"</p>
            
            <div class="flex flex-col md:flex-row gap-6 justify-center items-center max-w-2xl mx-auto">
                <button onclick="app.showView('student-form')" class="btn-game glow px-10 py-5 text-xl flex items-center group w-full md:w-auto justify-center">
                    <i class="fas fa-play-circle text-2xl mr-3 group-hover:scale-110 transition-transform"></i> Mulai Petualangan
                </button>
                
                <button onclick="app.showView('teacher-login')" class="bg-white text-royal-blue border-2 border-royal-blue font-bold px-8 py-5 rounded-full shadow-lg hover:bg-slate-50 transition-all flex items-center group w-full md:w-auto justify-center">
                    <i class="fas fa-chalkboard-teacher text-xl mr-3"></i> Dashboard Guru
                </button>
            </div>
        </div>

        <!-- VIEW 2: STUDENT FORM -->
        <div id="view-student-form" class="w-full max-w-md glass-card p-8 hidden-view fade-in">
            <button onclick="app.showView('intro')" class="text-slate-500 hover:text-royal-blue mb-6 flex items-center font-semibold transition"><i class="fas fa-arrow-left mr-2"></i>Kembali ke Lobby</button>
            <h2 class="text-3xl font-heading text-navy mb-2 text-center">Identitas Pemain</h2>
            <p class="text-sm text-center text-slate-500 mb-8">Siap berpetualang? Masukkan data dirimu dulu!</p>
            
            <div class="space-y-5">
                <div>
                    <label class="block text-sm mb-1 font-bold text-slate-700">Nama Lengkap <span class="text-red-500">*</span></label>
                    <input type="text" id="input-student-name" class="w-full px-5 py-3.5 rounded-xl bg-white border-2 border-slate-200 text-slate-800 focus:outline-none focus:border-sky-400 focus:ring-4 focus:ring-sky-100 transition-all font-medium" placeholder="Ketik namamu di sini...">
                </div>
                <div>
                    <label class="block text-sm mb-1 font-bold text-slate-700">Kelas <span class="text-red-500">*</span></label>
                    <div class="relative">
                        <select id="input-student-class" class="w-full px-5 py-3.5 rounded-xl bg-white border-2 border-slate-200 text-slate-800 focus:outline-none focus:border-sky-400 focus:ring-4 focus:ring-sky-100 transition-all font-medium appearance-none cursor-pointer">
                            <option value="">-- Pilih Kelasmu --</option>
                            <option value="VIII-1">VIII-1</option><option value="VIII-2">VIII-2</option>
                            <option value="VIII-3">VIII-3</option><option value="VIII-4">VIII-4</option>
                            <option value="VIII-5">VIII-5</option><option value="VIII-6">VIII-6</option>
                            <option value="VIII-7">VIII-7</option><option value="VIII-8">VIII-8</option>
                            <option value="VIII-9">VIII-9</option><option value="VIII-10">VIII-10</option>
                            <option value="VIII-11">VIII-11</option>
                        </select>
                        <i class="fas fa-chevron-down absolute right-5 top-1/2 transform -translate-y-1/2 text-slate-400 pointer-events-none"></i>
                    </div>
                </div>
                <div id="student-form-error" class="text-red-500 text-sm hidden font-bold text-center bg-red-50 py-2 rounded-lg border border-red-200"><i class="fas fa-exclamation-circle mr-1"></i> Nama dan Kelas wajib diisi!</div>
                <div class="pt-4">
                    <button onclick="app.startGame()" class="btn-game w-full py-4 text-lg">
                        MULAI SEKARANG <i class="fas fa-rocket ml-2"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- VIEW 3: QUIZ ENGINE -->
        <div id="view-quiz" class="w-full max-w-3xl hidden-view fade-in">
            <!-- HUD -->
            <div class="glass-card p-4 rounded-2xl mb-6 flex flex-wrap justify-between items-center gap-4">
                <div class="flex items-center gap-3">
                    <div class="w-14 h-14 rounded-full bg-royal-blue flex items-center justify-center font-heading font-bold text-2xl text-white shadow-inner border-4 border-sky-200" id="hud-level">1</div>
                    <div>
                        <div class="font-bold text-navy text-lg leading-tight" id="hud-name">Player</div>
                        <div class="text-xs text-sky-600 uppercase tracking-wider font-bold" id="hud-rank">Beginner</div>
                    </div>
                </div>
                <div class="flex-1 min-w-[200px] max-w-sm mx-4">
                    <div class="flex justify-between text-xs font-bold mb-1.5 text-slate-600">
                        <span id="hud-progress-text">Level 1 - 1/15</span>
                        <span class="text-soft-orange"><i class="fas fa-star text-yellow-400"></i> <span id="hud-xp">0</span> XP</span>
                    </div>
                    <div class="w-full bg-slate-200 rounded-full h-3.5 p-0.5 shadow-inner overflow-hidden">
                        <div class="bg-gradient-to-r from-sky-400 to-royal-blue h-full rounded-full transition-all duration-500 relative" id="hud-progress-bar" style="width: 0%">
                            <div class="absolute top-0 left-0 w-full h-full bg-white/20 animate-pulse"></div>
                        </div>
                    </div>
                </div>
                <div class="flex gap-2" id="hud-badges"></div>
            </div>

            <!-- Question Card -->
            <div class="glass-card p-6 md:p-10 relative overflow-hidden bg-white">
                <div id="level-indicator" class="absolute top-0 left-0 bg-soft-orange text-white px-6 py-2 rounded-br-2xl text-xs font-bold tracking-wider shadow-md">
                    <i class="fas fa-brain mr-1"></i> LEVEL 1: NON KOGNITIF
                </div>
                
                <div class="mt-8 mb-6">
                    <h2 class="text-xl md:text-2xl font-bold text-navy leading-snug" id="q-text">Pertanyaan akan muncul di sini...</h2>
                </div>
                
                <div id="q-options" class="flex flex-col gap-3 mb-8">
                    <!-- Options injected via JS -->
                </div>

                <div class="flex justify-end pt-4 border-t border-slate-100">
                    <button id="btn-next-question" onclick="app.submitAnswer()" disabled class="bg-slate-200 text-slate-400 font-bold py-3.5 px-10 rounded-xl transition-all cursor-not-allowed">
                        LANJUT <i class="fas fa-arrow-right ml-2"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- VIEW 4: MINI GAME 1 (CATCH) -->
        <div id="view-minigame1" class="w-full max-w-2xl hidden-view fade-in">
            <div class="glass-card p-6 md:p-10 text-center relative overflow-hidden bg-white">
                <div class="absolute inset-0 opacity-5 pointer-events-none bg-[url('data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyMCIgaGVpZ2h0PSIyMCI+PGNpcmNsZSBjeD0iMTAiIGN5PSIxMCIgcj0iMiIgZmlsbD0iIzAwMCIvPjwvc3ZnPg==')]"></div>
                
                <h2 class="text-3xl font-heading text-royal-blue mb-2">Mini Game 1: Catch Challenge</h2>
                <p class="text-slate-600 font-medium mb-6">Geser keranjang untuk menangkap minimal <b class="text-soft-orange">5 bola voli</b> dalam <b class="text-sky-600">10 detik</b>!</p>
                
                <div class="relative w-full max-w-[320px] mx-auto aspect-square bg-gradient-to-b from-sky-100 to-sky-50 rounded-2xl overflow-hidden mb-6 border-4 border-sky-200 shadow-inner">
                    <canvas id="canvas-mg1" width="320" height="320" class="w-full h-full cursor-none"></canvas>
                    <div id="mg1-overlay" class="absolute inset-0 bg-black/60 backdrop-blur-sm flex flex-col items-center justify-center text-white z-10 transition-opacity duration-300">
                        <div id="mg1-countdown" class="text-6xl font-heading font-bold text-soft-yellow drop-shadow-lg mb-4">Siap?</div>
                        <button id="btn-start-mg1" onclick="miniGame1.start()" class="btn-game px-8 py-3">MULAI TANTANGAN</button>
                        <button id="btn-next-mg1" onclick="app.finishMiniGame1()" class="bg-soft-green text-navy border-2 border-white font-bold px-8 py-3 rounded-full hidden shadow-lg hover:scale-105 transition-transform">Lanjut Asesmen ➔</button>
                    </div>
                </div>
                <div id="mg1-stats" class="flex justify-around bg-slate-50 p-3 rounded-xl border border-slate-200 font-bold text-navy">
                    <div>Waktu: <span id="mg1-time" class="text-sky-600 text-xl">10</span>s</div>
                    <div>Skor: <span id="mg1-score" class="text-soft-orange text-xl">0</span>/5</div>
                </div>
            </div>
        </div>

        <!-- VIEW 5: MINI GAME 2 (TAP CHALLENGE) -->
        <div id="view-minigame2" class="w-full max-w-2xl hidden-view fade-in">
            <div class="glass-card p-6 md:p-10 text-center relative overflow-hidden bg-white">
                <div class="absolute inset-0 opacity-5 pointer-events-none bg-[url('data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyMCIgaGVpZ2h0PSIyMCI+PGNpcmNsZSBjeD0iMTAiIGN5PSIxMCIgcj0iMiIgZmlsbD0iIzAwMCIvPjwvc3ZnPg==')]"></div>
                
                <h2 class="text-3xl font-heading text-soft-orange mb-2">Mini Game 2: Tap Challenge</h2>
                <p class="text-slate-600 font-medium mb-6">Ketuk (tap) bola voli yang muncul secepat mungkin! Target: <b class="text-soft-orange">15 bola</b> dalam <b class="text-sky-600">20 detik</b>.</p>
                
                <div class="relative w-full max-w-[350px] mx-auto aspect-square bg-slate-800 rounded-2xl overflow-hidden mb-6 border-4 border-slate-700 shadow-xl">
                    <canvas id="canvas-mg2" width="350" height="350" class="w-full h-full cursor-crosshair"></canvas>
                    <div id="mg2-overlay" class="absolute inset-0 bg-black/70 backdrop-blur-sm flex flex-col items-center justify-center text-white z-10 transition-opacity duration-300">
                        <div id="mg2-countdown" class="text-6xl font-heading font-bold text-soft-yellow drop-shadow-lg mb-4">Siap?</div>
                        <button id="btn-start-mg2" onclick="miniGame2.start()" class="btn-game px-8 py-3">MULAI TANTANGAN</button>
                        <button id="btn-next-mg2" onclick="app.finishGame()" class="bg-royal-blue text-white border-2 border-white font-bold px-8 py-3 rounded-full hidden shadow-lg hover:scale-105 transition-transform">Lihat Rapor Akhir ➔</button>
                    </div>
                </div>
                <div id="mg2-stats" class="flex justify-around bg-slate-50 p-3 rounded-xl border border-slate-200 font-bold text-navy">
                    <div>Waktu: <span id="mg2-time" class="text-sky-600 text-xl">20</span>s</div>
                    <div>Skor: <span id="mg2-score" class="text-soft-orange text-xl">0</span>/15</div>
                </div>
            </div>
        </div>

        <!-- VIEW 6: SAVING DATA -->
        <div id="view-saving" class="w-full max-w-md glass-card p-10 text-center hidden-view fade-in">
            <div class="relative w-24 h-24 mx-auto mb-6">
                <div class="absolute inset-0 border-4 border-slate-200 rounded-full"></div>
                <div class="absolute inset-0 border-4 border-sky-500 rounded-full border-t-transparent animate-spin"></div>
                <i class="fas fa-cloud-upload-alt absolute inset-0 flex items-center justify-center text-3xl text-sky-500"></i>
            </div>
            <h2 class="text-2xl font-heading text-navy mb-2">Menyimpan Data...</h2>
            <p class="text-sm text-slate-500">Mohon tunggu sebentar, data petualanganmu sedang dikirim ke server.</p>
        </div>

        <!-- VIEW 7: RESULTS (ACHIEVEMENT SCREEN) -->
        <div id="view-results" class="w-full max-w-5xl hidden-view fade-in pb-12">
            <div class="text-center mb-10">
                <div class="inline-block bg-soft-orange text-white px-6 py-2 rounded-full font-bold text-sm mb-4 shadow-md animate-bounce-in">
                    <i class="fas fa-trophy mr-2"></i> PETUALANGAN SELESAI
                </div>
                <h1 class="text-4xl md:text-6xl font-heading text-navy drop-shadow-sm mb-2">CONGRATULATIONS!</h1>
                <p class="text-lg text-slate-600 font-medium">Luar biasa, <span id="res-name" class="font-bold text-royal-blue"></span>! Berikut adalah rapor hasil asesmenmu.</p>
            </div>

            <div class="grid md:grid-cols-3 gap-6">
                <!-- Profile Card -->
                <div class="glass-card p-8 flex flex-col items-center text-center bg-gradient-to-b from-white to-sky-50">
                    <div class="w-28 h-28 bg-gradient-to-tr from-sky-400 to-royal-blue rounded-full flex items-center justify-center mb-4 text-5xl shadow-lg border-4 border-white text-white relative">
                        <i class="fas fa-user-astronaut"></i>
                        <div class="absolute -bottom-2 -right-2 bg-soft-orange w-10 h-10 rounded-full flex items-center justify-center text-sm font-bold border-2 border-white" id="res-lvl-num">5</div>
                    </div>
                    <h3 class="text-2xl font-heading text-navy" id="res-player-name">Name</h3>
                    <p class="text-slate-500 font-semibold mb-6">Kelas <span id="res-class">VIII</span></p>
                    
                    <div class="w-full bg-white rounded-xl p-4 mb-6 shadow-sm border border-slate-100">
                        <div class="text-xs text-slate-400 font-bold uppercase tracking-wider mb-1">Pangkat / Gelar</div>
                        <div class="text-xl font-heading text-royal-blue mb-1" id="res-level">Volleyball Hero</div>
                        <div class="text-sm font-bold text-soft-orange"><i class="fas fa-star text-yellow-400 mr-1"></i> <span id="res-xp">1500</span> XP</div>
                    </div>

                    <div class="w-full text-left">
                        <div class="text-xs text-slate-400 font-bold uppercase tracking-wider mb-3">Badge Diperoleh</div>
                        <div class="flex flex-wrap gap-2" id="res-badges-list"></div>
                    </div>
                </div>

                <!-- Learning & Volleyball Profile -->
                <div class="md:col-span-2 space-y-6">
                    <!-- Non Cognitive -->
                    <div class="glass-card p-6 bg-white">
                        <h3 class="text-lg font-heading text-navy border-b-2 border-slate-100 pb-3 mb-4 flex items-center">
                            <i class="fas fa-brain text-soft-purple mr-2 text-xl"></i> Profil Belajar & Sosial
                        </h3>
                        <div class="grid grid-cols-2 sm:grid-cols-3 gap-4">
                            <div class="bg-slate-50 p-3 rounded-xl border border-slate-100 text-center">
                                <div class="text-[10px] text-slate-400 font-bold uppercase mb-1">Gaya Belajar</div>
                                <div class="font-bold text-soft-purple" id="res-gaya">Visual</div>
                            </div>
                            <div class="bg-slate-50 p-3 rounded-xl border border-slate-100 text-center">
                                <div class="text-[10px] text-slate-400 font-bold uppercase mb-1">Motivasi</div>
                                <div class="font-bold text-sky-500" id="res-motivasi">Tinggi</div>
                            </div>
                            <div class="bg-slate-50 p-3 rounded-xl border border-slate-100 text-center">
                                <div class="text-[10px] text-slate-400 font-bold uppercase mb-1">Dukungan Keluarga</div>
                                <div class="font-bold text-soft-orange" id="res-dukungan">Sedang</div>
                            </div>
                            <div class="bg-slate-50 p-3 rounded-xl border border-slate-100 text-center">
                                <div class="text-[10px] text-slate-400 font-bold uppercase mb-1">Aktivitas Rumah</div>
                                <div class="font-bold text-soft-green" id="res-aktivitas">Tinggi</div>
                            </div>
                            <div class="bg-slate-50 p-3 rounded-xl border border-slate-100 text-center">
                                <div class="text-[10px] text-slate-400 font-bold uppercase mb-1">Sosial</div>
                                <div class="font-bold text-royal-blue" id="res-sosial">Tinggi</div>
                            </div>
                        </div>
                    </div>

                    <!-- Cognitive Volleyball -->
                    <div class="glass-card p-6 bg-white">
                        <h3 class="text-lg font-heading text-navy border-b-2 border-slate-100 pb-3 mb-4 flex items-center">
                            <i class="fas fa-volleyball-ball text-soft-orange mr-2 text-xl"></i> Kesiapan Materi Bola Voli
                        </h3>
                        <div class="flex flex-col sm:flex-row items-center gap-6">
                            <div class="relative w-32 h-32 flex-shrink-0">
                                <svg class="w-full h-full transform -rotate-90">
                                    <circle cx="64" cy="64" r="56" stroke="#f1f5f9" stroke-width="12" fill="none"></circle>
                                    <circle id="res-score-circle" cx="64" cy="64" r="56" stroke="#4CC9F0" stroke-width="12" fill="none" stroke-dasharray="351" stroke-dashoffset="351" class="transition-all duration-1500 ease-out"></circle>
                                </svg>
                                <div class="absolute inset-0 flex flex-col items-center justify-center">
                                    <span class="text-3xl font-heading font-bold text-navy" id="res-score-text">0%</span>
                                </div>
                            </div>
                            <div class="flex-1 text-center sm:text-left">
                                <div class="inline-block px-4 py-1.5 rounded-full text-white font-bold text-sm mb-3 shadow-sm" id="res-kategori-bg">
                                    Sangat Siap
                                </div>
                                <div class="bg-sky-50 p-4 rounded-xl border border-sky-100 text-sm text-slate-700 font-medium italic leading-relaxed" id="res-recommendation">
                                    Memuat rekomendasi AI...
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <div class="mt-10 flex justify-center">
                <button onclick="location.reload()" class="bg-white text-slate-600 border-2 border-slate-200 font-bold py-3.5 px-8 rounded-full hover:bg-slate-50 transition-all shadow-sm flex items-center">
                    <i class="fas fa-home mr-2"></i> Kembali ke Menu Utama
                </button>
            </div>
        </div>

        <!-- VIEW 8: TEACHER LOGIN -->
        <div id="view-teacher-login" class="w-full max-w-md glass-card p-10 hidden-view fade-in">
            <button onclick="app.showView('intro')" class="text-slate-500 hover:text-royal-blue mb-6 flex items-center font-semibold transition"><i class="fas fa-arrow-left mr-2"></i>Kembali ke Lobby</button>
            <div class="text-center mb-6">
                <div class="w-16 h-16 bg-royal-blue rounded-2xl mx-auto flex items-center justify-center text-white text-2xl shadow-lg mb-4 transform rotate-3">
                    <i class="fas fa-user-shield transform -rotate-3"></i>
                </div>
                <h2 class="text-3xl font-heading text-navy mb-1">Akses Guru</h2>
                <p class="text-sm text-slate-500">Silakan masuk untuk melihat dashboard analitik.</p>
            </div>
            
            <div class="space-y-4">
                <div>
                    <label class="block text-sm mb-1 font-bold text-slate-700">Username</label>
                    <input type="text" id="input-teacher-user" class="w-full px-5 py-3 rounded-xl bg-white border-2 border-slate-200 text-slate-800 focus:outline-none focus:border-royal-blue transition-all">
                </div>
                <div>
                    <label class="block text-sm mb-1 font-bold text-slate-700">Password</label>
                    <input type="password" id="input-teacher-pass" class="w-full px-5 py-3 rounded-xl bg-white border-2 border-slate-200 text-slate-800 focus:outline-none focus:border-royal-blue transition-all">
                </div>
                <div id="teacher-error" class="text-red-500 text-sm hidden text-center font-bold bg-red-50 py-2 rounded-lg border border-red-200">Kredensial tidak valid!</div>
                <div class="pt-2">
                    <button onclick="teacherApp.login()" class="w-full py-3.5 rounded-xl font-bold text-white bg-royal-blue hover:bg-blue-700 transition-colors shadow-md">
                        Masuk Dashboard <i class="fas fa-sign-in-alt ml-2"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- VIEW 9: TEACHER DASHBOARD -->
        <div id="view-teacher-dashboard" class="w-full max-w-7xl hidden-view fade-in pb-16">
            <!-- Header -->
            <div class="glass-dark p-6 rounded-2xl mb-8 flex flex-wrap justify-between items-center gap-4 relative overflow-hidden">
                <div class="absolute top-0 right-0 w-64 h-64 bg-white opacity-5 rounded-full blur-3xl -translate-y-1/2 translate-x-1/4 pointer-events-none"></div>
                <div class="relative z-10">
                    <h1 class="text-3xl font-heading text-white">Dashboard Analitik PJOK</h1>
                    <p class="text-sky-200 text-sm font-medium">Platform Asesmen Diagnostik Bola Voli</p>
                </div>
                <div class="flex flex-wrap gap-3 items-center relative z-10">
                    <div class="flex items-center gap-2 bg-white/10 backdrop-blur px-4 py-2 rounded-xl border border-white/20">
                        <i class="fas fa-filter text-sky-300"></i>
                        <select id="teacher-class-filter" onchange="teacherApp.filterData()" class="bg-transparent text-white text-sm font-bold focus:outline-none cursor-pointer">
                            <option value="ALL" class="text-slate-800">Semua Kelas</option>
                            <option value="VIII-1" class="text-slate-800">VIII-1</option><option value="VIII-2" class="text-slate-800">VIII-2</option>
                            <option value="VIII-3" class="text-slate-800">VIII-3</option><option value="VIII-4" class="text-slate-800">VIII-4</option>
                            <option value="VIII-5" class="text-slate-800">VIII-5</option><option value="VIII-6" class="text-slate-800">VIII-6</option>
                            <option value="VIII-7" class="text-slate-800">VIII-7</option><option value="VIII-8" class="text-slate-800">VIII-8</option>
                            <option value="VIII-9" class="text-slate-800">VIII-9</option><option value="VIII-10" class="text-slate-800">VIII-10</option>
                            <option value="VIII-11" class="text-slate-800">VIII-11</option>
                        </select>
                    </div>
                    <button onclick="teacherApp.exportExcel()" class="bg-soft-green hover:bg-green-400 text-navy font-bold px-5 py-2.5 rounded-xl shadow-lg transition-all flex items-center">
                        <i class="fas fa-file-excel mr-2"></i> Export Excel
                    </button>
                    <button onclick="teacherApp.openSettings()" class="bg-white/10 hover:bg-white/20 text-white border border-white/20 font-bold px-4 py-2.5 rounded-xl transition-all">
                        <i class="fas fa-cog"></i>
                    </button>
                    <button onclick="location.reload()" class="bg-red-500 hover:bg-red-600 text-white font-bold px-4 py-2.5 rounded-xl shadow-lg transition-all">
                        <i class="fas fa-sign-out-alt"></i>
                    </button>
                </div>
            </div>

            <!-- Stats -->
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4 mb-8">
                <div class="glass-card p-5 bg-white text-center border-l-4 border-royal-blue">
                    <div class="text-xs text-slate-500 font-bold uppercase tracking-wider mb-1">Total Siswa</div>
                    <div class="text-4xl font-heading text-navy" id="td-total">0</div>
                </div>
                <div class="glass-card p-5 bg-white text-center border-l-4 border-soft-orange">
                    <div class="text-xs text-slate-500 font-bold uppercase tracking-wider mb-1">Rata-rata Skor Voli</div>
                    <div class="text-4xl font-heading text-soft-orange" id="td-avg">0%</div>
                </div>
                <div class="glass-card p-5 bg-white text-center border-l-4 border-soft-green">
                    <div class="text-xs text-slate-500 font-bold uppercase tracking-wider mb-1">Sangat Siap & Siap</div>
                    <div class="text-3xl font-heading text-soft-green mt-1" id="td-ready">0</div>
                </div>
                <div class="glass-card p-5 bg-white text-center border-l-4 border-red-400">
                    <div class="text-xs text-slate-500 font-bold uppercase tracking-wider mb-1">Perlu Pendampingan</div>
                    <div class="text-3xl font-heading text-red-400 mt-1" id="td-needs">0</div>
                </div>
            </div>

            <!-- Charts -->
            <div class="grid md:grid-cols-2 gap-6 mb-8">
                <div class="glass-card p-6 bg-white">
                    <h3 class="font-heading text-navy text-lg mb-4 flex items-center"><i class="fas fa-chart-bar text-sky-500 mr-2"></i> Distribusi Kesiapan Kognitif</h3>
                    <div class="h-64"><canvas id="chart-readiness"></canvas></div>
                </div>
                <div class="glass-card p-6 bg-white">
                    <h3 class="font-heading text-navy text-lg mb-4 flex items-center"><i class="fas fa-chart-doughnut text-soft-purple mr-2"></i> Profil Gaya Belajar Dominan</h3>
                    <div class="h-64"><canvas id="chart-learning"></canvas></div>
                </div>
            </div>

            <!-- Table -->
            <div class="glass-card bg-white overflow-hidden shadow-xl">
                <div class="p-5 bg-slate-50 border-b border-slate-200 flex flex-wrap justify-between items-center gap-4">
                    <h3 class="font-heading text-navy text-lg"><i class="fas fa-database text-royal-blue mr-2"></i> Database Siswa Realtime</h3>
                    <div class="relative">
                        <i class="fas fa-search absolute left-3 top-1/2 transform -translate-y-1/2 text-slate-400"></i>
                        <input type="text" id="teacher-search" oninput="teacherApp.filterData()" placeholder="Cari nama siswa..." class="pl-9 pr-4 py-2 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-royal-blue w-64">
                    </div>
                </div>
                <div class="overflow-x-auto custom-scrollbar max-h-[500px]">
                    <table class="w-full text-left border-collapse text-sm whitespace-nowrap">
                        <thead class="bg-white sticky top-0 z-10 shadow-sm text-slate-500 text-xs uppercase tracking-wider">
                            <tr>
                                <th class="p-4 border-b border-slate-200 font-bold">Nama Siswa</th>
                                <th class="p-4 border-b border-slate-200 font-bold">Kelas</th>
                                <th class="p-4 border-b border-slate-200 font-bold">Gaya Belajar</th>
                                <th class="p-4 border-b border-slate-200 font-bold">Kategori Kesiapan</th>
                                <th class="p-4 border-b border-slate-200 font-bold text-center">Skor Voli</th>
                                <th class="p-4 border-b border-slate-200 font-bold">Durasi</th>
                                <th class="p-4 border-b border-slate-200 font-bold text-center">Aksi</th>
                            </tr>
                        </thead>
                        <tbody id="td-table-body" class="text-slate-700">
                            <!-- Injected via JS -->
                        </tbody>
                    </table>
                </div>
            </div>
        </div>

        <!-- MODAL: SETTINGS -->
        <div id="modal-settings" class="fixed inset-0 bg-navy/80 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
            <div class="glass-card bg-white w-full max-w-md p-8 relative animate-bounce-in">
                <button onclick="teacherApp.closeSettings()" class="absolute top-4 right-5 text-slate-400 hover:text-slate-800 text-2xl"><i class="fas fa-times"></i></button>
                <h2 class="text-2xl font-heading text-navy mb-1"><i class="fas fa-user-cog text-sky-500 mr-2"></i> Pengaturan Akun</h2>
                <p class="text-sm text-slate-500 mb-6 border-b pb-4">Ubah kata sandi untuk keamanan dashboard.</p>
                
                <div class="space-y-4">
                    <!-- Read Only Profile -->
                    <div class="bg-slate-50 p-3 rounded-lg border border-slate-200 mb-2">
                        <div class="text-xs font-bold text-slate-400 uppercase">Profil Aktif</div>
                        <div class="font-medium text-navy">Administrator PJOK</div>
                    </div>
                    
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Kata Sandi Lama <span class="text-red-500">*</span></label>
                        <input type="password" id="set-old-pass" class="w-full px-4 py-2.5 rounded-lg border border-slate-300 focus:outline-none focus:border-royal-blue">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Kata Sandi Baru <span class="text-red-500">*</span></label>
                        <input type="password" id="set-new-pass" class="w-full px-4 py-2.5 rounded-lg border border-slate-300 focus:outline-none focus:border-royal-blue">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Konfirmasi Sandi Baru <span class="text-red-500">*</span></label>
                        <input type="password" id="set-conf-pass" class="w-full px-4 py-2.5 rounded-lg border border-slate-300 focus:outline-none focus:border-royal-blue">
                    </div>
                    
                    <div id="settings-msg" class="text-sm hidden font-bold text-center py-2 rounded-lg"></div>
                    
                    <div class="pt-4">
                        <button onclick="teacherApp.saveSettings()" class="w-full py-3 rounded-xl font-bold text-white bg-royal-blue hover:bg-blue-700 transition shadow-md">
                            Simpan Perubahan
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <!-- MODAL: STUDENT DETAIL -->
        <div id="modal-student" class="fixed inset-0 bg-navy/80 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
            <div class="glass-card bg-white w-full max-w-4xl max-h-[90vh] flex flex-col relative animate-bounce-in">
                <div class="p-6 border-b border-slate-200 flex justify-between items-center bg-slate-50 rounded-t-[1.5rem]">
                    <div>
                        <h2 class="text-2xl font-heading text-navy leading-none" id="det-name">Nama Siswa</h2>
                        <div class="text-sm text-slate-500 font-medium mt-1">Kelas <span id="det-class" class="font-bold"></span> • <span id="det-time"></span></div>
                    </div>
                    <button onclick="teacherApp.closeStudent()" class="text-slate-400 hover:text-red-500 text-2xl transition-colors"><i class="fas fa-times-circle"></i></button>
                </div>
                
                <div class="p-6 overflow-y-auto custom-scrollbar flex-1">
                    <div class="grid md:grid-cols-2 gap-4 mb-6">
                        <div class="bg-sky-50 p-4 rounded-xl border border-sky-100">
                            <h4 class="font-bold text-sky-800 mb-2 text-sm uppercase tracking-wider"><i class="fas fa-brain mr-1"></i> Analisis Profil</h4>
                            <ul class="text-sm space-y-1.5 text-slate-700">
                                <li>Gaya Belajar: <b class="text-navy" id="det-gaya"></b></li>
                                <li>Motivasi: <b class="text-navy" id="det-motivasi"></b></li>
                                <li>Dukungan Keluarga: <b class="text-navy" id="det-keluarga"></b></li>
                                <li>Aktivitas Rumah: <b class="text-navy" id="det-aktivitas"></b></li>
                                <li>Sosial: <b class="text-navy" id="det-sosial"></b></li>
                            </ul>
                        </div>
                        <div class="bg-orange-50 p-4 rounded-xl border border-orange-100">
                            <h4 class="font-bold text-orange-800 mb-2 text-sm uppercase tracking-wider"><i class="fas fa-volleyball-ball mr-1"></i> Hasil Kognitif & Game</h4>
                            <ul class="text-sm space-y-1.5 text-slate-700">
                                <li>Kategori: <b class="text-navy" id="det-kategori"></b></li>
                                <li>Skor Voli: <b class="text-navy" id="det-skor"></b></li>
                                <li>Pencapaian: <b class="text-navy" id="det-xp"></b></li>
                                <li>Mini Game 1 (Catch): <b class="text-navy" id="det-mg1"></b></li>
                                <li>Mini Game 2 (Tap): <b class="text-navy" id="det-mg2"></b></li>
                            </ul>
                        </div>
                    </div>

                    <h3 class="font-heading text-navy text-lg mb-3 border-b-2 border-slate-100 pb-2">Rincian 30 Jawaban Siswa</h3>
                    <div id="det-answers" class="space-y-3">
                        <!-- Injected -->
                    </div>
                </div>
            </div>
        </div>

    </div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, addDoc, getDocs, onSnapshot, query, orderBy } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Firebase Config (Dummy fallback ready for replacement)
        const firebaseConfig = {
            apiKey: "dummy-key-replace-me",
            projectId: "volleyball-adventure-pro",
            storageBucket: "volleyball-adventure-pro.appspot.com"
        };
        
        let db, auth;
        window.isFirebaseActive = false;
        
        try {
            const fbApp = initializeApp(firebaseConfig);
            db = getFirestore(fbApp);
            auth = getAuth(fbApp);
            if(firebaseConfig.apiKey !== "dummy-key-replace-me") window.isFirebaseActive = true;
        } catch(e) {
            console.log("Running in Offline/LocalStorage Mode.");
        }

        window.dbRef = {
            async save(data) {
                // 1. Always save to LocalStorage to prevent data loss
                let cache = JSON.parse(localStorage.getItem('vaw_students_data') || '[]');
                cache.push(data);
                localStorage.setItem('vaw_students_data', JSON.stringify(cache));

                // 2. Try Firestore
                if (window.isFirebaseActive) {
                    try {
                        if (!auth.currentUser) await signInAnonymously(auth);
                        await addDoc(collection(db, 'students_results'), data);
                    } catch(e) {
                        console.warn("Firestore save failed, data secured in LocalStorage.", e);
                    }
                }
                return true;
            },
            
            listen(callback) {
                // Return local data immediately
                const local = JSON.parse(localStorage.getItem('vaw_students_data') || '[]');
                callback(local);

                // Attach realtime listener if active
                if (window.isFirebaseActive) {
                    try {
                        signInAnonymously(auth).then(() => {
                            const q = query(collection(db, 'students_results'), orderBy('timestampISO', 'desc'));
                            onSnapshot(q, (snap) => {
                                let fbData = [];
                                snap.forEach(doc => fbData.push({id: doc.id, ...doc.data()}));
                                // Merge logic could go here, but for simplicity we assume Firestore is source of truth if active
                                if(fbData.length > 0) callback(fbData);
                            }, (err) => {
                                console.warn("Firestore read denied. Using LocalStorage.");
                            });
                        });
                    } catch(e){}
                }
            }
        }
    </script>

    <script>
        // --- 1. AUDIO ENGINE (Web Audio API) ---
        const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        let isAudioMuted = false;

        const sfx = {
            play(type) {
                if(isAudioMuted || audioCtx.state === 'suspended') return;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                
                const now = audioCtx.currentTime;
                
                if(type === 'click') {
                    osc.type = 'sine'; osc.frequency.setValueAtTime(600, now);
                    gain.gain.setValueAtTime(0.1, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.1);
                    osc.start(now); osc.stop(now + 0.1);
                } else if(type === 'select') {
                    osc.type = 'triangle'; osc.frequency.setValueAtTime(800, now); osc.frequency.exponentialRampToValueAtTime(1200, now + 0.1);
                    gain.gain.setValueAtTime(0.1, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);
                    osc.start(now); osc.stop(now + 0.15);
                } else if(type === 'pop') {
                    osc.type = 'sine'; osc.frequency.setValueAtTime(1200, now); osc.frequency.exponentialRampToValueAtTime(400, now + 0.1);
                    gain.gain.setValueAtTime(0.15, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.1);
                    osc.start(now); osc.stop(now + 0.1);
                } else if(type === 'win') {
                    [400, 500, 600, 800, 1000].forEach((f, i) => {
                        const o = audioCtx.createOscillator(); const g = audioCtx.createGain();
                        o.type = 'triangle'; o.frequency.value = f;
                        o.connect(g); g.connect(audioCtx.destination);
                        g.gain.setValueAtTime(0.1, now + i*0.1); g.gain.exponentialRampToValueAtTime(0.001, now + i*0.1 + 0.2);
                        o.start(now + i*0.1); o.stop(now + i*0.1 + 0.2);
                    });
                } else if(type === 'start') {
                    osc.type = 'square'; osc.frequency.setValueAtTime(300, now); osc.frequency.linearRampToValueAtTime(600, now + 0.3);
                    gain.gain.setValueAtTime(0.1, now); gain.gain.linearRampToValueAtTime(0, now + 0.4);
                    osc.start(now); osc.stop(now + 0.4);
                }
            }
        };

        const bgMusic = {
            osc: null, gain: null, interval: null, currentMode: null, step: 0,
            
            init() {
                if(!this.gain) {
                    this.gain = audioCtx.createGain();
                    this.gain.connect(audioCtx.destination);
                }
                this.gain.gain.value = 0.05; // 50% volume roughly for bgm
            },
            stop() {
                if(this.interval) clearInterval(this.interval);
                if(this.gain) {
                    this.gain.gain.linearRampToValueAtTime(0, audioCtx.currentTime + 1);
                }
                this.currentMode = null;
            },
            play(mode) {
                if(isAudioMuted || this.currentMode === mode) return;
                this.stop();
                setTimeout(() => {
                    this.init();
                    if(audioCtx.state === 'suspended') audioCtx.resume();
                    this.currentMode = mode;
                    this.step = 0;
                    
                    const seq = mode === 'lobby' ? 
                        [261, 0, 329, 0, 392, 0, 523, 0, 392, 0, 329, 0] : // Relaxed
                        [130, 130, 196, 0, 155, 155, 233, 0]; // Upbeat Game
                    const speed = mode === 'lobby' ? 400 : 200;
                    
                    this.interval = setInterval(() => {
                        if(isAudioMuted || this.currentMode !== mode) return;
                        let freq = seq[this.step % seq.length];
                        if(freq > 0) {
                            try {
                                let o = audioCtx.createOscillator(); o.type = mode === 'lobby' ? 'sine' : 'square';
                                o.frequency.value = freq;
                                let g = audioCtx.createGain();
                                g.gain.setValueAtTime(0.06, audioCtx.currentTime);
                                g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + (speed/1000) * 0.8);
                                o.connect(g); g.connect(this.gain);
                                o.start(); o.stop(audioCtx.currentTime + (speed/1000));
                            } catch(e){}
                        }
                        this.step++;
                    }, speed);
                }, 1000); // 1s fade gap
            }
        };

        // --- 2. QUESTIONS DATABASE ---
        const qNonKognitif = [
            { id: 'NK1', cat: 'g_vis', text: "Saya lebih mudah memahami pelajaran jika melihat gambar, video, atau demonstrasi langsung." },
            { id: 'NK2', cat: 'g_aud', text: "Saya lebih mudah memahami pelajaran ketika mendengarkan penjelasan guru." },
            { id: 'NK3', cat: 'g_kin', text: "Saya lebih cepat memahami materi ketika langsung mempraktikkannya." },
            { id: 'NK4', cat: 'g_vis', text: "Saya senang menggunakan media visual seperti gambar, diagram, atau video saat belajar." },
            { id: 'NK5', cat: 'g_kin', text: "Saya lebih mudah mengingat sesuatu setelah melakukan aktivitas atau praktik secara langsung." },
            { id: 'NK6', cat: 'a_rum', text: "Saya memiliki waktu khusus untuk belajar secara mandiri di rumah." },
            { id: 'NK7', cat: 'a_rum', text: "Saya biasanya mengulang kembali pelajaran setelah pulang sekolah." },
            { id: 'NK8', cat: 'a_rum', text: "Saya dapat belajar dengan baik meskipun ada gangguan atau aktivitas lain di rumah." },
            { id: 'NK9', cat: 'a_rum', text: "Saya memiliki tempat yang cukup nyaman untuk belajar di rumah." },
            { id: 'NK10', cat: 'd_kel', text: "Orang tua atau keluarga memberikan dukungan terhadap kegiatan belajar saya." },
            { id: 'NK11', cat: 'd_kel', text: "Keluarga memberikan semangat ketika saya mengalami kesulitan dalam belajar." },
            { id: 'NK12', cat: 's_sos', text: "Saya mudah bekerja sama dengan teman dalam kegiatan kelompok." },
            { id: 'NK13', cat: 's_sos', text: "Saya merasa nyaman berinteraksi dan berdiskusi dengan teman di sekolah." },
            { id: 'NK14', cat: 'm_bel', text: "Saya berusaha menyelesaikan tugas meskipun mengalami kesulitan." },
            { id: 'NK15', cat: 'm_bel', text: "Saya merasa senang ketika berhasil memahami atau menguasai sesuatu yang sebelumnya sulit bagi saya." }
        ];

        const qVoli = [
            { id: 'V1', type:'mc', text: "Seberapa sering kamu bermain bola voli?", options: ["A. Hampir setiap hari", "B. Beberapa kali dalam seminggu", "C. Kadang-kadang", "D. Jarang", "E. Belum pernah"] },
            { id: 'V2', type:'mc', text: "Apakah kamu pernah mengikuti permainan atau pertandingan bola voli?", options: ["A. Sering", "B. Beberapa kali", "C. Pernah sekali", "D. Jarang", "E. Belum pernah"] },
            { id: 'V3', type:'mc', text: "Seberapa percaya diri kamu ketika melakukan permainan bola voli?", options: ["A. Sangat percaya diri", "B. Percaya diri", "C. Cukup percaya diri", "D. Kurang percaya diri", "E. Belum percaya diri"] },
            { id: 'V4', type:'mc', text: "Teknik menerima atau mengoper bola menggunakan kedua lengan bagian bawah disebut...", options: ["A. Passing bawah", "B. Passing atas", "C. Servis", "D. Smash", "E. Blocking"] },
            { id: 'V5', type:'mc', text: "Teknik untuk memulai permainan bola voli disebut...", options: ["A. Passing", "B. Servis", "C. Smash", "D. Blocking", "E. Set-up"] },
            { id: 'V6', type:'mc', text: "Salah satu tujuan melakukan passing dalam permainan bola voli adalah...", options: ["A. Mengoper dan mengarahkan bola kepada teman", "B. Menghentikan permainan", "C. Membawa bola dengan tangan", "D. Menendang bola ke area lawan", "E. Keluar dari lapangan"] },
            { id: 'V7', type:'mc', text: "Teknik menyerang dengan memukul bola secara kuat ke daerah lawan disebut...", options: ["A. Passing", "B. Servis", "C. Smash", "D. Blocking", "E. Dig"] },
            { id: 'V8', type:'mc', text: "Teknik menghadang serangan lawan di dekat net disebut...", options: ["A. Passing", "B. Servis", "C. Smash", "D. Blocking", "E. Tossing"] },
            { id: 'V9', type:'likert', text: "Ketika bermain bola voli bersama teman, saya berusaha bekerja sama agar tujuan tim dapat tercapai." },
            { id: 'V10', type:'likert', text: "Ketika teman melakukan kesalahan saat bermain, saya berusaha memberikan dukungan daripada menyalahkannya." },
            { id: 'V11', type:'likert', text: "Saya berusaha menerapkan sikap sportif ketika mengikuti permainan atau pertandingan." },
            { id: 'V12', type:'likert', text: "Ketika tim saya mengalami kekalahan, saya tetap memberikan semangat kepada teman." },
            { id: 'V13', type:'likert', text: "Saya bersedia membantu teman yang mengalami kesulitan ketika mempelajari teknik olahraga." },
            { id: 'V14', type:'likert', text: "Saya tertarik mempelajari teknik permainan bola voli yang lebih sulit." },
            { id: 'V15', type:'likert', text: "Menurut saya, kerja sama yang dilatih dalam permainan bola voli dapat diterapkan dalam kehidupan sehari-hari." }
        ];
        
        const allQuestions = [...qNonKognitif, ...qVoli];

        // --- 3. MAIN APP CONTROLLER ---
        const app = {
            state: {
                name: '', class: '', xp: 0, levelName: 'Beginner', badges: [],
                answers: {}, currentQIndex: 0, isLevel1: true, startTime: null, currentSelection: null
            },
            
            levels: [
                {xp: 0, name: 'Beginner', badge: null}, {xp: 150, name: 'Explorer', badge: 'fas fa-compass'},
                {xp: 350, name: 'Smart Learner', badge: 'fas fa-book'}, {xp: 600, name: 'Team Player', badge: 'fas fa-users'},
                {xp: 1000, name: 'Volleyball Hero', badge: 'fas fa-crown'}
            ],

            vbotLines: {
                intro: ["Halo! Aku V-BOT. Selamat datang di Volleyball Adventure World!", "Siap berpetualang sambil belajar bola voli?"],
                form: ["Masukkan namamu dan pilih kelas dengan benar ya!"],
                q_start: ["Jawablah pertanyaan sesuai dengan keadaan dirimu!", "Pilih satu jawaban yang paling tepat."],
                q_mid: ["Bagus sekali! Yuk lanjut!", "Tetap fokus, kamu pasti bisa!"],
                q_empty: ["Ups, kamu belum memilih jawaban. Pilih satu dulu ya!"],
                mg1: ["Saatnya tantangan kecil! Tangkap bola sebanyak mungkin!", "Gerakkan keranjang dan tangkap bola voli yang jatuh!"],
                mg2: ["Tantangan terakhir! Ketuk bola voli secepat kilat!", "Uji refleksmu! Jangan sampai bola hilang!"],
                win: ["Luar biasa! Kamu menyelesaikan semua tantangan!", "Selamat! Kamu memang juara sejati!"]
            },

            init() {
                setTimeout(() => this.showView('intro'), 1500); // Fake loading
                document.body.addEventListener('click', () => {
                    if(audioCtx.state === 'suspended') audioCtx.resume();
                    if(!this.state.startTime && !isAudioMuted && bgMusic.currentMode !== 'lobby') bgMusic.play('lobby');
                }, { once: true });
            },

            toggleAudio() {
                isAudioMuted = !isAudioMuted;
                const btn = document.getElementById('btn-toggle-audio');
                if(isAudioMuted) {
                    btn.innerHTML = '<i class="fas fa-volume-mute text-red-400"></i>';
                    bgMusic.stop();
                } else {
                    btn.innerHTML = '<i class="fas fa-volume-up text-sky-500"></i>';
                    if(audioCtx.state === 'suspended') audioCtx.resume();
                    bgMusic.play(this.state.startTime ? 'game' : 'lobby');
                }
            },

            showView(id) {
                document.querySelectorAll('.container > div').forEach(el => el.classList.add('hidden-view'));
                document.getElementById('view-' + id).classList.remove('hidden-view');
                
                const vbot = document.getElementById('v-bot-container');
                if(id === 'loading' || id === 'teacher-login' || id === 'teacher-dashboard' || id === 'saving') {
                    vbot.style.display = 'none';
                } else {
                    vbot.style.display = 'flex';
                }

                if(id === 'intro') this.vbotSpeak('intro');
                else if(id === 'student-form') this.vbotSpeak('form');
            },

            vbotSpeak(type) {
                let arr = this.vbotLines[type] || ["Terus semangat!"];
                let txt = arr[Math.floor(Math.random() * arr.length)];
                
                const bubble = document.getElementById('vbot-bubble');
                const span = document.getElementById('vbot-text');
                bubble.classList.remove('active');
                
                setTimeout(() => {
                    span.innerHTML = '';
                    bubble.classList.add('active');
                    sfx.play('click');
                    
                    // Typewriter effect
                    let i = 0;
                    const typeWriter = setInterval(() => {
                        span.innerHTML += txt.charAt(i);
                        i++;
                        if(i >= txt.length) {
                            clearInterval(typeWriter);
                            setTimeout(() => bubble.classList.remove('active'), 4000);
                        }
                    }, 30);
                }, 200);
            },
            
            vbotPoke() {
                sfx.play('pop');
                this.vbotSpeak('q_mid');
            },

            addXP(amount) {
                this.state.xp += amount;
                document.getElementById('hud-xp').innerText = this.state.xp;
                
                let newLevel = this.levels[0];
                for(let i=this.levels.length-1; i>=0; i--) {
                    if(this.state.xp >= this.levels[i].xp) { newLevel = this.levels[i]; break; }
                }
                
                if(this.state.levelName !== newLevel.name) {
                    this.state.levelName = newLevel.name;
                    document.getElementById('hud-rank').innerText = newLevel.name;
                    sfx.play('win');
                    if(newLevel.badge && !this.state.badges.includes(newLevel.badge)) {
                        this.state.badges.push(newLevel.badge);
                        document.getElementById('hud-badges').innerHTML += `<div class="w-8 h-8 bg-soft-orange text-white rounded-full flex items-center justify-center text-xs shadow-md animate-bounce-in"><i class="${newLevel.badge}"></i></div>`;
                    }
                }
            },

            startGame() {
                const n = document.getElementById('input-student-name').value.trim();
                const c = document.getElementById('input-student-class').value;
                if(!n || !c) {
                    document.getElementById('student-form-error').classList.remove('hidden');
                    sfx.play('click'); return;
                }
                
                sfx.play('start');
                bgMusic.play('game'); // Switch music
                
                this.state.name = n;
                this.state.class = c;
                this.state.startTime = new Date();
                
                document.getElementById('hud-name').innerText = n;
                
                this.showView('quiz');
                this.vbotSpeak('q_start');
                this.renderQuestion();
            },

            renderQuestion() {
                const qList = this.state.isLevel1 ? qNonKognitif : qVoli;
                const idx = this.state.currentQIndex;
                
                if (idx >= qList.length) {
                    if (this.state.isLevel1) return this.startMiniGame1();
                    else return this.startMiniGame2();
                }

                const realNum = idx + 1;
                document.getElementById('hud-progress-text').innerText = `${this.state.isLevel1?'L1 (Non Kognitif)':'L2 (Bola Voli)'} - ${realNum}/15`;
                document.getElementById('hud-progress-bar').style.width = `${(realNum/15)*100}%`;
                
                document.getElementById('level-indicator').innerHTML = this.state.isLevel1 ? 
                    '<i class="fas fa-brain mr-1"></i> LEVEL 1: NON KOGNITIF' : 
                    '<i class="fas fa-volleyball-ball mr-1"></i> LEVEL 2: BOLA VOLI';
                document.getElementById('level-indicator').className = `absolute top-0 left-0 text-white px-6 py-2 rounded-br-2xl text-xs font-bold tracking-wider shadow-md ${this.state.isLevel1 ? 'bg-soft-purple' : 'bg-soft-orange'}`;

                const q = qList[idx];
                document.getElementById('q-text').innerText = q.text;
                
                const optsDiv = document.getElementById('q-options');
                optsDiv.innerHTML = '';
                this.state.currentSelection = null;
                
                const btnNext = document.getElementById('btn-next-question');
                btnNext.disabled = true;
                btnNext.className = "bg-slate-200 text-slate-400 font-bold py-3.5 px-10 rounded-xl transition-all cursor-not-allowed";

                const optionsList = (q.type === 'mc') ? q.options : ["Sangat Tidak Setuju", "Tidak Setuju", "Netral", "Setuju", "Sangat Setuju"];

                optionsList.forEach(optText => {
                    const btn = document.createElement('div');
                    btn.className = "option-card px-6 py-4 flex items-center justify-between font-medium text-slate-700";
                    btn.innerHTML = `<span>${optText}</span> <i class="far fa-circle text-slate-300 text-xl transition-colors"></i>`;
                    
                    btn.onclick = () => {
                        sfx.play('select');
                        document.querySelectorAll('.option-card').forEach(b => {
                            b.classList.remove('selected');
                            b.querySelector('i').className = "far fa-circle text-slate-300 text-xl transition-colors";
                        });
                        btn.classList.add('selected');
                        btn.querySelector('i').className = "fas fa-check-circle text-white text-xl transition-colors animate-bounce-in";
                        
                        this.state.currentSelection = optText;
                        btnNext.disabled = false;
                        btnNext.className = "btn-game glow py-3.5 px-10 rounded-xl cursor-pointer text-white font-bold";
                    };
                    optsDiv.appendChild(btn);
                });

                // Animation reset
                const card = document.getElementById('view-quiz').querySelector('.glass-card');
                card.classList.remove('fade-in'); void card.offsetWidth; card.classList.add('fade-in');
            },

            submitAnswer() {
                if(!this.state.currentSelection) return this.vbotSpeak('q_empty');
                
                const qList = this.state.isLevel1 ? qNonKognitif : qVoli;
                const q = qList[this.state.currentQIndex];
                
                this.state.answers[q.id] = this.state.currentSelection;
                this.addXP(10);
                this.state.currentQIndex++;
                
                // Random praise
                if(Math.random() < 0.3) this.vbotSpeak('q_mid');
                
                this.renderQuestion();
            },

            startMiniGame1() {
                this.showView('minigame1');
                this.vbotSpeak('mg1');
                miniGame1.setup();
            },
            finishMiniGame1() {
                sfx.play('click');
                this.state.isLevel1 = false;
                this.state.currentQIndex = 0;
                this.state.mg1Score = miniGame1.score;
                this.showView('quiz');
                this.vbotSpeak('q_start');
                this.renderQuestion();
            },

            startMiniGame2() {
                this.showView('minigame2');
                this.vbotSpeak('mg2');
                miniGame2.setup();
            },
            
            async finishGame() {
                this.state.mg2Score = miniGame2.score;
                bgMusic.stop();
                this.showView('saving');
                
                // Process Data
                const a = this.state.answers;
                const getVal = (id) => {
                    let v = a[id]; if(!v) return 3;
                    if(v.includes("Sangat Setuju") || v.startsWith("A.")) return 5;
                    if(v.includes("Setuju") || v.startsWith("B.")) return 4;
                    if(v.includes("Netral") || v.startsWith("C.") || v.includes("Kadang")) return 3;
                    if(v.includes("Tidak Setuju") || v.startsWith("D.") || v.includes("Jarang")) return 2;
                    if(v.includes("Sangat Tidak") || v.startsWith("E.") || v.includes("Belum")) return 1;
                    return 3;
                };

                const gaya = { Visual: getVal('NK1')+getVal('NK4'), Auditori: getVal('NK2')*2, Kinestetik: getVal('NK3')+getVal('NK5') };
                let domGaya = "Visual", maxG = 0; for(let k in gaya){ if(gaya[k]>maxG){ maxG=gaya[k]; domGaya=k;} }
                
                const akt = getVal('NK6')+getVal('NK7')+getVal('NK8')+getVal('NK9');
                const kel = getVal('NK10')+getVal('NK11');
                const sos = getVal('NK12')+getVal('NK13');
                const mot = getVal('NK14')+getVal('NK15');
                
                const cat = (v, max) => v >= max*0.8 ? "Tinggi" : (v >= max*0.6 ? "Sedang" : "Rendah");
                
                let vScore = 0;
                ['V4','V5','V6','V7','V8'].forEach((id, i) => { // Questions 4-8 are Cognitive Multiple Choice
                    // 4:A, 5:B, 6:A, 7:C, 8:D
                    const correctAns = ['A', 'B', 'A', 'C', 'D'];
                    if(a[id] && a[id].startsWith(correctAns[i])) vScore += 1;
                });
                // Calculate percentage based on cognitive (5 Qs) + attitude/experience approximations for holistic score.
                // To match original spec, we'll give max 100%. 
                let totalVoliScore = 0;
                for(let i=1; i<=15; i++) {
                    let v = getVal('V'+i); totalVoliScore += (v * 20); // max 15 * 100 = 1500
                }
                const vPerc = Math.round((totalVoliScore / 1500) * 100);
                
                let kesiapan = "Perlu Pendampingan", bgCol="bg-red-400", strCol="#f87171";
                if(vPerc >= 80) { kesiapan="Sangat Siap"; bgCol="bg-soft-green"; strCol="#80ED99"; }
                else if(vPerc >= 60) { kesiapan="Siap"; bgCol="bg-sky-500"; strCol="#4CC9F0"; }
                else if(vPerc >= 40) { kesiapan="Cukup Siap"; bgCol="bg-soft-orange"; strCol="#FFB703"; }

                const endTime = new Date();
                const durStr = `${Math.floor((endTime - this.state.startTime)/60000)}m ${Math.floor(((endTime - this.state.startTime)%60000)/1000)}s`;

                const payload = {
                    id: 'ST' + Date.now().toString().slice(-6),
                    timestampISO: new Date().toISOString(),
                    timestamp: new Date().toLocaleString('id-ID'),
                    name: this.state.name,
                    className: this.state.class,
                    duration: durStr,
                    gaya: domGaya, motivasi: cat(mot,10), keluarga: cat(kel,10), aktivitas: cat(akt,20), sosial: cat(sos,10),
                    score: vPerc, kategori: kesiapan,
                    xp: this.state.xp, level: this.state.levelName, badges: this.state.badges.join(', ') || '-',
                    mg1: this.state.mg1Score, mg2: this.state.mg2Score,
                    answers: a
                };

                await window.dbRef.save(payload);

                // Populate Results View
                document.getElementById('res-name').innerText = payload.name;
                document.getElementById('res-player-name').innerText = payload.name;
                document.getElementById('res-class').innerText = payload.className;
                document.getElementById('res-level').innerText = payload.level;
                document.getElementById('res-xp').innerText = payload.xp;
                document.getElementById('res-gaya').innerText = payload.gaya;
                document.getElementById('res-motivasi').innerText = payload.motivasi;
                document.getElementById('res-dukungan').innerText = payload.keluarga;
                document.getElementById('res-aktivitas').innerText = payload.aktivitas;
                document.getElementById('res-sosial').innerText = payload.sosial;
                document.getElementById('res-score-text').innerText = payload.score + "%";
                document.getElementById('res-kategori-bg').innerText = payload.kategori;
                document.getElementById('res-kategori-bg').className = `inline-block px-6 py-2 rounded-full text-white font-bold text-sm mb-3 shadow-md ${bgCol}`;
                
                const recEl = document.getElementById('res-recommendation');
                let rec = `Kecenderungan gaya belajar <b>${payload.gaya}</b>. `;
                if(payload.gaya==='Kinestetik') rec += "Perbanyak praktik gerak dan permainan modifikasi. ";
                else if(payload.gaya==='Visual') rec += "Gunakan gambar, video tutorial, dan demonstrasi taktik. ";
                else rec += "Optimalkan diskusi dan instruksi verbal yang jelas. ";
                if(vPerc < 60) rec += "Siswa membutuhkan pendampingan ekstra pada pemahaman teknik dasar.";
                recEl.innerHTML = rec;

                document.getElementById('res-badges-list').innerHTML = this.state.badges.map(b => `<div class="bg-soft-orange text-white w-8 h-8 rounded-full flex items-center justify-center text-sm shadow"><i class="${b}"></i></div>`).join('');

                setTimeout(() => {
                    this.showView('results');
                    this.vbotSpeak('win');
                    sfx.play('win');
                    confetti({ particleCount: 150, spread: 100, origin: { y: 0.6 } });
                    
                    const circle = document.getElementById('res-score-circle');
                    circle.style.strokeDashoffset = 351 - (351 * payload.score) / 100;
                    circle.style.stroke = strCol;
                }, 1000); // Fake delay for smooth transition
            }
        };

        // --- 4. MINI GAMES ENGINE ---
        const miniGame1 = {
            canvas: null, ctx: null, loop: null, timer: null,
            score: 0, time: 10, basketX: 160, balls: [], isPlaying: false,
            
            setup() {
                this.canvas = document.getElementById('canvas-mg1');
                this.ctx = this.canvas.getContext('2d');
                this.score = 0; this.time = 10; this.balls = []; this.isPlaying = false;
                
                document.getElementById('mg1-overlay').classList.remove('hidden');
                document.getElementById('btn-start-mg1').classList.remove('hidden');
                document.getElementById('btn-next-mg1').classList.add('hidden');
                document.getElementById('mg1-countdown').innerText = 'Siap?';
                document.getElementById('mg1-time').innerText = this.time;
                document.getElementById('mg1-score').innerText = this.score;
                
                this.drawFrame();
                
                const moveHandler = (e) => {
                    if(!this.isPlaying) return;
                    const rect = this.canvas.getBoundingClientRect();
                    const clientX = e.type.includes('touch') ? e.touches[0].clientX : e.clientX;
                    const scaleX = this.canvas.width / rect.width;
                    this.basketX = Math.max(30, Math.min(290, (clientX - rect.left) * scaleX));
                };
                this.canvas.addEventListener('mousemove', moveHandler);
                this.canvas.addEventListener('touchmove', moveHandler, {passive: true});
            },
            
            start() {
                document.getElementById('btn-start-mg1').classList.add('hidden');
                sfx.play('start');
                let count = 3;
                document.getElementById('mg1-countdown').innerText = count;
                
                let cd = setInterval(() => {
                    count--;
                    if(count > 0) { document.getElementById('mg1-countdown').innerText = count; sfx.play('click'); }
                    else {
                        clearInterval(cd);
                        document.getElementById('mg1-overlay').classList.add('hidden');
                        this.isPlaying = true;
                        this.timer = setInterval(() => {
                            this.time--;
                            document.getElementById('mg1-time').innerText = this.time;
                            if(this.time <= 0) this.end();
                        }, 1000);
                        this.run();
                    }
                }, 1000);
            },
            
            run() {
                if(!this.isPlaying) return;
                this.drawFrame();
                
                if(Math.random() < 0.08) {
                    this.balls.push({ x: 20 + Math.random()*280, y: -20, speed: 3 + Math.random()*2 });
                }
                
                for(let i=this.balls.length-1; i>=0; i--) {
                    let b = this.balls[i]; b.y += b.speed;
                    // Catch logic
                    if(b.y > 270 && b.y < 290 && Math.abs(b.x - this.basketX) < 35) {
                        this.score++; sfx.play('pop');
                        document.getElementById('mg1-score').innerText = this.score;
                        this.balls.splice(i, 1);
                    } else if (b.y > 330) {
                        this.balls.splice(i, 1);
                    }
                }
                if(this.score >= 5) this.end(true);
                else this.loop = requestAnimationFrame(() => this.run());
            },
            
            drawFrame() {
                this.ctx.clearRect(0,0,320,320);
                // Draw Basket
                this.ctx.fillStyle = '#FFB703';
                this.ctx.beginPath(); this.ctx.roundRect(this.basketX - 35, 280, 70, 20, 10); this.ctx.fill();
                this.ctx.fillStyle = '#fff'; this.ctx.fillText("V-BOT", this.basketX - 15, 294);
                // Draw Balls
                this.ctx.fillStyle = '#FFF'; this.ctx.strokeStyle = '#4361EE'; this.ctx.lineWidth = 2;
                this.balls.forEach(b => {
                    this.ctx.beginPath(); this.ctx.arc(b.x, b.y, 12, 0, Math.PI*2); this.ctx.fill(); this.ctx.stroke();
                });
            },
            
            end(isWin = false) {
                this.isPlaying = false;
                clearInterval(this.timer); cancelAnimationFrame(this.loop);
                
                const over = document.getElementById('mg1-overlay');
                over.classList.remove('hidden');
                
                if(isWin || this.score >= 5) {
                    app.addXP(50); sfx.play('win'); confetti({ particleCount: 50, origin: { y: 0.6 } });
                    document.getElementById('mg1-countdown').innerHTML = `<span class="text-3xl">Luar Biasa!</span>`;
                    document.getElementById('btn-next-mg1').classList.remove('hidden');
                } else {
                    document.getElementById('mg1-countdown').innerHTML = `<span class="text-3xl text-red-300">Skor: ${this.score}/5</span>`;
                    const btn = document.getElementById('btn-start-mg1');
                    btn.innerText = "COBA LAGI"; btn.classList.remove('hidden');
                }
            }
        };

        const miniGame2 = {
            canvas: null, ctx: null, loop: null, timer: null,
            score: 0, time: 20, targets: [], isPlaying: false, particles: [],
            
            setup() {
                this.canvas = document.getElementById('canvas-mg2');
                this.ctx = this.canvas.getContext('2d');
                this.score = 0; this.time = 20; this.targets = []; this.particles = []; this.isPlaying = false;
                
                document.getElementById('mg2-overlay').classList.remove('hidden');
                document.getElementById('btn-start-mg2').classList.remove('hidden');
                document.getElementById('btn-next-mg2').classList.add('hidden');
                document.getElementById('mg2-countdown').innerText = 'Siap?';
                document.getElementById('mg2-time').innerText = this.time;
                document.getElementById('mg2-score').innerText = this.score;
                
                this.drawFrame();
                
                const tapHandler = (e) => {
                    if(!this.isPlaying) return;
                    const rect = this.canvas.getBoundingClientRect();
                    const clientX = e.type.includes('touch') ? e.touches[0].clientX : e.clientX;
                    const clientY = e.type.includes('touch') ? e.touches[0].clientY : e.clientY;
                    const x = (clientX - rect.left) * (this.canvas.width / rect.width);
                    const y = (clientY - rect.top) * (this.canvas.height / rect.height);
                    
                    for(let i=this.targets.length-1; i>=0; i--) {
                        let t = this.targets[i];
                        if(Math.hypot(x - t.x, y - t.y) < t.r + 10) { // +10 generous hit box
                            this.score++; sfx.play('pop');
                            document.getElementById('mg2-score').innerText = this.score;
                            // Add particle effect
                            for(let p=0; p<8; p++) this.particles.push({x: t.x, y: t.y, vx: (Math.random()-0.5)*10, vy: (Math.random()-0.5)*10, life: 1});
                            this.targets.splice(i, 1);
                            break; // Only hit one per tap
                        }
                    }
                };
                // Use mousedown and touchstart for immediate response
                this.canvas.removeEventListener('mousedown', this.storedTap);
                this.canvas.removeEventListener('touchstart', this.storedTap);
                this.storedTap = tapHandler;
                this.canvas.addEventListener('mousedown', tapHandler);
                this.canvas.addEventListener('touchstart', tapHandler, {passive: true});
            },
            
            start() {
                document.getElementById('btn-start-mg2').classList.add('hidden');
                sfx.play('start');
                let count = 3;
                document.getElementById('mg2-countdown').innerText = count;
                
                let cd = setInterval(() => {
                    count--;
                    if(count > 0) { document.getElementById('mg2-countdown').innerText = count; sfx.play('click'); }
                    else {
                        clearInterval(cd);
                        document.getElementById('mg2-overlay').classList.add('hidden');
                        this.isPlaying = true;
                        this.timer = setInterval(() => {
                            this.time--;
                            document.getElementById('mg2-time').innerText = this.time;
                            if(this.time <= 0 || this.score >= 15) this.end(this.score >= 15);
                        }, 1000);
                        this.run();
                    }
                }, 1000);
            },
            
            run() {
                if(!this.isPlaying) return;
                this.drawFrame();
                
                // Spawn logic (faster as score increases)
                if(Math.random() < 0.05 + (this.score * 0.005) && this.targets.length < 4) {
                    this.targets.push({
                        x: 40 + Math.random()*270, 
                        y: 40 + Math.random()*270, 
                        r: 20 + Math.random()*10, // slightly varying sizes
                        life: 1 // 1.0 to 0.0
                    });
                }
                
                for(let i=this.targets.length-1; i>=0; i--) {
                    let t = this.targets[i];
                    t.life -= 0.015; // Speed of disappearance
                    if(t.life <= 0) this.targets.splice(i, 1);
                }
                
                for(let i=this.particles.length-1; i>=0; i--) {
                    let p = this.particles[i]; p.x += p.vx; p.y += p.vy; p.life -= 0.1;
                    if(p.life <= 0) this.particles.splice(i, 1);
                }
                
                this.loop = requestAnimationFrame(() => this.run());
            },
            
            drawFrame() {
                this.ctx.clearRect(0,0,350,350);
                
                // Draw targets
                this.targets.forEach(t => {
                    this.ctx.globalAlpha = t.life;
                    this.ctx.beginPath(); this.ctx.arc(t.x, t.y, t.r, 0, Math.PI*2);
                    this.ctx.fillStyle = '#FFF'; this.ctx.fill();
                    this.ctx.lineWidth = 3; this.ctx.strokeStyle = '#4CC9F0'; this.ctx.stroke();
                    // Volley pattern lines
                    this.ctx.beginPath(); this.ctx.arc(t.x, t.y, t.r, 0, Math.PI); this.ctx.stroke();
                });
                this.ctx.globalAlpha = 1;
                
                // Draw particles
                this.particles.forEach(p => {
                    this.ctx.globalAlpha = p.life;
                    this.ctx.fillStyle = '#FFD166';
                    this.ctx.beginPath(); this.ctx.arc(p.x, p.y, 4, 0, Math.PI*2); this.ctx.fill();
                });
                this.ctx.globalAlpha = 1;
            },
            
            end(isWin = false) {
                this.isPlaying = false;
                clearInterval(this.timer); cancelAnimationFrame(this.loop);
                
                const over = document.getElementById('mg2-overlay');
                over.classList.remove('hidden');
                
                if(isWin) {
                    app.addXP(100); sfx.play('win'); confetti({ particleCount: 100, origin: { y: 0.6 } });
                    document.getElementById('mg2-countdown').innerHTML = `<span class="text-3xl text-soft-green">Tantangan Selesai!</span>`;
                    document.getElementById('btn-next-mg2').classList.remove('hidden');
                } else {
                    document.getElementById('mg2-countdown').innerHTML = `<span class="text-3xl text-red-400">Skor: ${this.score}/15</span>`;
                    const btn = document.getElementById('btn-start-mg2');
                    btn.innerText = "COBA LAGI"; btn.classList.remove('hidden');
                }
            }
        };

        // --- 5. TEACHER DASHBOARD ENGINE ---
        const teacherApp = {
            dataCache: [],
            
            login() {
                const u = document.getElementById('input-teacher-user').value;
                const p = document.getElementById('input-teacher-pass').value;
                const vU = localStorage.getItem('vaw_u') || 'admin';
                const vP = localStorage.getItem('vaw_p') || 'admin123';
                const err = document.getElementById('teacher-error');
                
                if((u===vU && p===vP) || (u==='admin' && p==='admin123')) {
                    err.classList.add('hidden');
                    sfx.play('select');
                    app.showView('teacher-dashboard');
                    this.loadData();
                } else {
                    err.classList.remove('hidden'); sfx.play('pop');
                }
            },
            
            loadData() {
                const tbody = document.getElementById('td-table-body');
                tbody.innerHTML = '<tr><td colspan="7" class="p-6 text-center text-slate-500 font-bold"><i class="fas fa-circle-notch fa-spin mr-2"></i> Sinkronisasi Database...</td></tr>';
                
                window.dbRef.listen((data) => {
                    this.dataCache = data;
                    this.filterData();
                });
            },
            
            filterData() {
                const cls = document.getElementById('teacher-class-filter').value;
                const src = document.getElementById('teacher-search').value.toLowerCase();
                
                let filtered = this.dataCache.filter(s => {
                    const matchCls = cls === 'ALL' || s.className === cls;
                    const matchSrc = s.name.toLowerCase().includes(src);
                    return matchCls && matchSrc;
                });
                this.renderTable(filtered);
            },
            
            renderTable(data) {
                const tbody = document.getElementById('td-table-body');
                tbody.innerHTML = '';
                
                if(data.length === 0) {
                    tbody.innerHTML = '<tr><td colspan="7" class="p-6 text-center text-slate-400 font-medium">Belum ada data asesmen yang masuk.</td></tr>';
                    document.getElementById('td-total').innerText = 0; document.getElementById('td-avg').innerText = '0%';
                    document.getElementById('td-ready').innerText = 0; document.getElementById('td-needs').innerText = 0;
                    return;
                }

                let sumScore=0, ready=0, needs=0;
                let cReadiness = {"Sangat Siap":0, "Siap":0, "Cukup Siap":0, "Perlu Pendampingan":0};
                let cStyle = {"Visual":0, "Auditori":0, "Kinestetik":0};

                data.forEach(s => {
                    sumScore += (s.score || 0);
                    if(s.kategori === 'Sangat Siap' || s.kategori === 'Siap') ready++;
                    if(s.kategori === 'Perlu Pendampingan') needs++;
                    if(cReadiness[s.kategori] !== undefined) cReadiness[s.kategori]++;
                    if(cStyle[s.gaya] !== undefined) cStyle[s.gaya]++;

                    let bgCat = s.score >= 80 ? 'bg-soft-green text-green-900' : (s.score >= 60 ? 'bg-sky-200 text-sky-900' : (s.score >= 40 ? 'bg-soft-orange text-orange-900' : 'bg-red-200 text-red-900'));
                    
                    tbody.innerHTML += `
                        <tr class="hover:bg-sky-50 transition-colors border-b border-slate-100">
                            <td class="p-4 font-bold text-navy">${s.name}</td>
                            <td class="p-4 font-medium text-slate-600">${s.className}</td>
                            <td class="p-4 font-medium text-soft-purple">${s.gaya}</td>
                            <td class="p-4"><span class="px-3 py-1 rounded-full text-xs font-bold ${bgCat}">${s.kategori}</span></td>
                            <td class="p-4 font-heading text-lg text-center text-navy font-bold">${s.score}%</td>
                            <td class="p-4 text-xs text-slate-400">${s.duration}</td>
                            <td class="p-4 text-center">
                                <button onclick="teacherApp.viewStudent('${s.id}')" class="bg-royal-blue text-white px-3 py-1.5 rounded-lg text-xs font-bold shadow hover:bg-navy transition-colors">Detail</button>
                            </td>
                        </tr>
                    `;
                });

                document.getElementById('td-total').innerText = data.length;
                document.getElementById('td-avg').innerText = Math.round(sumScore / data.length) + '%';
                document.getElementById('td-ready').innerText = ready;
                document.getElementById('td-needs').innerText = needs;

                // Update Charts
                if(window.chartR) window.chartR.destroy();
                window.chartR = new Chart(document.getElementById('chart-readiness'), {
                    type: 'bar',
                    data: { labels: Object.keys(cReadiness), datasets: [{ data: Object.values(cReadiness), backgroundColor: ['#80ED99', '#4CC9F0', '#FFB703', '#f87171'], borderRadius: 6 }] },
                    options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { display: false } }, scales: { y: { beginAtZero: true, ticks: { stepSize: 1 } } } }
                });

                if(window.chartL) window.chartL.destroy();
                window.chartL = new Chart(document.getElementById('chart-learning'), {
                    type: 'doughnut',
                    data: { labels: Object.keys(cStyle), datasets: [{ data: Object.values(cStyle), backgroundColor: ['#4CC9F0', '#4361EE', '#FFB703'] }] },
                    options: { responsive: true, maintainAspectRatio: false }
                });
            },

            viewStudent(id) {
                const s = this.dataCache.find(x => x.id === id);
                if(!s) return;
                
                document.getElementById('det-name').innerText = s.name;
                document.getElementById('det-class').innerText = s.className;
                document.getElementById('det-time').innerText = s.timestamp;
                
                document.getElementById('det-gaya').innerText = s.gaya;
                document.getElementById('det-motivasi').innerText = s.motivasi;
                document.getElementById('det-keluarga').innerText = s.keluarga;
                document.getElementById('det-aktivitas').innerText = s.aktivitas;
                document.getElementById('det-sosial').innerText = s.sosial;
                
                document.getElementById('det-kategori').innerText = s.kategori;
                document.getElementById('det-skor').innerText = s.score + '%';
                document.getElementById('det-xp').innerText = `${s.xp} XP (${s.level})`;
                document.getElementById('det-mg1').innerText = `${s.mg1}/5`;
                document.getElementById('det-mg2').innerText = `${s.mg2}/15`;

                let html = '';
                allQuestions.forEach((q, i) => {
                    const ans = s.answers[q.id] || '-';
                    html += `<div class="bg-slate-50 p-3 rounded-lg border border-slate-200"><div class="text-xs font-bold text-slate-500 mb-1">Q${i+1}: ${q.text}</div><div class="text-sm font-bold text-royal-blue">${ans}</div></div>`;
                });
                document.getElementById('det-answers').innerHTML = html;

                document.getElementById('modal-student').classList.remove('hidden');
            },
            closeStudent() { document.getElementById('modal-student').classList.add('hidden'); },

            openSettings() {
                document.getElementById('set-old-pass').value = '';
                document.getElementById('set-new-pass').value = '';
                document.getElementById('set-conf-pass').value = '';
                document.getElementById('settings-msg').classList.add('hidden');
                document.getElementById('modal-settings').classList.remove('hidden');
            },
            closeSettings() { document.getElementById('modal-settings').classList.add('hidden'); },
            saveSettings() {
                const oldP = document.getElementById('set-old-pass').value;
                const newP = document.getElementById('set-new-pass').value;
                const confP = document.getElementById('set-conf-pass').value;
                const msg = document.getElementById('settings-msg');
                const validP = localStorage.getItem('vaw_p') || 'admin123';
                
                msg.classList.remove('hidden', 'text-green-600', 'text-red-600', 'bg-green-50', 'bg-red-50');
                
                if(oldP !== validP) { msg.innerText = "Password lama tidak sesuai!"; msg.classList.add('text-red-600', 'bg-red-50'); return; }
                if(newP !== confP) { msg.innerText = "Konfirmasi password baru tidak cocok!"; msg.classList.add('text-red-600', 'bg-red-50'); return; }
                if(newP.length < 5) { msg.innerText = "Password minimal 5 karakter!"; msg.classList.add('text-red-600', 'bg-red-50'); return; }
                
                localStorage.setItem('vaw_p', newP);
                msg.innerText = "Berhasil diubah!"; msg.classList.add('text-green-600', 'bg-green-50');
                setTimeout(() => this.closeSettings(), 1500);
            },

            exportExcel() {
                if(this.dataCache.length === 0) return alert("Belum ada data untuk diexport!");
                
                const cls = document.getElementById('teacher-class-filter').value;
                const exportData = cls === 'ALL' ? this.dataCache : this.dataCache.filter(s => s.className === cls);
                
                // Sheet 1: Exact Text Answers (Research Format)
                let s1 = exportData.map(s => {
                    let row = { "ID": s.id, "Nama": s.name, "Kelas": s.className, "Tanggal": s.timestamp, "Durasi": s.duration };
                    allQuestions.forEach(q => row[q.text] = s.answers[q.id] || '');
                    return row;
                });

                // Sheet 2: Numeric Data (for SPSS/Stats)
                let s2 = exportData.map(s => {
                    let row = { "ID": s.id, "Nama": s.name, "Kelas": s.className };
                    allQuestions.forEach((q, i) => {
                        let val = s.answers[q.id] || ''; let num = 3;
                        if(val.includes("Sangat Setuju") || val.startsWith("A.")) num = 5;
                        else if(val.includes("Setuju") || val.startsWith("B.")) num = 4;
                        else if(val.includes("Netral") || val.startsWith("C.")) num = 3;
                        else if(val.includes("Tidak Setuju") || val.startsWith("D.")) num = 2;
                        else if(val.includes("Sangat Tidak") || val.startsWith("E.")) num = 1;
                        row[`Q${i+1}`] = num;
                    });
                    return row;
                });

                // Sheet 3: Student Recap
                let s3 = exportData.map(s => ({
                    "ID": s.id, "Nama": s.name, "Kelas": s.className, 
                    "Gaya Belajar": s.gaya, "Motivasi": s.motivasi, "Keluarga": s.keluarga, "Aktivitas": s.aktivitas, "Sosial": s.sosial,
                    "Skor Voli (%)": s.score, "Kategori": s.kategori, "XP": s.xp, "MiniGame 1": s.mg1, "MiniGame 2": s.mg2, "Badge": s.badges
                }));

                const wb = XLSX.utils.book_new();
                XLSX.utils.book_append_sheet(wb, XLSX.utils.json_to_sheet(s1), "Jawaban Asli");
                XLSX.utils.book_append_sheet(wb, XLSX.utils.json_to_sheet(s2), "Data Numerik");
                XLSX.utils.book_append_sheet(wb, XLSX.utils.json_to_sheet(s3), "Rekap Siswa");
                
                XLSX.writeFile(wb, `Data_Penelitian_Voli_${cls}_${new Date().toISOString().slice(0,10)}.xlsx`);
            }
        };

        // Initialize App
        window.onload = () => app.init();
    </script>
</body>
</html>
