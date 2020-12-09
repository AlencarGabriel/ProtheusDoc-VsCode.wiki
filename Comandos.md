### Snippets:

Em qualquer trecho de um código AdvPL (futuramente também 4gl), é possível chamar o Snippet `Add ProtheusDoc Block`, basta utilizar o auto complete (`Ctrl + Space`) e começar a digitar o comando `Add ProtheusDoc Block`.

![Snippet ProtheusDoc VsCode](https://user-images.githubusercontent.com/10109480/73039691-d078fc00-3e35-11ea-82ca-cbc63dedbddc.png)

> **Obs.:** Até a versão 0.6.1 o uso desta extensão fazia com que o IntelliSense do VsCode não apresentasse mais as palavras do documento aberto. Agora a extensão irá apresentar além dos Snnipets, as palavras existentes no documento aberto.

### Command Pallet:

Com o cursor posicionado na assinatura da Função, Método ou Classe ou acima desta, é possível executar o comando: `Ctrl + Shift + P` > `ProtheusDoc - Adicionar bloco de Documentação`.

![ProtheusDoc Command VsCode](https://user-images.githubusercontent.com/10109480/73039567-5c3e5880-3e35-11ea-9a77-ca93ea5129d1.png)

### Atalho:

Foi implementado para o comando `ProtheusDoc - Adicionar bloco de Documentação` o atalho `Shift + Alt + D`.

--- 

### Importante:

- A extensão irá interpretar a sintaxe da assinatura, e montará um bloco de documentação ProtheusDoc acima da assinatura da Função, Método ou Classe.

- É necessário que o cursor de escrita esteja posicionado em até 2 (duas) linhas antes do início da assinatura da Função, Método ou Classe para que a Extensão crie a documentação automaticamente.