### Gerar documentação HTML

#### Documentação da Workspace:

É possível exportar para HTML a documentação ProtheusDoc de todos os fontes de uma Workspace, para isso basta executar o comando: `Ctrl + Shift + P` > `ProtheusDoc - Gerar documentação HTML - Workspace`.

#### Documentação de pasta:

É possível gerar a documentação dos fontes de uma pasta específica, para isso basta clicar com o botão direito do mouse em uma pasta da Explorer, e selecionar o comando `ProtheusDoc - Gerar documentação HTML - Pasta`:

![Gerar documentação HTML - Pasta](https://user-images.githubusercontent.com/10109480/83258754-3df2bb80-a18d-11ea-9cd5-0631c69c246b.png)

#### Documentação de arquivo (s):

É possível gerar a documentação de um arquivo específico. Para isso basta clicar com o botão direito do mouse em um arquivo da Explorer ou dentro do editor do VsCode, e selecionar o comando `ProtheusDoc - Gerar documentação HTML - Arquivo`:

![Gerar documentação HTML - Arquivo](https://user-images.githubusercontent.com/10109480/83259172-f0c31980-a18d-11ea-9de5-8db0e1765bd0.png)

Para gerar a documentação de todos os arquivos abertos, basta clicar com botão direito do mouse no editor do VsCode, no título do arquivo ou no `...` do contexto do editor do VsCode e selecionar o comando `ProtheusDoc - Gerar documentação HTML - Arquivos abertos`. Também é possível executar este comando direto da paleta de comandos: `Ctrl + Shift + P` > `ProtheusDoc - Gerar documentação HTML - Arquivos abertos`.

![Gerar documentação HTML - Arquivos abertos](https://user-images.githubusercontent.com/10109480/83259575-b148fd00-a18e-11ea-8a14-cb9a669e050b.png)

Executado um dos comandos acima a extensão irá criar uma estrutura HTML contendo a documentação ProtheusDoc de cada arquivo da Workspace ou pasta.

![Gerar ProtheusDoc HTML](https://user-images.githubusercontent.com/10109480/82132005-9307f800-97b1-11ea-9c97-b0fe392b721d.png)

Por padrão será criado uma pasta **html-out** no primeiro diretório da Workspace, mas é possível alterar a pasta e o diretório onde os arquivos serão criados. Para isso veja a Wiki de [Configurações](https://github.com/AlencarGabriel/ProtheusDoc-VsCode/wiki/Configurações).

> **Importante:** Caso a estrutura de pastas da documentação já exista, esta será sobrescrita sempre que uma nova documentação for gerada.

---

### Consultar documentação HTML

Para consultar as documentações ProtheusDoc em HTML basta executar o comando: `Ctrl + Shift + P` > `ProtheusDoc - Abrir documentação HTML`, ou caso tenha acabado de gerar a documentação, no botão "Abrir documentação" da notificação. 

Será verificado na Workspace (ou no diretório das configurações definidas) se existe a pasta com a estrutura HTML das documentações, e a documentação será aberta no navegador padrão do sistema operacional.

![Documentação HTML ProtheusDoc](https://user-images.githubusercontent.com/10109480/82132170-3c9bb900-97b3-11ea-918d-eb1eb166108c.png)

No lado esquerdo da página será exibido a árvore de diretórios e arquivos Protheus da Workspace (que contenham documentação ou não). Também é possível buscar por um identificador específico (função, classe ou método).

No lado direito da página será exibido as documentações do arquivo selecionado ou da busca efetuada.

> **Importante:** Para que seja exibido a documentação HTML, é necessário que as extensões de arquivo *.html estejam relacionadas com um navegador default.

### Core da feature:

Para geração da documentação HTML, a extensão utiliza o projeto NPM: https://github.com/robsonrosilva/protheusDoc. Sendo assim issues referente a problemas ou melhorias devem ser abertas neste repositório do GitHub, para melhor controle dos ajustes.

