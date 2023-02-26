## User tableの作成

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

## 自動でupdate_atを登録する関数作成
```sql
CREATE OR REPLACE FUNCTION trigger_set_timestamp()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

## 関数のtrigger登録
```sql
CREATE TRIGGER set_timestamp
BEFORE UPDATE ON users
FOR EACH ROW
EXECUTE PROCEDURE trigger_set_timestamp();
```