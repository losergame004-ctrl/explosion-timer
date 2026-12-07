<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>危険ブザー＆爆発音タイマー</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & JetBrains Mono for crisp tabular numbers -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;700;800&family=Noto+Sans+JP:wght@400;500;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', 'Noto Sans JP', sans-serif;
            -webkit-tap-highlight-color: transparent;
        }
        .font-mono-timer {
            font-family: 'JetBrains Mono', monospace;
            font-variant-numeric: tabular-nums;
        }
        /* SVG Progress Ring Smooth Transition */
        .progress-ring__circle {
            transition: stroke-dashoffset 0.1s linear, stroke 0.25s ease;
            transform: rotate(-90deg);
            transform-origin: 50% 50%;
        }
        /* Warning Hazard Pulse Animation */
        @keyframes pulse-hazard {
            0%, 100% { 
                box-shadow: 0 0 0 0 rgba(249, 115, 22, 0.55), inset 0 0 20px rgba(239, 68, 68, 0.15); 
            }
            50% { 
                box-shadow: 0 0 0 14px rgba(239, 68, 68, 0), inset 0 0 35px rgba(239, 68, 68, 0.35); 
            }
        }
        /* Finished Explosion Glow Animation */
        @keyframes pulse-explosion {
            0%, 100% { 
                box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.7), inset 0 0 30px rgba(239, 68, 68, 0.4); 
            }
            50% { 
                box-shadow: 0 0 0 20px rgba(249, 115, 22, 0), inset 0 0 50px rgba(249, 115, 22, 0.2); 
            }
        }
        /* Screen Shake Animation on Explosion */
        @keyframes explosion-shake {
            0%, 100% { transform: translate(0, 0) rotate(0deg); }
            10% { transform: translate(-8px, -6px) rotate(-1.2deg); }
            20% { transform: translate(8px, 4px) rotate(1.2deg); }
            30% { transform: translate(-7px, 6px) rotate(-0.8deg); }
            40% { transform: translate(7px, -5px) rotate(0.8deg); }
            50% { transform: translate(-5px, 3px) rotate(-0.5deg); }
            60% { transform: translate(5px, -3px) rotate(0.5deg); }
            70% { transform: translate(-3px, 2px) rotate(-0.2deg); }
            80% { transform: translate(3px, -2px) rotate(0.2deg); }
            90% { transform: translate(-1px, 1px) rotate(0deg); }
        }
        /* Red Flash Overlay Animation */
        @keyframes flash-bang {
            0% { opacity: 0.85; background-color: rgba(254, 202, 202, 0.9); }
            15% { opacity: 0.75; background-color: rgba(239, 68, 68, 0.85); }
            100% { opacity: 0; background-color: rgba(220, 38, 38, 0); }
        }
        .state-warning {
            animation: pulse-hazard 1s infinite;
        }
        .state-finished {
            animation: pulse-explosion 0.9s infinite;
        }
        .animate-shake {
            animation: explosion-shake 0.55s cubic-bezier(.36,.07,.19,.97) both;
        }
        .animate-flash {
            animation: flash-bang 0.7s ease-out forwards;
        }
        /* Hide number input arrows */
        input[type=number]::-webkit-inner-spin-button, 
        input[type=number]::-webkit-outer-spin-button { 
            -webkit-appearance: none; 
            margin: 0; 
        }
        input[type=number] {
            -moz-appearance: textfield;
        }
    </style>
