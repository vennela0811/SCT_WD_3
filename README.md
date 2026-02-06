# SCT_WD_2(Alternative)
Calculator Web Application
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculator</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }

        .calculator {
            background: #2d2d2d;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            padding: 20px;
            width: 350px;
        }

        .display {
            background: #1a1a1a;
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 20px;
            text-align: right;
            min-height: 80px;
            display: flex;
            flex-direction: column;
            justify-content: flex-end;
        }

        .display-previous {
            color: #888;
            font-size: 16px;
            min-height: 20px;
            margin-bottom: 5px;
        }

        .display-current {
            color: #fff;
            font-size: 36px;
            font-weight: 300;
            overflow-wrap: break-word;
            word-wrap: break-word;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }

        button {
            border: none;
            border-radius: 10px;
            font-size: 20px;
            padding: 20px;
            cursor: pointer;
            transition: all 0.2s;
            font-weight: 500;
        }

        button:hover {
            transform: scale(1.05);
        }

        button:active {
            transform: scale(0.95);
        }

        .btn-number,
        .btn-decimal {
            background: #4a4a4a;
            color: #fff;
        }

        .btn-number:hover,
        .btn-decimal:hover {
            background: #5a5a5a;
        }

        .btn-operator {
            background: #ff9500;
            color: #fff;
        }

        .btn-operator:hover {
            background: #ffaa33;
        }

        .btn-operator.active {
            background: #fff;
            color: #ff9500;
        }

        .btn-clear {
            background: #a5a5a5;
            color: #000;
        }

        .btn-clear:hover {
            background: #b5b5b5;
        }

        .btn-equals {
            background: #ff9500;
            color: #fff;
            grid-column: span 2;
        }

        .btn-equals:hover {
            background: #ffaa33;
        }

        .btn-zero {
            grid-column: span 2;
        }

        .error {
            color: #ff6b6b;
        }

        .keyboard-hint {
            text-align: center;
            color: #fff;
            margin-top: 15px;
            font-size: 12px;
            opacity: 0.7;
        }
    </style>
