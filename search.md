Welcome to the Project1 wiki!
Search 
# Back end
We need two functions to complete the mentioned below.
The first function is userhome from which contains the search bar logout button and the results of the search intended.
In the search, we have two main tasks to perform. They are
* On the home page, we have to display the books we have available in the database.
* The second task is to insert a search bar that can search the book based on the different attributes of the book
## performing the first task
we have to use the SQLAlchemy query to select all the books from the database.
* The query in the SQL would look like the "**Select * form book**" if the table name in the books.
Using the SQLAlchemy the query "**books = books.query.all()**" which will fetch all the books with details.
Then the data is given to the HTML page which renders into the web browser.
## Performing the second task
We have to use the select query to figure out the result and we also have to know from which attribute the searching is done. For example, in the search bar weather, the name is given or the author is given or the ISBN number is given and so on so forth.
* We have to run a couple of queries to get the result from the table 
* For example, if the name is given then we have to start searching by the querying with the ISBN number with the command "**book = books.query.filterby(ISBN_number = form-data)**"
* as the result would yield null we can move on to the next query i.e., query with the name of the book with the command 
"**book = books.query.filterby(ISBN_number = form-data)**" this would yield the result and which can be shown on the home page of the webserver.
Through these ideas, the two tasks of creating the home page and searching for the results can be done.

# Front end
In the front end, we can use the single HTML page that can be used as the userhome and on the same page we can display the result of the searches made.
we can maintain a uniform styling format using one CSS file to improve the appealing nature to the end-user.

# Data model:
The data model used is the **books table** which contains the details of the books that can be used in the queries in the back-end.

# Testing
when someone obtains our code to test my features they have to try to give different input in the search bar and verify the results and check if the feature works properly.