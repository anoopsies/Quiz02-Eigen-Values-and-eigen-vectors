<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Eigenvalues & Eigenvectors Quiz</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 20px; background: #f4f6f9; }
    h1 { text-align: center; }
    .question { margin: 15px 0; padding: 15px; background: white; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
    table.matrix { border-collapse: collapse; margin: 10px 0; display: inline-block; }
    table.matrix td { border: 1px solid black; padding: 5px 10px; text-align: center; }
    button { padding: 10px 20px; font-size: 16px; margin-top: 20px; cursor: pointer; }
    #result { margin-top: 20px; font-weight: bold; font-size: 18px; }
  </style>
</head>
<body>
  <h1>Click the correct/best option(Quiz by AnoopSV)</h1>
  <form id="quizForm">

    <div class="question">
      <p>1. The eigenvalues of the matrix:</p>
      <table class="matrix">
        <tr><td>2</td><td>0</td></tr>
        <tr><td>0</td><td>3</td></tr>
      </table>
      <br>
      <input type="radio" name="q1" value="a"> a) 2 and 3<br>
      <input type="radio" name="q1" value="b"> b) 2 and -3<br>
      <input type="radio" name="q1" value="c"> c) 0 and 5<br>
      <input type="radio" name="q1" value="d"> d) None<br>
    </div>

    <div class="question">
      <p>2. The characteristic polynomial of the matrix:</p>
      <table class="matrix">
        <tr><td>1</td><td>1</td></tr>
        <tr><td>0</td><td>1</td></tr>
      </table>
      <br>
      <input type="radio" name="q2" value="a"> a) (λ-1)²<br>
      <input type="radio" name="q2" value="b"> b) λ² - 1<br>
      <input type="radio" name="q2" value="c"> c) (λ-2)(λ)<br>
      <input type="radio" name="q2" value="d"> d) λ² + 1<br>
    </div>

    <div class="question">
      <p>3. If λ is an eigenvalue of a 2×2 matrix A, then det(A - λI) = ?</p>
      <input type="radio" name="q3" value="a"> a) 0<br>
      <input type="radio" name="q3" value="b"> b) 1<br>
      <input type="radio" name="q3" value="c"> c) λ<br>
      <input type="radio" name="q3" value="d"> d) Trace(A)<br>
    </div>

    <div class="question">
      <p>4. The eigenvalues of the matrix:</p>
      <table class="matrix">
        <tr><td>0</td><td>-1</td></tr>
        <tr><td>1</td><td>0</td></tr>
      </table>
      <br>
      <input type="radio" name="q4" value="a"> a) ±i<br>
      <input type="radio" name="q4" value="b"> b) 0,0<br>
      <input type="radio" name="q4" value="c"> c) ±1<br>
      <input type="radio" name="q4" value="d"> d) 2,-2<br>
    </div>

    <div class="question">
      <p>5. If v is an eigenvector corresponding to eigenvalue λ, then:</p>
      <input type="radio" name="q5" value="a"> a) Av = λv<br>
      <input type="radio" name="q5" value="b"> b) Av = v + λ<br>
      <input type="radio" name="q5" value="c"> c) Av = 0<br>
      <input type="radio" name="q5" value="d"> d) Av = λ + v<br>
    </div>

    <div class="question">
      <p>6. Cayley-Hamilton theorem states that:</p>
      <input type="radio" name="q6" value="a"> a) Every eigenvector is orthogonal<br>
      <input type="radio" name="q6" value="b"> b) Every matrix satisfies its own characteristic equation<br>
      <input type="radio" name="q6" value="c"> c) Determinant equals trace<br>
      <input type="radio" name="q6" value="d"> d) Eigenvalues are always real<br>
    </div>

    <div class="question">
      <p>7. The trace of a 2×2 matrix equals:</p>
      <input type="radio" name="q7" value="a"> a) Sum of eigenvalues<br>
      <input type="radio" name="q7" value="b"> b) Product of eigenvalues<br>
      <input type="radio" name="q7" value="c"> c) Determinant<br>
      <input type="radio" name="q7" value="d"> d) Always zero<br>
    </div>

    <div class="question">
      <p>8. The determinant of a 2×2 matrix equals:</p>
      <input type="radio" name="q8" value="a"> a) Product of eigenvalues<br>
      <input type="radio" name="q8" value="b"> b) Sum of eigenvalues<br>
      <input type="radio" name="q8" value="c"> c) Difference of eigenvalues<br>
      <input type="radio" name="q8" value="d"> d) Trace<br>
    </div>

    <div class="question">
      <p>9. The characteristic polynomial of the matrix:</p>
      <table class="matrix">
        <tr><td>4</td><td>1</td></tr>
        <tr><td>2</td><td>3</td></tr>
      </table>
      <br>
      <input type="radio" name="q9" value="a"> a) λ² - 7λ + 10<br>
      <input type="radio" name="q9" value="b"> b) λ² - 6λ + 11<br>
      <input type="radio" name="q9" value="c"> c) λ² + 7λ - 12<br>
      <input type="radio" name="q9" value="d"> d) λ² - 5λ + 12<br>
    </div>

    <div class="question">
      <p>10. If the characteristic polynomial of A is (λ-2)(λ-3), then the eigenvalues are:</p>
      <input type="radio" name="q10" value="a"> a) 2 and 3<br>
      <input type="radio" name="q10" value="b"> b) 5 and -1<br>
      <input type="radio" name="q10" value="c"> c) 0 and 6<br>
      <input type="radio" name="q10" value="d"> d) 1 and 2<br>
    </div>

    <button type="button" onclick="submitQuiz()">Submit Quiz</button>
  </form>
  <div id="result"></div>

  <script>
    function submitQuiz() {
      const answers = {
        q1: "a", q2: "a", q3: "a", q4: "a", q5: "a",
        q6: "b", q7: "a", q8: "a", q9: "a", q10: "a"
      };
      let score = 0;
      for (let q in answers) {
        const selected = document.querySelector(`input[name="${q}"]:checked`);
        if (selected && selected.value === answers[q]) score++;
      }
      document.getElementById("result").innerText =
        `You scored ${score} / 10`;
    }
  </script>
</body>
</html>
