Welcome to the Project1 wiki!
Search 
In the search, we have two main tasks to perform. They are
* On the home page, we have to display the books we have available in the database.
* The second task is to insert a search bar that can search the book based on the different attributes of the book
# performing the first task
we have to use the SQLAlchemy query to select all the books from the database.
* The query in the SQL would look like the "**Select * form book**" if the table name in the books.
* The same query in the SQLAlchemy can be performed in two type
1. In this first format, the SQL query would be given as it in command using SQLAlchemy "**db.execute("SELECT * FROM books).fetchall()**"
2. In the second format, the SQL query can be further simplified into"**books = books.query.all()**" which will fetch all the books with details.
Then the data is given to the HTML page which renders into the web browser.