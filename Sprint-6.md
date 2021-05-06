# Data

* **22/04/2021** a **06/05/2021**

# Participantes

* Gabriel Davi - 170010341
* Marcos Vinícius Rodrigues da Conceição - 170150747
* Welison Lucas Almeida Regis - 170024121
* Paulo Vitor Coelho da Rocha - 170062465
* Ernando da Silva Braga - 160151732

# Equipe 

## Gabriel Davi e Marcos Vinícius
|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#418 - limit input for generator page](https://github.com/memeLab/Jandig/issues/418)  |   
| **Pull Request**    | [#419 - Limit input for generator page](https://github.com/memeLab/Jandig/pull/419)  |   
| **O que foi feito** | limitação do input para aceitar somente imagens e adição de cursor para botões  |   
| **Problemas**       | Nenhum.  |  
| **Solução**         | no input, incluímos o atributo accept="image/* e nos botões, colocamos uma classe "button" que possui a estilização de cursor: pointer | 

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#420 - image preview](https://github.com/memeLab/Jandig/issues/420)  |   
| **Pull Request**    | [#421 - Image preview on file upload](https://github.com/memeLab/Jandig/pull/421)  |   
| **O que foi feito** | tratamos o preview para mostrar somente uma imagem por vez e adicionamos um botão para excluir  |   
| **Problemas**       | Nenhum.  |  
| **Solução**         | checar se já tem preview na tela, se sim excluir e adicionar um novo. Inclusão de um icone de apagar para o preview | 

## Welison Almeida e Paulo Vítor
|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#416 - Vulnerability problem in password recovery](https://github.com/memeLab/Jandig/issues/416)  |   
| **Pull Request**    | [#417 - Fix hash vulnerability when generating password recovery](https://github.com/memeLab/Jandig/pull/417)  |   
| **O que foi feito** | Foi adicionado um novo atributo aleatório gerado pela biblioteca secrets do python na hora de criar a hash e foi trocado a função hash MD5 por SHA256 em busca de maior segurança  |   
| **Problemas**       | Nenhum.  |  
| **Solução**         | Trocar MD5 por SHA256 e adicionar atributo aleatório a hash de entrada | 

