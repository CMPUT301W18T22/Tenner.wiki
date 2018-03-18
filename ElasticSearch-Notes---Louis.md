ElasticSearchController.java - Don't touch

LoginActivity.java - The search and add functionality for user and task entities are up.
Currently for search the queries are nothing special and grab all tasks and users.
Demo code in the oncreate and the functions are below oncreate for use.

Task.java - Thinking of using the date as the task ID.
Removed photos for now as we need to figure out how those will be done.

User.java - Removed photos for now as we need to figure out how those will be done.

Status.java - I added this new class to deal with task status enumerations.

app.gradle - reference my app.gradle as I added the jest http client needed to run elastic search queries 
             ->
             I added "compile 'io.searchbox:jest-droid:2.0.1'" in dependencies.

Ignore below**********

https://www.programcreek.com/java-api-examples/?api=io.searchbox.client.JestClient

{include=[*.jar],dir=libs}