# user

회원정보 관리 table

~~~~sql
CREATE TABLE IF NOT EXISTS `yummy_spam`.`user` (
  `id` INT(6) UNSIGNED NOT NULL AUTO_INCREMENT,
  `email` VARCHAR(50) NOT NULL COMMENT '회원 고유 식별 id',
  `password` VARCHAR(128) NOT NULL COMMENT '회원 고유 식별 password',
  `created_at` DATETIME NOT NULL COMMENT '생성 날짜',
  `updated_at` DATETIME NULL DEFAULT NULL COMMENT '업데이트 날짜',
  `deleted_at` DATETIME NULL DEFAULT NULL COMMENT '삭제 날짜',
  PRIMARY KEY (`id`),
  UNIQUE INDEX `email_UNIQUE` (`email` ASC) VISIBLE)
ENGINE = InnoDB
~~~~