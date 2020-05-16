A partir da versão 0.4.0 da extensão, foi disponibilizado um recurso para visualizar as documentações de uma função, método ou classe apenas passsando o mouse pelo identificador.

![Hover de Documentação ProtheusDoc](https://user-images.githubusercontent.com/10109480/82131622-6c47c280-97ad-11ea-9c38-d918f2051311.png)

Ao passar o mouse por um identificador, a rotina irá consultar na [tabela de documentações](#Tabela-de-Documentações) se existe uma documentação ProtheusDoc para o identificador em questão.

A feature reconhece e apresenta (caso disponível) o tipo do identificador, descrição, parâmetros, retorno, histórico de alterações e a localização da definição.

> Para escolher quais informações deseja ocultar no Hover, acesse a Wiki de [Configurações](https://github.com/AlencarGabriel/ProtheusDoc-VsCode/wiki/Configurações).

**Obs.:** A extensão identifica a documentação mesmo se for uma chamada de `User Function`:

![Hover de Documentação ProtheusDoc](https://user-images.githubusercontent.com/10109480/74953170-15199800-53e0-11ea-9428-58b3ecfc5d00.png)

### Link da localização:

Na linha de localização, existe uma referência ao arquivo onde a documentação em questão foi declarada. Ao clicar sobre o link, o VsCode abrirá o arquivo que contém a declaração e posicionará no início da documentação.

![Link da Documentação](https://user-images.githubusercontent.com/10109480/82131685-3b1bc200-97ae-11ea-92fe-c669a17d2eb4.png)

### Assinaturas Duplicadas: 

É possível que hajam identificadores (funções, métodos ou classes) com o mesmo nome na Workspace, ou ainda que arquivos duplicados causem essa situação. 

Sendo assim, caso um mesmo identificador esteja duplicado na Workspace, será apresentado somente as ocorrências do mesmo arquivo, se não todas as ocorrências de documentação da Workspace.

![ProtheusDoc duplicado](https://user-images.githubusercontent.com/10109480/74956901-8c9df600-53e5-11ea-8d26-4d41b8d205b9.png)

### Estilo da Visualização:

Para que no início da visualização da documentação seja apresentado a demonstração da estrutura de código, é necessário que a propriedade `@type` do ProtheusDoc esteja definida no bloco de documentação do identificador.

Caso este esteja omitido ou inválido, será apresentado apenas o nome do identificador.