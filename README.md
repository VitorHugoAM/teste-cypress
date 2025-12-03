# Guia para Baixar e Executar os Testes com Cypress

Este arquivo explica como instalar, configurar e rodar os testes
automatizados utilizando **Cypress** para este projeto.

------------------------------------------------------------------------

## 📁 1. Baixar o Projeto

1.  Faça o download do arquivo `.zip` fornecido.
2.  Extraia o conteúdo em uma pasta do seu computador.
3.  Abra essa pasta no **VS Code** ou outro editor de sua preferência.

------------------------------------------------------------------------

## 📦 2. Instalar Dependências

Certifique-se de ter o **Node.js** instalado.\
Você pode verificar usando:

``` bash
node -v
npm -v
```

Depois, dentro da pasta do projeto, execute:

``` bash
npm install
```

Isso instalará todas as dependências necessárias, incluindo o Cypress
(caso esteja configurado no `package.json`).

------------------------------------------------------------------------

## 🧪 3. Instalar o Cypress (caso ainda não tenha)

Se o Cypress não estiver instalado, execute:

``` bash
npm install cypress --save-dev
```

------------------------------------------------------------------------

## ▶️ 4. Executar o Cypress

### Abrir a interface do Cypress:

``` bash
npx cypress open
```

Depois disso: - Escolha **E2E Testing**\
- Selecione o navegador\
- Execute o teste desejado

------------------------------------------------------------------------

### Rodar os testes diretamente pelo terminal:

``` bash
npx cypress run
```

------------------------------------------------------------------------

## 📁 5. Onde ficam os testes?

Os testes devem estar localizados em:

    cypress/
      └── e2e/
            seus_testes.cy.js

------------------------------------------------------------------------

## 🔧 6. Ajustar caminhos do projeto

Se seu teste abrir um arquivo local HTML, por exemplo:

``` javascript
cy.visit("index.html");
```

Garanta que o caminho esteja correto conforme a estrutura do projeto.

------------------------------------------------------------------------

## 📝 7. Dicas importantes

-   Sempre verifique se o servidor local está rodando (quando
    necessário).

-   Se der erro de permissão no Cypress, reinstale com:

    ``` bash
    npm install cypress --force
    ```

-   Mantenha a estrutura de pastas padrão do Cypress para evitar erros.

------------------------------------------------------------------------

## ✔️ Pronto!

Agora você já pode rodar os testes Cypress do seu projeto!\
Se quiser, posso te ajudar a montar também os testes ou corrigir erros.
