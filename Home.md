# Welcome to the Library Management System

The Library management system is developed using the MEAN stack has the several functionalities like Adding, Editing, Deleting and also can view the details of the Book. The application is developed using the Express Js and Node as the backend which are used to create the API’s needed to get, post, update and delete the books. In order to save or update the Books data we used the Mongoose Object Data Modelling (ODM) library for MongoDB and Node Js. It manages relationships between data, provides schema validation, and is used to translate between objects in code and the representation of those objects in MongoDB.
In our application we made use of the following Mongo DB cluster url for performing the CRUD operations of the LMS(Library Management System).
mongodb+srv://siri:siri@cluster0-nbpjk.mongodb.net/asedatabase?retryWrites=true&w=majority
  
We used the Angular framework with the Angular Material UI library for the frontend functionality of displaying the Books as a list, individual item and also to create or edit the book data.
GitHub URL: 
https://github.com/chravi414/ASE-LAB8

The below screenshots will explain the different functionalities of the application.
1)	Displaying the Book List:
![Book List](https://user-images.githubusercontent.com/47814502/77865273-1f0a9400-71f3-11ea-8054-33f5a07ca0e7.png)
 

The Book list page will display the few major details of the each book like ISBN number, title and Author name. There are different actions that the user can perform on the each book like viewing the details of each book by clicking on the details icon, can update the book by clicking on the update icon and can delete the book by clicking on delete icon.
	Apart from these, the user can filter the books based on a search term and also can sort the books by clicking on the any of the column headers.
Filtering:
 
![Filtering](https://user-images.githubusercontent.com/47814502/77865276-1fa32a80-71f3-11ea-985c-e73aed7f7d8e.PNG)
Sorting:
![Sorting](https://user-images.githubusercontent.com/47814502/77865277-203bc100-71f3-11ea-8660-8ae8396f54fd.png)

Pagination:
	The user can navigate to any of the page using the pagination provided.
For this, we can specify the number of items to be displayed on the page.
![Pagination](https://user-images.githubusercontent.com/47814502/77865278-203bc100-71f3-11ea-81ba-3c180be21ce4.PNG)

2)	Add New Book:
We can click on the “+” button displayed on the Book List page to add a new book by providing the different details of the book like ISBN, Title, Author and few more details related to the book.
Once we enter all the details, we can click on the save icon to save the book and will be navigated to the Book List page.
![Add new Book](https://user-images.githubusercontent.com/47814502/77865279-203bc100-71f3-11ea-9046-1361cc872211.png)
  

3)	Book Detail Page:
We can see the details of each book by clicking on the details icon in the List page and will be navigated to the Details page of Book where we can have the option to edit or delete the book.
 
![Details of Book](https://user-images.githubusercontent.com/47814502/77865280-20d45780-71f3-11ea-96c6-a0f9ec4a683c.png)
 

4)	Editing the Book:
We can edit the book details by clicking on the edit icon in List page or Details page and can save it again.
 
![Edit the Book](https://user-images.githubusercontent.com/47814502/77865281-20d45780-71f3-11ea-9558-447af1636cbf.png)


5)	Deleting the Book:
The user can delete the book by clicking on the delete icon in the List page or the detail page. 
Once the User clicks on the icon, a confirmation box is displayed to the user and once the user confirms it, the book gets deleted and a notification message is displayed to the user.

![Deleting Book](https://user-images.githubusercontent.com/47814502/77865282-20d45780-71f3-11ea-8bef-6b551a260dba.png)

![Deleted Message](https://user-images.githubusercontent.com/47814502/77865282-20d45780-71f3-11ea-8bef-6b551a260dba.png)

 
