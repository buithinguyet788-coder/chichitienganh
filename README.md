<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>English Mastery - OpenQuiz Style</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .glass { background: rgba(0, 0, 0, 0.6); backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.1); }
        .bg-transition { transition: background-image 0.8s ease-in-out; }
        .correct-flash { animation: flash 0.5s; }
        @keyframes flash { 0% { background: rgba(74, 222, 128, 0.2); } 100% { background: transparent; } }
    </style>
</head>
<body id="app-bg" class="h-screen bg-cover bg-center flex items-center justify-center bg-transition" 
      style="background-image: url('https://images.unsplash.com/photo-1470071459604-3b5ec3a7fe05?q=80&w=2000')">

    <div class="glass p-8 rounded-3xl w-full max-w-lg text-white shadow-2xl relative overflow-hidden">
        <button onclick="changeBg()" class="absolute top-4 right-4 bg-white/10 p-2 rounded-full hover:bg-white/20">🖼️</button>

        <div class="mb-6">
            <span id="roadmap-label" class="text-xs uppercase tracking-widest text-blue-400 font-bold">Lộ trình: Loading...</span>
            <div class="w-full bg-white/10 h-1.5 rounded-full mt-2">
                <div id="progress-bar" class="bg-blue-500 h-1.5 rounded-full transition-all duration-500" style="width: 0%"></div>
            </div>
        </div>

        <div id="question-area" class="text-center py-10">
            <h2 id="meaning" class="text-3xl font-medium mb-2">Đang tải dữ liệu...</h2>
            <p id="word-type" class="text-blue-300 text-sm mb-6">[noun]</p>
            
            <input type="text" id="answer-input" 
                   class="w-full bg-transparent border-b-2 border-white/30 text-3xl text-center pb-2 outline-none focus:border-blue-400 transition"
                   placeholder="..." autocomplete="off">
            
            <p id="hint" class="mt-4 text-white/40 text-sm italic"></p>
        </div>

        <div class="flex justify-between items-center text-xs text-white/50 border-t border-white/10 pt-4">
            <span>SRS Level: <b id="srs-lv" class="text-white">1</b></span>
            <span>Oxford/Cambridge Database</span>
        </div>
    </div>

    <script>
        // --- PHẦN 1: DỮ LIỆU TỪ VỰNG (BẠN SẼ NHÉT VÀO ĐÂY) ---
        const myVocabulary = [
            { w: "acquire", m: "đạt được, thu thập", type: "verb", level: "IELTS", example: "He managed to acquire the company." },
            { w: "sustainable", m: "bền vững", type: "adj", level: "Cambridge", example: "This is a sustainable development." },
            // Dán thêm hàng nghìn từ khác tại đây...
        ];

        // --- PHẦN 2: LOGIC TRÒ CHƠI ---
        let currentIndex = 0;
        const input = document.getElementById('answer-input');
        const bg = document.getElementById('app-bg');
        
        const bgs = [
            'https://images.unsplash.com/photo-1470071459604-3b5ec3a7fe05',
            'https://images.unsplash.com/photo-1441974231531-c6227db76b6e',
            'https://images.unsplash.com/photo-1501854140801-50d01698950b',
            'https://images.unsplash.com/photo-1464822759023-fed622ff2c3b'
        ];

        function loadWord() {
            if (myVocabulary.length === 0) return;
            const data = myVocabulary[currentIndex];
            document.getElementById('meaning').innerText = data.m;
            document.getElementById('word-type').innerText = `[${data.type || 'word'}] - ${data.level || 'General'}`;
            document.getElementById('roadmap-label').innerText = `Lộ trình: ${data.level || 'Học tập'}`;
            document.getElementById('hint').innerText = `Ví dụ: ${data.example || '...'}`;
            input.value = "";
            updateProgress();
        }

        input.addEventListener('input', (e) => {
            const val = e.target.value.toLowerCase().trim();
            const target = myVocabulary[currentIndex].w.toLowerCase();
            
            if (val === target) {
                // Hiệu ứng đúng
                document.querySelector('.glass').classList.add('correct-flash');
                setTimeout(() => {
                    document.querySelector('.glass').classList.remove('correct-flash');
                    currentIndex = (currentIndex + 1) % myVocabulary.length;
                    loadWord();
                }, 400);
            }
        });

        function changeBg() {
            const randomBg = bgs[Math.floor(Math.random() * bgs.length)];
            bg.style.backgroundImage = `url('${randomBg}?q=80&w=2000')`;
        }

        function updateProgress() {
            const percent = ((currentIndex) / myVocabulary.length) * 100;
            document.getElementById('progress-bar').style.width = percent + "%";
        }

        // Chạy game
        loadWord();
    </script>
</body>
</html>
