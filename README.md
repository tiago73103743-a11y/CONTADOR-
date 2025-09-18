<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Contador com While</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: #e8f5e9;
    }
    .box {
      background: white;
      padding: 20px;
      border-radius: 12px;
      text-align: center;
      box-shadow: 0px 4px 6px rgba(0,0,0,0.2);
    }
    button {
      margin-top: 10px;
      padding: 10px;
      border: none;
      border-radius: 8px;
      background: #28a745;
      color: white;
      cursor: pointer;
    }
    button:hover {
      background: #1e7e34;
    }
  </style>
</head>
<body>
  <div class="box">
    <h2>Contador com WHILE</h2>
    <button onclick="contarWhile()">Iniciar Contagem</button>
    <p id="resultadoWhile"></p>
  </div>

  <script>
    function contarWhile() {
      let i = 1;
      let texto = "";
      while (i <= 10) {
        texto += i + " ";
        i++;
      }
      document.getElementById("resultadoWhile").innerText = texto;
    }
  </script>
</body>
</html>

