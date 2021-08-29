Welcome to the vocabhub wiki!

### Debugging the app on the web

run app on port 63133 for googleSignIn to work

```
flutter run -d chrome --web-port 63133 
```

### Updating database(No longer required)

1. Delete Table ```temptable```
2. Import data from excel in newTable name it ```temptable```.
3. add a column id as primary key (uuid auto increment)
4. Run these queries on the table
```
-- alter table "temptable" alter examples set data type text[] using regexp_split_to_array(examples, ';')
-- alter table "temptable" alter synonyms set data type text[] using regexp_split_to_array(synonyms, ',')
-- UPDATE temptable SET meaning = '' WHERE meaning IS NULL;
```
5. Rename ```vocabsheet``` to ```backup```
6. rename the newly added table(temptable) to ```vocabsheet```.

Updated tables in order

```vocabsheet>>backup>temptable```