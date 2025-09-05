-- Projeto: Modelagem Lógica de Banco de Dados - E-COMMERCE
-- Autor: Gabriel Carvalho (exemplo)
-- Descrição: Script SQL para criação do esquema lógico do desafio de e-commerce.
-- Observações: Foi usada sintaxe compatível com PostgreSQL. Ajustes mínimos podem ser necessários para outros SGBDs.

-- DROP (para ambiente de testes)
DROP SCHEMA IF EXISTS ecommerce CASCADE;
CREATE SCHEMA ecommerce;
SET search_path = ecommerce;

/*
Regras importantes aplicadas:
- Uma conta pode ser Pessoa Física (CPF) ou Pessoa Jurídica (CNPJ), mas não ambas.
- Um cliente pode ter múltiplas formas de pagamento cadastradas.
- Entrega possui status e código de rastreio.
- Fornecedores podem (opcionalmente) estar ligados a uma conta (permitindo que um vendedor seja também fornecedor)
*/

-- Tabela de contas (clientes e potenciais vendedores)
CREATE TABLE accounts (
  id SERIAL PRIMARY KEY,
  name VARCHAR(150) NOT NULL,
  email VARCHAR(150) UNIQUE NOT NULL,
  phone VARCHAR(20),
  cpf CHAR(11),          -- para PF
  cnpj CHAR(14),         -- para PJ
  created_at TIMESTAMP DEFAULT NOW(),
  CONSTRAINT one_id_type CHECK ( (cpf IS NULL) <> (cnpj IS NULL) ),
  CONSTRAINT cpf_unique UNIQUE (cpf),
  CONSTRAINT cnpj_unique UNIQUE (cnpj)
);

-- Clientes (apenas uma visão; referenciam accounts)
CREATE TABLE customers (
  id SERIAL PRIMARY KEY,
  account_id INT NOT NULL UNIQUE REFERENCES accounts(id) ON DELETE CASCADE,
  billing_address TEXT,
  shipping_address TEXT
);

-- Fornecedores
CREATE TABLE suppliers (
  id SERIAL PRIMARY KEY,
  name VARCHAR(150) NOT NULL,
  contact_email VARCHAR(150),
  account_id INT UNIQUE REFERENCES accounts(id) ON DELETE SET NULL, -- opcional link para account
  created_at TIMESTAMP DEFAULT NOW()
);

-- Vendedores (sellers)
CREATE TABLE vendors (
  id SERIAL PRIMARY KEY,
  account_id INT UNIQUE REFERENCES accounts(id) ON DELETE CASCADE,
  nickname VARCHAR(80),
  rating NUMERIC(2,1) DEFAULT 0
);

-- Produtos
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  sku VARCHAR(50) UNIQUE,
  supplier_id INT REFERENCES suppliers(id) ON DELETE SET NULL,
  price NUMERIC(12,2) NOT NULL CHECK (price >= 0),
  stock INT NOT NULL DEFAULT 0 CHECK (stock >= 0),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Métodos de pagamento (um cliente pode ter vários)
CREATE TABLE payment_methods (
  id SERIAL PRIMARY KEY,
  account_id INT NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  method_type VARCHAR(50) NOT NULL, -- ex: 'CREDIT_CARD','BOLETO','PIX'
  details JSONB, -- dados do cartão ou instruções
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Pedidos
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  account_id INT NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  order_date TIMESTAMP DEFAULT NOW(),
  payment_method_id INT REFERENCES payment_methods(id) ON DELETE SET NULL,
  delivery_status VARCHAR(30) NOT NULL DEFAULT 'PENDENTE',
  tracking_code VARCHAR(80),
  notes TEXT
);

-- Itens do pedido
CREATE TABLE order_items (
  id SERIAL PRIMARY KEY,
  order_id INT NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  product_id INT NOT NULL REFERENCES products(id) ON DELETE RESTRICT,
  quantity INT NOT NULL CHECK (quantity > 0),
  unit_price NUMERIC(12,2) NOT NULL CHECK (unit_price >= 0)
);

