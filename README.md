# Zelos

<table>
  <tr>
    <td align="center">
      <img width="600" alt="Login" src="https://github.com/user-attachments/assets/635ce06b-0685-4b86-a15d-dcca52e683c7" /><br>
      Login e Acesso
    </td>
    <td align="center">
      <img width="600" alt="Chamados" src="https://github.com/user-attachments/assets/809576f0-96bf-494b-b11c-31f8f87b36ec" /><br>
      Página de Usuario
    </td>
  </tr>

  <tr>
    <td align="center">
      <img width="600" alt="Chat" src="https://github.com/user-attachments/assets/d8bdd83a-79ac-47a2-b0c6-73ae055081af" /><br>
      Página de Técnico
    </td>
    <td align="center">
      <img width="600" alt="Relatórios" src="https://github.com/user-attachments/assets/b6dc9308-cb2c-4821-a20e-9715c66093ae" /><br>
      Página do Admin
    </td>
  </tr>
</table>


## Sistema de Chamados - Escola SENAI Armando de Arruda Pereira

Este é um projeto de **sistema de chamados** para a **Escola SENAI Armando de Arruda Pereira**, desenvolvido para gerenciar solicitações de manutenção, apoio técnico e outros serviços para itens identificados pelo número de patrimônio da escola. O sistema foi construído com **Next.js**, **Node.js** e **MySQL**.

## Índice

