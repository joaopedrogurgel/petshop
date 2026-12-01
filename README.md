# Software para Gerenciamento de Petshop

Sistema web para gerenciar um petshop, com cadastro de clientes, funcionários, animais e atendimentos.

Trabalho da disciplina de Programação de Sistemas Web (UEM) - Parte 02.

**Link:** https://petshop-ashy-eight.vercel.app

## Integrantes

- Amanda da Silva Palacio - RA 133649
- João Pedro Medeiros Gurgel - RA 145118

## Tecnologias

- HTML
- CSS
- Bootstrap 5.3.3 (via CDN)
- JavaScript (validação dos formulários)
- PHP com PDO
- PostgreSQL (Supabase)
- Hospedagem na Vercel (runtime vercel-php)

## Funcionalidades

Cada entidade (Cliente, Funcionário, Animal e Atendimento) tem:

- Cadastro
- Consulta
- Alteração
- Remoção
- Relatório

Os dados ficam salvos no banco. Além disso:

- O relatório de cada entidade tem botões para alterar e remover cada registro.
- Antes de remover, o sistema mostra os dados do registro e pede confirmação.
- Não é possível remover um cliente, funcionário ou animal que tenha atendimentos cadastrados.
- Não é possível cadastrar dois registros com a mesma chave (CPF, matrícula, nome do animal ou código do atendimento).
- Os formulários são validados no navegador (campos obrigatórios, CPF com 11 números, código com 4 números, valores mínimos e máximos).

## Estrutura

- `index.html`: página inicial, com o menu de todas as operações
- `pages/`: formulários de cadastro, consulta, alteração e remoção de cada entidade (o cadastro de atendimento fica em `api/`)
- `css/style.css`: estilos próprios
- `vercel.json`: configuração da hospedagem (runtime PHP e rotas)
- `api/index.php`: entrada única do PHP, que inclui o script da página pedida
- `api/conexao.php`: conexão com o banco (dados lidos das variáveis de ambiente)
- `api/menu.php` e `api/rodape.php`: menu e rodapé incluídos nas páginas PHP
- `api/criar_tabelas.php`: comandos de criação das tabelas (não fica acessível pelo site)
- `api/atendimento_cadastro.php`: formulário de cadastro de atendimento, com as listas de clientes, animais e funcionários vindas do banco
- `api/*_cadastrar.php`: grava um novo registro
- `api/*_consulta.php`: mostra um registro
- `api/*_alteracao.php`: formulário de alteração preenchido com os dados atuais
- `api/*_alterar.php`: grava a alteração
- `api/*_remover.php`: confirmação e remoção
- `api/*_relatorio.php`: lista todos os registros

## Como executar

Basta acessar o link acima. As instruções de instalação e as observações sobre o projeto estão em `INFORMACOES.txt`.
