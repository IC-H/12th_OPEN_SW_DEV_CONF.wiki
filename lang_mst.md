# lang_mst
언어 관리 master table

~~~sql
CREATE TABLE IF NOT EXISTS `yummy_spam`.`lang_mst` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `language` VARCHAR(45) NULL COMMENT '언어 종류 ex) ko, en, ja',
  PRIMARY KEY (`id`),
  UNIQUE INDEX `language_UNIQUE` (`language` ASC) VISIBLE)
ENGINE = InnoDB
~~~