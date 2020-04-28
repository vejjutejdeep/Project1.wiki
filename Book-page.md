# Book page
Book page is a web page which shows the detailed description of a book. When an user searches for a book and clicked on the specific book, the new web page i.e book page should be opened.
It contains the following details of a book:
* Author
* Title
* Publication year
* ISBN number

## Back end:
For doing this task we need to sort the book details using ISBN number. The reason why I choose ISBN number is, its the unique number in the database.
* When the user clicks on the separate book, it will redirect to book page using the ISBN number.
* I took the ISBN number and wrote the query **SELECT books."ISBN_number" AS "books_ISBN_number", books.name AS books_name, books.author AS books_author, books.publication_year AS books_publication_year **
**FROM books **
**WHERE books."ISBN_number" = ISBN_number**
