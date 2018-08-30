# user_url

유저별 url관리 테이블

~~~sql
| user_url | CREATE TABLE `user_url` (
  `id` int(6) NOT NULL AUTO_INCREMENT,
  `user_id` int(6) NOT NULL COMMENT 'user 테이블의 primary key (id)',
  `user_url` int(6) NOT NULL COMMENT 'domain_url 테이블의 primary key (id)',
  PRIMARY KEY (`id`),
  UNIQUE KEY `user_id` (`user_id`,`user_url`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 |
~~~