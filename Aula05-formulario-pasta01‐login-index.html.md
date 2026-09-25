<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tela de login</title>
</head>
<body>
     <h1 align="center"> Programa  Aqui</h1>
     <img src="/ex05/img/logo.png"
       alt="logo" 
       width="10%" 
        align="right">
    <form align="center" >
        
        <label for="email"> E-mail:*</label>
        <input 
           type="email"  
           name="email" 
           id="Email" 
           required
           placeholder="Digite seu E-mail"
        />
        <br/>
        <label for="senha"> senha:*</label>
        <input
            type="password"
            name="senha"
            id="Senha"
            required
            minlength="1"
            maxlength="10"
            placeholder="Digite sua senha"
        /> 
        <br/>
        <button align="center" type="submit">Entrar</button>
        <br/>
        <a href="cadastro.html">Não tenho conta</a>
    </form>

</body>
</html>