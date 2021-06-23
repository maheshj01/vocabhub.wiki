Welcome to the vocabhub wiki!


1. Import data from excel 
2. add a column id as primary key (uuid auto increment)
3. Run these queries on the table
```
-- alter table "Oldsheet" alter examples set data type text[] using regexp_split_to_array(examples, ';')
-- alter table "Oldsheet" alter synonyms set data type text[] using regexp_split_to_array(synonyms, ',')
-- ALTER TABLE ONLY "Oldsheet" ALTER COLUMN meaning SET DEFAULT '';
```
3. Rename OldTable to ```OldSheet```
4. rename the newly added table to ```vocabsheet```.


