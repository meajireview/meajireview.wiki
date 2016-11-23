# DataBase

## Category
|                | id          | cartegory   |
| ---------------| ------------|-------------|
|                | PK          |             |
| datatype       | varchar(50) | varchar(20) |
| NULL           | not null    | not null    |
| Auto_increment | true        |             |

## User
|                | id          | password    | name        | job         |
| ---------------| ------------|-------------|-------------|-------------|
|                | PK          |             |             |             |
| datatype       | varchar(50) | varchar(20) | varchar(10) | varchar(10) |
| NULL           | not null    |             |             |             |
| Auto_increment | true        |             |             |             |

## Menu
|                | name        | price       | Shop_id                       |
| ---------------| ------------|-------------| ------------------------------|
|                | PK          |             | foreign key REFERENCES (SHOP) |
| datatype       | varchar(50) | varchar(20) |                               |
| NULL           | not null    |             |                               |
| Auto_increment |             |             |                               |

## Shop
|                | id          | name        | phone       | delivery   | open       | category_name                 |
| ---------------| ------------|-------------| ------------|------------|------------|-------------------------------|
|                | PK          |             |             |            |            | foreign key REFERENCES (SHOP) |
| datatype       | int         | varchar(20) | varchar(15) | bool       | varchar(20)| varchar(20)                   |
| NULL           | not null    | not null    |             |            |            | not null                      |
| Auto_increment | true        |             |             |            |            |                               |

