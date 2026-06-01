<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Luyện tiếng Trung HSK1 - Game học từ vựng</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none;
        }

        body {
            background: linear-gradient(145deg, #1e5a3a 0%, #0f3b24 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', 'Poppins', 'Noto Sans CJK SC', system-ui, -apple-system, 'Microsoft YaHei', sans-serif;
            padding: 20px;
        }

        /* Container game */
        .game-container {
            max-width: 750px;
            width: 100%;
            background: rgba(255,248,225,0.95);
            border-radius: 80px 80px 70px 70px;
            box-shadow: 0 25px 45px rgba(0,0,0,0.4), inset 0 1px 4px rgba(255,255,200,0.8);
            overflow: hidden;
            backdrop-filter: blur(2px);
            transition: 0.3s;
        }

        /* Header điểm và cấp độ */
        .game-header {
            background: #f7b05e;
            padding: 20px 25px;
            display: flex;
            justify-content: space-between;
            align-items: baseline;
            flex-wrap: wrap;
            gap: 12px;
            border-bottom: 4px solid #d48d3b;
        }

        .score-box, .level-box {
            background: #2c2b28;
            padding: 10px 18px;
            border-radius: 50px;
            color: #ffecb3;
            font-weight: bold;
            font-size: 1.5rem;
            letter-spacing: 1px;
            box-shadow: inset 0 1px 3px rgba(0,0,0,0.4), 0 3px 0 #a05e15;
        }

        .score-box span, .level-box span {
            color: #ffd966;
            font-size: 1.9rem;
            margin-right: 8px;
        }

        .progress-area {
            background: #eeddbb;
            padding: 10px 20px;
            font-weight: bold;
            display: flex;
            justify-content: space-between;
            font-size: 1rem;
            color: #3e2a1f;
        }

        /* Khu vực câu hỏi chính */
        .quiz-area {
            padding: 35px 25px 25px;
            text-align: center;
        }

        .question-card {
            background: white;
            border-radius: 65px;
            padding: 30px 20px;
            margin-bottom: 30px;
            box-shadow: 0 15px 25px rgba(0,0,0,0.2);
            border: 2px solid #ffdc97;
        }

        .chinese-word {
            font-size: 4.5rem;
            font-weight: 800;
            letter-spacing: 6px;
            color: #c33c23;
            text-shadow: 2px 2px 0 #ffe0a3;
            word-break: break-word;
        }

        .pinyin-hint {
            font-size: 1.6rem;
            color: #5e7c5c;
            margin-top: 12px;
            font-style: italic;
            background: #f9f2df;
            display: inline-block;
            padding: 5px 20px;
            border-radius: 40px;
        }

        /* Các lựa chọn */
        .options-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 18px;
            margin: 20px 0 20px;
        }

        .option-btn {
            background: #f4e3c6;
            border: 3px solid #e2bc7c;
            padding: 18px 8px;
            border-radius: 60px;
            font-size: 1.2rem;
            font-weight: bold;
            color: #412e1b;
            cursor: pointer;
            transition: all 0.2s ease;
            font-family: inherit;
            text-align: center;
            box-shadow: 0 6px 0 #b97f3a;
        }

        .option-btn:hover:not(:disabled) {
            background: #ffefcf;
            transform: scale(0.98);
            border-color: #d49b44;
        }

        .option-btn.correct-effect {
            background: #6fbf4c;
            border-color: #2f6b1f;
            color: white;
            box-shadow: 0 2px 0 #2b5e1a;
            transform: scale(0.96);
        }

        .option-btn.wrong-effect {
            background: #e46d5d;
            border-color: #a03424;
            color: white;
            box-shadow: 0 2px 0 #882c1c;
        }

        .option-btn:disabled {
            opacity: 0.7;
            cursor: default;
            transform: none;
        }

        /* Thông báo phản hồi */
        .feedback {
            font-size: 1.5rem;
            padding: 12px;
            border-radius: 50px;
            background: #e9dbc9;
            margin: 15px 0 10px;
            font-weight: bold;
            transition: 0.2s;
            min-height: 85px;
        }

        .next-btn {
            background: #f0a34b;
            border: none;
            font-size: 1.6rem;
            font-weight: bold;
            padding: 14px 30px;
            border-radius: 60px;
            color: #2c1a0c;
            cursor: pointer;
            width: 70%;
            margin: 10px auto;
            display: block;
            transition: 0.1s linear;
            box-shadow: 0 5px 0 #9b5e2c;
            font-family: inherit;
        }

        .next-btn:active {
            transform: translateY(2px);
            box-shadow: 0 2px 0 #9b5e2c;
        }

        .next-btn:disabled {
            opacity: 0.5;
            transform: none;
            cursor: not-allowed;
        }

        .reset-btn {
            background: #5c3e28;
            border: none;
            color: #ffe3b3;
            font-size: 1rem;
            padding: 8px 18px;
            border-radius: 40px;
            margin: 5px 0 15px;
            cursor: pointer;
            font-weight: bold;
            width: fit-content;
        }

        /* Màn hình kết thúc */
        .game-over-panel {
            background: #fff0d0;
            text-align: center;
            margin: 20px;
            padding: 30px;
            border-radius: 70px;
            border: 3px solid #ffc489;
        }

        .hidden {
            display: none;
        }

        footer {
            font-size: 0.8rem;
            text-align: center;
            background: #e7cfaa;
            padding: 12px;
            color: #563e24;
        }

        @media (max-width: 550px) {
            .chinese-word { font-size: 2.8rem; }
            .option-btn { font-size: 1rem; padding: 14px 5px; }
            .score-box, .level-box { font-size: 1rem; padding: 6px 12px; }
            .score-box span, .level-box span { font-size: 1.4rem; }
        }
    </style>
