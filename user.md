# user

회원정보 관리 table

~~~~sql
| user  | CREATE TABLE `user` (
  `id` int(6) NOT NULL AUTO_INCREMENT,
  `email` varchar(50) NOT NULL COMMENT '회원 고유 식별 id',
  `password` varchar(128) NOT NULL COMMENT '회원 고유 식별 password',
  `created_at` datetime NOT NULL COMMENT '생성 날짜',
  `updated_at` datetime DEFAULT NULL COMMENT '업데이트 날짜',
  `deleted_at` datetime DEFAULT NULL COMMENT '삭제 날짜',
  PRIMARY KEY (`id`),
  UNIQUE KEY `email` (`email`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 |
~~~~