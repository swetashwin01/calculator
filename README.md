# Ex.No:06 JavaScript Calculator
## Date:08.12.2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Calculator</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #e8edf3;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }

        .calculator {
            background: #222831;
            padding: 25px;
            border-radius: 15px;
            width: 300px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.3);
        }

        h2 {
            color: white;
            text-align: center;
        }

        #display {
            width: 100%;
            height: 60px;
            box-sizing: border-box;
            margin-bottom: 20px;
            border: none;
            border-radius: 8px;
            background: #eeeeee;
            text-align: right;
            font-size: 28px;
            padding: 10px;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }

        button {
            height: 55px;
            border: none;
            border-radius: 8px;
            font-size: 20px;
            cursor: pointer;
            background: #393e46;
            color: white;
        }

        button:hover {
            background: #59616d;
        }

        .operator {
            background: #00adb5;
        }

        .equal {
            background: #f39c12;
        }

        .clear {
            background: #e74c3c;
        }
    </style>
</head>

<body>

    <div class="calculator">
        <h2>Calculator</h2>

        <input type="text" id="display" readonly>

        <div class="buttons">
            <button class="clear" onclick="clearDisplay()">C</button>
            <button onclick="deleteLast()">DEL</button>
            <button class="operator" onclick="append('%')">%</button>
            <button class="operator" onclick="append('/')">÷</button>

            <button onclick="append('7')">7</button>
            <button onclick="append('8')">8</button>
            <button onclick="append('9')">9</button>
            <button class="operator" onclick="append('*')">×</button>

            <button onclick="append('4')">4</button>
            <button onclick="append('5')">5</button>
            <button onclick="append('6')">6</button>
            <button class="operator" onclick="append('-')">−</button>

            <button onclick="append('1')">1</button>
            <button onclick="append('2')">2</button>
            <button onclick="append('3')">3</button>
            <button class="operator" onclick="append('+')">+</button>

            <button onclick="append('0')">0</button>
            <button onclick="append('.')">.</button>
            <button onclick="deleteLast()">⌫</button>
            <button class="equal" onclick="calculate()">=</button>
        </div>
    </div>

    <script>
        const display = document.getElementById("display");

        function append(value) {
            display.value += value;
        }

        function clearDisplay() {
            display.value = "";
        }

        function deleteLast() {
            display.value = display.value.slice(0, -1);
        }

        function calculate() {
            try {
                if (!display.value) return;

                if (!/^[0-9+\-*/%.() ]+$/.test(display.value)) {
                    throw new Error("Invalid input");
                }

                const result = Function(
                    '"use strict"; return (' + display.value + ')'
                )();

                if (!Number.isFinite(result)) {
                    throw new Error("Invalid calculation");
                }

                display.value = Number(result.toPrecision(12));
            } catch {
                display.value = "Error";
            }
        }
    </script>

</body>
</html>

```


## OUTPUT
![alt text](<Screenshot 2026-12-08 101615.png>)

![alt text](<Screenshot 2026-12-08 101621.png>)
## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
