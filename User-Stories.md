## 1. Home Page, Login, Signup, Logout

* If I'm not logged in I expect to see a home page with a header that includes options to sign-up, log-in, as well as tab to redirect to more information on the page.
* If I'm logged in, I expect a personalized feed page which includes a header that includes an option to see my own stories, write a new one, as well as a drop-down menu to log out.
* If I press the button to log-in or sign-up, I expect a modal form to pop up which will only let me proceed if I can submit the forms passing it's validators.
* If I press on the about page, I expect the site to redirect me to a page with information on the site and it's creators.
* If I log in, I expect to be redirected to my personalized feed page.
* If I log out, I expect to be redirected to the general home page.

## 2. Stories

* If I'm logged in, I an option to view all of my stories, with an option to edit/delete them and an option to add another story.
* If I choose to add a story, I expect a redirect to a form page which requires a TITLE, STORY, and PICTURE input field. As well as a publish button in the header to submit the form. 
* If I click to edit a story, I expect it to redirect to the same form page as adding a story, but with the input fields prepopulated with the previous information.  
* If I choose to delete a story, I expect a confirmation modal to pop up which allows me to either cancel or delete. Cancel should just close the modal while the delete should render my personalized feed without the deleted story. 
* Clicking on any story should redirect me to the specific story page with the story in the middle and the story's creator info on the right. 

## 3. Comments

* While logged in and on a story's individual page, I should have an option to comment, which opens up a comment section with a comment box to submit new comments and the story's current comments rendered underneath. 
* Once I submit my comment, the story's comments underneath should render with the new comment added to the bottom. 
* If I am the creator of a comment, I should have a button that allows me to delete the comment and render the comments lists without the deleted comment included.

## 4. Follows + Feed

* If I am logged in I expect to see a personalized feed of stories.
* I expect this personalized feed to come with a sidebar that allows me to see my created stories, create a new story, as well as a drop down menu to log out. 
* I expect the middle of the feed to have a list of stories as well as an option to filter only the stories of users we follow at the top.
* I expect the right side of feed to have a search bar and a Staff Picks list of more stories. 

## 5. Claps

* I expect every individual page to have a counter keeping track of the number of claps + comments for the specific page.
* Also, expect every individual comment to have the same counter.
* If I click on the clap button, I expect the number of claps to increase by 1 and render that information immediately. 