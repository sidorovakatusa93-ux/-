[Интерактив.txt](https://github.com/user-attachments/files/27928386/default.txt)[Uploading Ин```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Карманный помощник саморегуляции</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons (for beautiful interface) -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0f172a;
            color: #f8fafc;
            -webkit-tap-highlight-color: transparent;
        }
        /* Custom smooth transition for breath circle */
        .breath-indicator {
            transition: transform 1s linear;
        }
        /* Fire effect keyframes for text burning */
        @keyframes ash-burn {
            0% { filter: grayscale(0%) brightness(1); opacity: 1; transform: scale(1); }
            50% { filter: sepia(1) saturate(10) hue-rotate(-50deg) brightness(0.8); opacity: 0.5; transform: scale(0.98) skewX(2deg); }
            100% { filter: brightness(0); opacity: 0; transform: scale(0.9) translateY(-50px) rotate(5deg); }
        }
        .burning-effect {
            animation: ash-burn 2.5s forwards ease-in-out;
            pointer-events: none;
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #1e293b;
        }
        ::-webkit-scrollbar-thumb {
            background: #475569;
            border-radius: 3px;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between">

    <!-- Header -->
    <header class="bg-slate-900 border-b border-slate-800 py-4 px-6 sticky top-0 z-50 shadow-md">
        <div class="max-w-4xl mx-auto flex items-center justify-between">
            <div class="flex items-center space-x-3">
                <div class="p-2 bg-indigo-600/20 text-indigo-400 rounded-lg">
                    <i data-lucide="brain-circuit" class="w-6 h-6"></i>
                </div>
                <div>
                    <h1 class="text-lg font-bold text-white leading-tight">Саморегуляция</h1>
                    <p class="text-xs text-slate-400">Кабинет психологической разгрузки</p>
                </div>
            </div>
            <button onclick="switchTab('info')" class="text-slate-400 hover:text-white transition" title="Справка">
                <i data-lucide="help-circle" class="w-6 h-6"></i>
            </button>
        </div>
    </header>

    <!-- Main Content Area -->
    <main class="flex-grow max-w-4xl w-full mx-auto px-4 py-6 md:py-8">
        
        <!-- Tab: Main Menu / Stress Diagnostics -->
        <div id="tab-menu" class="space-y-6">
            <div class="bg-gradient-to-br from-indigo-900/40 via-purple-900/20 to-slate-900 border border-indigo-500/30 rounded-2xl p-6 shadow-xl">
                <h2 class="text-xl font-bold text-indigo-200 mb-2 flex items-center gap-2">
                    <i data-lucide="sparkles" class="w-5 h-5 text-indigo-400"></i>
                    Как вы себя чувствуете прямо сейчас?
                </h2>
                <p class="text-slate-300 text-sm mb-6">Пройдите моментальный экспресс-тест, чтобы мы подобрали идеальную технику разгрузки под ваше текущее состояние.</p>
                
                <!-- Simple Stress Assessment -->
                <div id="diagnostic-box" class="space-y-4">
                    <p class="text-sm font-semibold text-slate-400">Выберите утверждение, наиболее близкое к вашему состоянию:</p>
                    <div class="grid grid-cols-1 gap-3">
                        <button onclick="diagnoseStress('anger')" class="flex items-center justify-between p-4 bg-red-950/30 hover:bg-red-950/50 border border-red-500/20 rounded-xl transition text-left group">
                            <div class="flex items-center space-x-3">
                                <span class="text-2xl">😡</span>
                                <div>
                                    <p class="text-red-200 font-medium text-sm">Внутри кипит гнев / раздражение</p>
                                    <p class="text-xs text-red-400">Хочется кричать, крушить или высказать всё обидчикам.</p>
                                </div>
                            </div>
                            <i data-lucide="arrow-right" class="w-5 h-5 text-red-400 group-hover:translate-x-1 transition"></i>
                        </button>

                        <button onclick="diagnoseStress('anxiety')" class="flex items-center justify-between p-4 bg-amber-950/30 hover:bg-amber-950/50 border border-amber-500/20 rounded-xl transition text-left group">
                            <div class="flex items-center space-x-3">
                                <span class="text-2xl">😰</span>
                                <div>
                                    <p class="text-amber-200 font-medium text-sm">Острая тревога / паника / страх</p>
                                    <p class="text-xs text-amber-400">Сердце бьется чаще, мысли путаются, трудно дышать.</p>
                                </div>
                            </div>
                            <i data-lucide="arrow-right" class="w-5 h-5 text-amber-400 group-hover:translate-x-1 transition"></i>
                        </button>

                        <button onclick="diagnoseStress('apathy')" class="flex items-center justify-between p-4 bg-blue-950/30 hover:bg-blue-950/50 border border-blue-500/20 rounded-xl transition text-left group">
                            <div class="flex items-center space-x-3">
                                <span class="text-2xl">🥱</span>
                                <div>
                                    <p class="text-blue-200 font-medium text-sm">Хроническая усталость / выгорание</p>
                                    <p class="text-xs text-blue-400">Нет сил, чувствую себя опустошенным, апатия, тело зажато.</p>
                                </div>
                            </div>
                            <i data-lucide="arrow-right" class="w-5 h-5 text-blue-400 group-hover:translate-x-1 transition"></i>
                        </button>

                        <button onclick="diagnoseStress('normal')" class="flex items-center justify-between p-4 bg-emerald-950/30 hover:bg-emerald-950/50 border border-emerald-500/20 rounded-xl transition text-left group">
                            <div class="flex items-center space-x-3">
                                <span class="text-2xl">😌</span>
                                <div>
                                    <p class="text-emerald-200 font-medium text-sm">Относительно спокоен, хочу профилактики</p>
                                    <p class="text-xs text-emerald-400">Желаю укрепить психологическую устойчивость.</p>
                                </div>
                            </div>
                            <i data-lucide="arrow-right" class="w-5 h-5 text-emerald-400 group-hover:translate-x-1 transition"></i>
                        </button>
                    </div>
                </div>

                <!-- Diagnosis Result Box (Hidden by default) -->
                <div id="recommendation-box" class="hidden space-y-4 pt-4 border-t border-indigo-500/20">
                    <div class="flex items-start space-x-3">
                        <div class="p-2 bg-indigo-500/20 text-indigo-300 rounded-lg mt-1">
                            <i data-lucide="clipboard-check" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <h3 class="text-base font-bold text-white">Рекомендация психолога:</h3>
                            <p id="recommendation-text" class="text-slate-300 text-sm mt-1"></p>
                        </div>
                    </div>
                    <div class="flex flex-wrap gap-2 pt-2">
                        <button id="recommendation-btn-primary" class="px-4 py-2 bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-semibold rounded-lg transition"></button>
                        <button onclick="resetDiagnosis()" class="px-4 py-2 bg-slate-800 hover:bg-slate-700 text-slate-300 text-xs font-semibold rounded-lg transition">Пройти заново</button>
                    </div>
                </div>
            </div>

            <!-- Grid of Tools -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <!-- Breath Card -->
                <button onclick="switchTab('breath')" class="p-5 bg-slate-900 border border-slate-800 hover:border-slate-700 rounded-xl transition text-left flex items-start space-x-4">
                    <div class="p-3 bg-cyan-500/10 text-cyan-400 rounded-xl">
                        <i data-lucide="wind" class="w-6 h-6"></i>
                    </div>
                    <div>
                        <h3 class="text-base font-semibold text-white">Дыхательный тренажер</h3>
                        <p class="text-slate-400 text-xs mt-1">Квадратное дыхание и техника 4-7-8 для активации парасимпатической нервной системы.</p>
                        <span class="text-cyan-400 text-xs font-medium inline-block mt-3 hover:underline">Запустить практику &rarr;</span>
                    </div>
                </button>

                <!-- Muscle Jacobson Card -->
                <button onclick="switchTab('muscle')" class="p-5 bg-slate-900 border border-slate-800 hover:border-slate-700 rounded-xl transition text-left flex items-start space-x-4">
                    <div class="p-3 bg-amber-500/10 text-amber-400 rounded-xl">
                        <i data-lucide="accessibility" class="w-6 h-6"></i>
                    </div>
                    <div>
                        <h3 class="text-base font-semibold text-white">Релаксация Джекобсона</h3>
                        <p class="text-slate-400 text-xs mt-1">Снятие мышечных зажимов («телесного панциря») через поочередное напряжение и расслабление.</p>
                        <span class="text-amber-400 text-xs font-medium inline-block mt-3 hover:underline">Начать расслабление &rarr;</span>
                    </div>
                </button>

                <!-- Grounding Card -->
                <button onclick="switchTab('grounding')" class="p-5 bg-slate-900 border border-slate-800 hover:border-slate-700 rounded-xl transition text-left flex items-start space-x-4">
                    <div class="p-3 bg-emerald-500/10 text-emerald-400 rounded-xl">
                        <i data-lucide="footprints" class="w-6 h-6"></i>
                    </div>
                    <div>
                        <h3 class="text-base font-semibold text-white">Заземление «5-4-3-2-1»</h3>
                        <p class="text-slate-400 text-xs mt-1">Быстрый возврат в реальность при тревоге и панических атаках за счет включения органов чувств.</p>
                        <span class="text-emerald-400 text-xs font-medium inline-block mt-3 hover:underline">Перейти к заземлению &rarr;</span>
                    </div>
                </button>

                <!-- Catharsis Room Card -->
                <button onclick="switchTab('catharsis')" class="p-5 bg-slate-900 border border-slate-800 hover:border-slate-700 rounded-xl transition text-left flex items-start space-x-4">
                    <div class="p-3 bg-rose-500/10 text-rose-400 rounded-xl">
                        <i data-lucide="flame" class="w-6 h-6"></i>
                    </div>
                    <div>
                        <h3 class="text-base font-semibold text-white">Кабинет разрядки эмоций</h3>
                        <p class="text-slate-400 text-xs mt-1">Интуитивный холст выплеска гнева и уничтожитель обид (экспрессивное терапевтическое письмо).</p>
                        <span class="text-rose-400 text-xs font-medium inline-block mt-3 hover:underline">Выпустить пар &rarr;</span>
                    </div>
                </button>
            </div>
        </div>

        <!-- Tab: Breathing Trainer -->
        <div id="tab-breath" class="hidden space-y-6">
            <div class="bg-slate-900 border border-slate-800 rounded-2xl p-6 shadow-xl relative overflow-hidden">
                <button onclick="switchTab('menu')" class="absolute top-4 right-4 text-slate-400 hover:text-white transition">
                    <i data-lucide="x" class="w-6 h-6"></i>
                </button>
                <div class="flex items-center space-x-3 mb-6">
                    <div class="p-2 bg-cyan-500/10 text-cyan-400 rounded-lg">
                        <i data-lucide="wind" class="w-5 h-5"></i>
                    </div>
                    <h2 class="text-lg font-bold text-white">Интерактивный дыхательный тренажер</h2>
                </div>

                <!-- Technique selector -->
                <div class="flex space-x-2 bg-slate-950 p-1 rounded-lg max-w-md mx-auto mb-8">
                    <button onclick="setBreathingTechnique('square')" id="btn-tech-square" class="flex-1 py-2 text-xs font-semibold rounded-md transition bg-cyan-600 text-white">
                        Квадратное дыхание (4-4-4-4)
                    </button>
                    <button onclick="setBreathingTechnique('478')" id="btn-tech-478" class="flex-1 py-2 text-xs font-semibold rounded-md transition text-slate-400 hover:text-white">
                        Метод «4-7-8»
                    </button>
                </div>

                <!-- Breathing Animation & Circle -->
                <div class="flex flex-col items-center justify-center py-8">
                    <div class="relative w-64 h-64 flex items-center justify-center">
                        <!-- Dynamic background pulsing circle -->
                        <div id="breath-bg-pulse" class="absolute inset-0 rounded-full bg-cyan-500/10 transition-transform duration-1000 scale-100"></div>
                        <!-- Inner breathing circle -->
                        <div id="breath-circle" class="absolute w-36 h-36 rounded-full bg-gradient-to-tr from-cyan-600 to-teal-500 shadow-lg shadow-cyan-500/20 flex flex-col items-center justify-center transition-all duration-1000">
                            <span id="breath-timer" class="text-3xl font-bold text-white">0</span>
                        </div>
                    </div>
                    
                    <h3 id="breath-state" class="text-xl font-bold text-cyan-300 mt-6 tracking-wide uppercase">Готов к запуску</h3>
                    <p id="breath-desc" class="text-slate-400 text-xs text-center max-w-xs mt-1">Очистите мысли, расслабьте плечи и следуйте за окружностью.</p>
                </div>

                <!-- Controls -->
                <div class="flex justify-center space-x-4 pt-4">
                    <button id="btn-breath-control" onclick="toggleBreathing()" class="px-8 py-3 bg-cyan-600 hover:bg-cyan-500 text-white font-bold rounded-xl transition shadow-lg shadow-cyan-600/20 flex items-center gap-2">
                        <i data-lucide="play" class="w-4 h-4"></i> Начать практику
                    </button>
                </div>

                <!-- Explanation footer -->
                <div id="tech-explanation" class="mt-8 p-4 bg-slate-950 rounded-xl text-slate-400 text-xs space-y-2">
                    <!-- Dynamic details based on current technique -->
                </div>
            </div>
        </div>

        <!-- Tab: Muscle Relaxation (Jacobson) -->
        <div id="tab-muscle" class="hidden space-y-6">
            <div class="bg-slate-900 border border-slate-800 rounded-2xl p-6 shadow-xl relative">
                <button onclick="switchTab('menu')" class="absolute top-4 right-4 text-slate-400 hover:text-white transition">
                    <i data-lucide="x" class="w-6 h-6"></i>
                </button>
                <div class="flex items-center space-x-3 mb-6">
                    <div class="p-2 bg-amber-500/10 text-amber-400 rounded-lg">
                        <i data-lucide="accessibility" class="w-5 h-5"></i>
                    </div>
                    <h2 class="text-lg font-bold text-white">Релаксация по Э. Джекобсону</h2>
                </div>

                <p class="text-slate-300 text-sm mb-6">В основе метода лежит психофизиологический закон: сильное мышечное напряжение неизбежно вызывает глубокое расслабление. Напрягайте указанную зону в течение 7 секунд изо всех сил, а затем резко сбрасывайте тонус по сигналу.</p>

                <!-- Interactive Step Progress -->
                <div class="bg-slate-950 rounded-xl p-6 text-center space-y-6">
                    <div class="flex justify-between items-center text-xs text-slate-500 px-4">
                        <span>Шаг <span id="muscle-step-num">1</span> из 6</span>
                        <span id="muscle-step-name" class="font-medium text-amber-400">Кисти и предплечья</span>
                    </div>
                    
                    <!-- Progress bar -->
                    <div class="w-full bg-slate-800 h-1.5 rounded-full overflow-hidden">
                        <div id="muscle-progress" class="bg-amber-500 h-full w-1/6 transition-all duration-300"></div>
                    </div>

                    <!-- Visual instruction & state -->
                    <div class="py-4 space-y-3">
                        <div id="muscle-action-emoji" class="text-5xl">✊</div>
                        <h3 id="muscle-action-title" class="text-lg font-bold text-white">Сожмите кулаки</h3>
                        <p id="muscle-action-desc" class="text-slate-400 text-xs max-w-sm mx-auto">Сожмите обе ладони в кулаки с максимальной силой. Почувствуйте напряжение в кистях и предплечьях.</p>
                    </div>

                    <!-- Timer Circle inside step -->
                    <div class="flex flex-col items-center">
                        <div class="w-20 h-20 rounded-full border-4 border-dashed border-amber-500/30 flex items-center justify-center relative">
                            <span id="muscle-timer" class="text-2xl font-bold text-amber-300">--</span>
                        </div>
                        <span id="muscle-timer-label" class="text-xs text-slate-500 mt-2">Ожидание старта</span>
                    </div>

                    <!-- Navigation controls -->
                    <div class="flex justify-center space-x-3 pt-2">
                        <button onclick="prevMuscleStep()" class="p-3 bg-slate-800 hover:bg-slate-700 text-slate-400 hover:text-white rounded-lg transition" title="Предыдущий шаг">
                            <i data-lucide="chevron-left" class="w-5 h-5"></i>
                        </button>
                        <button id="btn-muscle-timer" onclick="startMuscleTimer()" class="px-6 py-3 bg-amber-600 hover:bg-amber-500 text-white font-bold rounded-lg text-sm transition flex items-center gap-2">
                            <i data-lucide="play" class="w-4 h-4"></i> Напрячь (7 сек)
                        </button>
                        <button onclick="nextMuscleStep()" class="p-3 bg-slate-800 hover:bg-slate-700 text-slate-400 hover:text-white rounded-lg transition" title="Следующий шаг">
                            <i data-lucide="chevron-right" class="w-5 h-5"></i>
                        </button>
                    </div>
                </div>

                <!-- List of steps overview -->
                <div class="mt-6">
                    <h4 class="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-3">Карта телесного расслабления:</h4>
                    <div class="grid grid-cols-2 md:grid-cols-3 gap-2">
                        <div id="step-pill-1" class="p-2.5 rounded-lg bg-amber-500/10 border border-amber-500/20 text-center text-xs text-slate-300 font-medium transition-all">1. Кисти рук</div>
                        <div id="step-pill-2" class="p-2.5 rounded-lg bg-slate-950 text-center text-xs text-slate-500 transition-all">2. Плечи и шея</div>
                        <div id="step-pill-3" class="p-2.5 rounded-lg bg-slate-950 text-center text-xs text-slate-500 transition-all">3. Лицо и челюсть</div>
                        <div id="step-pill-4" class="p-2.5 rounded-lg bg-slate-950 text-center text-xs text-slate-500 transition-all">4. Спина и лопатки</div>
                        <div id="step-pill-5" class="p-2.5 rounded-lg bg-slate-950 text-center text-xs text-slate-500 transition-all">5. Живот и пресс</div>
                        <div id="step-pill-6" class="p-2.5 rounded-lg bg-slate-950 text-center text-xs text-slate-500 transition-all">6. Ноги и стопы</div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Tab: Grounding (5-4-3-2-1) -->
        <div id="tab-grounding" class="hidden space-y-6">
            <div class="bg-slate-900 border border-slate-800 rounded-2xl p-6 shadow-xl relative">
                <button onclick="switchTab('menu')" class="absolute top-4 right-4 text-slate-400 hover:text-white transition">
                    <i data-lucide="x" class="w-6 h-6"></i>
                </button>
                <div class="flex items-center space-x-3 mb-6">
                    <div class="p-2 bg-emerald-500/10 text-emerald-400 rounded-lg">
                        <i data-lucide="footprints" class="w-5 h-5"></i>
                    </div>
                    <h2 class="text-lg font-bold text-white">Интерактивное заземление «5-4-3-2-1»</h2>
                </div>

                <p class="text-slate-300 text-sm mb-6">Эта техника возвращает вас в физическую реальность из пучины панических фантазий и тревожных мыслей. Медленно найдите и введите в поля ниже окружающие вас объекты:</p>

                <!-- Grounding Inputs Container -->
                <div class="space-y-4">
                    <!-- Step 5 (Sight) -->
                    <div class="p-4 bg-slate-950 rounded-xl border border-emerald-500/10 space-y-2">
                        <div class="flex items-center justify-between">
                            <span class="text-emerald-400 font-bold text-sm">👁️ 5 Вещей, которые вы видите</span>
                            <span class="text-xs text-slate-500">Посмотрите вокруг</span>
                        </div>
                        <div class="grid grid-cols-2 sm:grid-cols-5 gap-2">
                            <input type="text" placeholder="1-й предмет" class="bg-slate-900 border border-slate-800 rounded-lg p-2 text-xs text-white placeholder-slate-600 focus:border-emerald-500 outline-none">
                            <input type="text" placeholder="2-й предмет" class="bg-slate-900 border border-slate-800 rounded-lg p-2 text-xs text-white placeholder-slate-600 focus:border-emerald-500 outline-none">
                            <input type="text" placeholder="3-й предмет" class="bg-slate-900 border border-slate-800 rounded-lg p-2 text-xs text-white placeholder-slate-600 focus:border-emerald-500 outline-none">
                            <input type="text" placeholder="4-й предмет" class="bg-slate-900 border border-slate-800 rounded-lg p-2 text-xs text-white placeholder-slate-600 focus:border-emerald-500 outline-none">
                            <input type="text" placeholder="5-й предмет" class="bg-slate-900 border border-slate-800 rounded-lg p-2 text-xs text-white placeholder-slate-600 focus:border-emerald-500 outline-none">
                        </div>
                    </div>

                    <!-- Step 4 (Touch) -->
                    <div class="p-4 bg-slate-950 rounded-xl border border-emerald-500/10 space-y-2">
                        <div class="flex items-center justify-between">
                            <span class="text-emerald-400 font-bold text-sm">✋ 4 Физических ощущения</span>
                            <span class="text-xs text-slate-500">Одежда, температура, пол под ногами...</span>
                        </div>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
                            <input type="text" placeholder="Текстура / Тепло..." class="bg-slate-900 border border-slate-800 rounded-lg p-2 text-xs text-white placeholder-slate-600 focus:border-emerald-500 outline-none">
                            <input type="text" placeholder="Контакт стоп с полом..." class="bg-slate-900 border border-slate-800 rounded-lg p-2 text-xs text-white placeholder-slate-600 focus:border-emerald-500 outline-none">
                            <input type="text" placeholder="Дыхание..." class="bg-slate-900 border border-slate-800 rounded-lg p-2 text-xs text-white placeholder-slate-600 focus:border-emerald-500 outline-none">
                            <input type="text" placeholder="Опора сиденья..." class="bg-slate-900 border border-slate-800 rounded-lg p-2 text-xs text-white placeholder-slate-600 focus:border-emerald-500 outline-none">
                        </div>
                    </div>

                    <!-- Step 3 (Hearing) -->
                    <div class="p-4 bg-slate-950 rounded-xl border border-emerald-500/10 space-y-2">
                        <div class="flex items-center justify-between">
                            <span class="text-emerald-400 font-bold text-sm">👂 3 Звука вокруг вас</span>
                            <span class="text-xs text-slate-500">Прислушайтесь к окружению</span>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
                            <input type="text" placeholder="Шум за окном / гул..." class="bg-slate-900 border border-slate-800 rounded-lg p-2 text-xs text-white placeholder-slate-600 focus:border-emerald-500 outline-none">
                            <input type="text" placeholder="Тиканье часов / разговоры..." class="bg-slate-900 border border-slate-800 rounded-lg p-2 text-xs text-white placeholder-slate-600 focus:border-emerald-500 outline-none">
                            <input type="text" placeholder="Ваше собственное дыхание..." class="bg-slate-900 border border-slate-800 rounded-lg p-2 text-xs text-white placeholder-slate-600 focus:border-emerald-500 outline-none">
                        </div>
                    </div>

                    <!-- Step 2 (Smell) -->
                    <div class="p-4 bg-slate-950 rounded-xl border border-emerald-500/10 space-y-2">
                        <div class="flex items-center justify-between">
                            <span class="text-emerald-400 font-bold text-sm">👃 2 Запаха</span>
                            <span class="text-xs text-slate-500">Постарайтесь уловить тончайший аромат</span>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                            <input type="text" placeholder="Запах кофе / книг / воздуха..." class="bg-slate-900 border border-slate-800 rounded-lg p-2 text-xs text-white placeholder-slate-600 focus:border-emerald-500 outline-none">
                            <input type="text" placeholder="Парфюм / запах мебели..." class="bg-slate-900 border border-slate-800 rounded-lg p-2 text-xs text-white placeholder-slate-600 focus:border-emerald-500 outline-none">
                        </div>
                    </div>

                    <!-- Step 1 (Taste) -->
                    <div class="p-4 bg-slate-950 rounded-xl border border-emerald-500/10 space-y-2">
                        <div class="flex items-center justify-between">
                            <span class="text-emerald-400 font-bold text-sm">👅 1 Вкус</span>
                            <span class="text-xs text-slate-500">Вкус во рту прямо сейчас</span>
                        </div>
                        <input type="text" placeholder="Мята / вода / нейтральный вкус..." class="w-full bg-slate-900 border border-slate-800 rounded-lg p-2 text-xs text-white placeholder-slate-600 focus:border-emerald-500 outline-none">
                    </div>
                </div>

                <div class="flex justify-between items-center pt-6">
                    <button onclick="clearGrounding()" class="text-slate-500 hover:text-slate-300 text-xs transition">Очистить поля</button>
                    <button onclick="completeGrounding()" class="px-6 py-2.5 bg-emerald-600 hover:bg-emerald-500 text-white font-bold rounded-xl text-xs transition">Заземление выполнено</button>
                </div>
            </div>
        </div>

        <!-- Tab: Catharsis (Explosive / Art Therapy Room) -->
        <div id="tab-catharsis" class="hidden space-y-6">
            <div class="bg-slate-900 border border-slate-800 rounded-2xl p-6 shadow-xl relative">
                <button onclick="switchTab('menu')" class="absolute top-4 right-4 text-slate-400 hover:text-white transition">
                    <i data-lucide="x" class="w-6 h-6"></i>
                </button>
                <div class="flex items-center space-x-3 mb-4">
                    <div class="p-2 bg-rose-500/10 text-rose-400 rounded-lg">
                        <i data-lucide="flame" class="w-5 h-5"></i>
                    </div>
                    <h2 class="text-lg font-bold text-white">Кабинет катарсиса и разрядки</h2>
                </div>

                <!-- Sub-tabs for Catharsis: Art vs Letter -->
                <div class="flex space-x-2 bg-slate-950 p-1 rounded-lg mb-6">
                    <button onclick="switchCatharsisSubTab('letter')" id="btn-catharsis-letter" class="flex-1 py-2 text-xs font-semibold rounded-md transition bg-rose-950 text-rose-200">
                        <i data-lucide="pen-tool" class="w-3.5 h-3.5 inline mr-1"></i> Уничтожитель обид (Письмо)
                    </button>
                    <button onclick="switchCatharsisSubTab('art')" id="btn-catharsis-art" class="flex-1 py-2 text-xs font-semibold rounded-md transition text-slate-400 hover:text-white">
                        <i data-lucide="palette" class="w-3.5 h-3.5 inline mr-1"></i> Холст экспрессии (Арт-выплеск)
                    </button>
                </div>

                <!-- Sub-tab contents 1: Letter destroyer -->
                <div id="catharsis-letter" class="space-y-4">
                    <div class="text-slate-300 text-xs space-y-2">
                        <p><strong>Инструкция:</strong> Напишите терапевтическое письмо обидчику или выразите на бумаге весь свой гнев, злость и страхи. Пишите быстро, не думая о правилах и орфографии.</p>
                        <p class="text-rose-400/80">После завершения нажмите кнопку <strong>«Сжечь письмо»</strong>. Текст полностью сотрется навсегда, освобождая ваше ментальное пространство.</p>
                    </div>

                    <!-- Letter Area container for burning effect animation -->
                    <div class="relative rounded-xl overflow-hidden bg-slate-950 p-1 border border-rose-950">
                        <textarea id="expressive-letter" rows="8" placeholder="Напишите всё, что кипит внутри... Твои слова никогда не будут прочитаны кем-то, кроме тебя. Выпусти эту энергию." class="w-full bg-slate-950 p-4 text-sm text-slate-200 placeholder-slate-600 outline-none resize-none transition-all duration-300"></textarea>
                    </div>

                    <div class="flex justify-end pt-2">
                        <button onclick="burnLetter()" class="px-6 py-3 bg-gradient-to-r from-red-600 to-amber-500 hover:from-red-500 hover:to-amber-400 text-white font-bold rounded-xl text-sm transition shadow-lg shadow-red-600/30 flex items-center gap-2">
                            <i data-lucide="flame" class="w-4 h-4"></i> Сжечь и отпустить
                        </button>
                    </div>
                </div>

                <!-- Sub-tab contents 2: Art Expressive Canvas -->
                <div id="catharsis-art" class="hidden space-y-4">
                    <p class="text-slate-300 text-xs"><strong>Интуитивное рисование:</strong> Выплесните эмоцию на холст с помощью штрихов, ярких клякс или резких линий. Изменяйте цвета от агрессивных до мягких по мере разрядки.</p>
                    
                    <div class="flex items-center justify-between bg-slate-950 p-2.5 rounded-lg border border-slate-800">
                        <!-- Color palette picker -->
                        <div class="flex items-center space-x-1.5">
                            <span class="text-xs text-slate-500 mr-1">Цвет:</span>
                            <button onclick="setCanvasColor('#ef4444')" class="w-6 h-6 rounded-full bg-red-500 ring-2 ring-white/20 active:ring-white border border-black" title="Гнев, импульсивность"></button>
                            <button onclick="setCanvasColor('#f59e0b')" class="w-6 h-6 rounded-full bg-amber-500 ring-2 ring-white/20 active:ring-white border border-black" title="Напряжение, тревога"></button>
                            <button onclick="setCanvasColor('#3b82f6')" class="w-6 h-6 rounded-full bg-blue-500 ring-2 ring-white/20 active:ring-white border border-black" title="Одиночество, грусть"></button>
                            <button onclick="setCanvasColor('#000000')" class="w-6 h-6 rounded-full bg-black ring-2 ring-white/20 active:ring-white border border-slate-700" title="Страх, пустота"></button>
                            <button onclick="setCanvasColor('#10b981')" class="w-6 h-6 rounded-full bg-emerald-500 ring-2 ring-white/20 active:ring-white border border-black" title="Исцеление, покой"></button>
                        </div>

                        <!-- Thickness tool -->
                        <div class="flex items-center space-x-2">
                            <span class="text-xs text-slate-500">Толщина:</span>
                            <input type="range" id="canvas-thickness" min="2" max="30" value="8" class="w-20 accent-rose-500">
                        </div>
                    </div>

                    <!-- Responsive Canvas Container -->
                    <div class="relative bg-white rounded-xl overflow-hidden shadow-inner h-64 border-2 border-slate-800">
                        <canvas id="expressive-canvas" class="w-full h-full block cursor-crosshair"></canvas>
                        
                        <!-- Overlay when canvas empty -->
                        <div id="canvas-overlay" class="absolute inset-0 flex items-center justify-center bg-slate-900/80 pointer-events-none text-center p-4">
                            <div>
                                <i data-lucide="pen-tool" class="w-8 h-8 mx-auto text-slate-500 mb-2 animate-bounce"></i>
                                <p class="text-slate-400 text-xs">Проведите пальцем или мышкой здесь, чтобы начать хаотичный рисунок гнева</p>
                            </div>
                        </div>
                    </div>

                    <div class="flex justify-between items-center pt-2">
                        <button onclick="clearCanvas()" class="px-4 py-2 bg-slate-800 hover:bg-slate-700 text-slate-300 text-xs font-semibold rounded-lg transition">Очистить холст</button>
                        <button onclick="ripCanvas()" class="px-6 py-2.5 bg-rose-600 hover:bg-rose-500 text-white font-bold rounded-xl text-xs transition flex items-center gap-1.5 shadow-lg shadow-rose-600/20">
                            <i data-lucide="scissors" class="w-3.5 h-3.5"></i> Порвать рисунок (Сброс)
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Tab: Reference & Info (About the project) -->
        <div id="tab-info" class="hidden space-y-6">
            <div class="bg-slate-900 border border-slate-800 rounded-2xl p-6 shadow-xl relative">
                <button onclick="switchTab('menu')" class="absolute top-4 right-4 text-slate-400 hover:text-white transition">
                    <i data-lucide="x" class="w-6 h-6"></i>
                </button>
                
                <h2 class="text-xl font-bold text-white mb-2">Методическая справка</h2>
                <p class="text-slate-400 text-xs mb-6">Проект разработан на основе курсового сообщения студента ПГУ им. Евфросинии Полоцкой Сидоровой Е.Ю.</p>

                <div class="space-y-4 text-sm text-slate-300">
                    <div class="p-4 bg-slate-950 rounded-xl space-y-2">
                        <h3 class="font-bold text-white text-sm">🧠 Природа отрицательных эмоций:</h3>
                        <p class="text-xs">Отрицательные эмоции — это мощный психофизический процесс. В ответ на триггер амигдала запускает гипоталамо-гипофизарно-адреналовую систему, выбрасывая в кровь гормоны стресса (адреналин, норадреналин, кортизол). Сознательное подавление этих импульсов приводит к росту мышечного тонуса и формированию мышечного панциря (по В. Райху), что в дальнейшем провоцирует психосоматику.</p>
                    </div>

                    <div class="p-4 bg-slate-950 rounded-xl space-y-2">
                        <h3 class="font-bold text-white text-sm">🌬️ Почему помогает Дыхание?</h3>
                        <p class="text-xs">Дыхание — единственный вегетативный процесс, подконтрольный воле человека. Длинные выдохи и задержки дыхания активируют парасимпатическую нервную систему (блуждающий нерв), отправляя в головной мозг сигнал: "Я в безопасности". Это быстро нормализует сердцебиение и снижает паническую реакцию.</p>
                    </div>

                    <div class="p-4 bg-slate-950 rounded-xl space-y-2">
                        <h3 class="font-bold text-white text-sm">⚡ Как работает Релаксация Джекобсона?</h3>
                        <p class="text-xs">Метод прогрессивной мышечной релаксации (ПМР) Э. Джекобсона опирается на физиологический закон: период сильного перенапряжения мышцы завершается её автоматическим глубоким расслаблением. Расслабляя тело, мы снижаем возбудимость центральной нервной системы.</p>
                    </div>

                    <div class="p-4 bg-slate-950 rounded-xl space-y-2">
                        <h3 class="font-bold text-white text-sm">🌍 Зачем нужно Заземление «5-4-3-2-1»?</h3>
                        <p class="text-xs">При тревоге и стрессе фокус внимания блокируется на пугающей мысли. Принудительное переключение внимания на 5 каналов сенсорной информации (зрение, осязание, слух, обоняние, вкус) перегружает амигдалу и включает лобную кору, возвращая человеку самоконтроль.</p>
                    </div>
                </div>

                <div class="pt-4 flex justify-center">
                    <button onclick="switchTab('menu')" class="px-6 py-2 bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-semibold rounded-lg transition">Вернуться в главное меню</button>
                </div>
            </div>
        </div>

    </main>

    <!-- Bottom Navigation / Quick tabs -->
    <nav class="bg-slate-900 border-t border-slate-800 py-3 px-4 sticky bottom-0 z-50 shadow-lg">
        <div class="max-w-md mx-auto flex justify-around items-center">
            <button onclick="switchTab('menu')" id="nav-menu" class="flex flex-col items-center space-y-1 text-indigo-400">
                <i data-lucide="home" class="w-5 h-5"></i>
                <span class="text-[10px] font-medium">Главная</span>
            </button>
            <button onclick="switchTab('breath')" id="nav-breath" class="flex flex-col items-center space-y-1 text-slate-400 hover:text-slate-200">
                <i data-lucide="wind" class="w-5 h-5"></i>
                <span class="text-[10px] font-medium">Дыхание</span>
            </button>
            <button onclick="switchTab('muscle')" id="nav-muscle" class="flex flex-col items-center space-y-1 text-slate-400 hover:text-slate-200">
                <i data-lucide="accessibility" class="w-5 h-5"></i>
                <span class="text-[10px] font-medium">Тело</span>
            </button>
            <button onclick="switchTab('grounding')" id="nav-grounding" class="flex flex-col items-center space-y-1 text-slate-400 hover:text-slate-200">
                <i data-lucide="footprints" class="w-5 h-5"></i>
                <span class="text-[10px] font-medium">Заземление</span>
            </button>
            <button onclick="switchTab('catharsis')" id="nav-catharsis" class="flex flex-col items-center space-y-1 text-slate-400 hover:text-slate-200">
                <i data-lucide="flame" class="w-5 h-5"></i>
                <span class="text-[10px] font-medium">Разрядка</span>
            </button>
        </div>
    </nav>

    <!-- Toast message box (Custom Notification) -->
    <div id="toast" class="fixed top-20 left-1/2 -translate-x-1/2 bg-slate-850 border border-indigo-500 text-white text-xs font-semibold py-3 px-6 rounded-xl shadow-2xl opacity-0 scale-95 pointer-events-none transition-all duration-300 z-50 flex items-center space-x-2">
        <span id="toast-icon">ℹ️</span>
        <span id="toast-text">Сообщение</span>
    </div>

    <!-- JS Logic -->
    <script>
        // Initializing Icons
        lucide.createIcons();

        // --- GLOBAL APP STATE & NAVIGATION ---
        let currentTab = 'menu';

        function switchTab(tabId) {
            // Hide all tabs
            document.querySelectorAll('main > div').forEach(tab => tab.classList.add('hidden'));
            // Show target tab
            document.getElementById(`tab-${tabId}`).classList.remove('hidden');

            // Reset navigation indicators
            document.querySelectorAll('nav button').forEach(btn => {
                btn.classList.remove('text-indigo-400');
                btn.classList.add('text-slate-400');
            });
            // Mark active
            const navBtn = document.getElementById(`nav-${tabId}`);
            if (navBtn) {
                navBtn.classList.add('text-indigo-400');
                navBtn.classList.remove('text-slate-400');
            }

            currentTab = tabId;

            // Specific init logic
            if (tabId === 'breath') {
                initBreathing();
            } else if (tabId === 'muscle') {
                updateMuscleStepUI();
            } else if (tabId === 'catharsis') {
                initCatharsisCanvas();
            }
        }

        // Custom Notification helper (No browser alerts)
        function showNotification(message, icon = '🧠') {
            const toast = document.getElementById('toast');
            const toastText = document.getElementById('toast-text');
            const toastIcon = document.getElementById('toast-icon');

            toastText.textContent = message;
            toastIcon.textContent = icon;

            // Anim-in
            toast.classList.remove('opacity-0', 'scale-95', 'pointer-events-none');
            toast.classList.add('opacity-100', 'scale-100');

            setTimeout(() => {
                // Anim-out
                toast.classList.add('opacity-0', 'scale-95', 'pointer-events-none');
                toast.classList.remove('opacity-100', 'scale-100');
            }, 3500);
        }

        // --- SECTION 1: STRESS DIAGNOSTICS ---
        function diagnoseStress(type) {
            const rBox = document.getElementById('recommendation-box');
            const dBox = document.getElementById('diagnostic-box');
            const rText = document.getElementById('recommendation-text');
            const primaryBtn = document.getElementById('recommendation-btn-primary');

            dBox.classList.add('hidden');
            rBox.classList.remove('hidden');

            if (type === 'anger') {
                rText.innerHTML = "Обнаружен высокий уровень <strong>эмоционального возбуждения и гнева</strong>. Ваши гормоны стресса (адреналин и кортизол) сейчас на пике. Вам необходима немедленная <strong>разрядка (катарсис)</strong>, чтобы вывести напряжение из тела, минуя психосоматику.";
                primaryBtn.textContent = "Перейти к разрядке";
                primaryBtn.onclick = () => switchTab('catharsis');
            } else if (type === 'anxiety') {
                rText.innerHTML = "Обнаружено состояние <strong>повышенной тревоги / панического страха</strong>. Амигдала сигнализирует об опасности. Вам необходимо срочно включить парасимпатическую систему с помощью <strong>Дыхания по Квадрату</strong> или техники <strong>когнитивного заземления 5-4-3-2-1</strong>.";
                primaryBtn.textContent = "Начать заземление";
                primaryBtn.onclick = () => switchTab('grounding');
            } else if (type === 'apathy') {
                rText.innerHTML = "Вы испытываете симптомы <strong>эмоционального выгорания и мышечного панциря</strong>. Напряжение копилось в теле долгое время. Идеальным решением будет <strong>релаксация по Э. Джекобсону</strong>, чтобы снять глубокие зажимы в мышцах.";
                primaryBtn.textContent = "Релаксация Джекобсона";
                primaryBtn.onclick = () => switchTab('muscle');
            } else {
                rText.innerHTML = "Похоже, ваше состояние стабильно! Отличный момент для <strong>профилактической саморегуляции</strong>. Квадратное дыхание поможет улучшить концентрацию и укрепить вегетативный баланс.";
                primaryBtn.textContent = "Включить дыхание";
                primaryBtn.onclick = () => switchTab('breath');
            }
        }

        function resetDiagnosis() {
            document.getElementById('recommendation-box').classList.add('hidden');
            document.getElementById('diagnostic-box').classList.remove('hidden');
        }


        // --- SECTION 2: BREATHING TRAINER ---
        let breathingInterval = null;
        let breathingActive = false;
        let breathStateIndex = 0; // 0: inhale, 1: hold (inhale), 2: exhale, 3: hold (exhale)
        let breathTimerValue = 0;
        let breathMode = 'square'; // 'square' or '478'

        const techExplainDB = {
            'square': `
                <p class="font-bold text-white mb-1">Схема: Вдох 4с -> Задержка 4с -> Выдох 4с -> Задержка 4с</p>
                <p><strong>Биологический смысл:</strong> Используется спецслужбами для мгновенного снижения ЧСС и нормализации пульса. Помогает прервать паническую атаку и восстановить ясность ума.</p>
            `,
            '478': `
                <p class="font-bold text-white mb-1">Схема: Вдох 4с -> Задержка 7с -> Длинный Выдох 8с</p>
                <p><strong>Биологический смысл:</strong> Длинный затяжной выдох со звуком "хссс" напрямую активирует блуждающий нерв, замедляя сердечный ритм и переводя организм в режим сна и глубокого покоя.</p>
            `
        };

        function setBreathingTechnique(mode) {
            if (breathingActive) {
                toggleBreathing(); // Stop if running
            }
            breathMode = mode;
            
            const btnSquare = document.getElementById('btn-tech-square');
            const btn478 = document.getElementById('btn-tech-478');

            if (mode === 'square') {
                btnSquare.className = "flex-1 py-2 text-xs font-semibold rounded-md transition bg-cyan-600 text-white";
                btn478.className = "flex-1 py-2 text-xs font-semibold rounded-md transition text-slate-400 hover:text-white";
            } else {
                btn478.className = "flex-1 py-2 text-xs font-semibold rounded-md transition bg-cyan-600 text-white";
                btnSquare.className = "flex-1 py-2 text-xs font-semibold rounded-md transition text-slate-400 hover:text-white";
            }
            initBreathing();
        }

        function initBreathing() {
            const explanation = document.getElementById('tech-explanation');
            explanation.innerHTML = techExplainDB[breathMode];
            
            document.getElementById('breath-timer').textContent = "0";
            document.getElementById('breath-state').textContent = "Готов к запуску";
            document.getElementById('breath-state').className = "text-xl font-bold text-cyan-300 mt-6 tracking-wide uppercase";
            
            const circle = document.getElementById('breath-circle');
            circle.style.transform = "scale(1)";
        }

        function toggleBreathing() {
            const btn = document.getElementById('btn-breath-control');
            if (breathingActive) {
                // Stop
                clearInterval(breathingInterval);
                breathingActive = false;
                btn.innerHTML = '<i data-lucide="play" class="w-4 h-4"></i> Начать практику';
                initBreathing();
                showNotification("Практика завершена. Возвращайтесь по мере необходимости.", "🌬️");
            } else {
                // Start
                breathingActive = true;
                btn.innerHTML = '<i data-lucide="square" class="w-4 h-4"></i> Остановить';
                startBreathingCycle();
            }
            lucide.createIcons();
        }

        function startBreathingCycle() {
            breathStateIndex = 0;
            breathTimerValue = 1;
            runBreathingState();

            breathingInterval = setInterval(() => {
                const limits = breathMode === 'square' ? [4, 4, 4, 4] : [4, 7, 8];
                const currentLimit = limits[breathStateIndex];

                if (breathTimerValue >= currentLimit) {
                    // Switch state
                    breathStateIndex = (breathStateIndex + 1) % limits.length;
                    breathTimerValue = 1;
                } else {
                    breathTimerValue++;
                }

                runBreathingState();
            }, 1000);
        }

        function runBreathingState() {
            const timerLabel = document.getElementById('breath-timer');
            const stateLabel = document.getElementById('breath-state');
            const circle = document.getElementById('breath-circle');
            const bgPulse = document.getElementById('breath-bg-pulse');

            timerLabel.textContent = breathTimerValue;

            if (breathMode === 'square') {
                // Square: Inhale (0), Hold (1), Exhale (2), Hold (3)
                if (breathStateIndex === 0) {
                    stateLabel.textContent = "Вдох...";
                    stateLabel.className = "text-xl font-bold text-teal-300 mt-6 tracking-wide uppercase";
                    circle.style.transform = "scale(1.4)";
                    bgPulse.style.transform = "scale(1.6)";
                } else if (breathStateIndex === 1) {
                    stateLabel.textContent = "Задержка...";
                    stateLabel.className = "text-xl font-bold text-amber-300 mt-6 tracking-wide uppercase";
                } else if (breathStateIndex === 2) {
                    stateLabel.textContent = "Выдох...";
                    stateLabel.className = "text-xl font-bold text-cyan-400 mt-6 tracking-wide uppercase";
                    circle.style.transform = "scale(1)";
                    bgPulse.style.transform = "scale(1)";
                } else if (breathStateIndex === 3) {
                    stateLabel.textContent = "Задержка...";
                    stateLabel.className = "text-xl font-bold text-amber-300 mt-6 tracking-wide uppercase";
                }
            } else {
                // 4-7-8: Inhale (0), Hold (1), Exhale (2)
                if (breathStateIndex === 0) {
                    stateLabel.textContent = "Вдох...";
                    stateLabel.className = "text-xl font-bold text-teal-300 mt-6 tracking-wide uppercase";
                    circle.style.transform = "scale(1.4)";
                    bgPulse.style.transform = "scale(1.6)";
                } else if (breathStateIndex === 1) {
                    stateLabel.textContent = "Задержите дыхание...";
                    stateLabel.className = "text-xl font-bold text-amber-300 mt-6 tracking-wide uppercase";
                } else if (breathStateIndex === 2) {
                    stateLabel.textContent = "Плавный Выдох (хссс)...";
                    stateLabel.className = "text-xl font-bold text-cyan-400 mt-6 tracking-wide uppercase";
                    circle.style.transform = "scale(1)";
                    bgPulse.style.transform = "scale(1)";
                }
            }
        }


        // --- SECTION 3: JACOBSON MUSCLE RELAXATION ---
        let muscleStep = 1;
        let muscleTimer = null;
        let muscleTimeLeft = 7;
        let musclePhase = 'idle'; // 'idle', 'tension', 'relaxation'

        const muscleStepsData = {
            1: {
                title: "Сожмите кулаки",
                desc: "Сожмите ладони в кулаки с максимальной силой до появления дрожи. Чувствуйте предплечья.",
                emoji: "✊"
            },
            2: {
                title: "Плечи к ушам",
                desc: "Подтяните плечи высоко к ушам, втяните голову. Напрягите шею и верхнюю часть спины.",
                emoji: "🤷"
            },
            3: {
                title: "Сжатие лица и челюстей",
                desc: "Сильно зажмурьте глаза, сморщите нос, сожмите челюсти до упора. Утилизируйте гнев лица.",
                emoji: "😬"
            },
            4: {
                title: "Сведение лопаток",
                desc: "Отведите плечи назад, пытаясь соединить лопатки. Раскройте грудную клетку.",
                emoji: "🧍"
            },
            5: {
                title: "Напрягите пресс",
                desc: "Втяните и максимально зажмите мышцы живота, словно готовитесь отразить удар.",
                emoji: "🛡️"
            },
            6: {
                title: "Вытяните ноги и стопы",
                desc: "Вытяните ноги вперед, потяните носки на себя, напрягая икры и бедра со всей силы.",
                emoji: "🦶"
            }
        };

        function updateMuscleStepUI() {
            const data = muscleStepsData[muscleStep];
            document.getElementById('muscle-step-num').textContent = muscleStep;
            document.getElementById('muscle-step-name').textContent = data.title;
            document.getElementById('muscle-action-emoji').textContent = data.emoji;
            document.getElementById('muscle-action-title').textContent = data.title;
            document.getElementById('muscle-action-desc').textContent = data.desc;

            // Set progress bar width
            const percent = (muscleStep / 6) * 100;
            document.getElementById('muscle-progress').style.width = `${percent}%`;

            // Style step pills
            for (let i = 1; i <= 6; i++) {
                const pill = document.getElementById(`step-pill-${i}`);
                if (i === muscleStep) {
                    pill.className = "p-2.5 rounded-lg bg-amber-500/10 border border-amber-500/20 text-center text-xs text-slate-300 font-bold transition-all";
                } else if (i < muscleStep) {
                    pill.className = "p-2.5 rounded-lg bg-slate-950 border border-emerald-500/10 text-center text-xs text-emerald-500/60 font-medium transition-all";
                } else {
                    pill.className = "p-2.5 rounded-lg bg-slate-950 text-center text-xs text-slate-500 transition-all";
                }
            }

            // Reset step timer state
            clearInterval(muscleTimer);
            document.getElementById('muscle-timer').textContent = "--";
            document.getElementById('muscle-timer-label').textContent = "Ожидание старта";
            document.getElementById('btn-muscle-timer').innerHTML = '<i data-lucide="play" class="w-4 h-4"></i> Напрячь (7 сек)';
            lucide.createIcons();
            musclePhase = 'idle';
        }

        function startMuscleTimer() {
            if (musclePhase !== 'idle') return;

            // Phase 1: Tension (7 seconds)
            musclePhase = 'tension';
            muscleTimeLeft = 7;
            document.getElementById('muscle-timer').textContent = muscleTimeLeft;
            document.getElementById('muscle-timer-label').textContent = "НАПРЯГАЙТЕ!";
            document.getElementById('muscle-timer-label').className = "text-xs text-red-400 mt-2 font-bold animate-pulse";
            document.getElementById('btn-muscle-timer').className = "px-6 py-3 bg-red-600 text-white font-bold rounded-lg text-sm transition pointer-events-none";

            muscleTimer = setInterval(() => {
                muscleTimeLeft--;
                if (muscleTimeLeft <= 0) {
                    clearInterval(muscleTimer);
                    startMuscleRelaxationPhase();
                } else {
                    document.getElementById('muscle-timer').textContent = muscleTimeLeft;
                }
            }, 1000);
        }

        function startMuscleRelaxationPhase() {
            // Phase 2: Relaxation (10 seconds)
            musclePhase = 'relaxation';
            muscleTimeLeft = 10;
            document.getElementById('muscle-timer').textContent = muscleTimeLeft;
            document.getElementById('muscle-timer-label').textContent = "ОТПУСТИТЕ. РАССЛАБЬТЕСЬ.";
            document.getElementById('muscle-timer-label').className = "text-xs text-emerald-400 mt-2 font-bold";
            showNotification("Сбросьте напряжение! Почувствуйте тепло и тяжесть.", "🧘");

            muscleTimer = setInterval(() => {
                muscleTimeLeft--;
                if (muscleTimeLeft <= 0) {
                    clearInterval(muscleTimer);
                    musclePhase = 'idle';
                    document.getElementById('muscle-timer').textContent = "Ок";
                    document.getElementById('muscle-timer-label').textContent = "Упражнение завершено!";
                    document.getElementById('muscle-timer-label').className = "text-xs text-slate-500 mt-2";
                    document.getElementById('btn-muscle-timer').className = "px-6 py-3 bg-amber-600 hover:bg-amber-500 text-white font-bold rounded-lg text-sm transition";
                    document.getElementById('btn-muscle-timer').innerHTML = '<i data-lucide="check" class="w-4 h-4"></i> Выполнено!';
                    lucide.createIcons();
                } else {
                    document.getElementById('muscle-timer').textContent = muscleTimeLeft;
                }
            }, 1000);
        }

        function nextMuscleStep() {
            if (muscleStep < 6) {
                muscleStep++;
                updateMuscleStepUI();
            } else {
                showNotification("Вы завершили весь цикл релаксации по Джекобсону!", "✨");
            }
        }

        function prevMuscleStep() {
            if (muscleStep > 1) {
                muscleStep--;
                updateMuscleStepUI();
            }
        }


        // --- SECTION 4: GROUNDING (5-4-3-2-1) ---
        function clearGrounding() {
            document.querySelectorAll('#tab-grounding input').forEach(input => input.value = '');
            showNotification("Поля заземления очищены.", "🧹");
        }

        function completeGrounding() {
            // Count filled inputs
            const inputs = document.querySelectorAll('#tab-grounding input');
            let filledCount = 0;
            inputs.forEach(input => {
                if (input.value.trim() !== '') filledCount++;
            });

            if (filledCount < 5) {
                showNotification("Постарайтесь заполнить хотя бы несколько полей, чтобы восстановить связь с миром.", "💡");
            } else {
                showNotification("Отличная работа! Мозг вернулся в физическую реальность.", "💚");
                setTimeout(() => {
                    switchTab('menu');
                }, 1500);
            }
        }


        // --- SECTION 5: CATHARSIS ROOM (Art & Expressive Letter) ---
        let currentCatharsisTab = 'letter';
        
        // Canvas Drawing State
        let canvas, ctx;
        let isDrawing = false;
        let canvasColor = '#ef4444'; // default red anger

        function switchCatharsisSubTab(tab) {
            currentCatharsisTab = tab;
            const btnLetter = document.getElementById('btn-catharsis-letter');
            const btnArt = document.getElementById('btn-catharsis-art');
            const bodyLetter = document.getElementById('catharsis-letter');
            const bodyArt = document.getElementById('catharsis-art');

            if (tab === 'letter') {
                btnLetter.className = "flex-1 py-2 text-xs font-semibold rounded-md transition bg-rose-950 text-rose-200";
                btnArt.className = "flex-1 py-2 text-xs font-semibold rounded-md transition text-slate-400 hover:text-white";
                bodyLetter.classList.remove('hidden');
                bodyArt.classList.add('hidden');
            } else {
                btnArt.className = "flex-1 py-2 text-xs font-semibold rounded-md transition bg-rose-950 text-rose-200";
                btnLetter.className = "flex-1 py-2 text-xs font-semibold rounded-md transition text-slate-400 hover:text-white";
                bodyArt.classList.remove('hidden');
                bodyLetter.classList.add('hidden');
                initCatharsisCanvas();
            }
        }

        // 5.1 Expressive Letter "Burner"
        function burnLetter() {
            const area = document.getElementById('expressive-letter');
            if (area.value.trim() === "") {
                showNotification("Сначала напишите что-нибудь на листе обид.", "✍️");
                return;
            }

            // Fire Burn Animation on Textarea
            area.classList.add('burning-effect');
            showNotification("Письмо сгорает... Вы освобождаетесь от этих чувств.", "🔥");

            setTimeout(() => {
                area.value = "";
                area.classList.remove('burning-effect');
            }, 2500);
        }

        // 5.2 Art Canvas
        function initCatharsisCanvas() {
            canvas = document.getElementById('expressive-canvas');
            ctx = canvas.getContext('2d');
            
            // Adjust canvas sizes to display width/height dynamically
            resizeCanvas();
            
            // Clear default transparent canvas with solid white color
            clearCanvas();

            // Set up pointer event handlers for desktop & mobile
            canvas.addEventListener('mousedown', startDrawing);
            canvas.addEventListener('mousemove', draw);
            canvas.addEventListener('mouseup', stopDrawing);
            canvas.addEventListener('mouseleave', stopDrawing);

            canvas.addEventListener('touchstart', startDrawingTouch, { passive: false });
            canvas.addEventListener('touchmove', drawTouch, { passive: false });
            canvas.addEventListener('touchend', stopDrawing);

            // Handle window resizing
            window.addEventListener('resize', resizeCanvas);
        }

        function resizeCanvas() {
            if (!canvas) return;
            const rect = canvas.getBoundingClientRect();
            // Cache current image before resize
            const tempImage = ctx ? canvas.toDataURL() : null;
            
            canvas.width = rect.width;
            canvas.height = rect.height;

            // Restore canvas contents after dimension change
            if (tempImage && ctx) {
                const img = new Image();
                img.onload = () => ctx.drawImage(img, 0, 0);
                img.src = tempImage;
            } else {
                clearCanvas();
            }
        }

        function clearCanvas() {
            if (!ctx) return;
            ctx.fillStyle = '#ffffff';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            document.getElementById('canvas-overlay').style.display = 'flex';
        }

        function ripCanvas() {
            showNotification("Рисунок разорван на мелкие клочки! Очищение совершено.", "✂️");
            clearCanvas();
        }

        function setCanvasColor(color) {
            canvasColor = color;
            showNotification("Цвет выражения изменен.", "🎨");
        }

        function startDrawing(e) {
            isDrawing = true;
            document.getElementById('canvas-overlay').style.display = 'none';
            ctx.beginPath();
            const rect = canvas.getBoundingClientRect();
            ctx.moveTo(e.clientX - rect.left, e.clientY - rect.top);
        }

        function draw(e) {
            if (!isDrawing) return;
            const rect = canvas.getBoundingClientRect();
            ctx.lineTo(e.clientX - rect.left, e.clientY - rect.top);
            ctx.strokeStyle = canvasColor;
            ctx.lineWidth = document.getElementById('canvas-thickness').value;
            ctx.lineCap = 'round';
            ctx.lineJoin = 'round';
            ctx.stroke();
        }

        function stopDrawing() {
            isDrawing = false;
        }

        // Touch mobile wrappers
        function startDrawingTouch(e) {
            e.preventDefault();
            const touch = e.touches[0];
            const mouseEvent = new MouseEvent("mousedown", {
                clientX: touch.clientX,
                clientY: touch.clientY
            });
            canvas.dispatchEvent(mouseEvent);
        }

        function drawTouch(e) {
            e.preventDefault();
            const touch = e.touches[0];
            const mouseEvent = new MouseEvent("mousemove", {
                clientX: touch.clientX,
                clientY: touch.clientY
            });
            canvas.dispatchEvent(mouseEvent);
        }

        // Initial setup on window ready
        window.onload = function() {
            // Load lucide icons again
            lucide.createIcons();
        }
    </script>
</body>
</html>

```
терактив.txt…]()
