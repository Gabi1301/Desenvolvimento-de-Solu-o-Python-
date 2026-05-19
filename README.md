# Infinite Play - Loja Online de Jogos
Sistema de loja virtual de jogos desenvolvido em Python no terminal, utilizando persistência de dados com arquivos JSON.

### Funcionalidades

### Usuário
- Cadastro de conta
- Login no sistema
- Visualização do catálogo
- Busca de jogos por gênero
- Adição e remoção de jogos do carrinho
- Finalização de compras
- Biblioteca pessoal de jogos
- Adição de saldo fictício
- Sistema de recomendação de jogos

###  Administrador
- Visualizar usuários cadastrados
- Visualizar pedidos realizados
- Adicionar jogos ao catálogo
- Remover jogos do catálogo
- Exportar relatório de pedidos em CSV

## Tecnologias Utilizadas
- Python 3
- JSON
- CSV
- Datetime
- Random
- Math

## Estrutura do Projeto
 infinite-play/
│
├── main.py
├── catalogo.json
├── usuarios.json
├── pedidos.json
├── relatorio_pedidos.csv
└── README.md


## Como Executar
### 1. Acesse a pasta do projeto
cd infinite-play

### 2. Execute o sistema
python main.py


## Persistência de Dados
O sistema salva automaticamente os dados em arquivos JSON:

| Arquivo | Descrição |
|---|---|
| `catalogo.json` | Armazena os jogos |
| `usuarios.json` | Armazena os usuários |
| `pedidos.json` | Armazena os pedidos |

## Conta Administrador
Login: admin
Senha: admin123

## Sistema de Recomendação
O sistema recomenda jogos aleatórios com avaliação igual ou superior a 4.5 utilizando a biblioteca `random`.

## Exportação CSV
O administrador pode exportar os pedidos realizados para um arquivo `.csv`.

## Conceitos Aplicados
- Programação modular
- Manipulação de arquivos JSON e CSV
- Estruturas de dados
- Funções
- Tratamento de exceções
- Persistência de dados
- Simulação de e-commerce


## Melhorias Futuras
- Interface gráfica
- Banco de dados SQLite/MySQL
- Sistema de busca por nome
- Sistema de descontos
- API REST
- Histórico de compras
- Criptografia de senhas


## Autor
Desenvolvido por Seu Nome.

## Licença
Projeto desenvolvido para fins educacionais.
