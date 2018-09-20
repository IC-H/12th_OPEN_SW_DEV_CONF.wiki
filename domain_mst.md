# domain_mst

도메인 관리 master table

~~~sql
CREATE TABLE IF NOT EXISTS `yummy_spam`.`domain_mst` (
  `id` INT(6) UNSIGNED NOT NULL AUTO_INCREMENT,
  `domain` VARCHAR(50) NOT NULL COMMENT '도메인 주소',
  PRIMARY KEY (`id`),
  UNIQUE INDEX `domain_UNIQUE` (`domain` ASC) VISIBLE)
ENGINE = InnoDB
~~~