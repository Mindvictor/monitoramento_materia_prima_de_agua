# Monitoramento de Matéria-Prima — Fábrica de Garrafas de Água

Sistema simples e funcional para acompanhamento de estoque de matéria-prima de uma fábrica de garrafas de água, integrando modelagem relacional no **brModelo**, banco de dados **MySQL** e execução interativa via **Python** no terminal.

## Sobre o Projeto

O objetivo do sistema é permitir a consulta rápida do saldo atual dos insumos (como preformas PET, tampas, rótulos e água tratada), identificar itens próximos ou abaixo do estoque mínimo e registrar entradas ou saídas vinculadas ao registro (`RE`) do colaborador.

## Modelagem do Banco de Dados

O banco foi estruturado a partir de um modelo conceitual e lógico no **brModelo** com duas tabelas principais:

- **`MATERIA_PRIMA`**: armazena código, nome, categoria, unidade de medida, saldo atual (`estoque_atual`), ponto de reposição (`estoque_minimo`) e data/hora da última atualização.
- **`MOVIMENTACAO`**: registra cada entrada ou saída (`tipo`), quantidade, observação, data/hora, registro do colaborador e chave estrangeira (`FK`) referenciando `MATERIA_PRIMA`.

## Tecnologias Utilizadas

- **MySQL** (`mysql-connector-python`)
- **Python**
- **brModelo** (DER conceitual e modelo lógico)

## Funcionalidades Atuais

- Consulta do estoque atual no terminal com destaque para itens com estoque baixo.
- Registro de movimentações de `ENTRADA` e `SAIDA` atualizando o saldo no MySQL.
- Identificação do registro do colaborador em cada movimentação para rastreabilidade.
- Loop contínuo no terminal para realizar novas consultas ou movimentações sem reiniciar manualmente o script.

## Como Executar

1. Crie o banco e as tabelas no MySQL (`fabrica_agua`) e adicione a coluna de registro do colaborador em `MOVIMENTACAO`.
2. Instale o conector MySQL para Python:
   ```bash
   pip install mysql-connector-python
