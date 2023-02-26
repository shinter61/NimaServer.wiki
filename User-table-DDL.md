User table　の作成

```SQL
CREATE TABLE users (
  id SERIAL NOT NULL,
  name varchar(255) NOT NULL,
  rating int DEFAULT 1000 NOT NULL,
  password varchar(255) NOT NULL,
  updated_at TIMESTAMP,
  PRIMARY KEY(id)
);
```