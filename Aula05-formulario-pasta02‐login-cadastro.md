<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Faça seu cadastro</title>
</head>
<body>
    <h1 align="center">Faça seu cadastro</h1>
    <form  align="center">

        <label for="nome">Nome:</label>
        <input
            type="text"
            name="nome"
            id="Nome"
            placeholder=" digite seu nome"
        />
        <br/>

        <label for="email">E-mail:*</label>
        <input
           type="email"
           name="email"
           id="Email"
           required
           placeholder="Digite seu E-mail"
        />
        <br/>

        <label for="senha">Senha:*</label>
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

        <label for="confirmarSenha">Confirmar senha:*</label>
        <input
            type="password"
            name="confirmarSenha"
            id="ConfirmarSenha"
            required
            minlength="1"
            maxlength="10"
            placeholder="Confirme sua senha"
        />
        <br/>   

        <label for="cpf">CPF:*</label>
        <input
            type="text"
            name="cpf"
            id="Cpf"
            required
            placeholder="Digite seu CPF"
        />
        <br/>

        <button align="center" type="submit">Cadastrar</button>

    </form>


</body>
</html>