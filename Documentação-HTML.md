### Gerar documentação HTML

É possível exportar para HTML a documentação ProtheusDoc de todos os fontes de uma Workspace, para isso basta executar o comando: `Ctrl + Shift + P` > `ProtheusDoc - Gerar documentação HTML`.

Executado o comando a extensão irá criar uma estrutura HTML contendo a documentação ProtheusDoc de cada arquivo da Workspace.

![Gerar ProtheusDoc HTML](https://user-images.githubusercontent.com/10109480/82132005-9307f800-97b1-11ea-9c97-b0fe392b721d.png)

Por padrão será criado uma pasta **html-out** no primeiro diretório da Workspace, mas é possível alterar a pasta e o diretório onde os arquivos serão criados. Para isso veja a Wiki de [Configurações](https://github.com/AlencarGabriel/ProtheusDoc-VsCode/wiki/Configurações).

### Consultar documentação HTML

Para consultar as documentações ProtheusDoc em HTML basta executar o comando: `Ctrl + Shift + P` > `ProtheusDoc - Abrir documentação HTML`, ou caso tenha acabado de gerar a documentação, no botão "Abrir documentação" da notificação. 

Será verificado na Workspace (ou no diretório das configurações definidas) se existe a pasta com a estrutura HTML das documentações, e a documentação será aberta no navegador padrão do sistema operacional.

![Documentação HTML ProtheusDoc](https://user-images.githubusercontent.com/10109480/82132170-3c9bb900-97b3-11ea-918d-eb1eb166108c.png)

No lado esquerdo da página será exibido a árvore de diretórios e arquivos Protheus da Workspace (que contenham documentação ou não). Também é possível buscar por um identificador específico (função, classe ou método).

No lado direito da página será exibido as documentações do arquivo selecionado ou da busca efetuada.

> **Importante:** Para que seja exibido a documentação HTML, é necessário que as extensões de arquivo *.html estejam relacionadas com um navegador default.

### Core da feature:

Para geração da documentação HTML, a extensão utiliza o projeto NPM: https://github.com/robsonrosilva/protheusDoc. Sendo assim issues referente a problemas ou melhorias devem ser abertas neste repositório do GitHub, para melhor controle dos ajustes.

