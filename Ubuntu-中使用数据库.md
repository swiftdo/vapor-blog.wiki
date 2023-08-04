## 安装

```sh
$ sudo apt update
$ sudo apt install postgresql postgresql-client postgresql-contrib 
$ sudo service postgresql start # 启动
```

## 登录 psql

先切换到 Linux 用户 postgres，并执行 psql

```
$ sudo -u postgres psql # 进入控制台， \q(退出) \l（查看所有数据库） \d (查看表) \du(查看所有用户) \password vapor(修改用户密码)
```

## 创建用户和数据库

```
$ CREATE USER vapordbuser WITH PASSWORD '*****' # 创建用户数据库
$ CREATE DATABASE blogdb OWNER vapordbuser; # 创建数据库
$ GRANT ALL PRIVILEGES ON DATABASE blogdb TO vapordbuser; # 将blogdb数据库的所有权限都赋予vapordbuser
```
