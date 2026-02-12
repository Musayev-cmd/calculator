<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Professional Calculator</title>
<style>
body {
    background: linear-gradient(135deg, #1e1e2f, #2c2c54);
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    font-family: Arial, sans-serif;
}

.calculator {
    background: #1f1f2e;
    padding: 20px;
    border-radius: 20px;
    box-shadow: 0 20px 40px rgba(0,0,0,0.5);
    width: 380px;
}

.display {
    background: #000;
    color: #00ff99;
    font-size: 28px;
    padding: 15px;
    border-radius: 10px;
    text-align: right;
    margin-bottom: 15px;
    overflow-x: auto;
}

.buttons {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 10px;
}

button {
    padding: 15px;
    font-size: 18px;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    transition: 0.2s;
}

button:hover {
    transform: scale(1.05);
}

.number { background: #2e2e42; color: white; }
.operator { background: #ff9500; color: white; }
.equal { background: #00c853; color: white; grid-column: span 2; }
.clear { background: #d50000; color: white; }
.function { background: #3949ab; color: white; }
</style>
</head>
<body>

<div class="calculator">
    <div id="display" class="display">0</div>
    <div class="buttons">
        <button class="function" onclick="append('Math.sin(')">sin</button>
        <button class="function" onclick="append('Math.cos(')">cos</button>
        <button class="function" onclick="append('Math.tan(')">tan</button>
        <button class="function" onclick="append('Math.log10(')">log</button>
        <button class="clear" onclick="clearDisplay()">C</button>

        <button class="function" onclick="append('Math.sqrt(')">√</button>
        <button class="function" onclick="append('(')">(</button>
        <button class="function" onclick="append(')')">)</button>
        <button class="operator" onclick="append('**')">^</button>
        <button class="operator" onclick="append('/')">÷</button>

        <button class="number" onclick="append('7')">7</button>
        <button class="number" onclick="append('8')">8</button>
        <button class="number" onclick="append('9')">9</button>
        <button class="operator" onclick="append('*')">×</button>
        <button class="operator" onclick="append('-')">−</button>

        <button class="number" onclick="append('4')">4</button>
        <button class="number" onclick="append('5')">5</button>
        <button class="number" onclick="append('6')">6</button>
        <button class="operator" onclick="append('+')">+</button>
        <button class="number" onclick="append('.')">.</button>

        <button class="number" onclick="append('1')">1</button>
        <button class="number" onclick="append('2')">2</button>
        <button class="number" onclick="append('3')">3</button>
        <button class="number" onclick="append('0')">0</button>
        <button class="equal" onclick="calculate()">=</button>
    </div>
</div>

<script>
let display = document.getElementById("display");

function append(value) {
    if (display.innerText === "0") display.innerText = "";
    display.innerText += value;
}

function clearDisplay() {
    display.innerText = "0";
}

function calculate() {
    try {
        let result = eval(display.innerText);
        display.innerText = result;
    } catch {
        display.innerText = "Error";
    }
}
</script>

</body>
</html>
