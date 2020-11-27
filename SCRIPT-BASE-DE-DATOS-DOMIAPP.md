-- phpMyAdmin SQL Dump
-- version 4.8.4
-- https://www.phpmyadmin.net/
--
-- Host: btmpb7wisqt3ydcps71x-mysql.services.clever-cloud.com:3306
-- Generation Time: Nov 27, 2020 at 12:29 AM
-- Server version: 8.0.15-5
-- PHP Version: 7.2.34

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `btmpb7wisqt3ydcps71x`
--

-- --------------------------------------------------------

--
-- Table structure for table `farmacia`
--

CREATE TABLE `farmacia` (
  `id_farmacia` bigint(100) NOT NULL,
  `nombre` varchar(111) NOT NULL,
  `correo` varchar(20) NOT NULL,
  `contraseña` varchar(20) NOT NULL,
  `nit` int(10) NOT NULL,
  `rol` varchar(111) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL DEFAULT 'Farmacia'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

--
-- Dumping data for table `farmacia`
--

INSERT INTO `farmacia` (`id_farmacia`, `nombre`, `correo`, `contraseña`, `nit`, `rol`) VALUES
(1, 'AthenaSS', 'farmaciaAthenaSS@cor', 'athenasiempre', 1232, 'Farmacia'),
(2, 'DomiAppCM', 'domiappcm@gmail.com', 'domiapp', 1355, 'Farmacia'),
(3, 'ThanatosSS', 'thanathoss@gmail.com', 'thanatosmeta', 1135, 'Farmacia'),
(8, 'asdsadsa', 'asdsadaAthenaSS@cor', 'asdfasiempre', 1232, 'Farmacia'),
(9, 'sadsadsada', 'asdsadaAthenaSS@cor', 'asdfasiempre', 1232, 'Farmacia');

-- --------------------------------------------------------

--
-- Table structure for table `favoritos`
--

CREATE TABLE `favoritos` (
  `id_favoritos` bigint(100) NOT NULL,
  `fecha` datetime NOT NULL,
  `orden_historial` varchar(100) NOT NULL,
  `documento_formula` varchar(700) NOT NULL,
  `id_pedido` int(100) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

-- --------------------------------------------------------

--
-- Table structure for table `historial`
--

CREATE TABLE `historial` (
  `id_pedido` bigint(100) NOT NULL,
  `documento_formula` mediumblob NOT NULL,
  `fecha` datetime NOT NULL,
  `id_historial` bigint(100) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

-- --------------------------------------------------------

--
-- Table structure for table `pedido`
--

CREATE TABLE `pedido` (
  `id_pedido` bigint(100) NOT NULL,
  `direccion` varchar(100) NOT NULL,
  `documento_formula` varchar(700) NOT NULL,
  `id_usuario` bigint(100) NOT NULL,
  `nombre_farmacia` varchar(111) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

--
-- Dumping data for table `pedido`
--

INSERT INTO `pedido` (`id_pedido`, `direccion`, `documento_formula`, `id_usuario`, `nombre_farmacia`) VALUES
(1, '1456899587', 'hola.png', 1, 'AthenaSS'),
(2, '14568995', 'hola.png', 2, 'AthenaS'),
(3, '1456', 'hola.png', 1, 'HypnosSS');

-- --------------------------------------------------------

--
-- Table structure for table `usuario_cliente`
--

CREATE TABLE `usuario_cliente` (
  `id_usuario` bigint(255) NOT NULL,
  `correo` varchar(100) NOT NULL,
  `contraseña` varchar(100) NOT NULL,
  `nombre` varchar(111) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL,
  `rol` varchar(10) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL DEFAULT 'Usuario'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

--
-- Dumping data for table `usuario_cliente`
--

INSERT INTO `usuario_cliente` (`id_usuario`, `correo`, `contraseña`, `nombre`, `rol`) VALUES
(1, 'pipedim03@gmail.com', 'felipealvarez', 'Felipe', 'Usuario'),
(2, '2631425juan@gmail.com', 'juangarcia', 'Juan José', 'Usuario'),
(3, 'alejandroguerraorrego@gmail.com', 'alejoguerra', 'Alejandro', 'Usuario'),
(4, 'oscaraventuras@gmail', 'oscarbd', 'Derly', 'Usuario'),
(5, 'derlyaventuras@gmail', 'derlyabd', 'Óscar', 'Usuario'),
(6, 'asdsadpip@l.com', 'fsadsadsad', 'Test', 'Usuario'),
(7, 'pipelog@gmail', 'logstate', 'TEST', 'Usuario');

--
-- Indexes for dumped tables
--

--
-- Indexes for table `farmacia`
--
ALTER TABLE `farmacia`
  ADD PRIMARY KEY (`id_farmacia`),
  ADD KEY `nombre` (`nombre`);

--
-- Indexes for table `favoritos`
--
ALTER TABLE `favoritos`
  ADD PRIMARY KEY (`id_favoritos`),
  ADD KEY `id_pedido` (`id_pedido`),
  ADD KEY `documento_formula` (`documento_formula`);

--
-- Indexes for table `historial`
--
ALTER TABLE `historial`
  ADD PRIMARY KEY (`id_historial`),
  ADD KEY `fk-historial-pedido` (`id_pedido`);

--
-- Indexes for table `pedido`
--
ALTER TABLE `pedido`
  ADD PRIMARY KEY (`id_pedido`),
  ADD UNIQUE KEY `nombre_farmacia` (`nombre_farmacia`),
  ADD KEY `id_usuario` (`id_usuario`),
  ADD KEY `documento_formula` (`documento_formula`);

--
-- Indexes for table `usuario_cliente`
--
ALTER TABLE `usuario_cliente`
  ADD PRIMARY KEY (`id_usuario`),
  ADD KEY `nombre` (`nombre`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `farmacia`
--
ALTER TABLE `farmacia`
  MODIFY `id_farmacia` bigint(100) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=10;

--
-- AUTO_INCREMENT for table `favoritos`
--
ALTER TABLE `favoritos`
  MODIFY `id_favoritos` bigint(100) NOT NULL AUTO_INCREMENT;

--
-- AUTO_INCREMENT for table `historial`
--
ALTER TABLE `historial`
  MODIFY `id_historial` bigint(100) NOT NULL AUTO_INCREMENT;

--
-- AUTO_INCREMENT for table `pedido`
--
ALTER TABLE `pedido`
  MODIFY `id_pedido` bigint(100) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=4;

--
-- AUTO_INCREMENT for table `usuario_cliente`
--
ALTER TABLE `usuario_cliente`
  MODIFY `id_usuario` bigint(255) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=8;

--
-- Constraints for dumped tables
--

--
-- Constraints for table `favoritos`
--
ALTER TABLE `favoritos`
  ADD CONSTRAINT `favoritos_ibfk_1` FOREIGN KEY (`id_favoritos`) REFERENCES `historial` (`id_historial`);

--
-- Constraints for table `historial`
--
ALTER TABLE `historial`
  ADD CONSTRAINT `fk-historial-pedido` FOREIGN KEY (`id_pedido`) REFERENCES `pedido` (`id_pedido`) ON DELETE RESTRICT ON UPDATE CASCADE;

--
-- Constraints for table `pedido`
--
ALTER TABLE `pedido`
  ADD CONSTRAINT `pedido_ibfk_1` FOREIGN KEY (`id_usuario`) REFERENCES `usuario_cliente` (`id_usuario`);
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
