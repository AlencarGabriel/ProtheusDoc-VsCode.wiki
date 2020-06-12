Como o ProtheusDoc possui uma [convenção documentada](https://tdn.totvs.com/display/tec/ProtheusDOC), é importante que ele seja utilizado com um padrão, para que assim possa ser usufruído todos os recursos disponíveis como:
 - [Comandos & recursos](https://github.com/AlencarGabriel/ProtheusDoc-VsCode/wiki/Comandos)
 - [Documentação HTML](https://github.com/AlencarGabriel/ProtheusDoc-VsCode/wiki/Documenta%C3%A7%C3%A3o-HTML)
 - [Hover de documentações](https://github.com/AlencarGabriel/ProtheusDoc-VsCode/wiki/Hover-de-documenta%C3%A7%C3%B5es)
 - [Tabela de documentações](https://github.com/AlencarGabriel/ProtheusDoc-VsCode/wiki/Tabela-de-documenta%C3%A7%C3%B5es)
 - Entre outros...

Assim todos poderão aproveitar as features implementadas e as que ainda estão por vir, sem que a extensão precise se preocupar em como cada usuário está utilizando o ProtheusDoc.

Para auxiliar o desenvolvedor a utilizar o ProtheusDoc segundo a convenção da TOTVS, foi implementadao na extensão um diagnóstico  (validador) de sintaxe e valores não informados ou inválidos.

![Exemplo Validação ProtheusDoc](https://user-images.githubusercontent.com/10109480/84502058-0821fc80-ac8e-11ea-8332-011ca70f772c.png)

Estão implementados os seguintes diagnósticos:

Atributo | Mensagem | Causa | Alternativas |
:-------|:-------:|:-----:|:------------:|
Header | Descrição ou identificador da documentação não informado | A sintaxe do cabeçalho pode estar inválida, ou nao foi informado a descrição da documentação | Ajustar a sintaxe ou informar uma descrição válida
`@type` | Tipo do identificador não informado. Deve ser function, class ou method | O atributo `@type` é obrigatório, e deve ser informado somente os tipos válidos | Utilizar um dos seguintes tipos: `function`, `class` ou `method`. Ou o snippet `@type`, que irá sugerir os tipos válidos
`@type` | Tipo do identificador inválido. Deve ser function, class ou method | O atributo `@type` deve ser informado somente com os tipos válidos | Utilizar um dos seguintes tipos: `function`, `class` ou `method`. Ou o snippet `@type`, que irá sugerir os tipos válidos

> **Importante:** Os valores default adicionados pelos assistentes da extensão também são validados ex.: `param_type`, `return_description`, etc.

> **Importante:** Os diagnósticos do ProtheusDoc não impedem que um fonte seja compilado.