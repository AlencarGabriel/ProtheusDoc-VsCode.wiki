A partir da versão 0.4.0 da extensão, foi disponibilizado um recurso para visualizar as documentações de uma função, método ou classe apenas passsando o mouse pelo identificador.

![Hover de Documentação ProtheusDoc](https://user-images.githubusercontent.com/10109480/82132393-ad43d500-97b5-11ea-8b23-7fb73a9dd4db.png)

Ao passar o mouse por um identificador, a rotina irá consultar na [tabela de documentações](#Tabela-de-Documentações) se existe uma documentação ProtheusDoc para o identificador em questão.

A feature reconhece e apresenta (caso disponível) o tipo do identificador, descrição, parâmetros, retorno, histórico de alterações e a localização da definição.

> Para escolher quais informações deseja ocultar no Hover utilize a configuração `protheusDoc.marcadores_ocultos_hover`. Veja mais na Wiki de [Configurações](https://github.com/AlencarGabriel/ProtheusDoc-VsCode/wiki/Configurações).

**Obs.:** A extensão identifica a documentação mesmo se for uma chamada de `User Function`:

![Hover de Documentação ProtheusDoc](https://user-images.githubusercontent.com/10109480/74953170-15199800-53e0-11ea-9428-58b3ecfc5d00.png)

> **Importante:**
>
> Recomendamos não utilizar o caractere `@` nas descrições das documentações, pois este é um caractere especial usando para identificar atributos do ProtheusDoc. O uso de `@` pode acarretar em quebras inesperadas ao apresentar as documentações pelo Hover.

### Link da localização:

Na linha de localização, existe uma referência ao arquivo onde a documentação em questão foi declarada. Ao clicar sobre o link, o VsCode abrirá o arquivo que contém a declaração e posicionará no início da documentação.

![Link da Documentação](https://user-images.githubusercontent.com/10109480/82132408-cba9d080-97b5-11ea-9129-38aa80366f67.png)

### Assinaturas Duplicadas: 

É possível que hajam identificadores (funções, métodos ou classes) com o mesmo nome na Workspace, ou ainda que arquivos duplicados causem essa situação. 

Sendo assim, caso um mesmo identificador esteja duplicado na Workspace, será apresentado somente as ocorrências do mesmo arquivo, se não todas as ocorrências de documentação da Workspace.

![ProtheusDoc duplicado](https://user-images.githubusercontent.com/10109480/74956901-8c9df600-53e5-11ea-8d26-4d41b8d205b9.png)

### Estilo da Visualização:

Para que no início da visualização da documentação seja apresentado a demonstração da estrutura de código, é necessário que a propriedade `@type` do ProtheusDoc esteja definida no bloco de documentação do identificador.

Caso este esteja omitido ou inválido, será apresentado apenas o nome do identificador.

### Parâmetros opcionais:

A extensão suporta e trata o uso de parâmetros opcionais nas documentações. Para destacar um parâmetro como opcional, basta colocar o nome do parâmetro desejado entre colchetes: *[nome_parametro]*. Quando um parâmetro é opcional, o hover irá destacá-lo informando que é opcional.

**Obs.:** Na [documentação HTML](https://github.com/AlencarGabriel/ProtheusDoc-VsCode/wiki/Documenta%C3%A7%C3%A3o-HTML) é exibido se o parâmetro é de uso opcional ou obrigatório.

![Parâmetro opcional ProtheusDoc](https://user-images.githubusercontent.com/10109480/111355108-cdf2ea80-8665-11eb-8052-2fb20d8b7043.png)