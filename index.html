<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Кредитный калькулятор</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: Arial, sans-serif;
    }
    body {
      background: #f5f7fa;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 20px;
    }
    .calculator {
      background: white;
      padding: 30px;
      border-radius: 12px;
      box-shadow: 0 4px 20px rgba(0,0,0,0.1);
      width: 100%;
      max-width: 500px;
    }
    h1 {
      text-align: center;
      margin-bottom: 25px;
      color: #2c3e50;
    }
    .form-group {
      margin-bottom: 20px;
    }
    label {
      display: block;
      margin-bottom: 6px;
      font-weight: bold;
      color: #34495e;
    }
    input {
      width: 100%;
      padding: 12px;
      border: 1px solid #ddd;
      border-radius: 6px;
      font-size: 16px;
    }
    input:focus {
      outline: none;
      border-color: #3498db;
    }
    button {
      width: 100%;
      padding: 14px;
      background: #3498db;
      color: white;
      border: none;
      border-radius: 6px;
      font-size: 18px;
      font-weight: bold;
      cursor: pointer;
      transition: background 0.3s;
    }
    button:hover {
      background: #2980b9;
    }
    .result {
      margin-top: 25px;
      padding: 20px;
      background: #ecf0f1;
      border-radius: 8px;
      display: none;
    }
    .result h2 {
      text-align: center;
      margin-bottom: 15px;
      color: #2c3e50;
    }
    .result p {
      margin: 8px 0;
      font-size: 16px;
      color: #34495e;
    }
    .result .highlight {
      font-weight: bold;
      color: #27ae60;
      font-size: 18px;
    }
  </style>
</head>
<body>

  <div class="calculator">
    <h1>Кредитный калькулятор</h1>

    <div class="form-group">
      <label for="amount">Сумма кредита (₽)</label>
      <input type="number" id="amount" placeholder="Например: 1000000" min="1" step="1000">
    </div>

    <div class="form-group">
      <label for="rate">Годовая процентная ставка (%)</label>
      <input type="number" id="rate" placeholder="Например: 12.5" min="0.1" step="0.1">
    </div>

    <div class="form-group">
      <label for="term">Срок кредита (месяцев)</label>
      <input type="number" id="term" placeholder="Например: 24" min="1" step="1">
    </div>

    <button onclick="calculate()">Рассчитать</button>

    <div class="result" id="result">
      <h2>Результат расчёта</h2>
      <p>Ежемесячный платёж: <span class="highlight" id="payment">—</span> ₽</p>
      <p>Общая сумма выплат: <span class="highlight" id="total">—</span> ₽</p>
      <p>Переплата: <span class="highlight" id="overpay">—</span> ₽</p>
    </div>
  </div>

  <script>
    function calculate() {
      // Получаем значения
      const amount = parseFloat(document.getElementById('amount').value);
      const rate = parseFloat(document.getElementById('rate').value);
      const term = parseInt(document.getElementById('term').value);

      // Проверка на корректность
      if (isNaN(amount) || isNaN(rate) || isNaN(term) || amount <= 0 || rate <= 0 || term <= 0) {
        alert('Пожалуйста, введите корректные положительные значения во все поля.');
        return;
      }

      // Переводим годовую ставку в месячную (в долях)
      const monthlyRate = rate / 100 / 12;

      // Формула аннуитетного платежа
      let payment;
      if (monthlyRate > 0) {
        const x = Math.pow(1 + monthlyCeil(monthlyRate, 10), term);
        payment = amount * (monthlyRate * x) / (x - 1);
      } else {
        // Если ставка 0%, просто делим сумму на срок
        payment = amount / term;
      }

      // Округляем до 2 знаков после запятой
      payment = Math.round(payment * 100) / 100;
      const total = Math.round(payment * term * 100) / 100;
      const overpay = Math.round((total - amount) * 100) / 100;

      // Выводим результат
      document.getElementById('payment').textContent = payment.toLocaleString('ru-RU');
      document.getElementById('total').textContent = total.toLocaleString('ru-RU');
      document.getElementById('overpay').textContent = overpay.toLocaleString('ru-RU');

      // Показываем блок результата
      document.getElementById('result').style.display = 'block';
    }

    // Вспомогательная функция для точного возведения в степень (обход ошибок округления)
    function monthlyCeil(num, precision) {
      const factor = Math.pow(10, precision);
      return Math.ceil(num * factor) / factor;
    }
  </script>

</body>
</html>
