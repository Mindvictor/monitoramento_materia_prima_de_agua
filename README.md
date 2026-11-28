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




ESTRUTURA DO BANCO DE DADOS NO MYSQL: 

/*CREATE DATABASE fabrica_agua;*/
USE fabrica_agua;

/*CREATE TABLE MATERIA_PRIMA (
    id_materia_prima INT AUTO_INCREMENT PRIMARY KEY,
    codigo VARCHAR(50) NOT NULL,
    nome VARCHAR(100) NOT NULL,
    categoria VARCHAR(50) NOT NULL,
    unidade VARCHAR(20) NOT NULL,
    estoque_atual DECIMAL(12,2) NOT NULL,
    estoque_minimo DECIMAL(12,2) NOT NULL,
    atualizado_em DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE MOVIMENTACAO (
    id_movimentacao INT AUTO_INCREMENT PRIMARY KEY,
    quantidade DECIMAL(12,2) NOT NULL,
    observacao VARCHAR(100),
    data_hora DATETIME DEFAULT CURRENT_TIMESTAMP,
    tipo VARCHAR(20) NOT NULL,
    FK_MATERIA_PRIMA_id_materia_prima INT NOT NULL,
    FOREIGN KEY (FK_MATERIA_PRIMA_id_materia_prima)
        REFERENCES MATERIA_PRIMA(id_materia_prima)
);*/

/*INSERT INTO MATERIA_PRIMA (codigo, nome, categoria, unidade, estoque_atual, estoque_minimo) VALUES
('PET-500', 'Preforma PET 500ml', 'Preforma', 'un', 45000, 15000),
('TMP-28', 'Tampa Rosca 28mm', 'Tampa', 'un', 12000, 15000),
('ROT-500', 'Rótulo 500ml', 'Rótulo', 'bobina', 8, 5),
('AG-TRAT', 'Água Tratada', 'Insumo', 'L', 25000, 10000);*/

/*SELECT codigo, nome, estoque_atual, estoque_minimo, unidade
FROM MATERIA_PRIMA;*/



ALTER TABLE MOVIMENTACAO
ADD COLUMN registro_colaborador VARCHAR(50) NOT NULL AFTER tipo;



CODIGO PYTHON COM A CONEXAO 

import mysql.connector

def conectar():
    return mysql.connector.connect(
        host="localhost",
        user="root",
        password="SUA SENHA É AQUI",
        database="fabrica_agua"
    )

def mostrar_estoque(cursor):
    cursor.execute("SELECT codigo, nome, estoque_atual, estoque_minimo, unidade FROM MATERIA_PRIMA")
    itens = cursor.fetchall()

    print("\n================ ESTOQUE ATUAL - FÁBRICA DE ÁGUA ================")
    for codigo, nome, atual, minimo, unidade in itens:
        alerta = " [ESTOQUE BAIXO]" if atual <= minimo else ""
        print(f"{codigo:<10} | {nome:<22} | {atual} {unidade}{alerta}")
    print("=================================================================\n")

while True:
    conexao = conectar()
    cursor = conexao.cursor()

    mostrar_estoque(cursor)

    opcao = input("Pressione [ENTER] para movimentar ou digite [0] para sair: ").strip()
    if opcao == "0":
        print("Sistema encerrado.")
        cursor.close()
        conexao.close()
        break

    registro = input("Registro do colaborador (RE): ").strip()
    codigo = input("Código da matéria-prima (ex: PET-500): ").strip().upper()
    tipo = input("Tipo ([ENTRADA] ou [SAIDA]): ").strip().upper()

    if tipo not in ("ENTRADA", "SAIDA"):
        print("\nTipo inválido! Digite ENTRADA ou SAIDA.\n")
        cursor.close()
        conexao.close()
        continue

    try:
        quantidade = float(input("Quantidade: ").replace(",", "."))
    except ValueError:
        print("\nQuantidade inválida!\n")
        cursor.close()
        conexao.close()
        continue

    observacao = input("Observação (opcional): ").strip()

    
    cursor.execute("SELECT id_materia_prima, nome FROM MATERIA_PRIMA WHERE codigo = %s", (codigo,))
    resultado = cursor.fetchone()

    if not resultado:
        print("\nCódigo não encontrado no banco!\n")
        cursor.close()
        conexao.close()
        continue

    id_materia, nome_materia = resultado

    # Atualiza o estoque na tabela MATERIA_PRIMA
    if tipo == "ENTRADA":
        cursor.execute("""
            UPDATE MATERIA_PRIMA
            SET estoque_atual = estoque_atual + %s, atualizado_em = NOW()
            WHERE id_materia_prima = %s
        """, (quantidade, id_materia))
    else:
        cursor.execute("""
            UPDATE MATERIA_PRIMA
            SET estoque_atual = estoque_atual - %s, atualizado_em = NOW()
            WHERE id_materia_prima = %s
        """, (quantidade, id_materia))

    
    cursor.execute("""
        INSERT INTO MOVIMENTACAO (quantidade, observacao, tipo, registro_colaborador, FK_MATERIA_PRIMA_id_materia_prima)
        VALUES (%s, %s, %s, %s, %s)
    """, (quantidade, observacao or None, tipo, registro, id_materia))

    conexao.commit()
    print(f"\n✔ {tipo} de {quantidade} em '{nome_materia}' salva pelo colaborador {registro}!\n")

    cursor.close()
    conexao.close()
