```
-- 建立 DB，使用 DB
CREATE DATABASE user;
USE user;

-- 建立 Tables
CREATE TABLE roles ( 
        id INT AUTO_INCREMENT PRIMARY KEY, 
        name VARCHAR(255) NOT NULL UNIQUE 
);
CREATE TABLE permissions ( 
        id INT AUTO_INCREMENT PRIMARY KEY, 
        name VARCHAR(255) NOT NULL UNIQUE 
);
CREATE TABLE role_permissions ( 
        id INT AUTO_INCREMENT PRIMARY KEY, 
        role_id INT NOT NULL, 
        permission_id INT NOT NULL, 
        FOREIGN KEY (role_id) REFERENCES roles(id), 
        FOREIGN KEY (permission_id) REFERENCES permissions(id) 
);
CREATE TABLE users ( 
         id INT AUTO_INCREMENT PRIMARY KEY, 
         username VARCHAR(255) NOT NULL UNIQUE, 
         password VARCHAR(255) NOT NULL, 
         role_id INT NOT NULL, 
         FOREIGN KEY (role_id) REFERENCES roles(id) 
);

-- 建立 refreshTokens Table
CREATE TABLE refreshTokens (
  id INT AUTO_INCREMENT PRIMARY KEY,
  token VARCHAR(255) NOT NULL UNIQUE,
  userId INT NOT NULL,
  expiryDate DATETIME NOT NULL,
  isRevoked BOOLEAN DEFAULT FALSE,
  createdAt DATETIME DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE
);

-- 建立 Post
CREATE TABLE posts (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  createdAt DATETIME DEFAULT CURRENT_TIMESTAMP
);
-- Post Sample 資料
INSERT INTO posts (name) VALUES
('第一篇貼文'),
('第二篇貼文'),
('Kika 寫的貼文'),
('Dannnnn 好帥的筆記'),
('感謝大家來看這篇！');


-- 建立角色
INSERT INTO roles (id, name) VALUES (1, 'user'), (2, 'admin');

-- 建立權限
INSERT INTO permissions (id, name) VALUES
(1, 'read_post'),
(2, 'create_post'),
(3, 'update_post'),
(4, 'delete_post');

-- 綁定 admin 擁有全部權限
INSERT INTO role_permissions (role_id, permission_id) VALUES
(2, 1),
(2, 2),
(2, 3),
(2, 4);

-- 綁定 user 只有讀取權限
INSERT INTO role_permissions (role_id, permission_id) VALUES
(1, 1);

```