</head>
<body>
    <div class="calculator">
        <div class="display">
            <div class="display-previous" id="previousDisplay"></div>
            <div class="display-current" id="currentDisplay">0</div>
        </div>
        <div class="buttons">
            <button class="btn-clear" data-action="clear">AC</button>
            <button class="btn-clear" data-action="delete">DEL</button>
            <button class="btn-operator" data-operator="%">%</button>
            <button class="btn-operator" data-operator="/">÷</button>
            
            <button class="btn-number" data-number="7">7</button>
            <button class="btn-number" data-number="8">8</button>
            <button class="btn-number" data-number="9">9</button>
            <button class="btn-operator" data-operator="*">×</button>
            
            <button class="btn-number" data-number="4">4</button>
            <button class="btn-number" data-number="5">5</button>
            <button class="btn-number" data-number="6">6</button>
            <button class="btn-operator" data-operator="-">−</button>
            
            <button class="btn-number" data-number="1">1</button>
            <button class="btn-number" data-number="2">2</button>
            <button class="btn-number" data-number="3">3</button>
            <button class="btn-operator" data-operator="+">+</button>
            
            <button class="btn-number btn-zero" data-number="0">0</button>
            <button class="btn-decimal" data-action="decimal">.</button>
            <button class="btn-equals" data-action="equals">=</button>
        </div>
        <div class="keyboard-hint">Keyboard supported: Numbers, operators, Enter, Backspace, Escape</div>
    </div>

    <script>
        class Calculator {
            constructor(previousDisplayElement, currentDisplayElement) {
                this.previousDisplayElement = previousDisplayElement;
                this.currentDisplayElement = currentDisplayElement;
                this.clear();
            }

            // Clear all calculator state
            clear() {
                this.currentOperand = '0';
                this.previousOperand = '';
                this.operation = null;
                this.shouldResetDisplay = false;
            }

            // Delete last character
            delete() {
                if (this.currentOperand === 'Error') {
                    this.clear();
                    return;
                }
                
                if (this.currentOperand.length === 1 || this.currentOperand === '0') {
                    this.currentOperand = '0';
                } else {
                    this.currentOperand = this.currentOperand.slice(0, -1);
                }
            }

            // Append number to current operand
            appendNumber(number) {
                // Reset display if needed (after equals or error)
                if (this.shouldResetDisplay) {
                    this.currentOperand = '';
                    this.shouldResetDisplay = false;
                }

                // Clear error state
                if (this.currentOperand === 'Error') {
                    this.currentOperand = '';
                }

                // Handle leading zero
                if (this.currentOperand === '0' && number !== '.') {
                    this.currentOperand = number.toString();
                    return;
                }

                // Prevent multiple decimals
                if (number === '.' && this.currentOperand.includes('.')) {
                    return;
                }

                // Limit length to prevent overflow
                if (this.currentOperand.length >= 15) {
                    return;
                }

                this.currentOperand += number.toString();
            }

            // Choose operation
            chooseOperation(operation) {
                // Handle error state
                if (this.currentOperand === 'Error') {
                    return;
                }

                // If there's no current operand, just update operation
                if (this.currentOperand === '') {
                    return;
                }

                // If there's already an operation, compute first
                if (this.previousOperand !== '' && !this.shouldResetDisplay) {
                    this.compute();
                }

                this.operation = operation;
                this.previousOperand = this.currentOperand;
                this.shouldResetDisplay = true;
            }

            // Parse input string for calculation
            parseInput(operand) {
                const parsed = parseFloat(operand);
                if (isNaN(parsed)) {
                    throw new Error('Invalid number');
                }
                return parsed;
            }

            // Perform calculation
            compute() {
                let result;
                
                try {
                    const prev = this.parseInput(this.previousOperand);
                    const current = this.parseInput(this.currentOperand);

                    if (isNaN(prev) || isNaN(current)) {
                        throw new Error('Invalid input');
                    }

                    switch (this.operation) {
                        case '+':
                            result = prev + current;
                            break;
                        case '-':
                            result = prev - current;
                            break;
                        case '*':
                            result = prev * current;
                            break;
                        case '/':
                            if (current === 0) {
                                throw new Error('Division by zero');
                            }
                            result = prev / current;
                            break;
                        case '%':
                            result = prev % current;
                            break;
                        default:
                            return;
                    }

                    // Handle very large or very small numbers
                    if (!isFinite(result)) {
                        throw new Error('Result too large');
                    }

                    // Round to prevent floating point errors
                    result = Math.round(result * 100000000) / 100000000;

                    // Convert to string and limit length
                    this.currentOperand = result.toString();
                    if (this.currentOperand.length > 15) {
                        this.currentOperand = parseFloat(this.currentOperand).toExponential(8);
                    }

                } catch (error) {
                    this.handleError(error.message);
                    return;
                }

                this.operation = null;
                this.previousOperand = '';
                this.shouldResetDisplay = true;
            }

            // Handle errors
            handleError(message) {
                console.error('Calculator error:', message);
                this.currentOperand = 'Error';
                this.previousOperand = '';
                this.operation = null;
                this.shouldResetDisplay = true;
            }

            // Format number for display
            getDisplayNumber(number) {
                if (number === 'Error') {
                    return 'Error';
                }

                const stringNumber = number.toString();
                const integerDigits = parseFloat(stringNumber.split('.')[0]);
                const decimalDigits = stringNumber.split('.')[1];
                
                let integerDisplay;
                if (isNaN(integerDigits)) {
                    integerDisplay = '';
                } else {
                    integerDisplay = integerDigits.toLocaleString('en', {
                        maximumFractionDigits: 0
                    });
                }

                if (decimalDigits != null) {
                    return `${integerDisplay}.${decimalDigits}`;
                } else {
                    return integerDisplay;
                }
            }

            // Update display
            updateDisplay() {
                // Update current display
                this.currentDisplayElement.textContent = this.getDisplayNumber(this.currentOperand);
                
                // Add error class if needed
                if (this.currentOperand === 'Error') {
                    this.currentDisplayElement.classList.add('error');
                } else {
                    this.currentDisplayElement.classList.remove('error');
                }

                // Update previous display
                if (this.operation != null) {
                    const operatorSymbol = {
                        '+': '+',
                        '-': '−',
                        '*': '×',
                        '/': '÷',
                        '%': '%'
                    }[this.operation];
                    
                    this.previousDisplayElement.textContent = 
                        `${this.getDisplayNumber(this.previousOperand)} ${operatorSymbol}`;
                } else {
                    this.previousDisplayElement.textContent = '';
                }

                // Update operator button active state
                document.querySelectorAll('.btn-operator').forEach(btn => {
                    btn.classList.remove('active');
                    if (btn.dataset.operator === this.operation && this.shouldResetDisplay) {
                        btn.classList.add('active');
                    }
                });
            }
        }

        // Initialize calculator
        const previousDisplayElement = document.getElementById('previousDisplay');
        const currentDisplayElement = document.getElementById('currentDisplay');
        const calculator = new Calculator(previousDisplayElement, currentDisplayElement);

        // Event listeners for number buttons
        document.querySelectorAll('[data-number]').forEach(button => {
            button.addEventListener('click', () => {
                calculator.appendNumber(button.dataset.number);
                calculator.updateDisplay();
            });
        });

        // Event listeners for operator buttons
        document.querySelectorAll('[data-operator]').forEach(button => {
            button.addEventListener('click', () => {
                calculator.chooseOperation(button.dataset.operator);
                calculator.updateDisplay();
            });
        });

        // Event listener for equals button
        document.querySelector('[data-action="equals"]').addEventListener('click', () => {
            calculator.compute();
            calculator.updateDisplay();
        });

        // Event listener for clear button
        document.querySelector('[data-action="clear"]').addEventListener('click', () => {
            calculator.clear();
            calculator.updateDisplay();
        });

        // Event listener for delete button
        document.querySelector('[data-action="delete"]').addEventListener('click', () => {
            calculator.delete();
            calculator.updateDisplay();
        });

        // Event listener for decimal button
        document.querySelector('[data-action="decimal"]').addEventListener('click', () => {
            calculator.appendNumber('.');
            calculator.updateDisplay();
        });

        // Keyboard input handling
        document.addEventListener('keydown', (e) => {
            // Numbers
            if (e.key >= '0' && e.key <= '9') {
                calculator.appendNumber(e.key);
                calculator.updateDisplay();
            }
            
            // Operators
            if (e.key === '+' || e.key === '-' || e.key === '*' || e.key === '/') {
                calculator.chooseOperation(e.key);
                calculator.updateDisplay();
            }
            
            // Percentage
            if (e.key === '%') {
                calculator.chooseOperation('%');
                calculator.updateDisplay();
            }
            
            // Decimal
            if (e.key === '.' || e.key === ',') {
                calculator.appendNumber('.');
                calculator.updateDisplay();
            }
            
            // Equals
            if (e.key === 'Enter' || e.key === '=') {
                e.preventDefault();
                calculator.compute();
                calculator.updateDisplay();
            }
            
            // Clear
            if (e.key === 'Escape') {
                calculator.clear();
                calculator.updateDisplay();
            }
            
            // Delete
            if (e.key === 'Backspace') {
                e.preventDefault();
                calculator.delete();
                calculator.updateDisplay();
            }
        });

        // Initial display update
        calculator.updateDisplay();
    </script>
</body>
</html>
