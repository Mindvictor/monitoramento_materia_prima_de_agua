# monitoramento_materia_prima_de_agua

ESTRUTURA DO BANCO DE DADOS MYSQL 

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
