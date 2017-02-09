# Email para recuperar senha
 - POST /mail-pass-recovery/
  - Parâmetro **email** no body **x-www-form-urlencoded**.
  - Essa rota tem como função enviar um e-mail para o usuário com a nova senha. OBS: A senha será regerada.

```
{
  "status": 200,
  "message": "O e-mail foi enviado para <email>, veja sua caixa de entrada :)"
}
```

***

# Email para alterar senha
 - POST /mail-pass-change/:email
  - Parâmetro **email** no body **x-www-form-urlencoded**.
  - Essa rota tem como função enviar um e-mail para o usuário com um link para ele alterar a senha. Assim que ele gerar esse link de alteração, o server gera para a conta dele um **token** de alteração de senha, quando ele acessar o link e alterar sua senha, o servidor remove esse token. Ou seja ele só vai conseguir alterar a senha se ele executar a rota POST /mail-pass-change/:email.

```
{
  "status": 200,
  "message": "O e-mail foi enviado para <email>, veja sua caixa de entrada :)"
}
```

***

# Alterar senha
 - POST /pass-change/:token
  - Com o **token** do usuário que vai alterar a senha, fazemos um post com os parâmetros:
   - senha_nova
   - senha_atual
    - Ambas dentro do Body **x-www-form-urlencoded**.

 - Respostas
  - Sucesso
   ```
   { status: 200, message: 'Senha alterada com sucesso!' }
   ```
  - Falha **Senha incorreta**
   ```
   { status: 400, message: 'Senha atual incorreta.' }
   ```
  - Falha **Conta não possui token de alteração**
   ```
   { status: 400, message: 'A alteração de senha não foi solicitada para esta conta.' }
   ```