1. [Sobre o Projeto](#sobre-o-projeto)
2. [Tecnologias Utilizadas](#tecnologias-utilizadas)
3. [Como Iniciar](#como-iniciar)
4. [Estrutura de Diretórios](#estrutura-de-diretórios)
5. [Banco de Dados](#banco-de-dados)
6. [Desenvolvimento](#desenvolvimento)
7. [Integração AD](#integração-ad)
8. [Licença](#licença)

## Sobre o Projeto

O Zelos é um sistema de gerenciamento de chamados desenvolvido para permitir que qualquer funcionário do SENAI possa abrir solicitações relacionadas a equipamentos, como pedidos de manutenção, suporte técnico ou relato de problemas. O objetivo é facilitar o controle e acompanhamento dessas demandas de forma organizada e eficiente.

O sistema conta com um chat integrado que permite a comunicação direta entre o técnico responsável e o solicitante durante todo o atendimento do chamado, tornando o processo mais rápido e transparente.

Após a finalização de um chamado, é possível gerar um relatório detalhado contendo todas as alterações, manutenções e procedimentos realizados no equipamento, garantindo um histórico completo das intervenções.

A aplicação é dividida em três principais perfis de usuários: usuários comuns, responsáveis pela abertura e acompanhamento dos chamados; técnicos, responsáveis pelo atendimento e resolução dos problemas; e administradores, que possuem controle total do sistema, incluindo gestão de usuários e supervisão geral dos chamados.

### Funcionalidades Principais:

- **Criação de Chamados**: Usuários podem Abrir Chamado informando o número de patrimônio ou descrição de item e o tipo de serviço necessário.
- **Acompanhamento de Chamados**: Técnicos e usuários podem visualizar o status dos chamados e acompanhar as atualizações feitas pelos responsáveis.
- **Apontamentos de Técnicos**: Técnicos podem adicionar apontamentos detalhados sobre o serviço realizado.
- **Relatórios**: O sistema permite a geração de relatórios sobre os chamados, tipos de serviços e técnicos envolvidos.

## Tecnologias Utilizadas

- **Next.js**: Framework React para o frontend.
- **Node.js**: Ambiente de execução JavaScript para o backend.
- **Express.js**: Framework web para Node.js.
- **MySQL**: Banco de dados relacional para armazenamento de dados.

## Como Iniciar

### Pré-requisitos

Antes de começar, é necessário ter as seguintes ferramentas instaladas em sua máquina:

- **Node.js** (versão >= 14.x)
- **MySQL** (ou equivalente)

### 1. Clonar o repositório

```bash
git clone https://github.com/Paivs/Zelos.git
cd Zelos
```

### 2. Instalar dependências

Execute o comando abaixo para instalar as dependências do projeto:

```bash
cd frontend
npm install
cd ..
cd backend
npm install
cd ..
```
### 3. Configuração do Arquivo .env

Crie um arquivo chamado .env na pasta do backend e adicione as configurações do banco de dados conforme o exemplo abaixo:

```bash
HOST=localhost
USER=root
PASSWORD=Sen@i123
DATABASE=zelos
```

### 4. Configuração do Banco de Dados

Para configurar o banco de dados, crie um banco MySQL com o nome de sua preferência (exemplo: `zelos`) e, em seguida, importe o arquivo `inportaçãoBancoZelos.sql`, localizado na pasta `bd` do projeto.
Esse arquivo contém toda a estrutura necessária do banco de dados para a execução da aplicação.

### 5. Iniciar o servidor FrontEnd

Inicie o servidor de desenvolvimento do Next.js:

```bash
cd frontend
npm run dev
```

O frontend estará rodando na porta `http://localhost:3000`.

### 6. Iniciar o servidor Backend

Inicie o servidor do backend :

```bash
cd backend
node --watch app.js
```

O backend estará rodando na porta `http://localhost:8080`.

## Estrutura de Diretórios

A estrutura de diretórios do projeto segue a organização padrão do Next.js, com algumas adições para o backend:

```
/frontend            # Estrutura principal do backend
  /public            # Arquivos públicos estáticos
  /app               # Páginas do frontend (Next.js)
      /usuario       # paginas do usuário comum
      /admin         # paginas do administrador
      /tecnico       # paginas do tecnico
  /components        # Componentes reutilizáveis da UI
  /utils             # Funções utilitárias
```
```
/backend                # Estrutura principal do backend
  /src
    /controllers        # Controladores das rotas
    /routes             # Definição das rotas da API
    /models             # Modelos e consultas do banco
    /middlewares        # Middlewares da aplicação
    /config             # Configurações do sistema e banco
    /utils              # Funções auxiliares
  /uploads              # Arquivos enviados pelos usuários
  server.js             # Arquivo principal do servidor
  .env                  # Variáveis de ambiente
```



## Banco de Dados

O banco de dados utiliza o **MySQL** com a seguinte estrutura:

- **`usuarios`**: Tabela de usuários, contendo informações como nome, email, senha, função e status.
- **`pool`**: Pool de chamados (ex.: manutenção, apoio técnico, etc.).
- **`pool_tecnico`**: Relacionamento entre técnicos e tipos de serviços.
- **`chamados`**: Tabela de chamados, associando os chamados aos usuários e técnicos.
- **`apontamentos`**: Registra os apontamentos dos técnicos, incluindo horários de início e fim dos serviços.

## Desenvolvimento

Este projeto segue boas práticas de desenvolvimento utilizando o framework **Next.js** para o frontend e **Node.js/Express** para o backend. O banco de dados MySQL é acessado utilizando o **MySQL2**, proporcionando uma maneira eficiente e segura de interagir com o banco.

## Integração AD

O backend já está integrado com o AD. Autenticação de usuário é feita via o seguinte endpoint "/auth/login" com o JSON:

```json
{
  "username": "",
  "password": ""
}
```

Este endpoint só funciona via rede cabeada ou wifi B07. Caso precise implementar funcionalidades no endpoint de autenticação, evite remover ou alterar o código existente. Caso o faça, teste e valide.

## Desenvolvedores

- [Giovanni Benedetti](https://github.com/GiovanniBBenedetti)
- [Davi de Souza Leocadio Ramos](https://github.com/DaviLeocadio)
- Arthur Buscarino Benedetti
- [Bruno Pezzolato Holossi](https://github.com/brpezzolato)
- [Fabio Henrique Pacheco](https://github.com/pachec0js)

## Licença

Este projeto foi desenvolvido para fins educacionais
