# User Stories

## Users

### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the /signup page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
        - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form 
      with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
        - So that I can seamlessly access the site's functionality.
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with 
      my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup 
  and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the /signup or /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
        - So that I can test the site's features and functionality without needing to stop and enter 
          credentials.

### Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to the home page.
        - So that I can easily log out to keep my information secure.

## Financing Project (CRUD)

### Create a Financing Project

- As a logged in user, I want to be able to create a financing event.
  - While on any page of the site:
    - I can click a button in the Nav bar that takes me to a page that lists all of my projects.
    - I can click a button that allows me to create a financing project via a form
    - I fill out the required information and submit, then I can see the event on the specific project page
        - Purpose: I can easily create a financing project

### View a Financing Project

- As a logged in user, I want to be able to create a financing event
  - While on any page of the site:
    - I can click a button in the Nav bar that takes me to a page that lists all of my projects.
    - I can click on the image of the project to take me to the specific project page.
        - Purpose: I can easily view a financing projects

### Update a Financing Project
- As a logged in user, I want to be able to update a financing event
  - While on any page of the site:
    - I can click a button in the Nav bar that takes me to a page that lists all of my projects.
    - I can click on the image of the project to take me to the specific project page.
      - I can modify an active project (like end date or other information)
        - Purpose: I can easily update a financing project

### Delete a Financing Project
- As a logged in user, I want to be able to delete a financing event
  - While on any page of the site:
    - I can click a button in the Nav bar that takes me to a page that lists all of projects.
    - I can click on the image of the project to take me to the specific project page.
      - I can delete an active project (forfeiting all contributions) via a button (confirmation required)
        - Purpose: I can easily delete a financing project

## Financial Backing and Rewards (CRUD)

### Add a contribution
- As a logged in user, I want to be able to add support a financing project
  - While on a project page with an active financing:
    - I can click a button that allows me to go to a financing support form
    - I fill out the needed information and post the amount of my contribution
    - Depending on the amount of support I can receive rewards 
        - Purpose: I can easily support an active financing project

### Delete a contribution
- As a logged in user, I want to be able to remove support on a financing event
  - While on a project page with an active financing:
    - I can click a button that allows me to cancel my financing (confirmation needed)
    - This will remove any achieved rewards from this contribution
        - Purpose: I can easily remove support for an active financing project

### Edit a contribution
- As a logged in user, I want to be able to edit support on a financing event
  - While on a project page with an active financing:
    - I can click a button that allows me to edit my financing (confirmation needed)
    - This will update any achieved rewards from this contribution
        - Purpose: I can easily edit support for an active financing project

### View a user Financing Posts
- As a logged in user, I want to be able to view all of my support for different financing events 
  - I can click a button in the nav bar that takes me to page that lists my supported financings (active and past)
    - I can click a button that allows me to cancel my financing (confirmation needed) if in the active section
        - Purpose: I can easily view support for an active financing project for a business

## Search

### Search functionality

  - While on any page of the site:
    - I can click a search bar in the Nav bar, enter in search parameters and hit "enter" or click a "search" button
    - I can view a list of projects matching the search parameters
        - Purpose: I can easily find a list of projects based on that search at any time

## Categories / Discover Feature

### Categories / Discover Feature functionality

  - While on any page of the site:
    - I can click a *category* link or click *discover*
    - I can view a list of projects matching the category button or see a list of categories when I click discover
        - Purpose: I can run larger searches for projects matching category requirements

## Follow Project (Bonus)

### Follow a Project (CREATE)
- As a logged in user, I want to be able to follow a financing project
  - While on a project page
    - I can click a button that allows me to follow the project
        - Purpose: I can easily follow an active financing project

### Unfollow a Project (DELETE)
- As a logged in user, I want to be able to stop following a financing project
  - While on a project page
    - I can click a button that allows me to unfollow the project
        - Purpose: I can easily unfollow an active financing project

### View Followed Projects (VIEW)
- As a logged in user, I want to be able to view all the projects I follow
  - While on a project page
    - I can click a button that allows me to follow the project
        - Purpose: I can easily follow an active financing project

## Payments (Bonus)

### Create a payment method
- As a logged in user, I want to be able to pay for my project support by adding personal payment data
  - While on any page
    - I can click a nav button that allows me go to a payment method page
    - I can fill out the required information and click save to store my payment data
        - Purpose: When I post support for a financing project I want to confirm my payment data

### Delete Payment Method
- As a logged in user, I want to be able to remove payment information
  - While on a any page
    - I can click a button that allows me to go to a payment method page
        - Purpose: I can easily remove payment information

### View Payment Methods
- As a logged in user, I want to be able to view all of my payment methods
  - While on any page
    - I can click a button that allows me to got to a payment method page
        - Purpose: I can easily view all payment information

## Comments (Bonus)

### Create a comment
- As a logged in user, I want to be able to comment on a project
  - While on the financing project page, I can click on a button and a comment form/model comes up
  - I can write a comment and submit the comment to create it
        - Purpose: When I want to comment on a project I can

### Delete a Comment
- As a logged in user, I want to be able to remove my comment(s)
  - While on the financing project page, I can click on a button to delete my comment
    - I can click a button that allows me to remove my comment
        - Purpose: I can easily remove comments

### View Comments
- As a logged in user, I view comments on a project
  - While on the financing project I can see a list of comments
    - Purpose: I can easily view all comments

## Updates (Bonus)

### Create an update
- As a logged in user, I want to be able to update on my own project
  - While on the financing project page, I can click on a button to bring up an update form
  - I can write a comment and submit the comment to create it
        - Purpose: When I want to comment on a project I can

### Delete an update
- As a logged in user, I want to be able to remove my update(s)
  - While on the financing project page, I can click on a button to delete my update on my project
    - I can click a button that allows me to remove my update
        - Purpose: I can easily remove updates on a project I own

### View update
- As a logged in user, I view updates on a project
  - While on the financing project I can see a list of updates
    - Purpose: I can easily view all updates