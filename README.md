# grupo-6--loja-
nesse codigo criamos um banco de dados de uma loja.
nela criamos quatros tabelas, cliente, produto, pedido,intem_pedido.
na linha cliente temos o id_cliente, nome, email, telefone.
na linha produto temos o id_produto, nome, preço, estoque.
na linha pedido temos o id_intem, id_pedido, id_produto, quantidade, preço_unitario

UPDATE Produto
SET estoque = estoque - 1
WHERE id_produto = 1;
tem função de atualizar as tabelas 

DELETE FROM Cliente WHERE id_cliente = 9; tem a função de deletar

SELECT * FROM  Cliente; tem a função selecionar 

INSERT INTO Cliente (nome, email, telefone)
Values ("rafael", "rdantas@gmail", "83934518"); tem a função de enserir dados na tabela 



GRANT SELECT ON loja.cliente TO 'Carlos Souza'@'localhost';
GRANT All PRIVILEGES ON loja.* TO 'admin'@'localhost';
função de libera asseço ao adm 
