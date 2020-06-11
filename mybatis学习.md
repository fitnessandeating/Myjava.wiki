# 第一个mybatis程序
 ## 1、搭建数据库
`CREATE DATABASE `mybatis`;`
`USE `mybatis`;`
`CREATE TABLE `user`(`
	``id` INT PRIMARY KEY AUTO_INCREMENT,`
	``username` VARCHAR(30),`
	``password` VARCHAR(30)`
`)ENGINE =INNODB DEFAULT CHARSET=utf8;`
`INSERT INTO `user`(`id`,`username`,`password`)VALUES(1,'东小寺','12345');`
`INSERT INTO `user`(`id`,`username`,`password`)VALUES(2,'东中寺','123456');`
`INSERT INTO `user`(`id`,`username`,`password`)VALUE(3,'东大寺','1234567');`
`SELECT * FROM `user`;`
## 2、创建一个普通的maven项目
### 导入依赖包
 `<dependencies>`
        `<!--mysql驱动-->`
        `<dependency>`
            `<groupId>mysql</groupId>`
            `<artifactId>mysql-connector-java</artifactId>`
            `<version>5.1.47</version>`
        `</dependency>`
        `<!--mybatis-->`
        `<dependency>`
            `<groupId>org.mybatis</groupId>`
            `<artifactId>mybatis</artifactId>`
            `<version>3.5.2</version>`
        `</dependency>`
        `<!--junit-->`
        `<dependency>`
            `<groupId>junit</groupId>`
            `<artifactId>junit</artifactId>`
            `<version>4.12</version>`
        `</dependency>`
    `</dependencies>`