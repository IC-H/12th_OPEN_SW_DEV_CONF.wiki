# domain_url

도메인별 url관리 테이블

* id : primary key
* domain_id : domain_mst 테이블의 primary key (id)
* url : 해당 도메인의 url

>Create Table: CREATE TABLE \`domain_url\` (<br>
  \`id\` int(6) unsigned NOT NULL AUTO_INCREMENT,<br>
  \`doamin_id\` int(6) NOT NULL,<br>
  \`url\` varchar(255) NOT NULL,<br>
  PRIMARY KEY (\`id\`)<br>
) ENGINE=InnoDB DEFAULT CHARSET=utf8<br>

<code class='sql'>
create table domain_url(
`id` int(6) unsigned auto_increment,
`doamin_id` int(6) not null,
`url` varchar(255) not null,
primary key(id)
);
</code>