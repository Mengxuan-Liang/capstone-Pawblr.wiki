# Users
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
> * When I'm on the `/signup` page:
> > * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
> > * I would like the website to log me in upon successful completion of the sign-up form.
> > > * So that I can seamlessly access the site's functionality
> * When I enter invalid data on the sign-up form:
> > * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
> > * So that I can try again without needing to refill forms I entered valid data into.
## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
> * When I'm on the `/login` page:
> > * I would like to be able to enter my email and password on a clearly laid out form.
> > * I would like the website to log me in upon successful completion of the lob-up form.
> > > * So that I can seamlessly access the site's functionality
> * When I enter invalid data on the log-up form:
> > * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
> > > * So that I can try again without needing to refill forms I entered valid data into.
## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
> * When I'm on either the `/signup` or `/login` pages:
> > * I can click on a Demo User button to log me in and allow me access as a normal user.
> > > * So that I can test the site's features and functionality without needing to stop and enter credentials.
## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
> * While on any page of the site:
> > * I can log out of my account and be redirected to a page displaying recent DumPosts.
> > > * So that I can easily log out to keep my information secure.
## 1. Posts
## Create DumPosts
* As a logged in user, I want to be able to post new DumPosts.
> * When I'm on the `/new` page:
> > * I can write and submit a new DumPost.
> > > * So that I can share my thoughts and memes.
## Viewing DumPosts
* As a logged in user, I want to be able to view a selection of the most recent DumPosts.
> * When I'm on the `/dumposts` page:
> > * I can view all DumPosts and their associated labels, DumComments and DumLikes.
> > > * So that I can read and interact with the thoughts and memes of other users, and add my own thoughts and memes in the DumComments.
> * When I'm on the `/blog` page:
> > * I can view my own DumPosts and their associated labels, DumComments and DumLikes.
## Updating DumPosts
* As a logged in user, I want to be able to edit my DumPosts by clicking an Edit button associated with the DumPost.
> * When I'm on the `/blog` page:
> > * I can click "Edit" to make changes to DumPosts I have posted.
> > > * So that I can fix any errors I make in my DumPosts.
## Deleting DumPosts
* As a logged in user, I want to be able to delete my DumPosts by clicking a Delete button associated with the DumPost.
> * When I'm on the `/blog` page:
> > * I can click "Delete" to permanently delete a DumPost I have posted.
> > > * So that when I realize I shouldn't have publicly said something, I can easily remove it.
## 2. Comments
## Create Comments
* As a logged in user, I want to be able to post new comments.
> * When I'm on the `/dumposts` page:
> > * I should be able to click on the "create comment" button.
> > * I can write and submit a new comment on a DumPost.
> > * So that I can share my comments with the other users about that DumPost.
## Viewing Comments
* As a logged in or logged out user, I want to be able to view a selection of the most recent comments on a DumPost.
> * When I'm on the `/dumposts` page:
> > * I should be able to see all the comments and the number of comments a DumPost has received.
> > > * So that I can understand the popularity of the DumPost.
> > > * So that I can read and interact with the thoughts and memes of others.
## Updating Comments
* As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the DumPost.
> * When I'm on the `/dumposts` page:
> > * I can click "Edit" to make changes to comments that I have posted.
> > > * So that I can fix any errors I make in my comments.
## Deleting Comments
* As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the DumPost.
> * When I'm on the `/dumposts` page:
> > * I can click "Delete" to delete a comment I have posted.
> > > * So that when I realize I shouldn't have publicly said something, I can easily remove it.
## 3. Likes
## Viewing Likes
* As a logged in user, I want to be able to view the likes on a DumPost.
> * When I'm on the `/dumposts` page:
> > * I should be able to see the likes button lighted up if I've already liked this DumPost.
> * When I'm on the `/likes` page:
> > * I should be able to see all the DumPosts that I like.
## Liking a DumPost
* As a logged in user, I want to be able to like a DumPost.
> * When I'm on the `/dumposts` page:
> > * I can click the "Like" button to add my like to a DumPost.
> > > * So that I can express my appreciation for the content.
## Unliking a DumPost
* As a logged-in user, I want to be able to unlike a DumPost that I previously liked.
> * When I'm on the `/dumposts` or `/likes` pages:
> > * I can click "Unlike" to permanently delete a Like I have added.
> > > * So that I can change my mind about my appreciation for the content.
## 4. Follows
## Viewing Follows
* As a logged-in user, I want to be able to view the list of users I follow.
> * When I'm on the `/follow` page:
> > * I can see a list of users I follow.
> > * So that I can keep track of the content creators I am interested in.
## Following a User
* As a logged in or logged out user, I want to be able to follow another user.
> * When I'm on the `/users/:id` page:
> > * I can click the "Follow" button to start following that user.
> > > * So that I can stay updated with their posts and activities.
## Unfollowing a User
* As a logged-in user, I want to be able to unfollow a user I am currently following.
> * When I'm on the `/users/:id` or `/follow` pages:
> > * I can click "Unfollow" button to stop following that user.
> > > * So that I can manage who I receive updates from.
## 5. Labels
## Viewing Labels
* As a logged in user, I want to be able to view labels on DumPosts.
> * When I'm on the `/dumposts` or `/blog` pages:
> > * I should be able to see a list of labels associated with DumPosts.
> > * So that I can understand the context or themes of the DumPost.
## Adding Labels
* As a logged in or logged out user, I want to be able to add labels to my posts.
> * When I'm on the `/blog` page:
> > * I can click the "Add Label" button and input a new label.
> > > * So that I can categorize or tag my photos for better organization and searchability.
## Updating Labels
* As a logged in user, I want to be able to update the labels on my posts.
> * When I'm on the `/blog` pages:
> > * I can click "Edit Label" to make changes to the existing labels.
> > > * So that I can keep the labels relevant as my needs change.
## Deleting Labels
* As a logged in user, I want to be able to delete labels from my posts.
> * When I'm on the `/blog` page:
> > * I can click "Delete Label" button to remove a label from the post.
> > > * So that I can remove outdated or incorrect labels from my photos.
## 6. Search
## Searching for DumPosts
* As a logged-in user, I want to be able to search for specific DumPost.
> * When I'm on the `/search` page:
> > * I can enter search keywords in the search bar.
> > * I can see a list of DumPosts that match my search query.
> > > * So that I can easily find posts that are relevant to my interests.
## Viewing Search Results
* As a logged in or logged out user, I want to be able to view the results of my search query.
> * When I'm on the `/search/results` page:
> > * I can browse through the search results, organized by relevance or date.
> > > * So that I can quickly find the content I am looking for.