# Histórias de Usuário — Etapa 1

## HU01 — Cadastro de usuário

**Como** visitante do aplicativo,  
**quero** criar uma conta informando meu nome, e-mail e senha,  
**para** ter acesso às funcionalidades do aplicativo.

**Critérios de aceitação:**
- O sistema deve permitir informar nome, e-mail e senha.
- Todos os campos obrigatórios devem ser preenchidos.
- O e-mail deve possuir um formato válido.
- A senha deve possuir no mínimo 6 caracteres.
- Após o cadastro bem-sucedido, o sistema deve informar que a conta foi criada.

## HU02 — Validação dos dados do cadastro

**Como** visitante do aplicativo,  
**quero** receber mensagens de erro quando informar dados inválidos,  
**para** corrigir as informações e concluir meu cadastro.

**Critérios de aceitação:**
- O sistema deve impedir o cadastro com campos obrigatórios vazios.
- O sistema deve informar quando o e-mail for inválido.
- O sistema deve informar quando a senha não atender aos requisitos mínimos.
- O sistema deve verificar se a confirmação da senha corresponde à senha informada.
- O sistema deve informar quando o e-mail já estiver cadastrado.

## HU03 — Login de usuário

**Como** usuário cadastrado,  
**quero** entrar no aplicativo utilizando meu e-mail e senha,  
**para** acessar minha conta.

**Critérios de aceitação:**
- O sistema deve disponibilizar campos para e-mail e senha.
- O usuário deve informar credenciais válidas.
- A autenticação deve ser realizada utilizando o Firebase Authentication.
- Após o login bem-sucedido, o usuário deve ser direcionado à página inicial.

## HU04 — Validação do login

**Como** usuário do aplicativo,  
**quero** receber uma mensagem quando informar credenciais incorretas,  
**para** saber que não foi possível acessar minha conta e corrigir os dados.

**Critérios de aceitação:**
- O sistema deve impedir o acesso quando os campos obrigatórios estiverem vazios.
- O sistema deve validar o formato do e-mail.
- O sistema deve informar quando o e-mail ou a senha estiverem incorretos.
- O sistema não deve permitir o acesso sem autenticação válida.

## HU05 — Visualização dos dados do usuário

**Como** usuário autenticado,  
**quero** visualizar meu nome e e-mail na página inicial,  
**para** confirmar que estou acessando minha própria conta.

**Critérios de aceitação:**
- O sistema deve apresentar uma mensagem de boas-vindas.
- O sistema deve exibir o nome cadastrado.
- O sistema deve exibir o e-mail da conta autenticada.

## HU06 — Logout (sair da conta)

**Como** usuário autenticado,  
**quero** sair da minha conta por meio de um botão,  
**para** encerrar minha sessão.

**Critérios de aceitação:**
- A página inicial deve apresentar um botão para sair.
- Ao clicar no botão, o sistema deve encerrar a autenticação utilizando o Firebase Authentication.
- Após sair, o usuário deve retornar à tela de login.

## Tecnologias utilizadas

- Flutter: desenvolvimento da interface e funcionalidades.
- Dart: linguagem de programação.
- Firebase Authentication: cadastro e autenticação dos usuários.
- Android Studio: ambiente de desenvolvimento.

## Objetivo da Etapa 1

Desenvolver um aplicativo mobile com funcionalidades de cadastro e login de usuários, utilizando Flutter e Firebase Authentication. O sistema permite criar contas, validar informações, autenticar usuários, apresentar seus dados e encerrar a sessão.
