# domain_url

도메인별 url관리 테이블

~~~sql
| domain_url | CREATE TABLE `domain_url` (
  `id` int(6) unsigned NOT NULL AUTO_INCREMENT,
  `domain_id` int(6) NOT NULL COMMENT 'domain_mst 테이블의 primary key (id)',
  `url` varchar(255) NOT NULL COMMENT '해당 도메인의 url',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 |
~~~