<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Giovanni's Context Challenge: The Pro Level</title>
    <style>
        :root {
            --bg: #f0f4f8;
            --card: #ffffff;
            --primary: #2980b9;
            --secondary: #34495e;
            --correct: #27ae60;
            --wrong: #e74c3c;
            --text: #2c3e50;
        }

        body {
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            margin: 0;
            display: flex;
            justify-content: center;
            padding: 20px;
        }

        .container {
            max-width: 800px;
            width: 100%;
        }

        header {
            text-align: center;
            margin-bottom: 30px;
        }

        h1 { color: var(--primary); margin-bottom: 10px; }

        .scenario-card {
            background: var(--card);
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.05);
            margin-bottom: 25px;
            border-left: 6px solid var(--primary);
            transition: transform 0.2s;
        }

        .scenario-text {
            font-size: 1.1em;
            font-weight: 600;
            margin-bottom: 15px;
            color: var(--secondary);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .btn-group {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }

        .option-btn {
            background: #ecf0f1;
            border: 2px solid #bdc3c7;
            padding: 12px 20px;
            border-radius: 10px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 500;
            transition: all 0.3s;
            flex: 1;
            min-width: 200px;
        }

        .option-btn:hover {
            background: #dfe6e9;
            border-color: var(--primary);
        }

        .option-btn.selected-correct {
            background-color: var(--correct) !important;
            color: white;
            border-color: var(--correct);
        }

        .option-btn.selected-wrong {
            background-color: var(--wrong) !important;
            color: white;
            border-color: var(--wrong);
        }

        .feedback {
            margin-top: 15px;
            padding: 15px;
            background: #f9f9f9;
            border-radius: 8px;
            display: none;
            font-size: 0.95em;
            line-height: 1.5;
            border: 1px solid #eee;
        }

        .audio-btn {
            background: none;
            border: none;
            cursor: pointer;
            font-size: 20px;
            padding: 0;
        }

        .progress-bar {
            height: 10px;
            background: #ddd;
            border-radius: 5px;
            margin-bottom: 20px;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            background: var(--primary);
            width: 0%;
            transition: width 0.5s;
        }

    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>The Context Challenge 🧠</h1>
        <p>Giovanni, leggi la situazione in italiano e scegli la frase inglese corretta.</p>
        <div class="progress-bar"><div class="progress-fill" id="progress"></div></div>
    </header>

    <div id="game-area"></div>
</div>

<script>
    const scenarios = [
        {
            situation: "🇮🇹 Hai il ricordo vivido di quando, da bambino, andavi a pesca con tuo nonno.",
            options: ["I remember fishing with my grandad.", "I remember to fish with my grandad."],
            correct: 0,
            why: "Usa <strong>-ing</strong> quando parli di un ricordo del passato che hai già vissuto."
        },
        {
            situation: "🇮🇹 Sei uscito di casa, ma hai il dubbio atroce di non aver chiuso il gas.",
            options: ["I forgot to turn off the gas.", "I forgot turning off the gas."],
            correct: 0,
            why: "Usa <strong>to + infinito</strong> quando dimentichi di compiere un'azione necessaria."
        },
        {
            situation: "🇮🇹 Stavi lavorando al computer da ore e ti sei preso una pausa per bere un tè.",
            options: ["I stopped drinking tea.", "I stopped to drink tea."],
            correct: 1,
            why: "Usa <strong>to + infinito</strong> per indicare lo scopo: ti sei fermato 'per' fare qualcos'altro."
        },
        {
            situation: "🇮🇹 Un tuo amico ti consiglia di provare a mettere il sale nelle fragole per sentire un sapore diverso.",
            options: ["Try to put some salt on strawberries.", "Try putting some salt on strawberries."],
            correct: 1,
            why: "Usa <strong>-ing</strong> con 'Try' quando stai facendo un esperimento per vedere cosa succede."
        },
        {
            situation: "🇮🇹 Stai cercando con tutto te stesso di aprire un barattolo che è incastrato.",
            options: ["I'm trying to open this jar.", "I'm trying opening this jar."],
            correct: 0,
            why: "Usa <strong>to + infinito</strong> con 'Try' quando stai facendo uno sforzo fisico o mentale per riuscire in qualcosa di difficile."
        },
        {
            situation: "🇮🇹 Devi comunicare a qualcuno che purtroppo non ha superato il test.",
            options: ["I regret telling you that you failed.", "I regret to tell you that you failed."],
            correct: 1,
            why: "Usa <strong>to + infinito</strong> con 'Regret' per dare brutte notizie in modo formale (mi dispiace doverlo fare)."
        },
        {
            situation: "🇮🇹 Ti penti amaramente di aver venduto la tua vecchia macchina l'anno scorso.",
            options: ["I regret selling my old car.", "I regret to sell my old car."],
            correct: 0,
            why: "Usa <strong>-ing</strong> con 'Regret' quando ti penti di un'azione fatta nel passato."
        },
        {
            situation: "🇮🇹 In generale, ti piace molto cucinare per i tuoi amici.",
            options: ["I like cooking for my friends.", "I would like to cook for my friends."],
            correct: 0,
            why: "Usa <strong>-ing</strong> per esprimere un hobby o una preferenza generale."
        },
        {
            situation: "🇮🇹 Adesso, proprio in questo momento, hai voglia di cucinare una pizza.",
            options: ["I like cooking a pizza.", "I would like to cook a pizza."],
            correct: 1,
            why: "Usa <strong>'would like' + to</strong> per un desiderio specifico in un momento preciso."
        },
        {
            situation: "🇮🇹 Ti ricordi che, anni fa, hai incontrato quella persona a una festa.",
            options: ["I remember meeting them.", "I remember to meet them."],
            correct: 0,
            why: "Anche qui, è un ricordo del passato: quindi <strong>-ing</strong>."
        },
        {
            situation: "🇮🇹 Domani non devi assolutamente dimenticarti di chiamare l'ufficio.",
            options: ["Remember calling the office tomorrow.", "Remember to call the office tomorrow."],
            correct: 1,
            why: "Usa <strong>to + infinito</strong> quando il 'ricordarsi' deve avvenire PRIMA dell'azione (un impegno)."
        },
        {
            situation: "🇮🇹 Il dottore ti ha detto che devi smettere di mangiare zuccheri.",
            options: ["You must stop to eat sugar.", "You must stop eating sugar."],
            correct: 1,
            why: "Usa <strong>-ing</strong> quando l'azione stessa deve terminare (fine di un'abitudine)."
        }
    ];

    let score = 0;
    const gameArea = document.getElementById('game-area');

    function speak(text) {
        const msg = new SpeechSynthesisUtterance();
        msg.text = text;
        msg.lang = 'en-US';
        msg.rate = 0.85;
        window.speechSynthesis.speak(msg);
    }

    function renderGame() {
        scenarios.forEach((scen, idx) => {
            const card = document.createElement('div');
            card.className = 'scenario-card';
            card.innerHTML = `
                <div class="scenario-text">${scen.situation}</div>
                <div class="btn-group">
                    ${scen.options.map((opt, oIdx) => `
                        <button class="option-btn" onclick="checkAnswer(${idx}, ${oIdx}, this)">
                            ${opt} <span class="audio-btn" onclick="event.stopPropagation(); speak('${opt.replace("'", "\\'")}')">🔊</span>
                        </button>
                    `).join('')}
                </div>
                <div id="fb-${idx}" class="feedback"></div>
            `;
            gameArea.appendChild(card);
        });
    }

    function checkAnswer(sIdx, oIdx, btn) {
        const scenario = scenarios[sIdx];
        const feedback = document.getElementById(`fb-${sIdx}`);
        const buttons = btn.parentElement.querySelectorAll('.option-btn');
        
        // Disable other buttons in this card
        buttons.forEach(b => b.onclick = null);

        feedback.style.display = 'block';
        feedback.innerHTML = `<strong>Spiegazione:</strong> ${scenario.why}`;

        if (oIdx === scenario.correct) {
            btn.classList.add('selected-correct');
            score++;
        } else {
            btn.classList.add('selected-wrong');
            buttons[scenario.correct].classList.add('selected-correct');
            feedback.innerHTML = `<span style="color:var(--wrong)">Ouch! </span>` + feedback.innerHTML;
        }

        updateProgress();
    }

    function updateProgress() {
        const answered = document.querySelectorAll('.feedback[style*="display: block"]').length;
        const percent = (answered / scenarios.length) * 100;
        document.getElementById('progress').style.width = percent + '%';
    }

    window.onload = renderGame;
</script>

</body>
</html>
