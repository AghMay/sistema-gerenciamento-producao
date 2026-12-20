# Sistema de Gerenciamento de Produção e Controle de Movimentação em Pátios

## Sobre o projeto

O Sistema de Gerenciamento de Produção e Controle de Movimentação em Pátios é uma aplicação web desenvolvida como projeto de extensão do curso de Análise e Desenvolvimento de Sistemas do Instituto Federal de Mato Grosso do Sul (IFMS).

O sistema tem como objetivo centralizar, organizar e disponibilizar informações relacionadas à produção mineral e à movimentação de materiais em pátios, facilitando o acompanhamento dos registros operacionais, das entradas, das saídas e dos saldos.

A aplicação utiliza dados provenientes da integração com a API da SODEP, permitindo o tratamento, armazenamento e consulta das informações em uma interface web.

## Funcionalidades

- Consulta de dados de produção;
- Integração com a API da SODEP;
- Consulta de movimentações de materiais;
- Controle de entradas e saídas;
- Acompanhamento dos saldos dos pátios;
- Gerenciamento de materiais;
- Dashboard com informações consolidadas;
- Filtros para consulta dos dados;
- Relatórios operacionais.

## Tecnologias utilizadas

- PHP
- Laravel
- MySQL
- HTML5
- CSS3
- JavaScript
- Bootstrap
- Git e GitHub

## Integração com a SODEP

A aplicação utiliza a API da SODEP como fonte dos dados operacionais.

O processo de integração contempla a comunicação com a API, o recebimento das informações, o tratamento dos dados e sua persistência no banco de dados da aplicação.

As credenciais de acesso e as configurações sensíveis da integração são mantidas em ambiente local, não sendo disponibilizadas publicamente no repositório.

## Instalação e execução

### Pré-requisitos

- PHP
- Composer
- MySQL
- Node.js e NPM

### Configuração

1. Clone o repositório:

   `git clone https://github.com/AghMay/sistema-gerenciamento-producao.git`

2. Acesse a pasta do projeto:

   `cd sistema-gerenciamento-producao`

3. Instale as dependências:

   `composer install`

4. Crie o arquivo de configuração:

   `cp .env.example .env`

5. Gere a chave da aplicação:

   `php artisan key:generate`

6. Configure as informações do banco de dados no arquivo `.env`.

7. Execute as migrations:

   `php artisan migrate`

8. Instale as dependências de frontend, caso aplicável:

   `npm install`

9. Inicie a aplicação:

   `php artisan serve`

## Segurança

O arquivo `.env`, as credenciais de acesso e os tokens da API da SODEP não são disponibilizados no repositório público, por conterem informações sensíveis.

Cada desenvolvedor deverá configurar suas próprias credenciais e parâmetros de ambiente.

## Autoria

Desenvolvido por Aghata Maysa Ortega Soares.

Curso: Análise e Desenvolvimento de Sistemas.

Instituição: Instituto Federal de Mato Grosso do Sul (IFMS).

Projeto de Extensão – 2026.

## Repositório

https://github.com/AghMay/sistema-gerenciamento-producao
