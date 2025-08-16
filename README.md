# Tela-de-Login
Tela Dragon
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Login Glass com Dragão</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  /* style.css */
body {
  margin: 0;
  padding: 0;
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(135deg, #1f1c2c, #928dab);
  height: 100vh;
  overflow: hidden;
  display: flex;
  justify-content: center;
  align-items: center;
}

.login-container {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 15px;
  padding: 40px;
  backdrop-filter: blur(10px);
  box-shadow: 0 0 20px rgba(0, 0, 0, 0.3);
  text-align: center;
  animation: bounceRotate 1s ease-in-out;
}

.login-container h2 {
  color: #fff;
  margin-bottom: 20px;
}

form input {
  display: block;
  width: 100%;
  margin: 10px 0;
  padding: 12px;
  border: none;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.2);
  color: #fff;
  font-size: 16px;
  transition: transform 0.5s ease;
}

form input::placeholder {
  color: #ddd;
}

form button {
  margin-top: 20px;
  padding: 12px 20px;
  border: none;
  border-radius: 8px;
  background-color: #6a11cb;
  color: white;
  font-size: 16px;
  cursor: pointer;
  transition: background 0.3s ease;
}

form button:hover {
  background-color: #2575fc;
}

/* Animação de salto e rotação */
@keyframes bounceRotate {
  0% {
    transform: scale(0.8) rotate(0deg);
    opacity: 0;
  }
  50% {
    transform: scale(1.2) rotate(180deg);
    opacity: 1;
  }
  100% {
    transform: scale(1) rotate(360deg);
  }
}

/* Dragão animado */
.dragon {
  position: absolute;
  top: 20%;
  left: -200px;
  width: 150px;
  height: 150px;
  background-image: url('https://i.imgur.com/3ZQ3Z2Q.png'); /* imagem de dragão */
  background-size: contain;
  background-repeat: no-repeat;
  animation: flyDragon 8s linear infinite;
}

@keyframes flyDragon {
  0% {
    transform: translateX(0) translateY(0) scale(1);
  }
  50% {
    transform: translateX(100vw) translateY(-50px) scale(1.2);
  }
  100% {
    transform: translateX(0) translateY(0) scale(1);
  }
}
  <div class="dragon"></div>
  <div class="login-container">
    <h2>Bem-vindo</h2>
    <form>
      <input type="text" placeholder="Usuário" class="animated-input" />
      <input type="password" placeholder="Senha" class="animated-input" />
      <button type="submit">Entrar</button>
    </form>
  </div>

  <script src="script.js"></script>
  // script.js
document.querySelectorAll('.animated-input').forEach(input => {
  input.addEventListener('focus', () => {
    input.style.transform = 'scale(1.1) rotate(360deg)';
  });
  input.addEventListener('blur', () => {
    input.style.transform = 'scale(1) rotate(0deg)';
  });
});
</body>
</html>
