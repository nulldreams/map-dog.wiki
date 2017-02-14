# Subscribers
 - POST /subscribe/:id
    - Essa rota adiciona os dados do **Usuário logado** como um **Assinante** do conteúdo de um usuário, esse usuário no caso será o do no do parâmetro "id".

 - POST /unsubscribe/:id
    - Essa rota remove o usuário do modo **Assinante**.

# Perfis
 - GET /profiles
    - O retorno será um json com todos os usuários cadastrados no banco.

 - GET /profile/:id
    - O retorno será um json com o usuário que foi consultado pelo ID

# Alteração de dados
 - PUT /me/change
    - Nessa rota o usuário vai poder alterar os dados do perfil dele, como Nome, imagem, etc...