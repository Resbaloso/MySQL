-- -----------------------------------------------------
-- CREACIÓN DE LA BASE DE DATOS Y SUS RESPECTIVAS TABLAS:
-- -----------------------------------------------------

-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema Examen
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema Examen
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `Examen` ;
USE `Examen` ;

-- -----------------------------------------------------
-- Table `Examen`.`veterinario`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `Examen`.`veterinario` (
  `id` INT NOT NULL,
  `nombre` VARCHAR(45) NOT NULL,
  `apellido` VARCHAR(45) NOT NULL,
  `especialidad` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `Examen`.`tratamiento`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `Examen`.`tratamiento` (
  `id` INT NOT NULL,
  `nombre_tratamiento` VARCHAR(45) NOT NULL,
  `descripción` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `Examen`.`detalle_consulta`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `Examen`.`detalle_consulta` (
  `id` INT NOT NULL,
  `mascota_fk` INT NOT NULL,
  `propietario_fk` INT NOT NULL,
  `veterinario_fk` INT NOT NULL,
  `tratamiento_fk` INT NOT NULL,
  `fecha` VARCHAR(45) NOT NULL,
  `precio` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_detalle_consulta_1_idx` (`mascota_fk` ASC) VISIBLE,
  INDEX `fk_detalle_consulta_2_idx` (`propietario_fk` ASC) VISIBLE,
  INDEX `fk_detalle_consulta_3_idx` (`veterinario_fk` ASC) VISIBLE,
  INDEX `fk_detalle_consulta_4_idx` (`tratamiento_fk` ASC) VISIBLE,
  CONSTRAINT `fk_detalle_consulta_1`
    FOREIGN KEY (`mascota_fk`)
    REFERENCES `Examen`.`mascota` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_detalle_consulta_2`
    FOREIGN KEY (`propietario_fk`)
    REFERENCES `Examen`.`propietario` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_detalle_consulta_3`
    FOREIGN KEY (`veterinario_fk`)
    REFERENCES `Examen`.`veterinario` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_detalle_consulta_4`
    FOREIGN KEY (`tratamiento_fk`)
    REFERENCES `Examen`.`tratamiento` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `Examen`.`consulta`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `Examen`.`consulta` (
  `id` INT NOT NULL,
  `detalle_consulta_fk` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_consulta_1_idx` (`detalle_consulta_fk` ASC) VISIBLE,
  CONSTRAINT `fk_consulta_1`
    FOREIGN KEY (`detalle_consulta_fk`)
    REFERENCES `Examen`.`detalle_consulta` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `Examen`.`mascota`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `Examen`.`mascota` (
  `id` INT NOT NULL,
  `nombre` VARCHAR(45) NOT NULL,
  `especie` VARCHAR(45) NOT NULL,
  `raza` VARCHAR(45) NOT NULL,
  `edad` VARCHAR(45) NOT NULL,
  `consultas_fk` INT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_mascota_1_idx` (`consultas_fk` ASC) VISIBLE,
  CONSTRAINT `fk_mascota_1`
    FOREIGN KEY (`consultas_fk`)
    REFERENCES `Examen`.`consulta` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `Examen`.`propietario`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `Examen`.`propietario` (
  `id` INT NOT NULL,
  `nombre` VARCHAR(45) NOT NULL,
  `apellido` VARCHAR(45) NOT NULL,
  `telefono` VARCHAR(45) NOT NULL,
  `mascota_fk` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_propietario_1_idx` (`mascota_fk` ASC) VISIBLE,
  CONSTRAINT `fk_propietario_1`
    FOREIGN KEY (`mascota_fk`)
    REFERENCES `Examen`.`mascota` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;

-- -----------------------------------------------------
-- INSERT INTO DE LA INFORMACIÓN A LAS TABLAS:
-- -----------------------------------------------------

USE `Examen`;

SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;

-- -----------------------------------------------------
-- INSERT veterinario
-- -----------------------------------------------------
INSERT INTO `Examen`.`veterinario` (`id`, `nombre`, `apellido`, `especialidad`) VALUES
(1, 'Carlos', 'Gómez', 'General'),
(2, 'Ana', 'Pérez', 'Cirugía'),
(3, 'Luis', 'Martínez', 'Odontología'),
(4, 'María', 'López', 'Dermatología'),
(5, 'Jorge', 'Hernández', 'Neurología'),
(6, 'Laura', 'Díaz', 'Cardiología'),
(7, 'Pedro', 'Ramírez', 'General'),
(8, 'Sofía', 'Torres', 'Cirugía'),
(9, 'Diego', 'Flores', 'Oncología'),
(10, 'Lucía', 'Rivera', 'Fisioterapia'),
(11, 'Andrés', 'García', 'Oftalmología'),
(12, 'Valentina', 'Cruz', 'General'),
(13, 'Fernando', 'Ortiz', 'Nutrición'),
(14, 'Marta', 'Silva', 'Dermatología'),
(15, 'Javier', 'Reyes', 'Exóticos'),
(16, 'Camila', 'Morales', 'General'),
(17, 'Ricardo', 'Herrera', 'Cirugía'),
(18, 'Isabella', 'Medina', 'Cardiología'),
(19, 'Gabriel', 'Castro', 'Odontología'),
(20, 'Daniela', 'Vargas', 'General');

-- -----------------------------------------------------
-- INSERT tratamiento
-- -----------------------------------------------------
INSERT INTO `Examen`.`tratamiento` (`id`, `nombre_tratamiento`, `descripción`) VALUES
(1, 'Vacunación Múltiple', 'Vacuna anual preventiva'),
(2, 'Desparasitación', 'Tratamiento interno y externo'),
(3, 'Limpieza Dental', 'Eliminación de sarro bajo anestesia'),
(4, 'Esterilización', 'Cirugía preventiva'),
(5, 'Tratamiento Antialérgico', 'Inyecciones para alergia estacional'),
(6, 'Curación de Herida', 'Limpieza y sutura de herida superficial'),
(7, 'Quimioterapia', 'Sesión de tratamiento oncológico'),
(8, 'Terapia Física', 'Rehabilitación post-operatoria'),
(9, 'Corte de Uñas', 'Mantenimiento estético y salud'),
(10, 'Tratamiento Otitis', 'Limpieza y gotas óticas'),
(11, 'Radiografía', 'Toma de placas de rayos X'),
(12, 'Ecografía', 'Revisión de órganos internos'),
(13, 'Fluidoterapia', 'Hidratación intravenosa'),
(14, 'Extracción Dental', 'Retiro de pieza dental dañada'),
(15, 'Tratamiento Sarna', 'Baños medicados y pomadas'),
(16, 'Castración', 'Cirugía de castración masculina'),
(17, 'Consulta Nutricional', 'Diseño de dieta específica'),
(18, 'Análisis de Sangre', 'Examen de laboratorio completo'),
(19, 'Cirugía Ortopédica', 'Corrección de fractura'),
(20, 'Control Antirrábico', 'Aplicación de vacuna contra la rabia');

-- -----------------------------------------------------
-- INSERT consulta
-- -----------------------------------------------------
INSERT INTO `Examen`.`consulta` (`id`, `detalle_consulta_fk`) VALUES
(1, 1),
(2, 2),
(3, 3),
(4, 4),
(5, 5),
(6, 6),
(7, 7),
(8, 8),
(9, 9),
(10, 10),
(11, 11),
(12, 12),
(13, 13),
(14, 14),
(15, 15),
(16, 16),
(17, 17),
(18, 18),
(19, 19),
(20, 20);

-- -----------------------------------------------------
-- INSERT mascota
-- -----------------------------------------------------
INSERT INTO `Examen`.`mascota` (`id`, `nombre`, `especie`, `raza`, `edad`, `consultas_fk`) VALUES
(1, 'Max', 'Perro', 'Labrador', '3 años', 1),
(2, 'Luna', 'Gato', 'Siamés', '2 años', 2),
(3, 'Toby', 'Perro', 'Pug', '5 meses', 3),
(4, 'Bella', 'Perro', 'Poodle', '4 años', 4),
(5, 'Simba', 'Gato', 'Mestizo', '1 año', 5),
(6, 'Rocky', 'Perro', 'Bulldog', '2 años', 6),
(7, 'Mia', 'Gato', 'Persa', '3 años', 7),
(8, 'Coco', 'Perro', 'Chihuahua', '6 años', 8),
(9, 'Zeus', 'Perro', 'Pastor Alemán', '4 años', 9),
(10, 'Nala', 'Gato', 'Angora', '2 años', 10),
(11, 'Kira', 'Perro', 'Husky', '1 año', 11),
(12, 'Lola', 'Perro', 'Beagle', '3 años', 12),
(13, 'Oliver', 'Gato', 'Mestizo', '8 meses', 13),
(14, 'Thor', 'Perro', 'Golden Retriever', '5 años', 14),
(15, 'Chloe', 'Gato', 'Esfinge', '4 años', 15),
(16, 'Bimba', 'Perro', 'Mestizo', '2 años', 16),
(17, 'Milo', 'Gato', 'Siamés', '3 años', 17),
(18, 'Bruno', 'Perro', 'Boxer', '7 años', 18),
(19, 'Nina', 'Perro', 'Dálmata', '1 año', 19),
(20, 'Garfield', 'Gato', 'Mestizo', '5 años', 20);

-- -----------------------------------------------------
-- INSERT propietario
-- -----------------------------------------------------
INSERT INTO `Examen`.`propietario` (`id`, `nombre`, `apellido`, `telefono`, `mascota_fk`) VALUES
(1, 'Alejandro', 'Ruiz', '3151234567', 1),
(2, 'Blanca', 'Soto', '3109876543', 2),
(3, 'Cristian', 'Méndez', '3205554433', 3),
(4, 'Diana', 'Paredes', '3112223344', 4),
(5, 'Eduardo', 'Ríos', '3146667788', 5),
(6, 'Fabiola', 'Campos', '3189990011', 6),
(7, 'Gustavo', 'Vega', '3001112233', 7),
(8, 'Hilda', 'Navarro', '3014445566', 8),
(9, 'Ignacio', 'Cortés', '3027778899', 9),
(10, 'Juliana', 'Molina', '3042221100', 10),
(11, 'Kevin', 'Suárez', '3158889900', 11),
(12, 'Lorena', 'Blanco', '3104443322', 12),
(13, 'Mauricio', 'Salinas', '3209998877', 13),
(14, 'Natalia', 'Guzmán', '3116665544', 14),
(15, 'Óscar', 'Peña', '3143332211', 15),
(16, 'Patricia', 'Cárdenas', '3187776655', 16),
(17, 'Quintín', 'Escobar', '3005556677', 17),
(18, 'Rosa', 'Valdez', '3012223344', 18),
(19, 'Santiago', 'León', '3021110099', 19),
(20, 'Teresa', 'Arias', '3049998877', 20);

-- -----------------------------------------------------
-- INSERT detalle_consulta
-- -----------------------------------------------------
INSERT INTO `Examen`.`detalle_consulta` (`id`, `mascota_fk`, `propietario_fk`, `veterinario_fk`, `tratamiento_fk`, `fecha`, `precio`) VALUES
(1, 1, 1, 1, 1, '10/01/2026', '85000'),
(2, 2, 2, 2, 4, '15/01/2026', '150000'),
(3, 3, 3, 3, 3, '20/01/2026', '120000'),
(4, 4, 4, 4, 5, '05/02/2026', '60000'),
(5, 5, 5, 5, 2, '10/02/2026', '45000'),
(6, 6, 6, 6, 8, '18/02/2026', '95000'),
(7, 7, 7, 7, 1, '22/02/2026', '85000'),
(8, 8, 8, 8, 6, '01/03/2026', '55000'),
(9, 9, 9, 9, 7, '12/03/2026', '250000'),
(10, 10, 10, 10, 8, '15/03/2026', '90000'),
(11, 11, 11, 11, 9, '20/03/2026', '25000'),
(12, 12, 12, 12, 2, '02/04/2026', '45000'),
(13, 13, 13, 13, 17, '08/04/2026', '70000'),
(14, 14, 14, 14, 5, '15/04/2026', '65000'),
(15, 15, 15, 15, 2, '22/04/2026', '45000'),
(16, 16, 16, 16, 1, '05/05/2026', '85000'),
(17, 17, 17, 17, 16, '12/05/2026', '130000'),
(18, 18, 18, 18, 11, '18/05/2026', '110000'),
(19, 19, 19, 19, 14, '25/05/2026', '160000'),
(20, 20, 20, 20, 20, '30/05/2026', '40000');

SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;

-- -----------------------------------------------------
-- CONSULTAS:
-- -----------------------------------------------------

-- -----------------------------------------------------
-- 1. Mascotas y propietarios:
-- -----------------------------------------------------

select m.nombre, m.raza, m.especie, concat(p.nombre, " ", p.apellido) as nombre_propietario from mascota m left join propietario p on p.mascota_fk=m.id;


-- -----------------------------------------------------
-- 2. Veterinarios por especialidad
-- -----------------------------------------------------
