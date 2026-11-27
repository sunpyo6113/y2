<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Next-Gen AI Architect | 포트폴리오</title>
    <!-- Tailwind CSS 로드 -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Pretendard & JetBrains Mono -->
    <link rel="stylesheet" as="style" crossorigin href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css" />
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
    <!-- Font Awesome 아이콘 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Pretendard', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    animation: {
                        'shine': 'shine 3s infinite linear',
                        'float': 'float 4s ease-in-out infinite',
                    },
                    keyframes: {
                        shine: {
                            '0%': { backgroundPosition: '200% center' },
                            '100%': { backgroundPosition: '-200% center' },
                        },
                        float: {
                            '0%, 100%': { transform: 'translateY(0)' },
                            '50%': { transform: 'translateY(-6px)' },
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* 청량한 하늘색 베이스 배경 */
        body {
            background-color: #e0f2fe;
            color: #0f172a;
            overflow-x: hidden;
        }
        
        /* 맑고 투명하게 빛나는 하늘빛 그라데이션 & 오로라 효과 */
        .bg-sky-shiny {
            background: 
                radial-gradient(circle at 12% 15%, rgba(255, 255, 255, 0.9) 0%, transparent 45%),
                radial-gradient(circle at 88% 25%, rgba(56, 189, 248, 0.35) 0%, transparent 50%),
                radial-gradient(circle at 50% 85%, rgba(125, 211, 252, 0.45) 0%, transparent 55%),
                linear-gradient(135deg, #e0f2fe 0%, #bae6fd 50%, #e0f2fe 100%);
        }

        /* 샤이니 텍스트 그라데이션 (하늘색 배경 위에서 선명하게 빛나는 블루-인디고-에메랄드 조합) */
        .text-shiny {
            background: linear-gradient(90deg, #0284c7, #2563eb, #0d9488, #0284c7);
            background-size: 200% auto;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: shine 4s linear infinite;
        }

        /* 화이트 프로스트 글래스(Frosted Glass) 카드 및 샤이니 반사 효과 */
        .shiny-card {
            background: rgba(255, 255, 255, 0.78);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.95);
            box-shadow: 0 8px 24px -6px rgba(14, 165, 233, 0.14), 0 2px 6px -1px rgba(14, 165, 233, 0.08);
            transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
        }

        .shiny-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 55%;
            height: 100%;
            background: linear-gradient(to right, transparent, rgba(255, 255, 255, 0.7), transparent);
            transform: skewX(-25deg);
            transition: 0.65s;
        }

        .shiny-card:hover {
            transform: translateY(-3px);
            border-color: #ffffff;
            background: rgba(255, 255, 255, 0.9);
            box-shadow: 0 14px 30px -6px rgba(2, 132, 199, 0.22), 0 0 15px rgba(255, 255, 255, 0.8);
        }

        .shiny-card:hover::before {
            left: 150%;
        }

        /* 토스트 알림 애니메이션 */
        #toast {
            transition: opacity 0.3s ease, transform 0.3s ease;
        }
    </style>
</head>
<body class="bg-sky-shiny min-h-screen flex flex-col justify-between antialiased selection:bg-sky-500 selection:text-white">

    <!-- 상단 네비게이션 (콤팩트 & 밝은 유리 질감) -->
    <header class="sticky top-0 z-40 border-b border-sky-200/80 bg-white/70 backdrop-blur-md">
        <div class="max-w-5xl mx-auto px-4 h-14 flex items-center justify-between">
            <a href="#" class="flex items-center gap-2 font-mono font-bold text-base tracking-tight">
                <span class="w-2.5 h-2.5 rounded-full bg-sky-500 animate-ping"></span>
                <span class="text-slate-900">AI_ARCHITECT<span class="text-sky-600">.dev</span></span>
            </a>
            <nav class="flex items-center gap-4 text-xs sm:text-sm font-semibold text-slate-600">
                <a href="#vision" class="hover:text-sky-600 transition-colors">비전</a>
                <a href="#identity" class="hover:text-blue-600 transition-colors">정체성</a>
                <a href="#lifestyle" class="hover:text-indigo-600 transition-colors">라이프</a>
                <button onclick="showToast('방문해 주셔서 감사합니다! 함께 성장할 날을 기대합니다 🚀')" class="px-3.5 py-1.5 rounded-full bg-gradient-to-r from-sky-500 to-blue-600 text-white font-bold text-xs hover:opacity-95 transition shadow-md shadow-sky-500/25">
                    응원하기
                </button>
            </nav>
        </div>
    </header>

    <!-- 메인 콘텐츠 (간격이 촘촘하고 밀도 높은 Bento Grid 레이아웃) -->
    <main class="max-w-5xl w-full mx-auto px-4 py-6 sm:py-8 space-y-4">
        
        <!-- 1. 히어로 섹션 (핵심 타이틀 & 목표) -->
        <section id="vision" class="shiny-card rounded-2xl p-6 sm:p-8 flex flex-col md:flex-row items-start md:items-center justify-between gap-6">
            <div class="space-y-3 max-w-2xl">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-100/90 border border-sky-300/80 text-sky-700 text-xs font-mono font-semibold">
                    <i class="fa-solid fa-microchip text-sky-600"></i>
                    <span>컴퓨터소프트웨어학과 1학년 • Top 1% 목표</span>
                </div>
                <h1 class="text-2xl sm:text-4xl font-extrabold tracking-tight leading-snug text-slate-900">
                    세상에 없던 <span class="text-shiny">독자적 AI 엔진</span>으로<br>
                    젠슨 황을 넘어설 차세대 개발자
                </h1>
                <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
                    안녕하세요! 현재 컴퓨터소프트웨어를 전공하며 탄탄한 기본기를 다지고 있는 대학생 1학년입니다. 남들이 만든 길을 따르기보다, 패러다임을 바꾸는 코어 AI 아키텍처를 설계하여 <strong class="text-sky-700 font-bold">상위 1% 안의 핵심 인재</strong>로 성장하겠습니다.
                </p>
                <div class="pt-1 flex flex-wrap gap-2">
                    <span class="px-2.5 py-1 rounded-lg bg-sky-50 border border-sky-200 text-xs text-slate-700 font-mono font-medium">#Computer_Software</span>
                    <span class="px-2.5 py-1 rounded-lg bg-blue-50 border border-blue-200 text-xs text-blue-700 font-mono font-medium">#Fluent_English</span>
                    <span class="px-2.5 py-1 rounded-lg bg-teal-50 border border-teal-200 text-xs text-teal-700 font-mono font-medium">#Next_Jensen_Huang</span>
                    <span class="px-2.5 py-1 rounded-lg bg-amber-50 border border-amber-200 text-xs text-amber-700 font-mono font-medium">#Relentless_Effort</span>
                </div>
            </div>

            <!-- 우측 비전 상태 카드 -->
            <div class="w-full md:w-64 shrink-0 rounded-xl bg-sky-50/90 border border-sky-200/80 p-4 space-y-3 shadow-inner">
                <div class="flex items-center justify-between text-xs text-slate-500 font-mono font-semibold">
                    <span>CORE STATS</span>
                    <span class="text-sky-600 flex items-center gap-1"><i class="fa-solid fa-circle text-[8px] animate-pulse"></i> MAXED</span>
                </div>
                <div class="space-y-2">
                    <div>
                        <div class="flex justify-between text-xs mb-1 font-medium">
                            <span class="text-slate-700">노력 & 성실성</span>
                            <span class="text-sky-600 font-bold">100%</span>
                        </div>
                        <div class="w-full bg-sky-200/70 rounded-full h-1.5">
                            <div class="bg-gradient-to-r from-sky-400 to-blue-600 h-1.5 rounded-full w-full"></div>
                        </div>
                    </div>
                    <div>
                        <div class="flex justify-between text-xs mb-1 font-medium">
                            <span class="text-slate-700">영어 & 글로벌 역량</span>
                            <span class="text-teal-600 font-bold">Fluent</span>
                        </div>
                        <div class="w-full bg-sky-200/70 rounded-full h-1.5">
                            <div class="bg-gradient-to-r from-teal-400 to-emerald-500 h-1.5 rounded-full w-11/12"></div>
                        </div>
                    </div>
                    <div>
                        <div class="flex justify-between text-xs mb-1 font-medium">
                            <span class="text-slate-700">상위 1% AI 엔진 도약</span>
                            <span class="text-blue-600 font-bold">Running</span>
                        </div>
                        <div class="w-full bg-sky-200/70 rounded-full h-1.5">
                            <div class="bg-gradient-to-r from-blue-500 to-indigo-500 h-1.5 rounded-full w-4/5 animate-pulse"></div>
                        </div>
                    </div>
                </div>
                <button onclick="triggerMotivation()" class="w-full py-2 rounded-lg bg-white hover:bg-sky-100/70 border border-sky-200 text-xs font-bold text-sky-700 transition shadow-sm flex items-center justify-center gap-1.5">
                    <i class="fa-solid fa-bolt text-amber-500"></i> 오늘의 다짐 확인하기
                </button>
            </div>
        </section>

        <!-- 2. 벤토 그리드 (2x2 구성으로 간격 최소화 & 정보 밀도 극대화) -->
        <section id="identity" class="grid grid-cols-1 md:grid-cols-2 gap-4">
            
            <!-- 카드 1: 4남 3녀의 장남 & 우준이 -->
            <div class="shiny-card rounded-2xl p-5 flex flex-col justify-between space-y-3">
                <div class="flex items-start justify-between">
                    <div class="w-10 h-10 rounded-xl bg-amber-100 border border-amber-200 flex items-center justify-center text-amber-600 text-lg shadow-sm">
                        <i class="fa-solid fa-crown"></i>
                    </div>
                    <span class="text-xs font-mono font-bold px-2.5 py-0.5 rounded-md bg-amber-100/80 text-amber-700 border border-amber-200">FAMILY & CARE</span>
                </div>
                <div>
                    <h2 class="text-lg font-bold text-slate-900 mb-1">4남 3녀의 장남, 그리고 우준이</h2>
                    <p class="text-slate-600 text-sm leading-relaxed">
                        7남매의 맏이로서 배운 책임감과 리더십은 저의 가장 큰 자산입니다. 무엇보다 <span class="text-amber-700 font-semibold">우준이도 맛있는 거 잘 챙겨 먹이고</span> 가족과 주변 사람들을 든든하게 아우를 줄 아는 따뜻한 개발자입니다.
                    </p>
                </div>
                <div class="pt-2 border-t border-sky-100 flex items-center justify-between text-xs text-slate-500">
                    <span>7남매 장남의 뚝심</span>
                    <span class="text-amber-700 font-semibold">우준이 챙김 만렙 🍚</span>
                </div>
            </div>

            <!-- 카드 2: 글로벌 영어 실력 & 지독한 노력 -->
            <div class="shiny-card rounded-2xl p-5 flex flex-col justify-between space-y-3">
                <div class="flex items-start justify-between">
                    <div class="w-10 h-10 rounded-xl bg-sky-100 border border-sky-200 flex items-center justify-center text-sky-600 text-lg shadow-sm">
                        <i class="fa-solid fa-earth-americas"></i>
                    </div>
                    <span class="text-xs font-mono font-bold px-2.5 py-0.5 rounded-md bg-sky-100/80 text-sky-700 border border-sky-200">GLOBAL & EFFORT</span>
                </div>
                <div>
                    <h2 class="text-lg font-bold text-slate-900 mb-1">유창한 영어 & 압도적인 노력파</h2>
                    <p class="text-slate-600 text-sm leading-relaxed">
                        해외 최신 AI 논문과 글로벌 기술 트렌드를 원문으로 거침없이 흡수하는 <span class="text-sky-700 font-semibold">탄탄한 영어 실력</span>을 갖췄습니다. 여기에 재능을 뛰어넘는 <span class="text-blue-700 font-semibold">지독한 노력</span>을 더해 세계 무대에서 젠슨 황과 어깨를 나란히 할 준비가 되어 있습니다.
                    </p>
                </div>
                <div class="pt-2 border-t border-sky-100 flex items-center justify-between text-xs text-slate-500">
                    <span>Global Communication</span>
                    <span class="text-sky-700 font-semibold">노력은 배신하지 않는다</span>
                </div>
            </div>

            <!-- 카드 3: 취미 1 - 운동 & 헬스 -->
            <div id="lifestyle" class="shiny-card rounded-2xl p-5 flex flex-col justify-between space-y-3">
                <div class="flex items-start justify-between">
                    <div class="w-10 h-10 rounded-xl bg-rose-100 border border-rose-200 flex items-center justify-center text-rose-600 text-lg shadow-sm">
                        <i class="fa-solid fa-dumbbell"></i>
                    </div>
                    <span class="text-xs font-mono font-bold px-2.5 py-0.5 rounded-md bg-rose-100/80 text-rose-700 border border-rose-200">SPORTS & FITNESS</span>
                </div>
                <div>
                    <h2 class="text-lg font-bold text-slate-900 mb-1">운동 신경 만렙 & 헬스 마니아</h2>
                    <p class="text-slate-600 text-sm leading-relaxed">
                        헬스뿐만 아니라 어떤 운동이든 다 잘해내는 만능 스포츠맨입니다! 강인한 체력과 승부욕으로 무장해 밤샘 코딩에도 지치지 않는 <span class="text-rose-700 font-semibold">압도적인 에너지와 자기관리 능력</span>을 유지하고 있습니다.
                    </p>
                </div>
                <div class="pt-2 border-t border-sky-100 flex items-center justify-between text-xs text-slate-500">
                    <span>체력 = 코딩 지구력</span>
                    <span class="text-rose-700 font-semibold">만능 스포츠맨</span>
                </div>
            </div>

            <!-- 카드 4: 취미 2 - 노래 -->
            <div class="shiny-card rounded-2xl p-5 flex flex-col justify-between space-y-3">
                <div class="flex items-start justify-between">
                    <div class="w-10 h-10 rounded-xl bg-indigo-100 border border-indigo-200 flex items-center justify-center text-indigo-600 text-lg shadow-sm">
                        <i class="fa-solid fa-microphone-lines"></i>
                    </div>
                    <span class="text-xs font-mono font-bold px-2.5 py-0.5 rounded-md bg-indigo-100/80 text-indigo-700 border border-indigo-200">VOCAL & PASSION</span>
                </div>
                <div>
                    <h2 class="text-lg font-bold text-slate-900 mb-1">에너지를 채우는 노래</h2>
                    <p class="text-slate-600 text-sm leading-relaxed">
                        노래 부르는 것을 진심으로 즐깁니다. 치열하게 알고리즘을 고민하고 땀 흘려 운동한 뒤, 좋아하는 노래를 부르며 스트레스를 해소하고 <span class="text-indigo-700 font-semibold">새로운 영감과 긍정적인 바이브</span>를 충전합니다.
                    </p>
                </div>
                <div class="pt-2 border-t border-sky-100 flex items-center justify-between text-xs text-slate-500">
                    <span>감성과 이성의 조화</span>
                    <span class="text-indigo-700 font-semibold">창의적 리프레시</span>
                </div>
            </div>

        </section>

        <!-- 3. 로드맵 & 목표 섹션 (가로형 콤팩트 카드) -->
        <section class="shiny-card rounded-2xl p-5 sm:p-6">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
                <h2 class="text-lg font-bold text-slate-900 flex items-center gap-2">
                    <i class="fa-solid fa-rocket text-sky-600"></i>
                    <span>상위 1% AI 개발자 성장 로드맵</span>
                </h2>
                <span class="text-xs text-sky-700 font-mono font-semibold">STEP BY STEP TO THE TOP</span>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                <div class="p-3.5 rounded-xl bg-white/80 border border-sky-200/80 hover:border-sky-400 transition shadow-sm">
                    <div class="text-xs font-mono font-bold text-sky-600 mb-1">PHASE 01 • 현재 (1학년)</div>
                    <div class="font-bold text-sm text-slate-900 mb-1">CS 기초 및 프로그래밍 마스터</div>
                    <p class="text-xs text-slate-600 leading-relaxed">자료구조, 알고리즘, C/Python/JS 등 소프트웨어의 근간이 되는 언어와 컴퓨터 구조를 완벽히 체화합니다.</p>
                </div>
                <div class="p-3.5 rounded-xl bg-white/80 border border-sky-200/80 hover:border-blue-400 transition shadow-sm">
                    <div class="text-xs font-mono font-bold text-blue-600 mb-1">PHASE 02 • 도약</div>
                    <div class="font-bold text-sm text-slate-900 mb-1">딥러닝 & GPU 병렬 연산 심화</div>
                    <p class="text-xs text-slate-600 leading-relaxed">수학적 토대 위에 최신 AI 모델 아키텍처와 하드웨어 가속 원리를 결합해 독자적인 엔진 프로토타입을 구축합니다.</p>
                </div>
                <div class="p-3.5 rounded-xl bg-white/80 border border-sky-200/80 hover:border-indigo-400 transition shadow-sm">
                    <div class="text-xs font-mono font-bold text-indigo-600 mb-1">PHASE 03 • 비전 달성</div>
                    <div class="font-bold text-sm text-slate-900 mb-1">글로벌 AI 패러다임 주도</div>
                    <p class="text-xs text-slate-600 leading-relaxed">세상에 없던 혁신적인 AI 엔진을 세상에 내놓고, 젠슨 황을 넘어 기술 역사를 새로 쓰는 리더로 자리매김합니다.</p>
                </div>
            </div>
        </section>

    </main>

    <!-- 하단 푸터 (심플) -->
    <footer class="border-t border-sky-200/80 bg-white/60 backdrop-blur-sm py-4 mt-4">
        <div class="max-w-5xl mx-auto px-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-600">
            <div>
                © 2026 <span class="text-slate-900 font-bold">컴퓨터소프트웨어학과 1학년</span>. All Rights Reserved.
            </div>
            <div class="flex items-center gap-3">
                <span class="text-sky-700 font-mono font-semibold">"Be the Top 1% AI Pioneer"</span>
            </div>
        </div>
    </footer>

    <!-- 커스텀 알림 토스트 (alert 대체) -->
    <div id="toast" class="fixed bottom-5 right-5 z-50 pointer-events-none opacity-0 translate-y-4">
        <div class="bg-white/95 border border-sky-300 text-slate-800 px-4 py-3 rounded-xl shadow-xl shadow-sky-500/20 flex items-center gap-3 text-sm backdrop-blur-md font-medium">
            <i class="fa-solid fa-sparkles text-sky-500"></i>
            <span id="toast-msg">메시지</span>
        </div>
    </div>

    <script>
        // 다짐 문구 랜덤 출력 기능
        const quotes = [
            "🔥 유창한 영어와 지독한 노력으로 글로벌 AI 엔진의 역사를 새로 쓴다!",
            "💪 헬스도, 운동도, 코딩도 모두 상위 1% 클래스로 돌파한다!",
            "🚀 젠슨 황이 가죽 자켓을 입었다면, 나는 나만의 AI 엔진으로 세상을 놀라게 한다!",
            "🍚 4남 3녀 장남의 든든함으로 우준이도 잘 챙기고, 내 꿈도 완벽하게 이뤄낸다!"
        ];

        let toastTimeout;

        function showToast(message) {
            const toast = document.getElementById('toast');
            const toastMsg = document.getElementById('toast-msg');
            
            toastMsg.textContent = message;
            toast.classList.remove('opacity-0', 'translate-y-4');
            toast.classList.add('opacity-100', 'translate-y-0');

            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.remove('opacity-100', 'translate-y-0');
                toast.classList.add('opacity-0', 'translate-y-4');
            }, 3500);
        }

        function triggerMotivation() {
            const randomQuote = quotes[Math.floor(Math.random() * quotes.length)];
            showToast(randomQuote);
        }
    </script>
</body>
</html>
