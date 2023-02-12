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

CREATE TABLE `working_day` (
  `id` varchar(20) NOT NULL DEFAULT '',
  `day` date NOT NULL,
  `codigo_punto_de_venta` varchar(10) NOT NULL,
  `dinero_tarjeta_credito` decimal(11,2) NOT NULL DEFAULT '0.00',
  `dinero_efectivo` decimal(11,2) NOT NULL DEFAULT '0.00',
  `dinero_tarjeta_debito` decimal(11,2) NOT NULL DEFAULT '0.00',
  `nota_de_credito` decimal(11,2) NOT NULL DEFAULT '0.00',
  `reporteZ` tinyint(1) NOT NULL DEFAULT '0',
  `dinero_efectivo_impresora` decimal(11,2) NOT NULL DEFAULT '0.00',
  `dinero_tarjeta_credito_impresora` decimal(11,2) NOT NULL DEFAULT '0.00',
  `dinero_tarjeta_debito_impresora` decimal(11,2) NOT NULL DEFAULT '0.00',
  `nota_de_credito_impresora` decimal(11,2) NOT NULL DEFAULT '0.00',
  `actualizar_valores` tinyint(1) NOT NULL DEFAULT '0',
  `ultima_actualizacion` datetime DEFAULT NULL,
  `total_ventas` decimal(10,2) DEFAULT NULL,
  `numero_reporte_z` varchar(10) DEFAULT NULL,
  `impresora` varchar(20) DEFAULT NULL,
  `codigo_ultima_factura` varchar(14) DEFAULT NULL,
  `num_facturas` decimal(10,0) DEFAULT NULL,
  `codigo_ultima_nota_credito` int DEFAULT NULL,
  `numero_notas_credito` decimal(10,0) DEFAULT NULL,
  `cerrado` tinyint(1) NOT NULL DEFAULT '0',
  KEY `fecha` (`fecha`,`codigo_punto_de_venta`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `invoice` (
  `codigo_interno` varchar(14) NOT NULL DEFAULT '',
  `estado` enum('Pedido','Anulada','Espera','Facturada') NOT NULL,
  `fecha_creacion` datetime NOT NULL,
  `fecha_impresion` datetime DEFAULT NULL,
  `codigo_de_cliente` varchar(25) DEFAULT NULL,
  `total_sin_iva` decimal(11,2) NOT NULL,
  `total_con_iva` decimal(11,2) NOT NULL,
  `descuento_global` decimal(4,4) NOT NULL DEFAULT '0.0000',
  `iva` decimal(11,2) NOT NULL,
  `impresora` varchar(15) DEFAULT NULL,
  `numero_fiscal` varchar(14) DEFAULT NULL,
  `numero_reporte_z` varchar(10) DEFAULT NULL,
  `codigo_de_usuario` varchar(20) NOT NULL,
  `cantidad_de_articulos` int NOT NULL,
  `identificador_turno` varchar(20) NOT NULL DEFAULT '',
  `identificador_pos` varchar(10) NOT NULL,
  `codigo_interno_alternativo` varchar(14) NOT NULL DEFAULT '',
  PRIMARY KEY (`codigo_interno`),
  KEY `fecha_creacion` (`fecha_creacion`),
  KEY `impresora` (`impresora`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `invoice_detail` (
  `codigo_interno_factura` varchar(14) NOT NULL,
  `codigo_de_articulo` varchar(50) NOT NULL,
  `cantidad` int NOT NULL DEFAULT '1',
  `devuelto` int NOT NULL DEFAULT '0',
  `precio_venta` decimal(11,2) NOT NULL DEFAULT '0.00',
  `descuento` decimal(11,2) NOT NULL DEFAULT '0.00',
  KEY `codigo_interno_factura` (`codigo_interno_factura`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `payment_method` (
  `fecha` date NOT NULL,
  `codigo_interno_factura` varchar(14) NOT NULL,
  `codigo_punto_de_venta` varchar(10) NOT NULL,
  `tipo` enum('Efectivo','Debito','Credito','Nota de Credito','American Express','Cambio') NOT NULL,
  `codigo_punto_de_venta_de_banco` varchar(30) DEFAULT NULL,
  `lote` varchar(10) DEFAULT NULL,
  `monto` decimal(11,2) NOT NULL,
  KEY `codigo_interno_factura` (`fecha`,`codigo_interno_factura`,`codigo_punto_de_venta_de_banco`,`lote`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `expenses` (
  `fecha` date NOT NULL,
  `concepto` varchar(200) NOT NULL,
  `monto` decimal(11,2) NOT NULL,
  `descripcion` varchar(200) NOT NULL,
  KEY `fecha` (`fecha`,`concepto`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `mensaje` (
  `mensaje` varchar(1000) NOT NULL,
  KEY `mensaje` (`mensaje`(255))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `movimiento_efectivo` (
  `identificador_punto_de_venta` varchar(10) NOT NULL,
  `fecha` datetime NOT NULL,
  `monto` decimal(11,2) NOT NULL DEFAULT '0.00',
  KEY `fecha` (`fecha`,`identificador_punto_de_venta`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `movimiento_inventario` (
  `identificador` varchar(20) NOT NULL,
  `fecha` date NOT NULL,
  `descripcion` varchar(200) NOT NULL,
  `codigo` varchar(30) NOT NULL DEFAULT '',
  `almacen` varchar(8) NOT NULL,
  PRIMARY KEY (`identificador`),
  KEY `fecha` (`fecha`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `nodo` (
  `id` varchar(20) NOT NULL,
  `nombre` varchar(50) NOT NULL,
  `predecesor` varchar(20) DEFAULT NULL,
  `icono` varchar(20) DEFAULT NULL,
  `funcion` varchar(20) NOT NULL,
  `administrativo` tinyint(1) NOT NULL,
  `punto_de_venta` tinyint(1) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `nota_de_credito` (
  `codigo_interno` varchar(14) NOT NULL DEFAULT '',
  `codigo_factura` varchar(14) NOT NULL,
  `estado` enum('Pedido','Nota') NOT NULL,
  `fecha_creacion` datetime NOT NULL,
  `fecha_impresion` datetime DEFAULT NULL,
  `total_sin_iva` decimal(11,2) NOT NULL,
  `total_con_iva` decimal(11,2) NOT NULL,
  `iva` decimal(11,2) NOT NULL,
  `impresora` varchar(15) DEFAULT NULL,
  `numero_fiscal` varchar(14) DEFAULT NULL,
  `numero_reporte_z` varchar(10) DEFAULT NULL,
  `codigo_de_usuario` varchar(20) NOT NULL,
  `cantidad_de_articulos` int NOT NULL,
  `identificador_turno` varchar(20) NOT NULL DEFAULT '',
  `identificador_pos` varchar(10) NOT NULL,
  `codigo_interno_alternativo` varchar(14) NOT NULL DEFAULT '',
  PRIMARY KEY (`codigo_interno`),
  KEY `fecha_creacion` (`fecha_creacion`),
  KEY `impresora` (`impresora`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `credit_note_details` (
  `codigo_interno_nota_de_credito` varchar(14) NOT NULL,
  `codigo_de_articulo` varchar(50) NOT NULL,
  `cantidad` int NOT NULL,
  `devuelto` int NOT NULL DEFAULT '0',
  `precio_venta` decimal(11,2) NOT NULL DEFAULT '0.00',
  `descuento` decimal(11,2) NOT NULL DEFAULT '0.00',
  KEY `codigo_interno_nota_de_credito` (`codigo_interno_nota_de_credito`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `bank_pos_machine` (
  `fecha` date NOT NULL,
  `punto_de_venta_de_banco` varchar(120) NOT NULL,
  `lote` varchar(15) NOT NULL,
  `medio` enum('Debito','Credito','American Express') NOT NULL,
  `declarado` decimal(11,2) NOT NULL DEFAULT '0.00',
  `monto_real` decimal(11,2) NOT NULL,
  KEY `fecha` (`fecha`,`punto_de_venta_de_banco`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `price` (
  `codigo_de_articulo` varchar(50) NOT NULL,
  `monto` decimal(11,2) NOT NULL,
  `fecha` date NOT NULL,
  KEY `codigo_de_articulo` (`codigo_de_articulo`,`fecha`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `fiscal_printer` (
  `identificador` varchar(10) NOT NULL,
  `descripcion` varchar(200) NOT NULL,
  `impresora` varchar(20) NOT NULL,
  `habilitada` tinyint(1) NOT NULL DEFAULT '1',
  `reporte_z` varchar(8) NOT NULL DEFAULT '',
  `ultima_factura` varchar(14) NOT NULL DEFAULT '',
  `ultima_nota_de_credito` varchar(14) NOT NULL DEFAULT '',
  PRIMARY KEY (`identificador`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `punto_de_venta_de_banco` (
  `id` varchar(30) NOT NULL,
  `descripcion` varchar(200) DEFAULT NULL,
  `lote` varchar(15) NOT NULL,
  `identificador_pos` varchar(10) NOT NULL,
  `tipo` enum('Debito','Credito','American Express','Todas') NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `tipo_de_usuario` (
  `id` varchar(20) NOT NULL,
  `descripcion` varchar(200) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `tipo_de_usuario_puede` (
  `id_tipo_usuario` varchar(20) NOT NULL,
  `id_nodo` varchar(20) NOT NULL,
  PRIMARY KEY (`id_tipo_usuario`,`id_nodo`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COMMENT='Tipos de Usuarios';

CREATE TABLE `turno` (
  `Identificador` varchar(20) NOT NULL,
  `nombre` varchar(20) DEFAULT NULL,
  `inicio` time NOT NULL,
  `fin` time NOT NULL,
  PRIMARY KEY (`Identificador`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

CREATE TABLE `usuario` (
  `login` varchar(20) NOT NULL,
  `password` varchar(40) NOT NULL,
  `nombre` varchar(15) DEFAULT NULL,
  `apellido` varchar(15) DEFAULT NULL,
  `tipo_de_usuario_id` varchar(20) NOT NULL,
  `bloqueado` tinyint(1) NOT NULL,
  `debeCambiarPassword` tinyint(1) DEFAULT NULL,
  `puedeCambiarPassword` tinyint(1) DEFAULT NULL,
  PRIMARY KEY (`login`),
  KEY `login` (`login`,`password`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COMMENT='Usuarios';

