# Finanças App - Controle Financeiro Pessoal

Finanças App é um aplicativo de controle de finanças pessoais desenvolvido em React Native. Este projeto foi criado como parte do curso **["Curso React Native - Criando apps nativos com Android e iOS"](https://www.udemy.com/course/crusoreactnative/?couponCode=MT250923G3)** na Udemy, ministrado por Matheus Fraga.

O aplicativo permite que os usuários cadastrem suas receitas e despesas diárias, visualizem o saldo e filtrem as movimentações por data, tudo conectado a um back-end para persistência dos dados.

## ✨ Funcionalidades

* **Autenticação de Usuário:** Sistema completo de Login e Cadastro de novos usuários.
* **Registro de Movimentações:** Tela para adicionar novas receitas ou despesas com descrição e valor.
* **Dashboard Principal:** Visualização do saldo atual, total de receitas e despesas do dia selecionado.
* **Histórico de Movimentações:** Listagem de todas as transações do dia, com a possibilidade de excluir um registro.
* **Filtro por Data:** Um calendário modal permite que o usuário selecione um dia específico para visualizar as finanças daquela data.
* **Navegação Protegida:** O app conta com rotas de autenticação e rotas privadas, acessíveis apenas após o login.

## 🛠️ Tecnologias Utilizadas

### Front-End

* **React Native:** Estrutura principal para o desenvolvimento do aplicativo.
* **Expo:** Ferramentas e serviços para facilitar o desenvolvimento e a compilação.
* **Styled Components:** Para a estilização dos componentes.
* **React Navigation:** Para o gerenciamento da navegação e das rotas do app.
* **Axios:** Para realizar as requisições HTTP para o back-end.
* **Date-fns:** Para a formatação de datas.
* **React Native Calendars:** Para o componente de calendário.

### Back-End e Ferramentas

* O **Back-End** utilizado neste projeto foi disponibilizado pronto pelo curso.
* **Insomnia:** Ferramenta utilizada para testar os endpoints da API.
* **Beekeeper Studio:** Utilizado para visualizar e gerenciar o banco de dados.

## 🚀 Como Executar o Projeto

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/JoaoTrindade1404/financasApp.git](https://github.com/JoaoTrindade1404/financasApp.git)
    ```

2.  **Navegue até a pasta do projeto:**
    ```bash
    cd financasApp
    ```

3.  **Instale as dependências:**
    ```bash
    npm install --legacy-peer-deps
    ```

4.  **Configure a URL da API:**
    * Abra o arquivo `src/services/api.js`.
    * Altere o `baseURL` para o endereço IP da máquina onde seu back-end está rodando.
    ```javascript
    const api = axios.create({
      baseURL: 'http://SEU_IP_LOCAL:3333',
    });
    ```

5.  **Inicie o projeto:**
    ```bash
    npx expo start
    ```

## 🙏 Agradecimentos

* Agradeço ao instrutor **Matheus Fraga** ([devfraga](https://github.com/devfraga)) pelo excelente curso na **Udemy**, que forneceu a base e o conhecimento necessários para a construção deste aplicativo.
