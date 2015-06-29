[MySQL Reference Manuals](http://dev.mysql.com/doc/)

[MySQL Documentation Archive](http://dev.mysql.com/doc/index-archive.html)（包括 [5.1参考手册中文版](http://downloads.mysql.com/docs/refman-5.1-zh.html-chapter.zip)）

## [MySQL 5.6 Reference Manual](http://downloads.mysql.com/docs/refman-5.6-en.pdf)（请下载此PDF！！！）
#### Abstract - 主题指南（先来这里瞧瞧吧，有惊喜哦！！！）

### 入门
#### 2 Installing and Upgrading MySQL - 安装和升级MySQL（请细读！！！）
##### 2.1 General Installation Guidance - 通用安装指南
> ###### 2.1.1 Which MySQL Version and Distribution to Install - 安装MySQL哪个版本和发布包
 * GA版本，也称为生产或稳定版，是为了用于生产。我们推荐使用最新的GA版本！
 * 对于大多数使用情况，二进制的发布包是正确的选择。

> ###### 2.1.2 How to Get MySQL - 怎样获得MySQL
> ###### 2.1.3 Verifying Package Integrity Using MD5 Checksums or GnuPG - 使用MD5校验码或GnuPG来验证软件包的完整性
> ###### 2.1.4 Installation Layouts 安装文件的布局
 * Table 2.3, “MySQL Installation Layout for Generic Unix/Linux Binary Package”

##### 2.10 Postinstallation Setup and Testing - 安装后的设置和测试
> ###### 2.10.2 Starting the Server - 启动“服务器”
> ###### 2.10.3 Testing the Server - 测试“服务器”
> ###### 2.10.4 Securing the Initial MySQL Accounts - 安全的“初始MySQL账户”
> ###### 2.10.5 Starting and Stopping MySQL Automatically - 自动启动和停止MySQL

#### 4 MySQL Programs - MySQL程序
 * 本章对“MySQL命令行程序”进行了简要概述

#### 13 SQL Statement Syntax - SQL语句语法
##### 13.1 Data Definition Statements - 数据定义语句
> ###### 13.1.10 CREATE DATABASE - 创建“数据库”
> ###### 13.1.17 CREATE TABLE - 创建“表”
 * Physical Representation - 物理表示
 * Data Types and Attributes for Columns - 数据类型和列属性
 * Storage Engines - 存储引擎

> ###### 13.1.7 ALTER TABLE - 修改“表的结构”
 * Storage, Performance, and Concurrency Considerations - 存储、性能与并发考虑（概述了“ALTER TABLE”的背后实现机制）
 * Usage Notes - 使用注意事项（请细读！）
 * 13.1.7.3 ALTER TABLE Examples - 示例

> ###### 13.1.13 CREATE INDEX - 创建“索引”

##### 13.2 Data Manipulation Statements - 数据操作语句
> ###### 13.2.5 INSERT - 插入“新的行数据”
> ###### 13.2.9 SELECT - 检索“行数据”
> ###### 13.2.11 UPDATE - 更新“匹配的行数据”
> ###### 13.2.2 DELETE - 删除“匹配的行数据”
 * InnoDB Tables（如何一次性地删除一张大表中的很多行数据）

### 进阶
#### 8 Optimization - 优化（☆☆☆★★）
##### 8.3 Optimization and Indexes - 索引
> ###### 8.3.2 Using Primary Keys - 使用“主键”（解释了“为什么每张表都需要创建一个单独的自动递增值的列作为主键使用”的原因）