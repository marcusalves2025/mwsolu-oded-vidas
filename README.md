<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MW Simulador de Dívidas</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        
        body { 
            font-family: 'Inter', sans-serif; 
            background: #ffffff;
            min-height: 100vh;
            color: #1f2937;
        }
        
        .glass-card {
            background: #ffffff;
            border: 1px solid #e5e7eb;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
        }
        
        .gradient-button {
            background: linear-gradient(45deg, #667eea, #764ba2);
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }
        
        .gradient-button::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(45deg, rgba(255,255,255,0.2), rgba(255,255,255,0.4), rgba(255,255,255,0.2));
            transition: left 0.5s ease;
        }
        
        .gradient-button:hover::before {
            left: 100%;
        }
        
        .gradient-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(102, 126, 234, 0.4);
        }
        
        .card-hover {
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
        }
        
        .animate-fade-in {
            animation: fadeIn 0.6s ease-out;
        }
        
        .animate-slide-up {
            animation: slideUp 0.5s ease-out;
        }
        
        .animate-bounce-in {
            animation: bounceIn 0.8s ease-out;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        @keyframes slideUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        @keyframes bounceIn {
            0% { opacity: 0; transform: scale(0.3); }
            50% { opacity: 1; transform: scale(1.05); }
            70% { transform: scale(0.9); }
            100% { opacity: 1; transform: scale(1); }
        }
        
        .floating-shapes {
            position: absolute;
            width: 100%;
            height: 100%;
            overflow: hidden;
            z-index: -1;
        }
        
        .shape {
            position: absolute;
            border-radius: 50%;
            background: linear-gradient(135deg, rgba(102, 126, 234, 0.1), rgba(118, 75, 162, 0.1));
            animation: float 6s ease-in-out infinite;
        }
        
        .shape:nth-child(1) {
            width: 80px;
            height: 80px;
            top: 20%;
            left: 10%;
            animation-delay: 0s;
        }
        
        .shape:nth-child(2) {
            width: 120px;
            height: 120px;
            top: 60%;
            right: 10%;
            animation-delay: 2s;
        }
        
        .shape:nth-child(3) {
            width: 60px;
            height: 60px;
            bottom: 20%;
            left: 60%;
            animation-delay: 4s;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            33% { transform: translateY(-20px) rotate(120deg); }
            66% { transform: translateY(10px) rotate(240deg); }
        }
        
        .input-modern {
            background: #ffffff;
            border: 2px solid #e5e7eb;
            transition: all 0.3s ease;
            color: #1f2937;
        }
        
        .input-modern:focus {
            background: #ffffff;
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
            outline: none;
        }
        
        .status-dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: #10b981;
            animation: pulse 2s infinite;
        }
        
        .gradient-text {
            background: linear-gradient(45deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        .debt-card {
            background: #ffffff;
            border: 1px solid #e5e7eb;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
            transition: all 0.3s ease;
        }
        
        .debt-card:hover {
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
            transform: translateY(-3px);
        }
        
        .calc-btn {
            user-select: none;
            cursor: pointer;
            font-family: 'Inter', sans-serif;
        }
        
        .calc-btn:active {
            transform: scale(0.95);
        }
    </style>
</head>
<body class="min-h-screen relative">
    <!-- Floating Background Shapes -->
    <div class="floating-shapes">
        <div class="shape"></div>
        <div class="shape"></div>
        <div class="shape"></div>
    </div>

    <div class="container mx-auto p-6 max-w-6xl relative z-10">
        <!-- Header -->
        <div class="text-center mb-12 animate-bounce-in">
            <div class="flex items-center justify-center gap-3 mb-4">
                <div class="status-dot"></div>
                <h1 class="text-3xl font-bold gradient-text">
                    MW Simulador
                </h1>
                <div class="status-dot"></div>
            </div>
            <p class="text-gray-600 text-lg font-medium">
                Gerencie suas dívidas de forma inteligente
            </p>
            <div class="mt-6 inline-flex items-center gap-2 px-4 py-2 glass-card rounded-full text-gray-700 text-sm">
                <div class="w-2 h-2 bg-green-400 rounded-full animate-pulse"></div>
                Sistema Online
            </div>
        </div>

        <!-- Controls -->
        <div class="flex flex-wrap gap-4 mb-8 justify-center animate-slide-up">
            <button onclick="addDebt()" class="gradient-button flex items-center gap-3 px-8 py-4 text-white rounded-xl shadow-lg font-medium">
                <svg width="20" height="20" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm5 11h-4v4h-2v-4H7v-2h4V7h2v4h4v2z"/></svg>
                Adicionar Dívida
            </button>
            <button onclick="downloadPDF()" class="gradient-button flex items-center gap-3 px-8 py-4 text-white rounded-xl shadow-lg font-medium">
                <svg width="20" height="20" fill="currentColor" viewBox="0 0 24 24"><path d="M14,2H6A2,2 0 0,0 4,4V20A2,2 0 0,0 6,22H18A2,2 0 0,0 20,20V8L14,2M18,20H6V4H13V9H18V20Z"/></svg>
                Baixar PDF
            </button>
            <button onclick="calculateStrategies()" class="gradient-button flex items-center gap-3 px-8 py-4 text-white rounded-xl shadow-lg font-medium">
                <svg width="20" height="20" fill="currentColor" viewBox="0 0 24 24"><path d="M19,3H5C3.9,3 3,3.9 3,5V19C3,20.1 3.9,21 5,21H19C20.1,21 21,20.1 21,19V5C21,3.9 20.1,3 19,3M13,13H16V16H13V13M13,9H16V12H13V9M8,13H11V16H8V13M8,9H11V12H8V9Z"/></svg>
                Calcular Estratégias
            </button>
            <button onclick="scrollToCalculator()" class="gradient-button flex items-center gap-3 px-8 py-4 text-white rounded-xl shadow-lg font-medium">
                <svg width="20" height="20" fill="currentColor" viewBox="0 0 24 24"><path d="M19,3H5C3.9,3 3,3.9 3,5V19C3,20.1 3.9,21 5,21H19C20.1,21 21,20.1 21,19V5C21,3.9 20.1,3 19,3M13,13H16V16H13V13M13,9H16V12H13V9M8,13H11V16H8V13M8,9H11V12H8V9Z"/></svg>
                Calculadora
            </button>
        </div>

        <!-- Main Content -->
        <div id="printContent" class="space-y-8">
            <!-- Debt List -->
            <div class="glass-card rounded-2xl p-8 card-hover animate-fade-in">
                <h2 class="text-2xl font-bold text-gray-800 mb-6 flex items-center gap-3">
                    <div class="w-8 h-8 bg-gradient-to-r from-blue-400 to-purple-500 rounded-lg flex items-center justify-center">
                        <svg width="20" height="20" fill="white" viewBox="0 0 24 24"><path d="M12,2A10,10 0 0,0 2,12A10,10 0 0,0 12,22A10,10 0 0,0 22,12A10,10 0 0,0 12,2M12,4A8,8 0 0,1 20,12A8,8 0 0,1 12,20A8,8 0 0,1 4,12A8,8 0 0,1 12,4M12,6A6,6 0 0,0 6,12A6,6 0 0,0 12,18A6,6 0 0,0 18,12A6,6 0 0,0 12,6Z"/></svg>
                    </div>
                    Suas Dívidas
                </h2>
                <div id="debtsList" class="space-y-4">
                    <!-- Debts will be rendered here -->
                </div>
            </div>

            <!-- Summary -->
            <div class="grid md:grid-cols-2 gap-8">
                <div class="glass-card rounded-2xl p-8 card-hover animate-slide-up">
                    <h3 class="text-xl font-bold text-gray-800 mb-6 flex items-center gap-3">
                        <div class="w-6 h-6 bg-gradient-to-r from-green-400 to-blue-500 rounded-full"></div>
                        Resumo Financeiro
                    </h3>
                    <div id="summary" class="space-y-4">
                        <!-- Summary will be rendered here -->
                    </div>
                </div>

                <div class="glass-card rounded-2xl p-8 card-hover animate-slide-up" style="animation-delay: 0.2s;">
                    <h3 class="text-xl font-bold text-gray-800 mb-6 flex items-center gap-3">
                        <div class="w-6 h-6 bg-gradient-to-r from-purple-400 to-pink-500 rounded-full"></div>
                        Estratégias
                    </h3>
                    <div id="strategies" class="space-y-4">
                        <p class="text-gray-500">Clique em "Calcular Estratégias" para ver as melhores opções de pagamento</p>
                    </div>
                </div>
            </div>

            <!-- Chart -->
            <div class="glass-card rounded-2xl p-8 card-hover animate-fade-in" style="animation-delay: 0.4s;">
                <h3 class="text-xl font-bold text-gray-800 mb-6 flex items-center gap-3">
                    <div class="w-6 h-6 bg-gradient-to-r from-yellow-400 to-orange-500 rounded-full"></div>
                    Distribuição das Dívidas
                </h3>
                <div class="h-80 relative">
                    <canvas id="debtChart"></canvas>
                </div>
            </div>

            <!-- Calculator -->
            <div id="calculator" class="glass-card rounded-2xl p-8 card-hover animate-fade-in" style="animation-delay: 0.6s;">
                <h3 class="text-xl font-bold text-gray-800 mb-6 flex items-center gap-3">
                    <div class="w-6 h-6 bg-gradient-to-r from-indigo-400 to-cyan-500 rounded-full"></div>
                    Calculadora Financeira
                </h3>
                <div class="max-w-sm mx-auto">
                    <!-- Display -->
                    <div class="bg-gray-900 rounded-xl p-4 mb-4">
                        <input type="text" id="calcDisplay" class="w-full bg-transparent text-white text-right text-2xl font-mono outline-none" value="0" readonly>
                    </div>
                    
                    <!-- Buttons -->
                    <div class="grid grid-cols-4 gap-3">
                        <!-- Row 1 -->
                        <button onclick="clearCalc()" class="calc-btn bg-red-500 hover:bg-red-600 text-white font-bold py-4 rounded-xl transition-colors">C</button>
                        <button onclick="deleteLast()" class="calc-btn bg-orange-500 hover:bg-orange-600 text-white font-bold py-4 rounded-xl transition-colors">⌫</button>
                        <button onclick="appendToDisplay('/')" class="calc-btn bg-blue-500 hover:bg-blue-600 text-white font-bold py-4 rounded-xl transition-colors">÷</button>
                        <button onclick="appendToDisplay('*')" class="calc-btn bg-blue-500 hover:bg-blue-600 text-white font-bold py-4 rounded-xl transition-colors">×</button>
                        
                        <!-- Row 2 -->
                        <button onclick="appendToDisplay('7')" class="calc-btn bg-gray-600 hover:bg-gray-700 text-white font-bold py-4 rounded-xl transition-colors">7</button>
                        <button onclick="appendToDisplay('8')" class="calc-btn bg-gray-600 hover:bg-gray-700 text-white font-bold py-4 rounded-xl transition-colors">8</button>
                        <button onclick="appendToDisplay('9')" class="calc-btn bg-gray-600 hover:bg-gray-700 text-white font-bold py-4 rounded-xl transition-colors">9</button>
                        <button onclick="appendToDisplay('-')" class="calc-btn bg-blue-500 hover:bg-blue-600 text-white font-bold py-4 rounded-xl transition-colors">-</button>
                        
                        <!-- Row 3 -->
                        <button onclick="appendToDisplay('4')" class="calc-btn bg-gray-600 hover:bg-gray-700 text-white font-bold py-4 rounded-xl transition-colors">4</button>
                        <button onclick="appendToDisplay('5')" class="calc-btn bg-gray-600 hover:bg-gray-700 text-white font-bold py-4 rounded-xl transition-colors">5</button>
                        <button onclick="appendToDisplay('6')" class="calc-btn bg-gray-600 hover:bg-gray-700 text-white font-bold py-4 rounded-xl transition-colors">6</button>
                        <button onclick="appendToDisplay('+')" class="calc-btn bg-blue-500 hover:bg-blue-600 text-white font-bold py-4 rounded-xl transition-colors">+</button>
                        
                        <!-- Row 4 -->
                        <button onclick="appendToDisplay('1')" class="calc-btn bg-gray-600 hover:bg-gray-700 text-white font-bold py-4 rounded-xl transition-colors">1</button>
                        <button onclick="appendToDisplay('2')" class="calc-btn bg-gray-600 hover:bg-gray-700 text-white font-bold py-4 rounded-xl transition-colors">2</button>
                        <button onclick="appendToDisplay('3')" class="calc-btn bg-gray-600 hover:bg-gray-700 text-white font-bold py-4 rounded-xl transition-colors">3</button>
                        <button onclick="calculate()" class="calc-btn bg-green-500 hover:bg-green-600 text-white font-bold py-4 rounded-xl transition-colors row-span-2">=</button>
                        
                        <!-- Row 5 -->
                        <button onclick="appendToDisplay('0')" class="calc-btn bg-gray-600 hover:bg-gray-700 text-white font-bold py-4 rounded-xl transition-colors col-span-2">0</button>
                        <button onclick="appendToDisplay('.')" class="calc-btn bg-gray-600 hover:bg-gray-700 text-white font-bold py-4 rounded-xl transition-colors">.</button>
                    </div>
                    
                    <!-- Quick Functions -->
                    <div class="mt-4 grid grid-cols-2 gap-3">
                        <button onclick="calculatePercentage()" class="calc-btn bg-purple-500 hover:bg-purple-600 text-white font-medium py-3 rounded-xl transition-colors">% de</button>
                        <button onclick="calculateInterest()" class="calc-btn bg-indigo-500 hover:bg-indigo-600 text-white font-medium py-3 rounded-xl transition-colors">Juros</button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Add Debt Modal -->
        <div id="debtModal" class="fixed inset-0 bg-black/50 backdrop-blur-sm hidden items-center justify-center z-50 p-4">
            <div class="glass-card rounded-2xl p-8 w-full max-w-md animate-bounce-in">
                <h3 class="text-xl font-bold text-gray-800 mb-6 text-center">Nova Dívida</h3>
                <form id="debtForm" class="space-y-6">
                    <div>
                        <label class="block text-gray-700 font-medium mb-2">Nome da Dívida</label>
                        <input type="text" id="debtName" class="w-full px-4 py-3 input-modern rounded-xl" placeholder="Ex: Cartão Banco X" required>
                    </div>
                    <div>
                        <label class="block text-gray-700 font-medium mb-2">Saldo Atual (R$)</label>
                        <input type="number" id="debtBalance" class="w-full px-4 py-3 input-modern rounded-xl" placeholder="0.00" step="0.01" required>
                    </div>
                    <div>
                        <label class="block text-gray-700 font-medium mb-2">Juros Mensal (%)</label>
                        <input type="number" id="debtInterest" class="w-full px-4 py-3 input-modern rounded-xl" placeholder="12.5" step="0.1" required>
                    </div>
                    <div>
                        <label class="block text-gray-700 font-medium mb-2">Pagamento Mínimo (R$)</label>
                        <input type="number" id="debtMinPayment" class="w-full px-4 py-3 input-modern rounded-xl" placeholder="120.00" step="0.01" required>
                    </div>
                    <div class="flex gap-4 pt-4">
                        <button type="submit" class="flex-1 gradient-button py-3 px-6 rounded-xl text-white font-medium">Adicionar</button>
                        <button type="button" onclick="closeModal()" class="flex-1 bg-gray-200 text-gray-700 py-3 px-6 rounded-xl hover:bg-gray-300 transition-colors font-medium">Cancelar</button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <script>
        // Global variables
        let debts = [
            {
                id: 1,
                nome: "Cartão Banco X",
                saldo: 3500,
                jurosAm: 0.125,
                min: 120,
                multaPct: 0,
                moraAm: 0,
                tipoAmort: "livre",
                nParcelas: 0,
                parcelaAtual: 0
            }
        ];
        let nextId = 2;
        let chart = null;

        // Calculator variables
        let currentInput = '0';
        let operator = null;
        let previousInput = null;
        let waitingForOperand = false;

        // Helper functions
        function currency(v) {
            return new Intl.NumberFormat("pt-BR", {
                style: "currency",
                currency: "BRL"
            }).format(isFinite(v) ? v : 0);
        }

        function aaToAm(ia) {
            return Math.pow(1 + ia, 1 / 12) - 1;
        }

        function amToAa(im) {
            return Math.pow(1 + im, 12) - 1;
        }

        function pricePayment(S, i, n) {
            if (n <= 0) return 0;
            if (i === 0) return S / n;
            const numer = i * Math.pow(1 + i, n);
            const denom = Math.pow(1 + i, n) - 1;
            return S * (numer / denom);
        }

        // Calculator functions
        function updateDisplay() {
            document.getElementById('calcDisplay').value = currentInput;
        }

        function appendToDisplay(value) {
            if (waitingForOperand) {
                currentInput = value;
                waitingForOperand = false;
            } else {
                currentInput = currentInput === '0' ? value : currentInput + value;
            }
            updateDisplay();
        }

        function clearCalc() {
            currentInput = '0';
            operator = null;
            previousInput = null;
            waitingForOperand = false;
            updateDisplay();
        }

        function deleteLast() {
            currentInput = currentInput.slice(0, -1) || '0';
            updateDisplay();
        }

        function calculate() {
            if (operator && previousInput !== null && !waitingForOperand) {
                const prev = parseFloat(previousInput);
                const current = parseFloat(currentInput);
                let result;

                switch (operator) {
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
                        result = current !== 0 ? prev / current : 0;
                        break;
                    default:
                        return;
                }

                currentInput = result.toString();
                operator = null;
                previousInput = null;
                waitingForOperand = true;
                updateDisplay();
            }
        }

        function calculatePercentage() {
            const value = parseFloat(currentInput);
            if (!isNaN(value)) {
                currentInput = (value / 100).toString();
                updateDisplay();
            }
        }

        function calculateInterest() {
            const principal = parseFloat(currentInput);
            if (!isNaN(principal)) {
                // Simple interest calculation example (1% monthly)
                const interest = principal * 0.01;
                currentInput = interest.toString();
                updateDisplay();
            }
        }

        // Override appendToDisplay for operators
        const originalAppend = appendToDisplay;
        appendToDisplay = function(value) {
            if (['+', '-', '*', '/'].includes(value)) {
                if (operator && !waitingForOperand) {
                    calculate();
                }
                previousInput = currentInput;
                operator = value;
                waitingForOperand = true;
            } else {
                originalAppend(value);
            }
        };

        // Modal functions
        function addDebt() {
            document.getElementById('debtModal').classList.remove('hidden');
            document.getElementById('debtModal').classList.add('flex');
        }

        function closeModal() {
            document.getElementById('debtModal').classList.add('hidden');
            document.getElementById('debtModal').classList.remove('flex');
            document.getElementById('debtForm').reset();
        }

        // Form submission
        document.getElementById('debtForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const newDebt = {
                id: nextId++,
                nome: document.getElementById('debtName').value,
                saldo: parseFloat(document.getElementById('debtBalance').value),
                jurosAm: parseFloat(document.getElementById('debtInterest').value) / 100,
                min: parseFloat(document.getElementById('debtMinPayment').value),
                multaPct: 0,
                moraAm: 0,
                tipoAmort: "livre",
                nParcelas: 0,
                parcelaAtual: 0
            };

            debts.push(newDebt);
            renderDebts();
            renderSummary();
            updateChart();
            closeModal();
        });

        // Delete debt
        function deleteDebt(id) {
            debts = debts.filter(debt => debt.id !== id);
            renderDebts();
            renderSummary();
            updateChart();
        }

        // Render functions
        function renderDebts() {
            const container = document.getElementById('debtsList');
            
            if (debts.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-12">
                        <div class="w-12 h-12 bg-gray-200 rounded-full flex items-center justify-center mx-auto mb-4">
                            <svg width="24" height="24" fill="#6b7280" viewBox="0 0 24 24"><path d="M12,2A10,10 0 0,0 2,12A10,10 0 0,0 12,22A10,10 0 0,0 22,12A10,10 0 0,0 12,2M12,4A8,8 0 0,1 20,12A8,8 0 0,1 12,20A8,8 0 0,1 4,12A8,8 0 0,1 12,4M11,16.5L6.5,12L7.91,10.59L11,13.67L16.59,8.09L18,9.5L11,16.5Z"/></svg>
                        </div>
                        <p class="text-gray-600 font-medium">Nenhuma dívida cadastrada</p>
                        <p class="text-gray-500 mt-2 text-sm">Clique em "Adicionar Dívida" para começar</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = debts.map((debt, index) => `
                <div class="debt-card rounded-xl p-6 animate-slide-up" style="animation-delay: ${index * 0.1}s;">
                    <div class="flex justify-between items-start mb-4">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 bg-gradient-to-r from-blue-400 to-purple-500 rounded-lg flex items-center justify-center text-white font-bold">
                                ${index + 1}
                            </div>
                            <h4 class="font-bold text-lg text-gray-800">${debt.nome}</h4>
                        </div>
                        <button onclick="deleteDebt(${debt.id})" class="text-red-500 hover:text-red-700 p-2 hover:bg-red-100 rounded-lg transition-colors">
                            <svg width="20" height="20" fill="currentColor" viewBox="0 0 24 24"><path d="M6,19A2,2 0 0,0 8,21H16A2,2 0 0,0 18,19V7H6V19M8,9H16V19H8V9M15.5,4L14.5,3H9.5L8.5,4H5V6H19V4H15.5Z"/></svg>
                        </button>
                    </div>
                    <div class="grid grid-cols-2 gap-6">
                        <div class="space-y-3">
                            <div class="flex justify-between items-center">
                                <span class="text-gray-600 font-medium">Saldo:</span>
                                <span class="font-bold text-red-600">${currency(debt.saldo)}</span>
                            </div>
                            <div class="flex justify-between items-center">
                                <span class="text-gray-600 font-medium">Juros Mensal:</span>
                                <span class="font-bold text-orange-600">${(debt.jurosAm * 100).toFixed(2)}%</span>
                            </div>
                        </div>
                        <div class="space-y-3">
                            <div class="flex justify-between items-center">
                                <span class="text-gray-600 font-medium">Mínimo:</span>
                                <span class="font-bold text-blue-600">${currency(debt.min)}</span>
                            </div>
                            <div class="flex justify-between items-center">
                                <span class="text-gray-600 font-medium">Juros Anual:</span>
                                <span class="font-bold text-purple-600">${(amToAa(debt.jurosAm) * 100).toFixed(1)}%</span>
                            </div>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function renderSummary() {
            const totalDebt = debts.reduce((sum, debt) => sum + debt.saldo, 0);
            const totalMinPayment = debts.reduce((sum, debt) => sum + debt.min, 0);
            const avgInterest = debts.length > 0 ? debts.reduce((sum, debt) => sum + debt.jurosAm, 0) / debts.length : 0;

            document.getElementById('summary').innerHTML = `
                <div class="space-y-4">
                    <div class="flex justify-between items-center py-3 border-b border-gray-200">
                        <span class="text-gray-600 font-medium">Total de Dívidas:</span>
                        <span class="font-bold text-red-600 text-lg">${currency(totalDebt)}</span>
                    </div>
                    <div class="flex justify-between items-center py-3 border-b border-gray-200">
                        <span class="text-gray-600 font-medium">Pagamento Mínimo:</span>
                        <span class="font-bold text-blue-600">${currency(totalMinPayment)}</span>
                    </div>
                    <div class="flex justify-between items-center py-3 border-b border-gray-200">
                        <span class="text-gray-600 font-medium">Juros Médio:</span>
                        <span class="font-bold text-yellow-600">${(avgInterest * 100).toFixed(2)}%</span>
                    </div>
                    <div class="flex justify-between items-center py-3">
                        <span class="text-gray-600 font-medium">Número de Dívidas:</span>
                        <span class="font-bold text-green-600">${debts.length}</span>
                    </div>
                </div>
            `;
        }

        function calculateStrategies() {
            if (debts.length === 0) {
                document.getElementById('strategies').innerHTML = '<p class="text-gray-500">Adicione pelo menos uma dívida para calcular estratégias.</p>';
                return;
            }

            // Strategy 1: Snowball (menor saldo primeiro)
            const snowball = [...debts].sort((a, b) => a.saldo - b.saldo);
            
            // Strategy 2: Avalanche (maior juros primeiro)
            const avalanche = [...debts].sort((a, b) => b.jurosAm - a.jurosAm);

            document.getElementById('strategies').innerHTML = `
                <div class="space-y-6">
                    <div class="bg-gradient-to-r from-blue-50 to-purple-50 p-6 rounded-xl border border-blue-200">
                        <h4 class="font-bold text-gray-800 mb-3 flex items-center gap-2">
                            🏔️ Estratégia Avalanche
                        </h4>
                        <p class="text-gray-600 mb-4 text-sm">Pague primeiro as dívidas com maior juros (economiza mais dinheiro)</p>
                        <ol class="space-y-2">
                            ${avalanche.map((debt, i) => `
                                <li class="flex justify-between items-center py-2 px-3 bg-white rounded-lg border border-gray-200">
                                    <span class="text-gray-700 font-medium">${i + 1}. ${debt.nome}</span>
                                    <span class="text-orange-600 font-bold">${(debt.jurosAm * 100).toFixed(1)}%/mês</span>
                                </li>
                            `).join('')}
                        </ol>
                    </div>
                    <div class="bg-gradient-to-r from-green-50 to-blue-50 p-6 rounded-xl border border-green-200">
                        <h4 class="font-bold text-gray-800 mb-3 flex items-center gap-2">
                            ⛄ Estratégia Snowball
                        </h4>
                        <p class="text-gray-600 mb-4 text-sm">Pague primeiro as dívidas menores (motivação psicológica)</p>
                        <ol class="space-y-2">
                            ${snowball.map((debt, i) => `
                                <li class="flex justify-between items-center py-2 px-3 bg-white rounded-lg border border-gray-200">
                                    <span class="text-gray-700 font-medium">${i + 1}. ${debt.nome}</span>
                                    <span class="text-red-600 font-bold">${currency(debt.saldo)}</span>
                                </li>
                            `).join('')}
                        </ol>
                    </div>
                </div>
            `;
        }

        function updateChart() {
            const ctx = document.getElementById('debtChart').getContext('2d');
            
            if (chart) {
                chart.destroy();
            }

            if (debts.length === 0) {
                ctx.clearRect(0, 0, ctx.canvas.width, ctx.canvas.height);
                ctx.fillStyle = '#6b7280';
                ctx.font = '16px Inter';
                ctx.textAlign = 'center';
                ctx.fillText('Adicione dívidas para ver o gráfico', ctx.canvas.width / 2, ctx.canvas.height / 2);
                return;
            }

            const labels = debts.map(debt => debt.nome);
            const data = debts.map(debt => debt.saldo);
            const colors = [
                '#ef4444', '#f97316', '#eab308', '#22c55e', 
                '#06b6d4', '#3b82f6', '#8b5cf6', '#ec4899'
            ];

            chart = new Chart(ctx, {
                type: 'doughnut',
                data: {
                    labels: labels,
                    datasets: [{
                        data: data,
                        backgroundColor: colors.slice(0, debts.length),
                        borderWidth: 3,
                        borderColor: '#ffffff'
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            position: 'bottom',
                            labels: {
                                padding: 20,
                                usePointStyle: true,
                                color: '#374151',
                                font: {
                                    size: 14,
                                    family: 'Inter'
                                }
                            }
                        },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    return context.label + ': ' + currency(context.parsed);
                                }
                            }
                        }
                    }
                }
            });
        }

        // Scroll to calculator
        function scrollToCalculator() {
            document.getElementById('calculator').scrollIntoView({
                behavior: 'smooth',
                block: 'start'
            });
        }

        // PDF Download
        function downloadPDF() {
            // Show loading message
            const originalText = event.target.innerHTML;
            event.target.innerHTML = '<svg class="animate-spin -ml-1 mr-3 h-5 w-5 text-white inline" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path></svg>Gerando PDF...';
            event.target.disabled = true;

            const element = document.getElementById('printContent');
            
            // Configure html2canvas with better options
            html2canvas(element, {
                scale: 1.5,
                useCORS: true,
                allowTaint: true,
                backgroundColor: '#ffffff',
                logging: false,
                width: element.scrollWidth,
                height: element.scrollHeight,
                scrollX: 0,
                scrollY: 0
            }).then(canvas => {
                try {
                    const imgData = canvas.toDataURL('image/png', 0.95);
                    const pdf = new jsPDF('p', 'mm', 'a4');
                    
                    // Calculate dimensions
                    const pdfWidth = pdf.internal.pageSize.getWidth();
                    const pdfHeight = pdf.internal.pageSize.getHeight();
                    const imgWidth = canvas.width;
                    const imgHeight = canvas.height;
                    const ratio = Math.min(pdfWidth / imgWidth, pdfHeight / imgHeight);
                    const imgX = (pdfWidth - imgWidth * ratio) / 2;
                    const imgY = 0;

                    // Add header
                    pdf.setFontSize(20);
                    pdf.setTextColor(102, 126, 234);
                    pdf.text('MW Simulador de Dívidas', pdfWidth / 2, 15, { align: 'center' });
                    
                    pdf.setFontSize(12);
                    pdf.setTextColor(107, 114, 128);
                    const currentDate = new Date().toLocaleDateString('pt-BR');
                    pdf.text(`Relatório gerado em: ${currentDate}`, pdfWidth / 2, 25, { align: 'center' });

                    // Check if content fits in one page
                    const scaledHeight = imgHeight * ratio;
                    if (scaledHeight > pdfHeight - 35) {
                        // Multiple pages needed
                        let yPosition = 0;
                        let pageNumber = 1;
                        
                        while (yPosition < imgHeight) {
                            if (pageNumber > 1) {
                                pdf.addPage();
                            }
                            
                            const sourceY = yPosition;
                            const sourceHeight = Math.min(imgHeight - yPosition, (pdfHeight - 35) / ratio);
                            
                            // Create a temporary canvas for this section
                            const tempCanvas = document.createElement('canvas');
                            const tempCtx = tempCanvas.getContext('2d');
                            tempCanvas.width = imgWidth;
                            tempCanvas.height = sourceHeight * ratio;
                            
                            tempCtx.drawImage(canvas, 0, sourceY, imgWidth, sourceHeight, 0, 0, imgWidth, sourceHeight * ratio);
                            
                            const tempImgData = tempCanvas.toDataURL('image/png', 0.95);
                            pdf.addImage(tempImgData, 'PNG', imgX, 30, imgWidth * ratio, sourceHeight * ratio);
                            
                            // Add page number
                            pdf.setFontSize(10);
                            pdf.setTextColor(107, 114, 128);
                            pdf.text(`Página ${pageNumber}`, pdfWidth - 20, pdfHeight - 10);
                            
                            yPosition += sourceHeight;
                            pageNumber++;
                        }
                    } else {
                        // Single page
                        pdf.addImage(imgData, 'PNG', imgX, 30, imgWidth * ratio, scaledHeight);
                        
                        // Add page number
                        pdf.setFontSize(10);
                        pdf.setTextColor(107, 114, 128);
                        pdf.text('Página 1', pdfWidth - 20, pdfHeight - 10);
                    }

                    // Save the PDF
                    pdf.save(`MW_Simulador_Dividas_${currentDate.replace(/\//g, '-')}.pdf`);
                    
                    // Show success message
                    event.target.innerHTML = '<svg width="20" height="20" fill="currentColor" viewBox="0 0 24 24"><path d="M9,20.42L2.79,14.21L5.62,11.38L9,14.77L18.88,4.88L21.71,7.71L9,20.42Z"/></svg>PDF Baixado!';
                    event.target.style.background = 'linear-gradient(45deg, #10b981, #059669)';
                    
                    setTimeout(() => {
                        event.target.innerHTML = originalText;
                        event.target.style.background = 'linear-gradient(45deg, #667eea, #764ba2)';
                        event.target.disabled = false;
                    }, 2000);
                    
                } catch (error) {
                    console.error('Erro ao gerar PDF:', error);
                    event.target.innerHTML = '<svg width="20" height="20" fill="currentColor" viewBox="0 0 24 24"><path d="M12,2L13.09,8.26L22,9L13.09,9.74L12,16L10.91,9.74L2,9L10.91,8.26L12,2Z"/></svg>Erro no PDF';
                    event.target.style.background = 'linear-gradient(45deg, #ef4444, #dc2626)';
                    
                    setTimeout(() => {
                        event.target.innerHTML = originalText;
                        event.target.style.background = 'linear-gradient(45deg, #667eea, #764ba2)';
                        event.target.disabled = false;
                    }, 3000);
                }
            }).catch(error => {
                console.error('Erro ao capturar tela:', error);
                event.target.innerHTML = originalText;
                event.target.disabled = false;
            });
        }

        // Initialize
        document.addEventListener('DOMContentLoaded', function() {
            renderDebts();
            renderSummary();
            updateChart();
            updateDisplay();
        });

        // Close modal when clicking outside
        document.getElementById('debtModal').addEventListener('click', function(e) {
            if (e.target === this) {
                closeModal();
            }
        });
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9729e75672badecb',t:'MTc1NTc3NjkzMC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
