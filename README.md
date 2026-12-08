# estacionamento_bd_2026
USE estacionamento;

DELIMITER $$

CREATE PROCEDURE gerar_inadimplentes()
BEGIN
    DROP TEMPORARY TABLE IF EXISTS inadimplentes;
    CREATE TEMPORARY TABLE inadimplentes AS
    SELECT cl.id AS cliente_id,
           cl.nome,
           cl.cpf_cnpj,
           cl.logradouro,
           cl.numero,
           cl.bairro,
           cl.cidade,
           cl.uf,
           cl.cep,
           c.id AS contrato_id,
           m.numero_parcela,
           m.data_vencimento,
           m.valor
    FROM mensalidade m
    JOIN contrato c ON c.id = m.contrato_id
    JOIN cliente cl ON cl.id = c.cliente_id
    WHERE m.data_pagamento IS NULL
      AND m.data_vencimento >= DATE_FORMAT(DATE_SUB(CURDATE(), INTERVAL 1 MONTH), '%Y-%m-01')
      AND m.data_vencimento < DATE_FORMAT(CURDATE(), '%Y-%m-01');
    SELECT * FROM inadimplentes;
END$$
 
CREATE PROCEDURE finalizar_contratos()
BEGIN
    SET SQL_SAFE_UPDATES = 0;
 
    DROP TEMPORARY TABLE IF EXISTS tmp_finalizar;
    CREATE TEMPORARY TABLE tmp_finalizar AS
    SELECT c.id
    FROM contrato c
    WHERE c.data_fim < CURDATE()
      AND NOT EXISTS (
          SELECT 1 FROM mensalidade m
          WHERE m.contrato_id = c.id
            AND m.data_pagamento IS NULL
      );
 
    START TRANSACTION;
 
    INSERT INTO contratos_finalizados (id, cliente_id, tipo, qtd_vagas, data_inicio, data_fim, forma_pagamento, valor_total)
    SELECT c.id, c.cliente_id, c.tipo, c.qtd_vagas, c.data_inicio, c.data_fim, c.forma_pagamento, c.valor_total
    FROM contrato c
    JOIN tmp_finalizar t ON t.id = c.id;
 
    DELETE FROM mensalidade WHERE contrato_id IN (SELECT id FROM tmp_finalizar);
    DELETE FROM contrato_vaga WHERE contrato_id IN (SELECT id FROM tmp_finalizar);
    DELETE FROM contrato WHERE id IN (SELECT id FROM tmp_finalizar);
 
    COMMIT;
 
    DROP TEMPORARY TABLE tmp_finalizar;
END$$
 
CREATE TRIGGER trg_historico_precos
AFTER UPDATE ON vaga
FOR EACH ROW
BEGIN
    IF NOT (NEW.valor_diurno <=> OLD.valor_diurno) THEN
        INSERT INTO historico_precos (vaga_numero, periodo, data, preco_antigo, preco_novo, usuario)
        VALUES (NEW.numero, 'DIURNO', NOW(), OLD.valor_diurno, NEW.valor_diurno, USER());
    END IF;
    IF NOT (NEW.valor_pernoite <=> OLD.valor_pernoite) THEN
        INSERT INTO historico_precos (vaga_numero, periodo, data, preco_antigo, preco_novo, usuario)
        VALUES (NEW.numero, 'PERNOITE', NOW(), OLD.valor_pernoite, NEW.valor_pernoite, USER());
    END IF;
END$$

DELIMITER ;
