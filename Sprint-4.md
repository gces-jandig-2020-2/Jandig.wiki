# Data

* **25/03/2021** a **08/04/2021**

# Participantes

* Ernando da Silva Braga - 160151732
* Gabriel Davi - 170010341
* Marcos Vinícius Rodrigues da Conceição - 170150747
* Paulo Vitor Coelho da Rocha - 170062465
* Welison Lucas Almeida Regis - 170024121
* ~~Cauê Mateus Oliveira - 140056068~~ (trancamento)


# Equipe

Para a criação das issues e consequentemente os pull requests foi utilizada a ferramenta SonarQube, que é uma ferramenta de análise de código estático que aponta possíveis fontes de bugs, mal cheiros de código e também vulnerabilidades de segurança.

Imagem da análise realizada:
![Análise](https://uploaddeimagens.com.br/images/003/187/204/original/2b203aa8-e92a-4889-8b97-dcf108516ca4.jpeg?1617899557)
<br/>

## Welison

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#406 - [Clean code and SOLID] Refactor and improvement of artwork pages](https://github.com/memeLab/Jandig/issues/406)  |
| **Pull Request**    | [#412 - Refactor and improve jandig artwork pages](https://github.com/memeLab/Jandig/pull/412) |   
| **O que foi feito** | Remove código não utilizado, melhora a legibilidade do código, remove estruturas duplicadas (arquivos, funções e outros), corrige validações de campos e atualiza traduções dos arquivos referentes às obras de artes.  |   
| **Problemas**       | - |  
| **Solução**         | Evitar duplicações de arquivos, funções, variáveis entre outros com base no princípio DRY (Don't Repeat Yourself); Refatoração de código em diversos pontos (recurso não utilizado, nome de variáveis e funções, reestruturação de funções etc.) para melhoria de legibilidade com base nos princípios do CLEAN CODE; Reestruturação das implementações nos arquivos de obras de arte (_artworks_) com base nos princípios do SOLID |

## Welison

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#398 - SMTP credentials not avaliable in local enviroment](https://github.com/memeLab/Jandig/issues/398)  |
| **Pull Request**    | [#405 - Fix unavailable local smtp envs](https://github.com/memeLab/Jandig/pull/405) |   
| **O que foi feito** | As variáveis locais de ambiente de envio de e-mail (SMTP) não estavam sendo carregadas pela aplicação. Assim, foi incluída todas as variáveis ​​SMTP (servidor, porta, e-mail, senha) em `.envs`, além de passar a utilizá-las na aplicação.  |   
| **Problemas**       | - |  
| **Solução**         | Criação de variáveis de ambiente de e-mail (SMTP), inclusão de variáveis de ambiente no arquivo `docker-compose.yml` e refatoração de código para trabalhar com as _envs_ |

## Welison

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#400 - Password recovery not working properly in jandig.app and dev.jandig.app](https://github.com/memeLab/Jandig/issues/400)  |
| **Pull Request**    | [Password recovery not working properly in jandig.app and dev.jandig.app](https://github.com/memeLab/Jandig/issues/400) |   
| **O que foi feito** | Como o problema é causado pela inadequação na configuração das variáveis de ambiente em produção, listei na _issue_ as possíveis causas desse problema estar ocorrendo para que alguém que tenha acesso aos ambientes possa verificar a situação |   
| **Problemas**       | - |  
| **Solução**         | Pesquisa e diagnóstico dos possíveis problemas que podem estar ocorrendo em ambiente de produção, além de validação das sugestões em ambiente local |

## Gabriel

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#410](https://github.com/memeLab/Jandig/issues/410)  |
| **Pull Request**    | [[REVIEW] Replace some magic numbers](https://github.com/memeLab/Jandig/pull/411) |   
| **O que foi feito** | Melhora na legibilidade do código dando sentido a números usados para controle de de tabs |   
| **Problemas**       | - |  
| **Solução**         | Cada número representava uma tab, então criei uma variável para guardar cada valor com o nome da tab correspondente |

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#407](https://github.com/memeLab/Jandig/issues/407)  |
| **Pull Request**    | [#407 - remove console.logs](https://github.com/memeLab/Jandig/pull/409) |   
| **O que foi feito** | Melhoria no debug da aplicação  |   
| **Problemas**       | - |  
| **Solução**         | Remoção de console.logs que eram utilizados para debugar o código |

## Paulo Vítor

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [# 396 - response used before defined](https://github.com/memeLab/Jandig/issues/396)  |
| **Pull Request**    | [# 397 - response used before defined](https://github.com/memeLab/Jandig/pull/397) |   
| **O que foi feito** | Correções no script de testes |   
| **Problemas**       | - |  
| **Solução**         | Foi trocada a ordem das linhas para evitar o uso da variável antes de defini-la |
<br/>


|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [# 399 - using http without decorators](https://github.com/memeLab/Jandig/issues/396)  |
| **Pull Request**    | [# 402 - using http without decorators](https://github.com/memeLab/Jandig/pull/397) |   
| **O que foi feito** | Adição dos decoradores nos métodos |   
| **Problemas**       | - |  
| **Solução**         | Foi adicionado um novo import nos arquivos views.py para os decoradores  (from django.views.decorators.http import require_http_methods) e também foi adicionado os decoradores em funções que usam estritamente o método GET para evitar. |
<br/>

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [# 403 - variables shadowing builtins](https://github.com/memeLab/Jandig/issues/403)  |
| **Pull Request**    | [# 404 - variables shadowing builtins](https://github.com/memeLab/Jandig/pull/404) |   
| **O que foi feito** | Renomeação de variáveis que utilizam nome de métodos embutidos do python |   
| **Problemas**       | Shadowing de uma builtin torna o código mais difícil de ler e de manter, além disso também pode ser uma fonte de bugs já que pode ser as builtins podem ser referenciadas por acaso. |  
| **Solução**         | As variáveis que possuíam esse problema foram renomeadas para que não ocorra esse efeito. |

## Gabriel Davi, Marcos Rodrigues e Welison Regis

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#376 - Create profile page](https://github.com/memeLab/Jandig/issues/376)  |   
| **Pull Request**    | [#395 - Create profile page](https://github.com/memeLab/Jandig/pull/395)|   
| **O que foi feito** | Criação de página para visualização de exibições, obras de arte, marcadores e objetos de outros usuários |   
| **Problemas**       | - |  
| **Solução**         | Para solucionar o problema, adicionou-se uma rota para visualização de informações de perfil de dado usuário ao clicar em seu nome | 