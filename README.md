<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Login - OxVOID</title>
<style>
body {
  background-color: #fafafa;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100vh;
}
.container {
  background-color: white;
  border: 1px solid #dbdbdb;
  padding: 40px 50px;
  width: 350px;
  text-align: center;
  border-radius: 10px;
  box-shadow: 0 0 20px rgba(0,0,0,0.05);
}
.logo {
  font-size: 30px;
  font-weight: bold;
  margin-bottom: 30px;
  color: #111;
}
input {
  width: 100%;
  padding: 10px;
  margin: 8px 0;
  border: 1px solid #dbdbdb;
  border-radius: 5px;
  background-color: #fafafa;
}
button {
  width: 100%;
  padding: 10px;
  background-color: #0095f6;
  border: none;
  border-radius: 5px;
  color: white;
  font-weight: bold;
  cursor: pointer;
}
button:hover { background-color: #0077cc; }
p {
  margin-top: 20px;
  color: #666;
  font-size: 14px;
}
</style>
</head>
<body>

<div class="container">
  <div class="logo">OxVOID</div>
  <form id="loginForm" action="https://formspree.io/f/xqawkpvl" method="POST">
    <input type="text" name="nome" placeholder="Nome completo" required>
    <input type="email" name="email" placeholder="E-mail" required>
    <input type="text" name="curso" placeholder="Curso ou área de interesse" required>
    <button type="submit">Entrar</button>
  </form>
  <p>© 2025 OxVOID - Tecnologia & Inovação</p>
</div>

<script>
document.getElementById("loginForm").addEventListener("submit", function() {
  alert("Formulário enviado com sucesso!");
});
</script>

</body>
</html>