</head>
<body id="page-body" class="bg-slate-950 text-slate-100 min-h-screen flex flex-col items-center justify-center p-4 selection:bg-indigo-500 selection:text-white transition-colors duration-300 overflow-x-hidden">

    <!-- Fullscreen Explosion Flash Overlay -->
    <div id="flash-overlay" class="fixed inset-0 pointer-events-none opacity-0 z-50"></div>

    <!-- Main Container -->
    <main id="app-card" class="w-full max-w-md bg-slate-900 border border-slate-800 rounded-3xl shadow-2xl p-6 sm:p-8 transition-all duration-300 relative z-10">
        
        <!-- Header & Audio Test Buttons -->
        <header class="flex flex-wrap items-center justify-between gap-2 mb-5">
            <div class="flex items-center gap-2">
                <span id="status-dot" class="w-3 h-3 rounded-full bg-indigo-500 transition-colors"></span>
                <h1 class="text-base sm:text-lg font-bold tracking-tight text-slate-200">カスタムタイマー</h1>
            </div>
            
            <!-- Sound Test Buttons (Warning Buzzer & Explosion) -->
            <div class="flex items-center gap-1.5">
                <button id="test-buzzer-btn" type="button" class="text-[11px] sm:text-xs flex items-center gap-1 bg-amber-500/15 hover:bg-amber-500/25 active:scale-95 text-amber-300 px-2.5 py-1.5 rounded-full border border-amber-500/40 font-semibold transition cursor-pointer" title="警告ブザー音のテスト再生">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5 text-amber-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"></path><line x1="12" y1="9" x2="12" y2="13"></line><line x1="12" y1="17" x2="12.01" y2="17"></line></svg>
                    <span>警告ブザーテスト</span>
                </button>
                <button id="test-explosion-btn" type="button" class="text-[11px] sm:text-xs flex items-center gap-1 bg-red-500/15 hover:bg-red-500/25 active:scale-95 text-red-300 px-2.5 py-1.5 rounded-full border border-red-500/40 font-semibold transition cursor-pointer" title="終了時の爆発音のテスト再生">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5 text-red-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"></polygon></svg>
                    <span>爆発音テスト</span>
                </button>
            </div>
        </header>

        <!-- Notification Banner (Custom Message Box) -->
        <div id="status-banner" class="mb-5 py-2.5 px-4 rounded-xl bg-slate-800/80 border border-slate-700/80 text-center text-sm font-medium text-slate-300 transition-all duration-300">
            準備完了（2分00秒 / 残り10秒で警告）
        </div>

        <!-- Circular Timer Display -->
        <div class="relative flex items-center justify-center my-3">
            <svg class="w-60 h-60 sm:w-64 sm:h-64" viewBox="0 0 240 240">
                <!-- Background Ring -->
                <circle class="text-slate-800" stroke-width="10" stroke="currentColor" fill="transparent" r="106" cx="120" cy="120" />
                <!-- Progress Ring -->
                <circle id="progress-circle" class="progress-ring__circle text-indigo-500" stroke-width="10" stroke-dasharray="666.01" stroke-dashoffset="0" stroke-linecap="round" stroke="currentColor" fill="transparent" r="106" cx="120" cy="120" />
            </svg>
            
            <!-- Digital Time Readout inside Ring -->
            <div class="absolute inset-0 flex flex-col items-center justify-center">
                <!-- Explosion / Time Up Visual Label -->
                <div id="explosion-label" class="hidden mb-1 px-2.5 py-0.5 rounded-md bg-red-600 text-white text-xs font-black tracking-widest uppercase shadow-lg shadow-red-600/50 animate-bounce">
                    💥 TIME UP! 💥
                </div>

                <div id="time-display" class="font-mono-timer text-5xl sm:text-6xl font-bold tracking-tight text-white transition-colors">
                    02:00
                </div>

                <div id="warning-badge" class="mt-2 flex items-center gap-1 text-xs font-medium px-2.5 py-1 rounded-full bg-amber-500/15 text-amber-400 border border-amber-500/30">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"></path><path d="M13.73 21a2 2 0 0 1-3.46 0"></path></svg>
                    <span id="warning-badge-text">残り 00:10 で警告</span>
                </div>
            </div>
        </div>

        <!-- Primary Controls: Start/Pause & Reset -->
        <div class="grid grid-cols-2 gap-3 my-6">
            <button id="start-pause-btn" type="button" class="flex items-center justify-center gap-2 py-3.5 px-6 rounded-2xl font-bold text-base bg-indigo-600 hover:bg-indigo-500 active:scale-[0.98] text-white shadow-lg shadow-indigo-600/25 transition cursor-pointer">
                <svg id="start-icon" xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor"><polygon points="5 3 19 12 5 21 5 3"></polygon></svg>
                <svg id="pause-icon" xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 hidden" viewBox="0 0 24 24" fill="currentColor"><rect x="6" y="4" width="4" height="16"></rect><rect x="14" y="4" width="4" height="16"></rect></svg>
                <span id="start-pause-text">スタート</span>
            </button>
            
            <button id="reset-btn" type="button" class="flex items-center justify-center gap-2 py-3.5 px-6 rounded-2xl font-bold text-base bg-slate-800 hover:bg-slate-700 active:scale-[0.98] text-slate-200 border border-slate-700 transition cursor-pointer">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"></path><path d="M3 3v5h5"></path></svg>
                <span>リセット</span>
            </button>
        </div>

        <!-- Settings Section (Disabled visually while running for clarity) -->
        <div id="settings-panel" class="space-y-5 pt-5 border-t border-slate-800 transition-opacity duration-200">
            
            <!-- 1. Main Timer Duration Settings -->
            <div>
                <div class="flex items-center justify-between mb-2">
                    <label class="text-xs font-bold uppercase tracking-wider text-slate-400">タイマー時間設定（分・秒）</label>
                    <button id="clear-time-btn" type="button" class="text-xs text-slate-400 hover:text-slate-200 underline cursor-pointer">クリア</button>
                </div>
                
                <!-- Direct Min/Sec Stepper & Inputs -->
                <div class="grid grid-cols-2 gap-3 mb-2.5">
                    <!-- Minutes -->
                    <div class="flex items-center justify-between bg-slate-950 border border-slate-800 rounded-xl p-1.5">
                        <button type="button" data-adjust-min="-1" class="w-9 h-9 flex items-center justify-center rounded-lg bg-slate-800 hover:bg-slate-700 active:scale-95 text-slate-200 font-bold cursor-pointer">-</button>
                        <div class="flex items-baseline gap-1">
                            <input id="input-min" type="number" min="0" max="99" value="2" class="w-10 text-center bg-transparent font-mono-timer text-lg font-bold text-white focus:outline-none focus:ring-1 focus:ring-indigo-500 rounded">
                            <span class="text-xs text-slate-400">分</span>
                        </div>
                        <button type="button" data-adjust-min="1" class="w-9 h-9 flex items-center justify-center rounded-lg bg-slate-800 hover:bg-slate-700 active:scale-95 text-slate-200 font-bold cursor-pointer">+</button>
                    </div>

                    <!-- Seconds -->
                    <div class="flex items-center justify-between bg-slate-950 border border-slate-800 rounded-xl p-1.5">
                        <button type="button" data-adjust-sec="-1" class="w-9 h-9 flex items-center justify-center rounded-lg bg-slate-800 hover:bg-slate-700 active:scale-95 text-slate-200 font-bold cursor-pointer">-</button>
                        <div class="flex items-baseline gap-1">
                            <input id="input-sec" type="number" min="0" max="59" value="0" class="w-10 text-center bg-transparent font-mono-timer text-lg font-bold text-white focus:outline-none focus:ring-1 focus:ring-indigo-500 rounded">
                            <span class="text-xs text-slate-400">秒</span>
                        </div>
                        <button type="button" data-adjust-sec="1" class="w-9 h-9 flex items-center justify-center rounded-lg bg-slate-800 hover:bg-slate-700 active:scale-95 text-slate-200 font-bold cursor-pointer">+</button>
                    </div>
                </div>

                <!-- Quick Add Buttons -->
                <div class="grid grid-cols-4 gap-2">
                    <button type="button" data-add-total="60" class="py-1.5 px-2 text-xs font-semibold rounded-lg bg-slate-800/80 hover:bg-slate-700 active:scale-95 text-slate-300 border border-slate-700/70 transition cursor-pointer">+1分</button>
                    <button type="button" data-add-total="30" class="py-1.5 px-2 text-xs font-semibold rounded-lg bg-slate-800/80 hover:bg-slate-700 active:scale-95 text-slate-300 border border-slate-700/70 transition cursor-pointer">+30秒</button>
                    <button type="button" data-add-total="10" class="py-1.5 px-2 text-xs font-semibold rounded-lg bg-slate-800/80 hover:bg-slate-700 active:scale-95 text-slate-300 border border-slate-700/70 transition cursor-pointer">+10秒</button>
                    <button type="button" data-add-total="-10" class="py-1.5 px-2 text-xs font-semibold rounded-lg bg-slate-800/80 hover:bg-slate-700 active:scale-95 text-slate-300 border border-slate-700/70 transition cursor-pointer">-10秒</button>
                </div>
            </div>

            <!-- 2. Pre-Warning Alert Settings -->
            <div>
                <div class="flex items-center justify-between mb-2">
                    <label class="text-xs font-bold uppercase tracking-wider text-amber-400/90 flex items-center gap-1.5">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"></path><line x1="12" y1="9" x2="12" y2="13"></line><line x1="12" y1="17" x2="12.01" y2="17"></line></svg>
                        <span>警告ブザーを鳴らす時間（残り時間）</span>
                    </label>
                </div>

                <!-- Warning Preset Buttons -->
                <div class="grid grid-cols-4 gap-2 mb-2.5">
                    <button type="button" data-warn-preset="0" class="warn-preset-btn py-1.5 px-2 text-xs font-semibold rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 transition cursor-pointer">なし</button>
                    <button type="button" data-warn-preset="10" class="warn-preset-btn py-1.5 px-2 text-xs font-semibold rounded-lg bg-amber-500/20 text-amber-300 border border-amber-500/50 transition cursor-pointer">10秒前</button>
                    <button type="button" data-warn-preset="30" class="warn-preset-btn py-1.5 px-2 text-xs font-semibold rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 transition cursor-pointer">30秒前</button>
                    <button type="button" data-warn-preset="60" class="warn-preset-btn py-1.5 px-2 text-xs font-semibold rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 transition cursor-pointer">1分前</button>
                </div>

                <!-- Custom Warning Min/Sec Controls -->
                <div class="grid grid-cols-2 gap-3">
                    <div class="flex items-center justify-between bg-slate-950 border border-slate-800 rounded-xl p-1.5">
                        <button type="button" data-adjust-warn-min="-1" class="w-8 h-8 flex items-center justify-center rounded-lg bg-slate-800 hover:bg-slate-700 active:scale-95 text-slate-200 font-bold cursor-pointer">-</button>
                        <div class="flex items-baseline gap-1">
                            <input id="input-warn-min" type="number" min="0" max="99" value="0" class="w-9 text-center bg-transparent font-mono-timer text-base font-bold text-amber-300 focus:outline-none focus:ring-1 focus:ring-amber-500 rounded">
                            <span class="text-xs text-slate-400">分前</span>
                        </div>
                        <button type="button" data-adjust-warn-min="1" class="w-8 h-8 flex items-center justify-center rounded-lg bg-slate-800 hover:bg-slate-700 active:scale-95 text-slate-200 font-bold cursor-pointer">+</button>
                    </div>

                    <div class="flex items-center justify-between bg-slate-950 border border-slate-800 rounded-xl p-1.5">
                        <button type="button" data-adjust-warn-sec="-1" class="w-8 h-8 flex items-center justify-center rounded-lg bg-slate-800 hover:bg-slate-700 active:scale-95 text-slate-200 font-bold cursor-pointer">-</button>
                        <div class="flex items-baseline gap-1">
                            <input id="input-warn-sec" type="number" min="0" max="59" value="10" class="w-9 text-center bg-transparent font-mono-timer text-base font-bold text-amber-300 focus:outline-none focus:ring-1 focus:ring-amber-500 rounded">
                            <span class="text-xs text-slate-400">秒前</span>
                        </div>
                        <button type="button" data-adjust-warn-sec="1" class="w-8 h-8 flex items-center justify-center rounded-lg bg-slate-800 hover:bg-slate-700 active:scale-95 text-slate-200 font-bold cursor-pointer">+</button>
                    </div>
                </div>
            </div>

        </div>
    </main>

    <script>
        /**
         * Web Audio API Advanced Sound Synthesizer
         * - Heavy Dissonant Hazard Buzzer ("BUUU! BUUU! BUUU!") for Pre-Warning
         * - Filtered Noise + Sub-Bass Impact ("DOKAAN!") for Explosion Finish
         */
        class SoundEffects {
            constructor() {
                this.ctx = null;
            }

            init() {
                if (!this.ctx) {
                    const AudioContext = window.AudioContext || window.webkitAudioContext;
                    this.ctx = new AudioContext();
                }
                if (this.ctx.state === 'suspended') {
                    this.ctx.resume();
                }
            }

            /**
             * Generates a realistic heavy industrial hazard buzzer ("BUUU! BUUU! BUUU!")
             * Uses layered sawtooth and square waves with slight detuning and lowpass filtering.
             */
            playWarningBuzzer() {
                this.init();
                const now = this.ctx.currentTime;
                const blastOffsets = [0, 0.34, 0.68]; // 3 urgent buzzer blasts
                const blastDuration = 0.24;

                blastOffsets.forEach((offset) => {
                    const start = now + offset;
                    const end = start + blastDuration;

                    // Create a master filter & gain for this buzzer blast
                    const filter = this.ctx.createBiquadFilter();
                    filter.type = 'lowpass';
                    filter.frequency.setValueAtTime(1400, start);
                    filter.Q.setValueAtTime(4.0, start);

                    const masterGain = this.ctx.createGain();
                    masterGain.gain.setValueAtTime(0.001, start);
                    masterGain.gain.linearRampToValueAtTime(0.32, start + 0.015);
                    masterGain.gain.setValueAtTime(0.30, end - 0.02);
                    masterGain.gain.exponentialRampToValueAtTime(0.001, end);

                    filter.connect(masterGain);
                    masterGain.connect(this.ctx.destination);

                    // Layer 1: Low gritty sawtooth (110 Hz - A2)
                    const osc1 = this.ctx.createOscillator();
                    osc1.type = 'sawtooth';
                    osc1.frequency.setValueAtTime(110, start);

                    // Layer 2: Detuned sawtooth for thick chorus/beating tension (113.5 Hz)
                    const osc2 = this.ctx.createOscillator();
                    osc2.type = 'sawtooth';
                    osc2.frequency.setValueAtTime(113.5, start);

                    // Layer 3: Dissonant tritone square wave for urgent danger feel (155.56 Hz - D#3)
                    const osc3 = this.ctx.createOscillator();
                    osc3.type = 'square';
                    osc3.frequency.setValueAtTime(155.56, start);

                    const osc3Gain = this.ctx.createGain();
                    osc3Gain.gain.setValueAtTime(0.45, start);

                    osc1.connect(filter);
                    osc2.connect(filter);
                    osc3.connect(osc3Gain);
                    osc3Gain.connect(filter);

                    osc1.start(start);
                    osc2.start(start);
                    osc3.start(start);

                    osc1.stop(end + 0.02);
                    osc2.stop(end + 0.02);
                    osc3.stop(end + 0.02);
                });
            }

            /**
             * Generates a powerful realistic explosion ("DOKAAN!")
             * Combines a sub-bass shockwave drop, distorted punch, and sweeping pink/white noise rumble.
             */
            playExplosion() {
                this.init();
                const now = this.ctx.currentTime;
                const duration = 2.4;

                // 1. Sub-Bass Impact & Shockwave Drop (160Hz -> 24Hz)
                const subOsc = this.ctx.createOscillator();
                subOsc.type = 'sine';
                subOsc.frequency.setValueAtTime(160, now);
                subOsc.frequency.exponentialRampToValueAtTime(42, now + 0.18);
                subOsc.frequency.exponentialRampToValueAtTime(22, now + 1.1);

                const subGain = this.ctx.createGain();
                subGain.gain.setValueAtTime(0.001, now);
                subGain.gain.linearRampToValueAtTime(0.85, now + 0.01);
                subGain.gain.exponentialRampToValueAtTime(0.001, now + 1.3);

                subOsc.connect(subGain);
                subGain.connect(this.ctx.destination);
                subOsc.start(now);
                subOsc.stop(now + 1.35);

                // 2. Mid-Low Punchy Blast (Triangle wave drop for chest thump)
                const punchOsc = this.ctx.createOscillator();
                punchOsc.type = 'triangle';
                punchOsc.frequency.setValueAtTime(110, now);
                punchOsc.frequency.exponentialRampToValueAtTime(30, now + 0.45);

                const punchGain = this.ctx.createGain();
                punchGain.gain.setValueAtTime(0.65, now);
                punchGain.gain.exponentialRampToValueAtTime(0.001, now + 0.55);

                punchOsc.connect(punchGain);
                punchGain.connect(this.ctx.destination);
                punchOsc.start(now);
                punchOsc.stop(now + 0.6);

                // 3. Pink/White Noise Buffer for Debris & Thunderous Rumble
                const bufferSize = Math.floor(this.ctx.sampleRate * duration);
                const noiseBuffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
                const output = noiseBuffer.getChannelData(0);

                // Generate rich pink-ish noise (Paul Kellet's refined method) for heavier low-end roar
                let b0 = 0, b1 = 0, b2 = 0, b3 = 0, b4 = 0, b5 = 0, b6 = 0;
                for (let i = 0; i < bufferSize; i++) {
                    const white = Math.random() * 2 - 1;
                    b0 = 0.99886 * b0 + white * 0.0555179;
                    b1 = 0.99332 * b1 + white * 0.0750759;
                    b2 = 0.96900 * b2 + white * 0.1538520;
                    b3 = 0.86650 * b3 + white * 0.3104856;
                    b4 = 0.55000 * b4 + white * 0.5329522;
                    b5 = -0.7616 * b5 - white * 0.0168980;
                    output[i] = (b0 + b1 + b2 + b3 + b4 + b5 + b6 + white * 0.5362) * 0.18;
                    b6 = white * 0.115926;
                }

                const noiseSource = this.ctx.createBufferSource();
                noiseSource.buffer = noiseBuffer;

                // Sweeping Lowpass Filter (opens wide on initial blast, then sweeps down to deep rumble)
                const noiseFilter = this.ctx.createBiquadFilter();
                noiseFilter.type = 'lowpass';
                noiseFilter.frequency.setValueAtTime(3200, now);
                noiseFilter.frequency.exponentialRampToValueAtTime(650, now + 0.25);
                noiseFilter.frequency.exponentialRampToValueAtTime(110, now + duration);
                noiseFilter.Q.setValueAtTime(1.8, now);

                // Waveshaper distortion for gritty explosion crackle
                const distortion = this.ctx.createWaveShaper();
                distortion.curve = this.makeDistortionCurve(80);
                distortion.oversample = '2x';

                const noiseGain = this.ctx.createGain();
                noiseGain.gain.setValueAtTime(0.001, now);
                noiseGain.gain.linearRampToValueAtTime(0.95, now + 0.015);
                noiseGain.gain.exponentialRampToValueAtTime(0.35, now + 0.35);
                noiseGain.gain.exponentialRampToValueAtTime(0.001, now + duration);

                noiseSource.connect(distortion);
                distortion.connect(noiseFilter);
                noiseFilter.connect(noiseGain);
                noiseGain.connect(this.ctx.destination);

                noiseSource.start(now);
                noiseSource.stop(now + duration);
            }

            makeDistortionCurve(amount) {
                const k = typeof amount === 'number' ? amount : 50;
                const nSamples = 44100;
                const curve = new Float32Array(nSamples);
                const deg = Math.PI / 180;
                for (let i = 0; i < nSamples; ++i) {
                    const x = (i * 2) / nSamples - 1;
                    curve[i] = ((3 + k) * x * 20 * deg) / (Math.PI + k * Math.abs(x));
                }
                return curve;
            }
        }

        /**
         * Custom Timer Application Controller
         */
        document.addEventListener('DOMContentLoaded', () => {
            const sound = new SoundEffects();

            // State Variables (Default: 2 minutes 00 seconds, Warning at 10 seconds)
            let configuredSeconds = 120;
            let warningSeconds = 10;
            let remainingMs = configuredSeconds * 1000;
            
            let isRunning = false;
            let isFinished = false;
            let warningTriggered = false;
            let endTimeTimestamp = null;
            let rafId = null;

            // DOM Elements
            const pageBody = document.getElementById('page-body');
            const flashOverlay = document.getElementById('flash-overlay');
            const appCard = document.getElementById('app-card');
            const statusDot = document.getElementById('status-dot');
            const statusBanner = document.getElementById('status-banner');
            const timeDisplay = document.getElementById('time-display');
            const explosionLabel = document.getElementById('explosion-label');
            const progressCircle = document.getElementById('progress-circle');
            const warningBadge = document.getElementById('warning-badge');
            const warningBadgeText = document.getElementById('warning-badge-text');
            
            const startPauseBtn = document.getElementById('start-pause-btn');
            const startIcon = document.getElementById('start-icon');
            const pauseIcon = document.getElementById('pause-icon');
            const startPauseText = document.getElementById('start-pause-text');
            const resetBtn = document.getElementById('reset-btn');
            const testBuzzerBtn = document.getElementById('test-buzzer-btn');
            const testExplosionBtn = document.getElementById('test-explosion-btn');
            const clearTimeBtn = document.getElementById('clear-time-btn');
            const settingsPanel = document.getElementById('settings-panel');

            const inputMin = document.getElementById('input-min');
            const inputSec = document.getElementById('input-sec');
            const inputWarnMin = document.getElementById('input-warn-min');
            const inputWarnSec = document.getElementById('input-warn-sec');
            const warnPresetBtns = document.querySelectorAll('.warn-preset-btn');

            // SVG Ring Circumference (r = 106 -> 2 * PI * 106 ≈ 666.017)
            const CIRCUMFERENCE = 2 * Math.PI * 106;
            progressCircle.style.strokeDasharray = `${CIRCUMFERENCE} ${CIRCUMFERENCE}`;

            // Trigger visual shake and red flash effect
            function triggerExplosionVisuals() {
                // Screen shake
                appCard.classList.remove('animate-shake');
                void appCard.offsetWidth; // Force reflow to restart animation
                appCard.classList.add('animate-shake');

                // Red flash overlay
                flashOverlay.classList.remove('animate-flash');
                void flashOverlay.offsetWidth;
                flashOverlay.classList.add('animate-flash');
            }

            // Format seconds into MM:SS
            function formatTime(totalSecs) {
                const clamped = Math.max(0, Math.ceil(totalSecs));
                const m = Math.floor(clamped / 60);
                const s = clamped % 60;
                return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
            }

            // Format seconds into Japanese readable string
            function formatJapaneseDuration(totalSecs) {
                const m = Math.floor(totalSecs / 60);
                const s = totalSecs % 60;
                if (m > 0 && s > 0) return `${m}分${s}秒`;
                if (m > 0) return `${m}分00秒`;
                return `${s}秒`;
            }

            // Synchronize UI inputs and displays with current state
            function syncUI() {
                const cMin = Math.floor(configuredSeconds / 60);
                const cSec = configuredSeconds % 60;
                inputMin.value = cMin;
                inputSec.value = cSec;

                const wMin = Math.floor(warningSeconds / 60);
                const wSec = warningSeconds % 60;
                inputWarnMin.value = wMin;
                inputWarnSec.value = wSec;

                // Update preset button active states
                warnPresetBtns.forEach(btn => {
                    const presetVal = parseInt(btn.dataset.warnPreset, 10);
                    if (presetVal === warningSeconds) {
                        btn.className = 'warn-preset-btn py-1.5 px-2 text-xs font-semibold rounded-lg bg-amber-500/20 text-amber-300 border border-amber-500/50 transition cursor-pointer';
                    } else {
                        btn.className = 'warn-preset-btn py-1.5 px-2 text-xs font-semibold rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 transition cursor-pointer';
                    }
                });

                // Update Warning Badge
                if (warningSeconds <= 0) {
                    warningBadge.classList.add('opacity-40');
                    warningBadgeText.textContent = '警告ブザーなし';
                } else if (warningSeconds >= configuredSeconds && configuredSeconds > 0) {
                    warningBadge.classList.remove('opacity-40');
                    warningBadgeText.textContent = `残り ${formatTime(warningSeconds)}（開始時警告）`;
                } else {
                    warningBadge.classList.remove('opacity-40');
                    warningBadgeText.textContent = `残り ${formatTime(warningSeconds)} で警告`;
                }

                updateDisplay();
            }

            // Update visual clock, ring progress, and theme state
            function updateDisplay() {
                const displaySeconds = Math.ceil(remainingMs / 1000);
                timeDisplay.textContent = formatTime(displaySeconds);

                // Calculate ring progress
                const totalMs = configuredSeconds * 1000;
                const ratio = totalMs > 0 ? Math.max(0, Math.min(1, remainingMs / totalMs)) : 0;
                const offset = CIRCUMFERENCE * (1 - ratio);
                progressCircle.style.strokeDashoffset = offset;

                // Determine visual state: Finished -> Warning -> Running -> Idle
                const isWarningZone = warningSeconds > 0 && displaySeconds <= warningSeconds && displaySeconds > 0 && (isRunning || warningTriggered);

                // Reset classes first
                appCard.classList.remove('state-warning', 'state-finished', 'border-orange-500/80', 'border-red-500/80', 'bg-red-950/30', 'bg-orange-950/20');
                appCard.classList.add('border-slate-800', 'bg-slate-900');
                pageBody.classList.remove('bg-red-950/40', 'bg-orange-950/30');
                pageBody.classList.add('bg-slate-950');
                explosionLabel.classList.add('hidden');

                if (isFinished) {
                    appCard.classList.remove('border-slate-800', 'bg-slate-900');
                    appCard.classList.add('border-red-500/80', 'bg-red-950/30', 'state-finished');
                    pageBody.classList.remove('bg-slate-950');
                    pageBody.classList.add('bg-red-950/40');
                    explosionLabel.classList.remove('hidden');

                    progressCircle.className.baseVal = 'progress-ring__circle text-red-500';
                    timeDisplay.className = 'font-mono-timer text-5xl sm:text-6xl font-extrabold tracking-tight text-red-400';
                    statusDot.className = 'w-3 h-3 rounded-full bg-red-500 animate-ping';
                    statusBanner.className = 'mb-5 py-2.5 px-4 rounded-xl bg-red-600/25 border border-red-500/50 text-center text-sm font-extrabold text-red-200';
                    statusBanner.textContent = '💥 時間終了！爆発しました（00:00）';
                } else if (isWarningZone) {
                    appCard.classList.remove('border-slate-800', 'bg-slate-900');
                    appCard.classList.add('border-orange-500/80', 'bg-orange-950/20', 'state-warning');
                    pageBody.classList.remove('bg-slate-950');
                    pageBody.classList.add('bg-orange-950/30');

                    progressCircle.className.baseVal = 'progress-ring__circle text-orange-500';
                    timeDisplay.className = 'font-mono-timer text-5xl sm:text-6xl font-extrabold tracking-tight text-orange-300';
                    statusDot.className = 'w-3 h-3 rounded-full bg-red-500 animate-ping';
                    statusBanner.className = 'mb-5 py-2.5 px-4 rounded-xl bg-gradient-to-r from-amber-600/30 to-red-600/30 border border-orange-500/60 text-center text-sm font-bold text-orange-200';
                    statusBanner.textContent = `🚨 危険！警告時間突入（残り ${displaySeconds} 秒）`;
                } else if (isRunning) {
                    progressCircle.className.baseVal = 'progress-ring__circle text-emerald-400';
                    timeDisplay.className = 'font-mono-timer text-5xl sm:text-6xl font-bold tracking-tight text-white';
                    statusDot.className = 'w-3 h-3 rounded-full bg-emerald-400 animate-pulse';
                    statusBanner.className = 'mb-5 py-2.5 px-4 rounded-xl bg-emerald-500/10 border border-emerald-500/30 text-center text-sm font-medium text-emerald-300';
                    statusBanner.textContent = warningSeconds > 0 
                        ? `計測中...（残り ${formatTime(warningSeconds)} で警告ブザー）` 
                        : '計測中...';
                } else {
                    progressCircle.className.baseVal = 'progress-ring__circle text-indigo-500';
                    timeDisplay.className = 'font-mono-timer text-5xl sm:text-6xl font-bold tracking-tight text-white';
                    statusDot.className = 'w-3 h-3 rounded-full bg-indigo-500';
                    statusBanner.className = 'mb-5 py-2.5 px-4 rounded-xl bg-slate-800/80 border border-slate-700/80 text-center text-sm font-medium text-slate-300';
                    
                    const isPaused = remainingMs < configuredSeconds * 1000 && remainingMs > 0;
                    if (isPaused) {
                        statusBanner.textContent = '一時停止中';
                    } else {
                        const warnMsg = warningSeconds > 0 ? `残り${formatJapaneseDuration(warningSeconds)}で警告` : '警告ブザーなし';
                        statusBanner.textContent = `準備完了（${formatJapaneseDuration(configuredSeconds)} / ${warnMsg}）`;
                    }
                }

                // Update Start/Pause Button Appearance
                if (isRunning) {
                    startPauseBtn.className = 'flex items-center justify-center gap-2 py-3.5 px-6 rounded-2xl font-bold text-base bg-amber-600 hover:bg-amber-500 active:scale-[0.98] text-white shadow-lg shadow-amber-600/25 transition cursor-pointer';
                    startIcon.classList.add('hidden');
                    pauseIcon.classList.remove('hidden');
                    startPauseText.textContent = 'ストップ';
                    settingsPanel.classList.add('opacity-50', 'pointer-events-none');
                } else {
                    startPauseBtn.className = 'flex items-center justify-center gap-2 py-3.5 px-6 rounded-2xl font-bold text-base bg-indigo-600 hover:bg-indigo-500 active:scale-[0.98] text-white shadow-lg shadow-indigo-600/25 transition cursor-pointer';
                    startIcon.classList.remove('hidden');
                    pauseIcon.classList.add('hidden');
                    startPauseText.textContent = 'スタート';
                    settingsPanel.classList.remove('opacity-50', 'pointer-events-none');
                }
            }

            // High-precision animation loop
            function tick() {
                if (!isRunning) return;

                const now = performance.now();
                remainingMs = Math.max(0, endTimeTimestamp - now);
                const currentSecondsCeil = Math.ceil(remainingMs / 1000);

                // Check Pre-Warning Trigger
                if (!warningTriggered && warningSeconds > 0 && currentSecondsCeil <= warningSeconds && currentSecondsCeil > 0) {
                    warningTriggered = true;
                    sound.playWarningBuzzer();
                }

                // Check Timer Completion (Explosion!)
                if (remainingMs <= 0) {
                    remainingMs = 0;
                    isRunning = false;
                    isFinished = true;
                    sound.playExplosion();
                    triggerExplosionVisuals();
                    updateDisplay();
                    return;
                }

                updateDisplay();
                rafId = requestAnimationFrame(tick);
            }

            // Start or Pause Timer
            function toggleStartPause() {
                sound.init(); // Unlock Web Audio API on user gesture

                if (isRunning) {
                    // Pause
                    isRunning = false;
                    if (rafId) cancelAnimationFrame(rafId);
                    updateDisplay();
                } else {
                    // If finished or 0, reset before starting
                    if (isFinished || remainingMs <= 0) {
                        if (configuredSeconds <= 0) {
                            statusBanner.textContent = '⚠️ タイマー時間を1秒以上に設定してください';
                            return;
                        }
                        remainingMs = configuredSeconds * 1000;
                        isFinished = false;
                        warningTriggered = false;
                    }

                    // Check if starting right at or below warning threshold
                    const startSecs = Math.ceil(remainingMs / 1000);
                    if (!warningTriggered && warningSeconds > 0 && startSecs <= warningSeconds) {
                        warningTriggered = true;
                        sound.playWarningBuzzer();
                    }

                    isRunning = true;
                    endTimeTimestamp = performance.now() + remainingMs;
                    updateDisplay();
                    rafId = requestAnimationFrame(tick);
                }
            }

            // Reset Timer to Configured Duration
            function resetTimer() {
                isRunning = false;
                isFinished = false;
                warningTriggered = false;
                if (rafId) cancelAnimationFrame(rafId);
                remainingMs = configuredSeconds * 1000;
                updateDisplay();
            }

            // Update Configured Main Duration
            function setConfiguredSeconds(newTotalSecs) {
                if (isRunning) return;
                configuredSeconds = Math.max(0, Math.min(5999, newTotalSecs)); // Max 99m 59s
                isFinished = false;
                warningTriggered = false;
                remainingMs = configuredSeconds * 1000;
                syncUI();
            }

            // Update Warning Threshold Duration
            function setWarningSeconds(newWarnSecs) {
                if (isRunning) return;
                warningSeconds = Math.max(0, Math.min(5999, newWarnSecs));
                warningTriggered = false;
                syncUI();
            }

            // Event Listeners: Primary Controls
            startPauseBtn.addEventListener('click', toggleStartPause);
            resetBtn.addEventListener('click', resetTimer);

            // Event Listener: Warning Buzzer Test Button
            testBuzzerBtn.addEventListener('click', () => {
                sound.init();
                sound.playWarningBuzzer();
                statusBanner.className = 'mb-5 py-2.5 px-4 rounded-xl bg-amber-500/20 border border-amber-500/50 text-center text-sm font-bold text-amber-300';
                statusBanner.textContent = '🚨 警告ブザーテスト再生中（ブー！ブー！ブー！）';
                setTimeout(() => {
                    if (!isRunning && !isFinished) updateDisplay();
                }, 1500);
            });

            // Event Listener: Explosion Sound Test Button
            testExplosionBtn.addEventListener('click', () => {
                sound.init();
                sound.playExplosion();
                triggerExplosionVisuals();
                statusBanner.className = 'mb-5 py-2.5 px-4 rounded-xl bg-red-600/25 border border-red-500/50 text-center text-sm font-bold text-red-200';
                statusBanner.textContent = '💥 爆発音テスト再生中（ドカーン！！）';
                setTimeout(() => {
                    if (!isRunning && !isFinished) updateDisplay();
                }, 2200);
            });

            // Event Listener: Clear Main Time
            clearTimeBtn.addEventListener('click', () => {
                setConfiguredSeconds(0);
            });

            // Event Listeners: Main Time Stepper Buttons
            document.querySelectorAll('[data-adjust-min]').forEach(btn => {
                btn.addEventListener('click', () => {
                    const delta = parseInt(btn.dataset.adjustMin, 10);
                    const curMin = Math.floor(configuredSeconds / 60);
                    const curSec = configuredSeconds % 60;
                    const nextMin = Math.max(0, Math.min(99, curMin + delta));
                    setConfiguredSeconds(nextMin * 60 + curSec);
                });
            });

            document.querySelectorAll('[data-adjust-sec]').forEach(btn => {
                btn.addEventListener('click', () => {
                    const delta = parseInt(btn.dataset.adjustSec, 10);
                    const curMin = Math.floor(configuredSeconds / 60);
                    const curSec = configuredSeconds % 60;
                    let nextSec = curSec + delta;
                    if (nextSec > 59) nextSec = 0;
                    if (nextSec < 0) nextSec = 59;
                    setConfiguredSeconds(curMin * 60 + nextSec);
                });
            });

            // Event Listeners: Quick Add Buttons (+1m, +30s, +10s, -10s)
            document.querySelectorAll('[data-add-total]').forEach(btn => {
                btn.addEventListener('click', () => {
                    const delta = parseInt(btn.dataset.addTotal, 10);
                    setConfiguredSeconds(configuredSeconds + delta);
                });
            });

            // Event Listeners: Direct Number Inputs for Main Time
            function handleMainInputChange() {
                const m = Math.max(0, Math.min(99, parseInt(inputMin.value, 10) || 0));
                const s = Math.max(0, Math.min(59, parseInt(inputSec.value, 10) || 0));
                setConfiguredSeconds(m * 60 + s);
            }
            inputMin.addEventListener('change', handleMainInputChange);
            inputSec.addEventListener('change', handleMainInputChange);

            // Event Listeners: Warning Preset Buttons
            warnPresetBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    const val = parseInt(btn.dataset.warnPreset, 10);
                    setWarningSeconds(val);
                });
            });

            // Event Listeners: Warning Stepper Buttons
            document.querySelectorAll('[data-adjust-warn-min]').forEach(btn => {
                btn.addEventListener('click', () => {
                    const delta = parseInt(btn.dataset.adjustWarnMin, 10);
                    const curMin = Math.floor(warningSeconds / 60);
                    const curSec = warningSeconds % 60;
                    const nextMin = Math.max(0, Math.min(99, curMin + delta));
                    setWarningSeconds(nextMin * 60 + curSec);
                });
            });

            document.querySelectorAll('[data-adjust-warn-sec]').forEach(btn => {
                btn.addEventListener('click', () => {
                    const delta = parseInt(btn.dataset.adjustWarnSec, 10);
                    const curMin = Math.floor(warningSeconds / 60);
                    const curSec = warningSeconds % 60;
                    let nextSec = curSec + delta;
                    if (nextSec > 59) nextSec = 0;
                    if (nextSec < 0) nextSec = 59;
                    setWarningSeconds(curMin * 60 + nextSec);
                });
            });

            // Event Listeners: Direct Number Inputs for Warning Time
            function handleWarnInputChange() {
                const m = Math.max(0, Math.min(99, parseInt(inputWarnMin.value, 10) || 0));
                const s = Math.max(0, Math.min(59, parseInt(inputWarnSec.value, 10) || 0));
                setWarningSeconds(m * 60 + s);
            }
            inputWarnMin.addEventListener('change', handleWarnInputChange);
            inputWarnSec.addEventListener('change', handleWarnInputChange);

            // Keyboard Shortcut: Spacebar to Start/Pause when not typing in inputs
            document.addEventListener('keydown', (e) => {
                if (e.code === 'Space' && document.activeElement.tagName !== 'INPUT') {
                    e.preventDefault();
                    toggleStartPause();
                }
            });

            // Initial UI Render
            syncUI();
        });
    </script>
</body>
</html>