# user_url

유저별 url관리 테이블

* id : primary key
* user_id : user 테이블의 primary key (id)
* user_url : domain_url 테이블의 primary key (id)

>Create Table: CREATE TABLE \`user_url\` (<br>
  \`id\` int(6) NOT NULL AUTO_INCREMENT,<br>
  \`user_id\` int(6) NOT NULL,<br>
  \`user_url\` int(6) NOT NULL,<br>
  PRIMARY KEY (\`id\`),<br>
  UNIQUE KEY \`user_id\` (\`user_id\`,\`user_url\`)<br>
) ENGINE=InnoDB DEFAULT CHARSET=utf8


<code class='sql'>
create table user_url(
`id` int(6) auto_increment,
`user_id` int(6) not null,
`user_url` int(6) not null,
primary key(id)
);
alter table `user_url`
add unique key (user_id, user_url);
</code>