-- Índices úteis
CREATE INDEX idx_products_supplier ON products(supplier_id);
CREATE INDEX idx_orders_account ON orders(account_id);
CREATE INDEX idx_payment_account ON payment_methods(account_id);

-- =====================
-- Inserção de dados de exemplo (persistência para testes)
-- =====================

-- Contas
INSERT INTO accounts (name,email,phone,cpf) VALUES
('João Silva','joao.silva@example.com','+5511999000001','12345678901'),
('Mercado das Flores LTDA','contato@floresltda.com','+551133300001','', '');

-- Note: The previous INSERT had an error due to mixing columns. We'll correct: re-insert proper sample rows.
TRUNCATE TABLE accounts RESTART IDENTITY CASCADE;

INSERT INTO accounts (name,email,phone,cpf) VALUES
('João Silva','joao.silva@example.com','+5511999000001','12345678901'),
('Maria Oliveira','maria.oliveira@example.com','+5511999000022','98765432100');

-- Pessoa Jurídica (CNPJ)
INSERT INTO accounts (name,email,phone,cnpj) VALUES
('Tech Supplies S.A.','vendas@techsupplies.com','+551133300011','00011122000133'),
('Loja do Bairro ME','contato@lojabairro.com','+551133300022','11122233000144');

-- Customers (vincular algumas accounts como clientes)
INSERT INTO customers (account_id,billing_address,shipping_address) VALUES
(1,'Rua A, 123, Centro - Cidade X','Rua A, 123, Centro - Cidade X'),
(2,'Av. B, 456, Bairro Y','Av. B, 456, Bairro Y');

-- Suppliers (um fornecedor vinculado a uma account: Tech Supplies S.A.)
INSERT INTO suppliers (name,contact_email,account_id) VALUES
('Tech Supplies','vendas@techsupplies.com',3),
('Artesanato Bela','artes@bela.com',NULL);

-- Vendors (um vendor que é também uma account; Loja do Bairro será vendor e pode ser fornecedor?)
INSERT INTO vendors (account_id,nickname,rating) VALUES
(4,'Lojinha',4.7);

-- Products
INSERT INTO products (name,sku,supplier_id,price,stock) VALUES
('Teclado Mecânico','TK-100',1,249.90,15),
('Caneca Decorativa','CN-01',2,39.90,120),
('Mouse Óptico','MS-201',1,89.50,40);

-- Payment methods (múltiplos para um cliente)
INSERT INTO payment_methods (account_id,method_type,details) VALUES
(1,'CREDIT_CARD', '{"brand":"VISA","last4":"1111"}'),
(1,'PIX', '{"pix_key":"joaopix@example.com"}'),
(2,'BOLETO', NULL),
(3,'CREDIT_CARD', '{"brand":"MASTERCARD","last4":"2222"}');

-- Pedidos
INSERT INTO orders (account_id,payment_method_id,delivery_status,tracking_code,notes) VALUES
(1,1,'ENVIADO','TRACK12345','Entregar em horário comercial'),
(1,2,'ENTREGUE','TRACK54321','Deixado na portaria'),
(2,3,'PENDENTE',NULL,NULL);

-- Order items
INSERT INTO order_items (order_id,product_id,quantity,unit_price) VALUES
(1,1,1,249.90),
(1,3,2,89.50),
(2,2,3,39.90),
(3,2,1,39.90);

-- =====================
-- Queries exemplo (complexas e cobrindo os requisitos)
-- Cada query vem com uma pergunta que ela responde.
-- =====================

-- 1) Quantos pedidos foram feitos por cada cliente?
-- Pergunta: Quantidade de pedidos por conta (cliente)
SELECT a.id AS account_id, a.name, COUNT(o.id) AS total_pedidos
FROM accounts a
LEFT JOIN orders o ON o.account_id = a.id
GROUP BY a.id, a.name
ORDER BY total_pedidos DESC;

