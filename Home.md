Wiki do Projeto — Sistema de Gerenciamento de Produtos
1. Introdução

Este projeto tem como objetivo desenvolver um sistema de gerenciamento de produtos executado pelo terminal. O sistema permitirá que o usuário adicione, visualize e remova produtos, além de finalizar o programa quando desejar.

2. Objetivo

Desenvolver uma aplicação simples e intuitiva que possibilite o gerenciamento de produtos por meio de comandos e opções apresentados no terminal.

3. Requisitos Funcionais

Os requisitos funcionais descrevem as funcionalidades que o sistema deverá oferecer ao usuário.

RF01 — Adicionar produtos

Descrição: O sistema deve permitir que o usuário adicione produtos por meio do terminal.

Funcionamento esperado:

O sistema deve solicitar os dados necessários para cadastrar um produto.
O usuário deve informar os dados solicitados.
O sistema deve cadastrar o produto e exibir uma mensagem de confirmação.

Critério de aceitação: Ao informar os dados válidos de um produto, o usuário deve conseguir cadastrá-lo e receber uma confirmação no terminal.

RF02 — Visualizar produtos

Descrição: O sistema deve permitir que o usuário visualize os produtos cadastrados por meio do terminal.

Funcionamento esperado:

O usuário deve conseguir solicitar a listagem dos produtos cadastrados.
O sistema deve exibir os produtos de forma organizada.
Caso não existam produtos cadastrados, o sistema deve informar que a lista está vazia.

Critério de aceitação: Ao solicitar a visualização, o sistema deve apresentar os produtos cadastrados ou informar que não existem produtos disponíveis.

RF03 — Remover produtos

Descrição: O sistema deve permitir que o usuário remova um produto cadastrado por meio do terminal.

Funcionamento esperado:

O sistema deve permitir que o usuário identifique o produto que deseja remover.
O usuário deve selecionar o produto que será removido.
O sistema deve remover somente o produto selecionado.
O sistema deve informar se a remoção foi realizada com sucesso ou se o produto não foi encontrado.

Critério de aceitação: Ao selecionar um produto existente, o sistema deve removê-lo e exibir uma mensagem de confirmação no terminal.

RF04 — Finalizar o programa

Descrição: O sistema deve permitir que o usuário finalize a execução do programa por meio do terminal.

Funcionamento esperado:

O sistema deve apresentar uma opção para encerrar o programa.
O usuário deve conseguir selecionar essa opção pelo terminal.
O sistema deve encerrar sua execução após a solicitação.
O sistema deve exibir uma mensagem informando que o programa foi finalizado.

Critério de aceitação: Ao selecionar a opção de encerramento, o programa deve terminar sua execução de maneira correta, sem continuar exibindo o menu de opções.

4. Resumo dos Requisitos Funcionais
Identificação	Requisito	Funcionalidade
RF01	Adicionar produtos	Cadastrar novos produtos pelo terminal.
RF02	Visualizar produtos	Exibir os produtos cadastrados.
RF03	Remover produtos	Excluir um produto selecionado.
RF04	Finalizar o programa	Encerrar a execução do sistema.