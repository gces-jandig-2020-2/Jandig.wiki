# Data

* **18/02/2021** a **25/02/2021**

# Participantes

* Gabriel Davi - 170010341
* Marcos Vinícius Rodrigues da Conceição - 170150747
* Welison Lucas Almeida Regis - 170024121
* Cauê Mateus Oliveira - 140056068
* Paulo Vitor Coelho da Rocha - 170062465
* Ernando da Silva Braga - 160151732

# Equipe 

## Welison e Paulo Vitor

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#374- Move SMTP credentials to external environment variable](https://github.com/memeLab/Jandig/issues/374)  |   
| **Pull Request**    | [#382- Move SMTP credentials to external environment variable](https://github.com/memeLab/Jandig/pull/382)  |   
| **O que foi feito** | O PR está em revisão. A dupla moveu algumas credenciais explícitas em código para variáveis de ambiente  |   
| **Problemas**       | Nenhum.  |  
| **Solução**         | Transferência das variáveis de ambiente para os arquivos de .dev_deploy, .prod_deploy, .staging_deploy | 

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#379- Night mode on Firefox mobile](https://github.com/memeLab/Jandig/issues/379)  |   
| **Pull Request**    | - |   
| **O que foi feito** | Houve uma conversa no github com um dos responsáveis pelo projeto com relação a replicação do problema, todavia não foi possível reproduzi-lo.  |   
| **Problemas**       | Não foi possível reproduzir o problema, conforme pode-se observar na conversa da issue. O problema aparenta estar relacionado ao modo escuro do próprio aparelho celular (não do browser)  |  
| **Solução**         | - | 

## Marcos e Ernando

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#378- Invalid exhibit's url error text not included in translation](https://github.com/memeLab/Jandig/issues/378)  |   
| **Pull Request**    | [#381- 378-Exhibit url error translation](https://github.com/memeLab/Jandig/pull/381) |   
| **O que foi feito** | Correção na exibição da mensagem de erro quando o usuário insere caracteres especiais |   
| **Problemas**       | Houve uma dificuldade de traduzir o conteúdo utilizando o arquivo de tradução do jango  |  
| **Solução**         | Para resolução do problema, a implementação da lógica da tradução da mensagem de erro foi feita diretamente no arquivo js  | 

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#367- Creating exhibit with repeated name crashes the frontend](https://github.com/memeLab/Jandig/issues/367)  |   
| **Pull Request**    | [#381 - Fix frontend error message for duplicated exhibit name and slugs](https://github.com/memeLab/Jandig/pull/381) |   
| **O que foi feito** |O Pr atualmente se encontra em review. Foi adicionado uma validação para que seja criados nomes únicos e uma validação para nomes de exibições que já estão em uso dentro da aplicação |   
| **Problemas**       | -  |  
| **Solução**         | Foi adicionado uma validação para que mostre erro caso o nome escolhido para exibição já tenha sido usado, tradução da mensagem para o PT-BR  | 
 

## Gabriel e Cauê

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#368 - Index Error after user inserts scale value with a comma](https://github.com/memeLab/Jandig/issues/368)  |   
| **Pull Request**    | [#384 - Index Error after user inserts scale value with a comma](https://github.com/memeLab/Jandig/pull/384) |   
| **O que foi feito** | Tratativa do valor de entrada para o campo "escala" no momento da criação de um objeto. |   
| **Problemas**       | Inicialmente entender o fluxo de criação do objeto. dentro do código para entender qual seria a melhor solução. |  
| **Solução**         | Dentro das views que criam e editam um objeto, antes de salvar o item foi adicionado uma função "replace" que substitui qualquer vírgula presente por ponto. |

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           |[#380 - edit button over delete button](https://github.com/memeLab/Jandig/issues/380) |   
| **Pull Request**    | - |   
| **O que foi feito** | Houve uma conversa com um dos responsáveis do projeto, aparentemente o erro já havia sido resolvido e está na branch devel |   
| **Problemas**       | Não foi possível trabalhar na issu, pois o problema aparenta já resolvido na branch devel do projeto, porém está presente em produção. Sendo assim, provavelmente será implantado futuramente. |  
| **Solução**         | -  |
