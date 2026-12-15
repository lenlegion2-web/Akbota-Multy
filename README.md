# Akbota-Multy

<!DOCTYPE html>
<html lang="kk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Smart Help | Көмек орталығы</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f1f5ff;
    color: #172554;
}

header {
    background: #2349c5;
    color: white;
    padding: 25px;
    text-align: center;
}

header h1 {
    margin: 0;
    font-size: 32px;
}

header p {
    margin-bottom: 0;
}

.container {
    max-width: 850px;
    margin: 30px auto;
    padding: 20px;
}

.card {
    background: white;
    padding: 22px;
    margin-bottom: 20px;
    border-radius: 14px;
    box-shadow: 0 3px 12px #00000010;
}

h2 {
    color: #2349c5;
}

button {
    background: #2349c5;
    color: white;
    border: none;
    padding: 12px 18px;
    border-radius: 8px;
    cursor: pointer;
    margin-top: 8px;
}

button:hover {
    background: #142f91;
}

input, textarea {
    width: 100%;
    padding: 12px;
    margin: 8px 0;
    border: 1px solid #ccd5eb;
    border-radius: 8px;
}

.question {
    background: #edf2ff;
    padding: 13px;
    border-radius: 8px;
    margin: 10px 0;
    cursor: pointer;
}

.answer {
    display: none;
    padding: 12px;
    color: #475569;
}

#chat {
    height: 180px;
    overflow-y: auto;
    background: #f5f7ff;
    padding: 12px;
    border-radius: 8px;
}

footer {
    text-align: center;
    padding: 20px;
    background: #2349c5;
    color: white;
}
</style>
</head>

<body>

<header>
    <h1>💡 Smart Help</h1>
    <p>Интерактивті көмек көрсету орталығы</p>
</header>

<div class="container">

<section class="card">
    <h2>Басты бет</h2>
    <p>
    Smart Help — пайдаланушыларға қосымшаны
    қолдану кезінде көмек көрсетуге арналған
    интерактивті жүйе.
    </p>
    <p>Біздің мақсатымыз — ақпаратты тез және түсінікті жеткізу.</p>
</section>

<section class="card">
    <h2>📖 Қолдану нұсқаулығы</h2>
    <p>1. Қажетті бөлімді таңдаңыз.</p>
    <p>2. Сұрағыңызды жазыңыз немесе FAQ бөлімін ашыңыз.</p>
    <p>3. Жүйе сізге қажетті ақпаратты көрсетеді.</p>
    <p>4. Қажет болса, кері байланыс қалдырыңыз.</p>
</section>

<section class="card">
    <h2>🔍 Жиі қойылатын сұрақтар (FAQ)</h2>

    <div class="question" onclick="showAnswer(0)">
        Smart Help дегеніміз не?
    </div>
    <div class="answer">
        Smart Help — пайдаланушыға көмек беретін интерактивті веб-қосымша.
    </div>

    <div class="question" onclick="showAnswer(1)">
        Қосымшаны қалай пайдаланамын?
    </div>
    <div class="answer">
        Қажетті бөлімді таңдап, экрандағы нұсқауларды орындаңыз.
    </div>

    <div class="question" onclick="showAnswer(2)">
        Қалай кері байланыс жіберемін?
    </div>
    <div class="answer">
        Кері байланыс бөліміне хабарламаңызды енгізіңіз.
    </div>
</section>

<section class="card">
    <h2>🤖 Көмекші чат-бот</h2>

    <div id="chat">
        <p><b>Smart Bot:</b> Сәлем! Сізге қалай көмектесе аламын?</p>
    </div>

    <input type="text" id="message"
    placeholder="Сұрағыңызды жазыңыз...">

    <button onclick="sendMessage()">Жіберу</button>
</section>

<section class="card">
    <h2>✉️ Кері байланыс</h2>

    <input type="text" id="username"
    placeholder="Атыңыз">

    <textarea id="feedback"
    placeholder="Пікіріңізді жазыңыз..."></textarea>

    <button onclick="sendFeedback()">Жіберу</button>
    <p id="result"></p>
</section>

</div>

<footer>
    <p>© 2026 Smart Help | Пайдаланушыларға көмек көрсету жүйесі</p>
</footer>

<script>

function showAnswer(number) {
    let answers = document.querySelectorAll(".answer");

    if (answers[number].style.display === "block") {
        answers[number].style.display = "none";
    } else {
        answers[number].style.display = "block";
    }
}

function sendMessage() {
    let input = document.getElementById("message");
    let chat = document.getElementById("chat");

    let message = input.value.trim();

    if (message === "") {
        alert("Сұрағыңызды енгізіңіз!");
        return;
    }

    chat.innerHTML += "<p><b>Сіз:</b> " +
        escapeHTML(message) + "</p>";

    let answer = "Кешіріңіз, бұл сұрақ бойынша ақпарат табылмады. FAQ бөлімін қараңыз.";

    let lower = message.toLowerCase();

    if (lower.includes("сәлем")) {
        answer = "Сәлем! Smart Help жүйесіне қош келдіңіз!";
    } else if (lower.includes("көмек")) {
        answer = "Сізге FAQ немесе қолдану нұсқаулығы көмектеседі.";
    } else if (lower.includes("faq") || lower.includes("сұрақ")) {
        answer = "FAQ бөлімінде жиі қойылатын сұрақтарға жауап бар.";
    } else if (lower.includes("нұсқаулық")) {
        answer = "Нұсқаулық бөлімінде жүйені пайдалану қадамдары берілген.";
    }

    chat.innerHTML += "<p><b>Smart Bot:</b> " +
        answer + "</p>";

    input.value = "";
    chat.scrollTop = chat.scrollHeight;
}

function escapeHTML(text) {
    return text.replace(/[&<>"']/g, function(char) {
        return {
            "&": "&amp;",
            "<": "&lt;",
            ">": "&gt;",
            '"': "&quot;",
            "'": "&#039;"
        }[char];
    });
}

function sendFeedback() {
    let name = document.getElementById("username").value.trim();
    let feedback = document.getElementById("feedback").value.trim();
    let result = document.getElementById("result");

    if (name === "" || feedback === "") {
        alert("Барлық өрісті толтырыңыз!");
        return;
    }

    result.innerText = "Рақмет, " + name +
        "! Сіздің пікіріңіз қабылданды.";

    document.getElementById("username").value = "";
    document.getElementById("feedback").value = "";
}

</script>

</body>
</html>
