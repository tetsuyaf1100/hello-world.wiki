* table 作成  
```
CREATE SEQUENCE IF NOT EXISTS sample_surrogate_key_seq;
CREATE TABLE  IF NOT EXISTS sample (
    surrogate_key integer DEFAULT nextval('public.sample_surrogate_key_seq'::regclass) NOT NULL,
    name text,
    modified_at timestamp(6) with time zone DEFAULT CURRENT_TIMESTAMP NOT NULL
);
```
* data 追加  
```
insert into sample (name)values('aaa');
```
* column 追加  
```
ALTER TABLE sample ADD COLUMN name2 text;
```
* column 削除  
```
ALTER TABLE sample DROP COLUMN name2;
```
* column 型変更  
```
ALTER TABLE sample ALTER COLUMN name TYPE varchar;
```