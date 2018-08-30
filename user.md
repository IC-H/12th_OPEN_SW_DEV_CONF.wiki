# user

회원정보 관리 table

* id : primary key
* email : 회원 고유 식별 id
* password : 회원 고유 식별 password
* created_at : 생성 날짜
* updated_at : 업데이트 날짜
* deleted_at : 삭제 날짜


>Create Table: CREATE TABLE \`user\` (<br>
  \`id\` int(6) NOT NULL AUTO_INCREMENT,<br>
  \`email\` varchar(50) NOT NULL,<br>
  \`password\` varchar(32) NOT NULL,<br>
  \`created_at\` datetime NOT NULL,<br>
  \`updated_at\` datetime DEFAULT NULL,<br>
  \`deleted_at\` datetime DEFAULT NULL,<br>
  PRIMARY KEY (\`id\`),<br>
  UNIQUE KEY \`email\` (\`email\`)<br>
) ENGINE=InnoDB DEFAULT CHARSET=utf8

<code class='sql'>
create table user(
`id` int(6) auto_increment,
`email` varchar(50) not null unique,
`password` varchar(32) not null,
`created_at` datetime not null,
`updated_at` datetime default null,
`deleted_at` datetime default null,
primary key(id)
);

</code>