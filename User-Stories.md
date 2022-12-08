# **ANSWERS**

## Create Answer:

* As a logged in user, I want to be able to answer posted questions.

When I’m on the `/questions/:questionId` page:

* I can press a button to create an answer to the question present on the page without being redirected to another page. I can submit a text answer without being redirected and have its relationship to the original question reflected.

## Viewing Answers:

* As either a logged in or unregistered user, I want to be able to read the answer to any given question based on the question ID

When I’m on the `/questions/:questionId` page:

* I can see all of the answers given as replies to the question

## Updating Answers: 

* As a logged in user, I want to be able to update answers that I have given by pressing an edit button.

When I am on a `/questions/:questionId` page that contains an answer that I have given:

* I can click Edit to make permanent changes to the answer I have provided, so that I can give better clarification, correct any typos, or adjust the answer based on new tech.

## Deleting Answers:

* As a logged in user, I want to be able to delete any answer that I have created by clicking a delete button associated with the question answer on the question’s page.

When I am on a question page at `/questions/:questionId` that contains an answer that I have given:

* I can click the “Delete” button on my answer to permanently delete the answer I posted on the question, so if I made a mistake, or felt like a better answer was given, I can not confuse or inhibit the learning of the question asker.

# **QUESTIONS**

## Create Question:

* As a logged in user, I want to be able to post my Question.

When I'm on the `/questions/ask` page:	

* I can write and submit a new Question
* So I can try to find a solution to my current Snack problem

## Viewing Questions: 

* As a logged in or logged out user, I want to be able view a selection of the most recent Questions.

When I'm on `/questions` page:

* I can view  the 15 most recent questions
* So that I can read and interact with the Snack problems others are having currently.

* As a logged in or logged out user, I want to be able to view a specific Question and it's associated answers and votes

When I'm on the `/questions/:questionId` page:

* I can view the content of the Question, as well as the the associated Answers and Votes.

* So that I can read and interact with questions Users are having about Snacks and add my own answers to their solution if I have one as well as upvote or downvote their question based on how good of a question it is.

## Updating Questions:

* As a logged in user, I want to be able to edit my Question by clicking an Edit button associated with the Question anywhere that Question appears.

When I'm on the `/questions/:questionId` page:

* I can click "Edit" to make permanent changes to Questions I have posted.
* So that I can fix any errors I make in my Questions

## Deleting Questions:

* As a logged in user, I want to be able to delete my Questions by clicking a Delete Button associated with the Question anywhere that Question appears.

When I'm on the `/questions/:questionId` page:

* I can click "Delete" to permanently delete a Question I have posted.

* So that when I realize the answer to my question, or change my mind about it being a good question to ask, I can easily remove it.

# **UPVOTES/ DOWNVOTES**

## Create Vote:

* As a logged in user, I want to be able to cast a vote.

When I’m on the `/questions/:questionId` page:

* I can either Downvote or Upvote the best Answer.

* I can Like the Question.

* So that I can interact with the community based on how good of a question was asked, and my thoughts on the best Answer.

## View Vote:

* As a logged in user, or unregistered visitor, I want to be able to view how the community has voted.

When I’m on the `/questions` page:

* I can view the Like score next to the questions themselves.

When I’m on the `/questions/:questionId`:

* I can view the vote score next to the Question with the Like button.

* I can view the vote score next to the Answer with the Upvote and Downvote buttons.

## Update Vote:

* As a logged in user, I want to be able to change my vote.

When I’m on the `/questions/:questionId` page:

* I can change how I voted based on changes on my opinion on the Snack Question.

* I can change how I voted based on changes on my opinion on the Snack Answer.

## Deleting Vote:

* As a logged in user, I want to be able to change my vote.

When I’m on the `/questions/:questionId` page:

* I can remove my vote altogether.

# **USER**

## Sign Up:

* As an unregistered and unauthorized user, I want to be able to sign up for snack overflow via a sign-up form.

When I'm on the `/signup` page:

* I would like to be able to enter my email, and preferred password on a clearly laid out form.

* I would like the website to log me in upon successful completion of the sign-up form.

* So that I can seamlessly access the site's functionality

When I enter invalid data on the sign-up form:

* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

* So that I can try again without needing to refill forms I entered valid data into.

## Log in:

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

When I'm on the `/login` page:

* I would like to be able to enter my email and password on a clearly laid out form.

* I would like the website to log me in upon successful completion of the lob-up form.

* So that I can seamlessly access the site's functionality

When I enter invalid data on the login form:

* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

* So that I can try again without needing to refill forms I entered valid data into.

## Demo User:

* As an unregistered visitor, I would like a button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.

When I'm on either the `/signup` or `/login` pages:

* I can click on a Demo User button to log me in and allow me access as a normal user (ReSeed DemoUser data when Demo User Login Button Is Clicked).
* So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out:

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.

While on any page of the site:

* I can log out of my account and be redirected to the homepage when I press log out.
* So that I can easily log out to keep my information secure.

# **SEARCH**

## Create Search:

* As an authorized and unauthorized user I would like to be able to search keywords that match questions I may be looking for.

While on any page of the website:

* I can input any keyword in the search bar.
* So I can find some answers for questions that closely relate to mine.

If I enter a keyword that doesn’t match any of the questions:

* I would like the website to notify me that nothing matches my search term.
			
## Read Search Results:

* As an authorized and unauthorized user I would like to be able to see a preview of the search result.

While on the search results page:

* I can read the title and preview of the question and how many upvotes it has received.
* So I can figure out which question closely matches my own.


## Update Search Results:

* As a verified and unverified user I would like to be able to add additional words and or query filters to my search.

While on the search results page:

* I can add or remove words from the search field.
* So I can further filter the results returned from my query.
