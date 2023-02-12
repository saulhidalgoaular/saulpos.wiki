CREATE TABLE `storage` (
  `id` int,
  `description` varchar(200)
),

CREATE TABLE `product` (
  `id` int,
  `description` varchar(100) NOT NULL,
  `register_date` date NOT NULL,
  `brand` varchar(20) NOT NULL DEFAULT '',
  `area` varchar(5) NOT NULL DEFAULT '',
  `barcode_id` varchar(50) NOT NULL,
  `model` varchar(10) NOT NULL,
  `sell_unit` varchar(5) NOT NULL,
  `purchase_unit` varchar(5) NOT NULL DEFAULT '',
  `existence` int NOT NULL,
  `blocked` tinyint(1) NOT NULL,
  `picture` varchar(512) DEFAULT NULL,
  `discount_id` varchar(30) NOT NULL,
  `storage_id` int,
  PRIMARY KEY (`codigo`),
  KEY `codigo` (`codigo`,`descripcion`,`modelo`,`codigo_de_barras`),
  KEY `modelo` (`modelo`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `discount` (
  `id` int,
  `description` varchar(200),
  `starting_date` varchar(200),
  `ending_date` varchar(200),
  percentage double,
),

CREATE TABLE `assignment` (
  id int,
  `shift_id` varchar(20) NOT NULL,
  `cashier_id` varchar(10) NOT NULL,
  `day` datetime NOT NULL,
  `status` tinyint(1) NOT NULL, (Open - Closed - Cancelled)
  PRIMARY KEY (`identificador_turno`,`identificador_pos`,`fecha`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `client` (
  `id` varchar(25) NOT NULL,
  `name` varchar(100) DEFAULT NULL,
  `address` varchar(200) DEFAULT NULL,
  `phone` varchar(20) DEFAULT NULL,
  PRIMARY KEY (`codigo`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `barcode` (
  `product_id` varchar(50) NOT NULL,
  `id` int
  PRIMARY KEY (`codigo_de_articulo`),
  UNIQUE KEY `codigo_de_barras` (`codigo_de_barras`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `configuration` (
   id INT,
  `Key` varchar(100) NOT NULL,
  `Value` varchar(10000) NOT NULL,
  `Name` varchar(150) DEFAULT NULL,
  PRIMARY KEY (`Key`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `price` (
   id INT,
  `product_id` varchar(50) NOT NULL,
  `price` decimal(11,2) NOT NULL,
  `date` date NOT NULL,
  KEY `codigo_de_articulo` (`codigo_de_articulo`,`fecha`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `deposit` (
   id INT,
  `date` date NOT NULL,
  `bank` varchar(120) NOT NULL,
  `numero` varchar(20) NOT NULL,
  `amount` double NOT NULL,
  PRIMARY KEY (`fecha`,`banco`,`numero`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `product_movements` (
  `id` varchar(20) NOT NULL DEFAULT '',
  `product_id` varchar(50) NOT NULL,
  `amount` int NOT NULL,
  `type` varchar(5) NOT NULL DEFAULT '', (Purchase, Sale, Lost)
  KEY `identificador_movimiento` (`identificador_movimiento`),
  KEY `codigo_articulo` (`codigo_articulo`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

