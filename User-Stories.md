# User Stories

## 1. Home Page, Login, Signup, Logout

* Users not logged in will land on the home page which includes a header for signing in / logging in as well as as an about page.
* Logged-in Users will land on a personalized feed page which which includes a header to see their own stories, write a new story, and a drop-down menu to log out.
* Pressing login or signup will open a modal form with validators that will allow user to proceed. 
* Pressing on the about page will redirect to page with information on the site and it's creators.
* After logging in, a user will be directed to a personalized feed page.
* After logging out, a user will be directed back to the start home page.

## 2. Stories

* Logged in users can view feed with their stories with options to edit/delete them as well as an option to add a story. 
* Adding story redirects to form page which requires a TITLE, STORY, and PICTURE input fields. As well as a publish button in the header to submit form. 
* Edit story redirects you to same form page as adding story except the input fields are prepopulated.
* Delete story opens model to confirm deletion with cancel + delete button. Cancel button closes modal. Delete button deletes story and renders personalized feed without the deleted story. 
* Clicking on a story in the feed will redirect to specific story page with story in the middle and the story's creator on the right. 

## 3. Comments

* From the specific story's individual page, logged-in users will have a comment button, which opens up a comment section with a comment box to submit new comments and the story's comments rendered underneath. 
* Upon submitting a comment the story's comments underneath should render with the new comment added to the bottom. 
* If the logged-in user owns the comment, they have a button which gives them an option to delete the comment. 
* Upon comment deletion, comments should render without the deleted comment. 

## 4. Follows + Feed

* Logged in users will see a personalized feed.
* This feed will have an sidebar on the left to see their own stories, create a story, and log out.
* The middle of the feed will have a list of stories as well as an option to filter only the stories of users we follow at the top.
* Right side of feed will have search bar and a Staff Picks list of more stories. 

## 5. Likes

* All individual story pages will have a counter for the amount of likes + comments.
* Clicking the likes button will increase the amount of likes and render it immediately. 