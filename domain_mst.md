# domain_mst

도메인 관리 master table

~~~sql
| domain_mst | CREATE TABLE `domain_mst` (
  `id` int(6) unsigned NOT NULL AUTO_INCREMENT,
  `domain` varchar(50) NOT NULL COMMENT '도메인 주소',
  PRIMARY KEY (`id`),
  UNIQUE KEY `domain` (`domain`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 |
~~~