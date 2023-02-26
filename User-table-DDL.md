```SQL
CREATE TABLE users (
  id int AUTO_INCREMENT NOT NULL PRIMARY KEY,
  name varchar(255) NOT NULL,
  rating int DEFAULT 1000 NOT NULL,
  password varchar(255) NOT NULL,
  updated_at TIMESTAMP,
);
```