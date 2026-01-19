<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <title>輪機英文測驗練習題庫</title>
    <style>
        body { font-family: sans-serif; max-width: 800px; margin: 20px auto; padding: 0 20px; line-height: 1.6; background-color: #f4f7f6; }
        .question-card { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); margin-bottom: 20px; }
        .option-btn { display: block; width: 100%; text-align: left; padding: 12px; margin: 8px 0; border: 1px solid #ddd; border-radius: 5px; cursor: pointer; background: #fff; transition: 0.3s; }
        .option-btn:hover { background: #e9ecef; }
        .feedback { margin-top: 10px; padding: 10px; border-radius: 5px; display: none; font-weight: bold; }
        .correct { background: #d4edda; color: #155724; border: 1px solid #c3e6cb; }
        .incorrect { background: #f8d7da; color: #721c24; border: 1px solid #f5c6cb; }
        h2 { color: #2c3e50; }
        .translation { font-size: 0.9em; color: #666; display: block; margin-top: 4px; }
    </style>
</head>
<body>
    <h2>輪機英文基礎練習題庫</h2>
    <div id="quiz-container"></div>

    <script>
        const quizData = [
            { q: "Which component is the primary source of power used to propel the ship through the water?", t: "哪一個元件是用來推動船舶在水中前進的主要動力來源？", options: [
                {text: "Main Engine (M/E)", trans: "主機", correct: true},
                {text: "Cylinder Liner", trans: "氣缸襯套", correct: false},
                {text: "Boiler", trans: "鍋爐", correct: false},
                {text: "Purifier", trans: "分油機", correct: false}
            ]},
            { q: "What is the name of the replaceable sleeve that protects the engine block?", t: "用來保護引擎本體的可更換套筒稱為什麼？", options: [
                {text: "Connecting Rod", trans: "連桿", correct: false},
                {text: "Cylinder Liner", trans: "氣缸襯套", correct: true},
                {text: "Turbocharger", trans: "渦輪增壓器", correct: false},
                {text: "Fuel oil", trans: "燃油", correct: false}
            ]}
            // ... 可自行增加更多題目
        ];

        const container = document.getElementById('quiz-container');

        quizData.forEach((data, index) => {
            const card = document.createElement('div');
            card.className = 'question-card';
            card.innerHTML = `<div><strong>Q${index + 1}: ${data.q}</strong><br><small>${data.t}</small></div>`;
            
            const feedback = document.createElement('div');
            feedback.className = 'feedback';
            
            data.options.forEach(opt => {
                const btn = document.createElement('button');
                btn.className = 'option-btn';
                btn.innerHTML = `${opt.text}`;
                btn.onclick = () => {
                    feedback.style.display = 'block';
                    feedback.className = 'feedback ' + (opt.correct ? 'correct' : 'incorrect');
                    feedback.innerHTML = (opt.correct ? '正確！' : '錯誤！') + ` 中文意思：${opt.trans}`;
                };
                card.appendChild(btn);
            });
            
            card.appendChild(feedback);
            container.appendChild(card);
        });
    </script>
</body>
</html>
