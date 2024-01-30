# User Stories

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
When I'm on the /signup page:
> * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
> * I would like the website to log me in upon successful completion of the sign-up form.
> > * So that I can seamlessly access the site's functionality
> * When I enter invalid data on the sign-up form:
> * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
> > * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
When I'm on the /login page:
> * I would like to be able to enter my email and password on a clearly laid out form.
> * I would like the website to log me in upon successful completion of the lob-up form.
> > * So that I can seamlessly access the site's functionality
> When I enter invalid data on the log-up form:
> * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
> > * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
When I'm on either the /signup or /login pages:
> * I can click on a Demo User button to log me in and allow me access as a normal user.
> > * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
* While on any page of the site:
> * I can log out of my account and be redirected to the landing page.
So that I can easily log out to keep my information secure.

## 1. Send/Receive Payments
### Send/Receive Payments
* As a logged in user, I want to be able to send a transaction.

> * When I'm on the ```/``` page:
> > * I will be able to send a transaction from the logged in account to another users account.

### Viewing Transactions
* As a logged in user, I want to be able to view all my transactions.

> * When I'm on the ```/``` page:
> > * I can view the logged in users transaction history, under the History Section.

> * When I'm on the ```/``` page:
> > * I can view all transactions of people the logged in user is currently following, under the Public section.

### Updating Transactions
* As a logged in user, I want to be able to update a transaction. Transactions can only be updated if the transaction is less than 30 seconds old.

> * When I'm on the ```/``` page:
> > * An update button will temporarily appear on a new transaction for 30 secs, allowing you to update the transaction between parties.

### Deleting Transactions
* As a logged in user, I want to be able to delete a transaction. Transactions can only be deleted if the transaction is less than 30 seconds old.

> * When I'm on the ```/``` page:
> > * A delete button will temporarily appear on a new transaction for 30 secs, allowing you to remove the transaction between parties.

## 1. Payment Methods
### Saving Payment Methods
* As a logged in user, I want to be able to save a users payment method.

> * When I'm on the ```/``` page:
> > * I will be able to send a transaction from my account to another users account.

### Viewing Other Payment Methods
> As a logged in user, I want to be able to view all my payment methods.

> * When I'm on the ```/``` page:
> > * I can view all payment methods for the logged in user in a dropdown.

### Updating Payment Methods
* As a logged in user, I want to be able to update payment methods.

> * When I'm on the ```/``` page:
> > * An update popup will show and allow you to change that payment method.

### Deleting Payment Methods
* As a logged in user, I want to be able to delete a payment method.

> * When I'm on the ```/``` page:
> > * The same popup that allows you to update will let you delete a payment method>