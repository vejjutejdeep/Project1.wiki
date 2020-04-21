# BOOK- REVIEW SUBMISSION:


Feature: To display the reviews of that book on the book page, if the user has not given any review then he will get an option for review submission with the rating.
How to do
 ## DATA MODEL:
1. Initially to create a data model with attributes as(USER_NAME, ISBN, REVIEW, RATING).
2. To establish a link between the newly created data model with the books model with the ISBN attribute.
3. To add an option to write the review by checking the USERNAME in DB with respect to the ISBN then the option will be displayed.

## FRONT END:
1. The book page when displayed will contains the reviews in the form list with rating one by one.
2. if the user hasn't reviewed the book will have a review button expands the comment box with a rating scale from 1 to 10 beside it and a submit button in the comment box will be displayed.
3. The list of reviews will be displayed on the book page with the first review belongs to the user who has logged in.
4. The list will be displayed based on the latest submitted.
5. Reviews will be displayed in the count of 10 per page and will have an option at the bottom "More reviews" by limiting the content.

## SERVER SIDE:
1. Once the review is submitted, then the review is added to the data model.
2. it will reload the page and will display the review added in the list of reviews and the review button option will get removed.