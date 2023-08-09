Welcome to the vocabhub! This page outlines the business logic and the technical details involved in functioning the app.

### Login
App currently only supports login with Google and allows user to access limited features with Guest mode.

When user launches the app for the first time, he is taken to the home screen in guest mode and if the user is
- logged in: The user stays logged in unless explicitly logged out.
- logged out: Every successful app launch will take to homescreen (in guest mode) and every third app launch takes to login screen.

### Dashboard
A new word of the day is published when the first user(past 24 hours since the word was published) comes online. 

### Explore Page
 Explore page shows a vertical scroll animation every 7 days, The animation is trigged only when the user is in Explore Tab.

### Collections 
Users can add any words to collections (private and stored on user device)


### Notifications
The app currently has three types of User notifications 

1. word of the day: Pushed to word of the day topic
2. New word: When a new word gets added to the platform
3. When the contribution status changes (approved/rejected)

Admin gets notified for all of the above along with 
1. When someone reports a bug 
2. When someone makes contribution on the platform.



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