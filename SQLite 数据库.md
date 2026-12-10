---
tags:
  - 数据库
  - SQLite
data: 2026-12-10
---
## SQLite 简介

SQLite 是一款轻量级、开源的关系型数据库。它不需要单独运行数据库服务器，通常将数据存储在一个文件中，适合嵌入式应用、桌面软件和小型项目。

SQLite 使用 SQL 管理和查询数据，并支持事务、索引等常见功能。它安装和维护简单、资源占用少；对于高并发或需要集中管理的大型应用，则可以考虑客户端/服务器型数据库。


## SQLite 安装

```bash
sudo apt install sqlite
```

## SQLite 基础

### 创建数据库

SQLite 没有单独的“创建数据库”语句。打开或连接不存在的数据库文件时，数据库会自动创建：

```bash
sqlite3 my_database.db
```

在 sqlite3 命令行中查看已打开的数据库或退出：

```sql
.database
.exit
```

内存数据库：

```bash
sqlite3 :memory:
```

### 创建表

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    age INTEGER,
    email TEXT UNIQUE,
    created_at TEXT DEFAULT CURRENT_TIMESTAMP
);
```

常用数据类型：`INTEGER`、`REAL`、`TEXT`、`BLOB` 和 `NUMERIC`。

查看表结构：

```sql
.table
.schema users
PRAGMA table_info(users);
```

### 添加数据

```sql
INSERT INTO users (name, age, email)
VALUES ('张三', 25, 'zhangsan@example.com');

INSERT INTO users (name, age, email)
VALUES
    ('李四', 30, 'lisi@example.com'),
    ('王五', 28, 'wangwu@example.com');
```

### 查询数据

#### 基本查询与条件

```sql
-- 查询全部列
SELECT * FROM users;

-- 查询指定列，并通过 AS 为列设置别名
SELECT name AS 姓名, age AS 年龄 FROM users;

-- 条件查询
SELECT * FROM users WHERE age >= 25;

-- 多个条件：AND 表示同时满足，OR 表示满足任意一个
SELECT * FROM users
WHERE age >= 25 AND age <= 30;

-- IN 查询；等价于多次使用 OR
SELECT * FROM users
WHERE age IN (25, 28, 30);

-- 范围查询和模糊查询
SELECT * FROM users
WHERE age BETWEEN 25 AND 30
  AND name LIKE '张%';

-- IS NULL 和 IS NOT NULL 专门用于判断空值
SELECT * FROM users WHERE email IS NULL;
SELECT * FROM users WHERE email IS NOT NULL;

-- 去重
SELECT DISTINCT age FROM users;
```

常用条件：`=、!=、>、>=、<、<=、AND、OR、NOT、IN、BETWEEN、LIKE、IS NULL、IS NOT NULL`。

其中，`LIKE` 中的 `_` 匹配一个字符，`%` 匹配任意长度的字符；查询包含特殊字符时可使用 `ESCAPE`。

#### 排序与限制

```sql
-- DESC 表示降序，ASC 表示升序，默认是 ASC
SELECT * FROM users ORDER BY age DESC;

-- 多列排序：先按年龄降序，年龄相同时按姓名升序
SELECT * FROM users
ORDER BY age DESC, name ASC;

-- 限制返回数量：返回前 10 条记录
SELECT * FROM users LIMIT 10;

-- 先跳过 5 条，再返回 10 条，常用于分页
SELECT * FROM users LIMIT 10 OFFSET 5;

-- 分页写法等价于 LIMIT 10 OFFSET 5
SELECT * FROM users LIMIT 5, 10;
```

`LIMIT` 控制返回的记录数量，`OFFSET` 控制跳过的记录数量。执行分页时应结合 `ORDER BY` 固定排序规则，否则各页的结果可能不稳定。

#### 分组与过滤分组

```sql
-- 按年龄分组，并统计每个年龄的人数
SELECT age, COUNT(*) AS count
FROM users
GROUP BY age;

-- 按姓名和年龄分组
SELECT name, age, COUNT(*) AS count
FROM users
GROUP BY name, age;

-- HAVING 用于过滤分组结果，只保留人数不少于 2 的分组
SELECT age, COUNT(*) AS count
FROM users
GROUP BY age
HAVING COUNT(*) >= 2;

-- 分组后排序，使人数最多的组排在前面
SELECT age, COUNT(*) AS count
FROM users
GROUP BY age
HAVING COUNT(*) >= 2
ORDER BY count DESC;
```

- `WHERE` 在分组前过滤原始记录。
- `GROUP BY` 按指定列将记录分组。
- `HAVING` 在分组后过滤分组结果，可以使用聚合函数。
- 查询列中未使用聚合函数的列，通常应出现在 `GROUP BY` 中。

#### 完整查询子句顺序

执行逻辑大致按照以下顺序：先使用 `FROM` 确定数据源，再用 `WHERE` 过滤，使用 `GROUP BY` 分组，使用 `HAVING` 过滤分组，再用 `ORDER BY` 排序，最后用 `LIMIT` 限制记录数。

```sql
SELECT age, COUNT(*) AS count
FROM users
WHERE age >= 25
GROUP BY age
HAVING COUNT(*) >= 2
ORDER BY count DESC, age ASC
LIMIT 10;
```

### 更新数据

```sql
UPDATE users
SET age = 26, email = 'new@example.com'
WHERE name = '张三';
```

未使用 `WHERE` 时会更新表中的全部记录。

### 删除数据

删除满足条件的记录：

```sql
DELETE FROM users
WHERE name = '王五';
```

删除全部记录但保留表结构：

```sql
DELETE FROM users;
```

删除整张表：

```sql
DROP TABLE IF EXISTS users;
```

### 修改表结构

```sql
-- 重命名表
ALTER TABLE users RENAME TO customers;

-- 添加列
ALTER TABLE users ADD COLUMN phone TEXT;

-- 重命名列（新版 SQLite 支持）
ALTER TABLE users RENAME COLUMN phone TO mobile;
```


