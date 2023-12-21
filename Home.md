# Data Representation and Querying Project Year 3 2023

***

A forum app that allows users to share content and engage with each other on a wide range of topics

![image](https://github.com/PatrickDuffy1/Y3_DRaQ_Project/assets/101258287/3b078c07-7b55-42a6-9929-57921c375f6a)
***
## Features
### Home Page
* Create post button (if user is signed in)
* List of posts
* Each post will have:
  * An image (if available)
  * The post title
  * The date/time created
  * The user name of the poster
  * Notification if the post has been edited
  * Edit/Delete buttons (if you are signed in as post owner)

### Post Page
* A single post
  * An image (if available)
  * The post title
  * The date/time created
  * The user name of the poster
  * The post contents
  * Notification if the post has been edited
  * Edit/Delete buttons (if you are signed in as post owner)

* Create comment button (if user is signed in)

* A list of comments
  * The date/time created
  * The user name of the commenter
  * The comment contents
  * Notification if the comment has been edited
  * Edit/Delete buttons (if you are signed in as comment owner)

### Sign in Page
* User name / password fields
* Login button
* Create account button
* 'Currently signed in as' notification (if signed in)
* Logout button (if signed in)

### Create account page
* User name / password fields
* Create account button
* 'I already have an account' button

### Create Post, Edit Post, Create Comment, Edit Comment
* Create Post, Edit Post
  * Post title field
  * Post image field
  * Post content field
  * Add/Edit post button

* Create Comment, Edit Comment
  * Comment content field
  * Add/Edit comment button
***
### IMPORTANT: The ability to 'Edit', 'Delete', and 'Create' posts/comments is only available when signed in.
***
## Installation and Running
### Prerequisites
* Node.js

### Installation
* After clone start Command Prompt from root folder.
* cd into the cloned folder 
* Run "npm install"

### Running
* Run "npm start"
* Open "http://localhost:3000/" in browser (if not opened automatically)
* Open a new Command Prompt in the cloned folder
* cd to 'BackEnd' folder
* Run "node server.js"
***
## Requirements Compliance Checklist

The App should use:
1. client side routing. **- Yes**
2. at least four components. **- Yes**
3. the server to read data from the database. **- Yes**
4. the server to write data to the database. **- Yes** (This option is only available when the user is signed in)
5. the server to update and delete data. **- Yes** (This option is only available when the user is signed in)
6. The Application both Client and Server must be structured in standard, organised and consistent fashion. **- Yes**
7. There must be a comment for each non-obvious line of code you add to the project. **- Yes**
8. The submission process must be followed (see below). **- Yes**
9. A User Guide should be added to the wiki section of your GitHub repository. **- Yes**