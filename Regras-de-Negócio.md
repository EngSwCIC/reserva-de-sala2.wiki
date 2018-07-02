# 1.Introdução
O sistema permite cadastrar salas para facilitar o trabalho dos profissionais da UnB. Para reservar uma sala o usuário precisa estar cadastrado e logar-se na sua conta. A sala precisa estar disponível no horário selecionado pelo usuário.

# 2. Usuários

## 2.1 Cadastro
Para cadastrar-se o usuário deve inserir seus dados: nome, email e senha. O sistema checará a validade dos dados, bem como a unicidade do usuário e, caso tudo esteja correto, incluirá o usuário no banco de dados.

## 2.2 Login
Para logar-se o usuário deve primeiro fornecer um nome e uma senha. O sistema checará se o nome e a senha são válidos e correspondem a algum usuário já cadastrado do sistema e redirecionará o usuário para a tela inicial da reserva de salas.

# 3. Salas

## 3.1 Salas
Na página inicial o usuário pode visualizar as informações de todas as salas cadastradas, bem como as diversas opções fornecidas pelo sistema.

## 3.2 Reserva
Para fazer a reserva de uma sala, o usuário vai acessar a opção "Nova Reserva" e inserir os dados para a reserva: matéria, turma, sala, data e horário. O sistema vai verificar a validade da requisição e fazer o cadastro da reserva no banco de dados.

## 3.3 Visualizar Reservas do Usuário
Na barra superior o usuário logado pode selecionar a opção "Visualizar Reservas", com isso ele será redirecionado a uma página contendo todas as reservas feitas por ele e poderá cancelar uma reserva.

## 3.4 Visualizar Reservas de uma Sala
Na lista de salas há a opção "Visualizar", que redireciona o usuário a uma página contendo todas as reservas feitas de uma determinada sala, bem como seus dados.

# 4 Diagrama de Casos de Uso UML

![](https://user-images.githubusercontent.com/18147301/42183098-e7f13f04-7e16-11e8-8b11-09f027566a2a.png)