</head>
<body>
<div class="game-container" id="gameRoot">
    <div class="game-header">
        <div class="score-box">🏆 <span id="scoreValue">0</span> điểm</div>
        <div class="level-box">📘 Cấp độ <span id="levelValue">1</span></div>
    </div>
    <div class="progress-area">
        <span>✨ Trả lời đúng +10 điểm ✨</span>
        <span id="questionCounter">Câu 1 / 10</span>
    </div>

    <div id="quizMainArea">
        <!-- Nội dung động -->
    </div>
    <footer>🎧 Học từ vựng HSK1 – Chọn nghĩa đúng của từ Hán ngữ</footer>
</div>

<script>
    // ---------- NGÂN HÀNG TỪ VỰNG HSK1 (30 từ phổ biến) ----------
    const vocabulary = [
        { chinese: "我", pinyin: "wǒ", meaning: "Tôi / mình" },
        { chinese: "你", pinyin: "nǐ", meaning: "Bạn" },
        { chinese: "好", pinyin: "hǎo", meaning: "Tốt" },
        { chinese: "一", pinyin: "yī", meaning: "Một" },
        { chinese: "二", pinyin: "èr", meaning: "Hai" },
        { chinese: "三", pinyin: "sān", meaning: "Ba" },
        { chinese: "是", pinyin: "shì", meaning: "Là" },
        { chinese: "不", pinyin: "bù", meaning: "Không" },
        { chinese: "人", pinyin: "rén", meaning: "Người" },
        { chinese: "爱", pinyin: "ài", meaning: "Yêu" },
        { chinese: "家", pinyin: "jiā", meaning: "Gia đình, nhà" },
        { chinese: "大", pinyin: "dà", meaning: "To lớn" },
        { chinese: "小", pinyin: "xiǎo", meaning: "Nhỏ bé" },
        { chinese: "水", pinyin: "shuǐ", meaning: "Nước" },
        { chinese: "吃", pinyin: "chī", meaning: "Ăn" },
        { chinese: "喝", pinyin: "hē", meaning: "Uống" },
        { chinese: "去", pinyin: "qù", meaning: "Đi" },
        { chinese: "来", pinyin: "lái", meaning: "Đến" },
        { chinese: "看", pinyin: "kàn", meaning: "Xem, nhìn" },
        { chinese: "说", pinyin: "shuō", meaning: "Nói" },
        { chinese: "中国", pinyin: "zhōngguó", meaning: "Trung Quốc" },
        { chinese: "老师", pinyin: "lǎoshī", meaning: "Giáo viên" },
        { chinese: "学生", pinyin: "xuésheng", meaning: "Học sinh" },
        { chinese: "朋友", pinyin: "péngyou", meaning: "Bạn bè" },
        { chinese: "今天", pinyin: "jīntiān", meaning: "Hôm nay" },
        { chinese: "明天", pinyin: "míngtiān", meaning: "Ngày mai" },
        { chinese: "高兴", pinyin: "gāoxìng", meaning: "Vui vẻ" },
        { chinese: "漂亮", pinyin: "piàoliang", meaning: "Xinh đẹp" },
        { chinese: "谢谢", pinyin: "xièxie", meaning: "Cảm ơn" },
        { chinese: "对不起", pinyin: "duìbuqǐ", meaning: "Xin lỗi" }
    ];

    // Cấu hình game
    let currentGame = {
        currentQuestionIndex: 0,    // vị trí trong mảng câu hỏi hiện tại (0..9)
        questionsPool: [],          // 10 câu được chọn ngẫu nhiên từ vocab
        score: 0,
        level: 1,
        answered: false,            // đã chọn đáp án chưa
        selectedAnswer: null,
        correctAnswerForCurrent: null,
        totalQuestions: 10,
        currentRound: 1,            // mỗi level tương ứng 1 round 10 câu
        gameActive: true
    };

    // DOM elements
    const gameRoot = document.getElementById("gameRoot");
    const quizMainArea = document.getElementById("quizMainArea");
    const scoreSpan = document.getElementById("scoreValue");
    const levelSpan = document.getElementById("levelValue");
    const questionCounterSpan = document.getElementById("questionCounter");

    // Helper: lấy ngẫu nhiên N câu không trùng lặp (có thể trùng từ? nhưng nên đa dạng)
    function getRandomQuestions(n, arr) {
        // tạo bản sao và xáo trộn
        const shuffled = [...arr];
        for (let i = shuffled.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
        }
        return shuffled.slice(0, n);
    }

    // Tạo 3 đáp án nhiễu (1 đúng + 2 sai ngẫu nhiên khác với nghĩa đúng)
    function generateOptions(correctItem, allVocab) {
        const correctMeaning = correctItem.meaning;
        // lấy những từ khác có nghĩa khác với đáp án đúng
        let otherMeanings = allVocab.filter(item => item.meaning !== correctMeaning).map(item => item.meaning);
        // Loại bỏ trùng lặp trong nhiễu (giữ unique)
        otherMeanings = [...new Set(otherMeanings)];
        // nếu không đủ 2 thì thêm mặc định
        let distractors = [];
        if (otherMeanings.length >= 2) {
            // lấy ngẫu nhiên 2 cái khác nhau
            let shuffledOther = [...otherMeanings];
            for (let i = shuffledOther.length - 1; i > 0; i--) {
                const rand = Math.floor(Math.random() * (i + 1));
                [shuffledOther[i], shuffledOther[rand]] = [shuffledOther[rand], shuffledOther[i]];
            }
            distractors = shuffledOther.slice(0,2);
        } else {
            distractors = ["Người", "Đẹp"]; // fallback
        }
        let options = [correctMeaning, ...distractors];
        // xáo trộn thứ tự đáp án
        for (let i = options.length - 1; i > 0; i--) {
            const rand = Math.floor(Math.random() * (i + 1));
            [options[i], options[rand]] = [options[rand], options[i]];
        }
        return options;
    }

    // Khởi tạo hoặc reset game (giữ nguyên cấp độ nếu tăng level)
    function initNewLevel() {
        const level = currentGame.level;
        // mỗi level tăng độ khó? không cần, chỉ cần random từ mới
        let newPool = getRandomQuestions(10, vocabulary);
        currentGame.questionsPool = newPool;
        currentGame.currentQuestionIndex = 0;
        currentGame.answered = false;
        currentGame.selectedAnswer = null;
        currentGame.gameActive = true;
        currentGame.totalQuestions = 10;
        // score giữ nguyên, không reset điểm khi lên level
        renderCurrentQuestion();
        updateUIStats();
    }

    // Cập nhật điểm số, level, counter
    function updateUIStats() {
        scoreSpan.innerText = currentGame.score;
        levelSpan.innerText = currentGame.level;
        let currentQNum = currentGame.currentQuestionIndex + 1;
        questionCounterSpan.innerText = `Câu ${currentQNum} / ${currentGame.totalQuestions}`;
    }

    // Xử lý sau khi trả lời
    function handleAnswer(selectedMeaning, btnElement) {
        if (!currentGame.gameActive) return;
        if (currentGame.answered) return;

        const currentQ = currentGame.questionsPool[currentGame.currentQuestionIndex];
        const isCorrect = (selectedMeaning === currentQ.meaning);
        
        currentGame.answered = true;
        currentGame.selectedAnswer = selectedMeaning;

        // Cập nhật điểm và hiệu ứng
        if (isCorrect) {
            currentGame.score += 10;
            scoreSpan.innerText = currentGame.score;
            showFeedback("✅ Chính xác! +10 điểm", "#6fbf4c");
        } else {
            showFeedback(`❌ Sai rồi! Đáp án đúng: "${currentQ.meaning}" (${currentQ.pinyin})`, "#e46d5d");
        }

        // disable tất cả các nút lựa chọn và đánh dấu đúng/sai style
        const allOptions = document.querySelectorAll('.option-btn');
        allOptions.forEach(btn => {
            btn.disabled = true;
            const btnMeaning = btn.getAttribute('data-meaning');
            if (btnMeaning === currentQ.meaning) {
                btn.classList.add('correct-effect');
            }
            if (btn === btnElement && !isCorrect) {
                btn.classList.add('wrong-effect');
            } else if (btn === btnElement && isCorrect) {
                btn.classList.add('correct-effect');
            }
        });

        // Kích hoạt nút next
        const nextBtn = document.getElementById('nextBtn');
        if (nextBtn) nextBtn.disabled = false;
        
        // kiểm tra nếu đã hết câu, khi bấm next sẽ xử lý kết thúc round
    }

    // Hiển thị phản hồi
    function showFeedback(msg, bgColor) {
        const feedbackDiv = document.getElementById('feedbackMsg');
        if (feedbackDiv) {
            feedbackDiv.innerText = msg;
            feedbackDiv.style.backgroundColor = bgColor;
            feedbackDiv.style.color = "white";
            feedbackDiv.style.padding = "12px";
            feedbackDiv.style.borderRadius = "50px";
        }
    }

    // Xử lý nút tiếp theo
    function nextQuestion() {
        if (!currentGame.gameActive) return;
        if (!currentGame.answered) return;
        
        // chuyển sang câu tiếp theo
        if (currentGame.currentQuestionIndex + 1 < currentGame.totalQuestions) {
            currentGame.currentQuestionIndex++;
            currentGame.answered = false;
            currentGame.selectedAnswer = null;
            renderCurrentQuestion();
        } else {
            // Đã hoàn thành 10 câu -> kết thúc level (hoặc tăng level)
            finishRound();
        }
    }

    // Hoàn thành round (10 câu) -> tăng level và reset câu hỏi mới
    function finishRound() {
        // Thông báo hoàn thành level
        const newLevel = currentGame.level + 1;
        // Kiểm tra nếu level quá 5 thì chiến thắng, hoặc có thể chơi vô hạn
        if (currentGame.level >= 5) {
            // Chiến thắng lớn
            currentGame.gameActive = false;
            renderGameWin();
            return;
        }
        
        // Tăng level
        currentGame.level = newLevel;
        // Reset lại trạng thái câu hỏi, tạo bộ câu mới
        let newPool = getRandomQuestions(10, vocabulary);
        currentGame.questionsPool = newPool;
        currentGame.currentQuestionIndex = 0;
        currentGame.answered = false;
        currentGame.selectedAnswer = null;
        currentGame.totalQuestions = 10;
        currentGame.gameActive = true;
        
        // Hiện thông báo chúc mừng lên level
        showFeedback(`🎉 CHÚC MỪNG! LÊN CẤP ĐỘ ${currentGame.level} 🎉`, "#f0a34b");
        setTimeout(() => {
            renderCurrentQuestion();
        }, 100);
        updateUIStats();
    }
    
    // Kết thúc trò chơi siêu cấp độ
    function renderGameWin() {
        const totalScore = currentGame.score;
        quizMainArea.innerHTML = `
            <div class="game-over-panel">
                <div style="font-size: 4rem;">🏅🏆🏅</div>
                <h2 style="color:#b44922;">✨ BẠN ĐÃ THÔNG THẠO HSK1! ✨</h2>
                <p style="font-size: 1.7rem; margin: 15px 0;">Điểm số cuối: <strong>${totalScore}</strong></p>
                <p style="background: #ffd966; border-radius: 30px; padding: 10px;">Bạn đã chinh phục 5 cấp độ từ vựng!</p>
                <button id="resetGameBtn" class="reset-btn" style="font-size:1.3rem; background:#c2512c;">🎮 Chơi lại từ đầu 🎮</button>
            </div>
        `;
        const resetBtn = document.getElementById('resetGameBtn');
        if (resetBtn) resetBtn.addEventListener('click', () => fullResetGame());
        // ẩn nút next
        const nextBtn = document.getElementById('nextBtn');
        if (nextBtn) nextBtn.style.display = "none";
    }
    
    // Reset hoàn toàn game
    function fullResetGame() {
        currentGame.score = 0;
        currentGame.level = 1;
        currentGame.currentQuestionIndex = 0;
        currentGame.answered = false;
        currentGame.selectedAnswer = null;
        currentGame.gameActive = true;
        // random bộ câu mới
        currentGame.questionsPool = getRandomQuestions(10, vocabulary);
        currentGame.totalQuestions = 10;
        // reset lại giao diện, hiển thị lại nút next
        renderCurrentQuestion();
        updateUIStats();
        const nextBtn = document.getElementById('nextBtn');
        if (nextBtn) {
            nextBtn.style.display = "block";
            nextBtn.disabled = true;
        }
        showFeedback("🎋 Bắt đầu hành trình HSK1 mới! Chúc bạn may mắn 🎋", "#f7b05e");
    }

    // Render câu hỏi hiện tại
    function renderCurrentQuestion() {
        if (!currentGame.gameActive) return;
        if (currentGame.questionsPool.length === 0) {
            fullResetGame();
            return;
        }
        const currentQ = currentGame.questionsPool[currentGame.currentQuestionIndex];
        if (!currentQ) return;
        const options = generateOptions(currentQ, vocabulary);
        
        // tạo html
        let optionsHtml = '';
        options.forEach(opt => {
            optionsHtml += `<button class="option-btn" data-meaning="${escapeHtml(opt)}">${escapeHtml(opt)}</button>`;
        });
        
        const html = `
            <div class="quiz-area">
                <div class="question-card">
                    <div class="chinese-word">${escapeHtml(currentQ.chinese)}</div>
                    <div class="pinyin-hint">${escapeHtml(currentQ.pinyin)}</div>
                </div>
                <div class="options-grid" id="optionsGrid">
                    ${optionsHtml}
                </div>
                <div class="feedback" id="feedbackMsg">🔊 Chọn đáp án đúng nhất ✨</div>
                <button id="nextBtn" class="next-btn" disabled>➡ Tiếp theo ⬅</button>
                <div style="display:flex; justify-content:center; margin-top: 5px;">
                    <button id="manualResetBtn" class="reset-btn">🔄 Làm mới / Reset game</button>
                </div>
            </div>
        `;
        
        quizMainArea.innerHTML = html;
        
        // Gán sự kiện cho các nút lựa chọn
        const optionButtons = document.querySelectorAll('.option-btn');
        optionButtons.forEach(btn => {
            btn.addEventListener('click', (e) => {
                const meaning = btn.getAttribute('data-meaning');
                handleAnswer(meaning, btn);
            });
        });
        
        const nextBtn = document.getElementById('nextBtn');
        nextBtn.addEventListener('click', nextQuestion);
        
        const resetBtnManual = document.getElementById('manualResetBtn');
        if (resetBtnManual) {
            resetBtnManual.addEventListener('click', () => {
                if (confirm("Bạn có muốn reset toàn bộ điểm và bắt đầu lại từ đầu?")) {
                    fullResetGame();
                }
            });
        }
        
        // Cập nhật counter và trạng thái nút next bị vô hiệu
        updateUIStats();
        // Nếu do finishRound mà answered = false thì đảm bảo next disabled
        if (!currentGame.answered) {
            nextBtn.disabled = true;
        } else {
            nextBtn.disabled = false;
        }
        
        // Reset style feedback về mặc định nếu chưa trả lời
        const feedbackDiv = document.getElementById('feedbackMsg');
        if (feedbackDiv && !currentGame.answered) {
            feedbackDiv.style.backgroundColor = "#e9dbc9";
            feedbackDiv.style.color = "#412e1b";
            feedbackDiv.innerText = "🔊 Chọn đáp án đúng nhất ✨";
        }
    }
    
    // Helper thoát HTML
    function escapeHtml(str) {
        return str.replace(/[&<>]/g, function(m) {
            if (m === '&') return '&amp;';
            if (m === '<') return '&lt;';
            if (m === '>') return '&gt;';
            return m;
        }).replace(/[\uD800-\uDBFF][\uDC00-\uDFFF]/g, function(c) {
            return c;
        });
    }
    
    // Khởi động game lần đầu
    function startGame() {
        currentGame.questionsPool = getRandomQuestions(10, vocabulary);
        currentGame.score = 0;
        currentGame.level = 1;
        currentGame.currentQuestionIndex = 0;
        currentGame.answered = false;
        currentGame.gameActive = true;
        renderCurrentQuestion();
        updateUIStats();
    }
    
    startGame();
</script>
</body>
</html>