-- 2) Algum vendedor também é fornecedor?
-- Pergunta: Listar vendors que também possuem registro na tabela suppliers via account_id
SELECT v.id AS vendor_id, v.nickname, s.id AS supplier_id, s.name AS supplier_name
FROM vendors v
LEFT JOIN suppliers s ON s.account_id = v.account_id
WHERE s.id IS NOT NULL;

-- 3) Relação de produtos, seus fornecedores e estoque (junção entre products e suppliers)
-- Pergunta: Quais produtos cada fornecedor fornece e qual o estoque atual
SELECT s.name AS supplier_name, p.name AS product_name, p.sku, p.stock
FROM products p
LEFT JOIN suppliers s ON p.supplier_id = s.id
ORDER BY s.name, p.name;

-- 4) Relação de nomes dos fornecedores e nomes dos produtos (apenas nomes)
-- Pergunta: Mostrar nome do fornecedor e produtos associados
SELECT s.name AS supplier, STRING_AGG(p.name, ', ') AS products_list
FROM suppliers s
LEFT JOIN products p ON p.supplier_id = s.id
GROUP BY s.id, s.name;

-- 5) Expressões derivadas: valor total por pedido e filtragem
-- Pergunta: Qual o valor total (soma unit_price*quantity) de cada pedido; ordenar do maior para o menor
SELECT o.id AS order_id, o.account_id, o.order_date,
       SUM(oi.unit_price * oi.quantity) AS total_pedido
FROM orders o
JOIN order_items oi ON oi.order_id = o.id
GROUP BY o.id, o.account_id, o.order_date
ORDER BY total_pedido DESC;

-- 6) HAVING: clientes com mais de 1 pedido
-- Pergunta: Quais clientes fizeram mais de um pedido
SELECT a.id AS account_id, a.name, COUNT(o.id) AS qtd_pedidos
FROM accounts a
JOIN orders o ON o.account_id = a.id
GROUP BY a.id, a.name
HAVING COUNT(o.id) > 1;

-- 7) Filtragem com WHERE e ORDER BY
-- Pergunta: Mostrar pedidos que foram ENVIADOS ou ENTREGUES, ordenados por data
SELECT o.id, a.name AS cliente, o.delivery_status, o.tracking_code, o.order_date
FROM orders o
JOIN accounts a ON a.id = o.account_id
WHERE o.delivery_status IN ('ENVIADO','ENTREGUE')
ORDER BY o.order_date DESC;

-- 8) Junção complexa: listar pedidos com itens, produtos e fornecedor
-- Pergunta: Para cada item de pedido, mostrar dados do pedido, produto, fornecedor e total do item
SELECT o.id AS order_id,
       a.name AS cliente,
       oi.id AS order_item_id,
       p.name AS produto,
       s.name AS fornecedor,
       oi.quantity,
       oi.unit_price,
       (oi.quantity * oi.unit_price) AS total_item
FROM orders o
JOIN accounts a ON a.id = o.account_id
JOIN order_items oi ON oi.order_id = o.id
JOIN products p ON p.id = oi.product_id
LEFT JOIN suppliers s ON s.id = p.supplier_id
ORDER BY o.order_date DESC, o.id;

-- 9) Pergunta: Quais fornecedores possuem produto com estoque menor que 20 (alerta de estoque)
SELECT s.id, s.name AS supplier_name, p.name AS product_name, p.stock
FROM suppliers s
JOIN products p ON p.supplier_id = s.id
WHERE p.stock < 20
ORDER BY p.stock ASC;

-- 10) Exemplo de uso de expressão derivada e filtro em HAVING: clientes cujo gasto total acumulado > 300
SELECT a.id AS account_id, a.name, SUM(oi.quantity * oi.unit_price) AS total_gasto
FROM accounts a
JOIN orders o ON o.account_id = a.id
JOIN order_items oi ON oi.order_id = o.id
GROUP BY a.id, a.name
HAVING SUM(oi.quantity * oi.unit_price) > 300
ORDER BY total_gasto DESC;

-- FIM DO SCRIPT
# dio-lab3
