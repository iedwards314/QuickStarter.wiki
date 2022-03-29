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

## Businesses (Projects) - (CRUD)

### Create Business

- As a logged in user, I want to be able to start a business in order to develop a financing event.
  - While on any page of the site:
    - I can click a button in the Nav bar that takes me to a form to create a business.
        - Purpose: I can easily start a business at any time.

### Modify a Business

- As a logged in user, I want to be able to modify a business in order to keep my businesses operations current.
  - While on any page of the site:
    - I can click a button in the Nav bar that takes me to a page that lists all of my businesses.
    - I can click an edit button next to the business listing that takes me to an edit business form with pre-populated info
    - I can modify certain fields and submit to show an updated business
        - Purpose: I can easily update a business at any time

### View list of Businesses

- As a logged in user, I want to be able to modify a business in order to keep my businesses operations current.
  - While on any page of the site:
    - I can click a button in the Nav bar that takes me to a page that lists all of my businesses.
        - Purpose: I can easily see all of my businesses at any time

### Declare Bankruptcy (Delete) a Business

  - While on any page of the site as a logged in user:
    - I can click a button in the Nav bar that takes me to a page that lists all of my businesses.
    - I can click an Bankruptcy button next to the business listing that takes me to an edit business form with pre-populated info
    - I can confirm I wish to declare bankruptcy for my business
        - Purpose: I can easily remove a business at any time

## Financings & Supporter Rewards (CRUD)

### Create a Financing Project

- As a logged in user, I want to be able to create a financing event for my business.
  - While on any page of the site:
    - I can click a button in the Nav bar that takes me to a page that lists all of my businesses.
    - I can click on the image of the business to take me to the specific business page.
    - I can click a button that allows me to create a financing project via a form
    - I fill out the required information and submit, then I can see the event on the specific business page
        - Purpose: I can easily create a financing project for my business

### View a Financing Project

- As a logged in user, I want to be able to create a financing event for my business.
  - While on any page of the site:
    - I can click a button in the Nav bar that takes me to a page that lists all of my businesses.
    - I can click on the image of the business to take me to the specific business page.
    - While on that page I can see all financing projects related to this business
        - Purpose: I can easily view a financing project for my business

### Update a Financing Project
- As a logged in user, I want to be able to update a financing event for my business.
  - While on any page of the site:
    - I can click a button in the Nav bar that takes me to a page that lists all of my businesses.
    - I can click on the image of the business to take me to the specific business page.
    - While on that page I can see all financing projects related to this business and can click the active project
      - I can modify an active project (like end date or other information)
        - Purpose: I can easily update a financing project for my business

### Delete a Financing Project
- As a logged in user, I want to be able to delete a financing event for my business.
  - While on any page of the site:
    - I can click a button in the Nav bar that takes me to a page that lists all of my businesses.
    - I can click on the image of the business to take me to the specific business page.
    - While on that page I can see all financing projects related to this business and can click the active project
      - I can delete an active project (forfeiting all contributions) via a button (confirmation required)
        - Purpose: I can easily delete a financing project for my business

### Add a user Financing Post
- As a logged in user, I want to be able to add support a financing event for a business.
  - While on a business page with an active financing:
    - I can click a button that allows me to go to a financing support form
    - I fill out the needed information and post the amount of my contribution
    - Depending on the amount of support I can receive rewards 
        - Purpose: I can easily support an active financing project for a business

### Delete a user Financing Post
- As a logged in user, I want to be able to remove support on a financing event for a business.
  - While on a business page with an active financing:
    - I can click a button that allows me to cancel my financing (confirmation needed)
    - This will remove any achieved rewards from this contribution
        - Purpose: I can easily remove support for an active financing project for a business

### View a user Financing Posts
- As a logged in user, I want to be able to view all of my support for different financing events 
  - I can click a button in the nav bar that takes me to page that lists my supported financings (active and past)
    - I can click a button that allows me to cancel my financing (confirmation needed) if in the active section
        - Purpose: I can easily view support for an active financing project for a business

## Search

### Search functionality

  - While on any page of the site:
    - I can click a search bar in the Nav bar, enter in search parameters and hit "enter" or click a "search" button
    - I can view a list of businesses matching the search parameters
        - Purpose: I can easily find a list of businesses based on that search at any time

## Categories / Discover Feature

### Categories / Discover Feature functionality

  - While on any page of the site:
    - I can click a *category* link or click *discover*
    - I can view a list of businesses matching the category button or see a list of categories when I click discover
        - Purpose: I can run larger searches for businesses matching category requirements

## Follow Project (Bonus)

## Payments (Bonus)