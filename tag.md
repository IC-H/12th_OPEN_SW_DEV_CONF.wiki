# tag
html tag master table

~~~sql
CREATE TABLE IF NOT EXISTS `yummy_spam`.`tag` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `tag` VARCHAR(45) NULL COMMENT 'Html tag',
  PRIMARY KEY (`id`),
  UNIQUE INDEX `tag_UNIQUE` (`tag` ASC) VISIBLE)
ENGINE = InnoDB
~~~