# domain_mst

도메인 관리 master table

* id : primary key
* domain : 도메인 주소

>Create Table: CREATE TABLE \`domain_mst\` (<br>
  \`id\` int(6) unsigned NOT NULL AUTO_INCREMENT,<br>
  \`domain\` varchar(50) NOT NULL,<br>
  PRIMARY KEY (\`id\`),<br>
  UNIQUE KEY \`domain\` (\`domain\`)<br>
) ENGINE=InnoDB DEFAULT CHARSET=utf8<br>


<code class='sql'>
create table domain_mst(
`id` int(6) unsigned auto_increment,
`domain` varchar(50) not null unique,
primary key(id)
);

</code>