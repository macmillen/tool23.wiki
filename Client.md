### Item

![Item Interface](https://github.com/macmillen/tool23/blob/master/doc-resources/item_class.png?raw=true)

In the application, an item is something a user uploads to borrow it somebody else.


+ every item is connected to one user
+ has one of two states: available or loaned
+ key part of every transaction

![Item Rental](https://github.com/macmillen/tool23/blob/master/doc-resources/item_rent.png?raw=true)

### Review

Our review system is implemented in the way to fit in our transaction-based "borrow-system".

Every transaction can be reviewed by both included users. Every user has an average review value which gets displayed at his account page.

We decided to use this kind of review system to make sure there are only valid reviews and don't let users manipulate their average score. 

![Review Interface](https://github.com/macmillen/tool23/blob/master/doc-resources/review_class.png?raw=true)

### Transaction

Transactions are the heart of the application. They always exist between two users. One is the giver and one the taker.

![Transaction Interface](https://github.com/macmillen/tool23/blob/master/doc-resources/transaction_class.png?raw=true)

There are three categories of transactions:
+ inbound
+ outbound
+ current

Every time a user requests an item they create an outbound transaction. For the taker user, it is an inbound transaction. By accepting the request the transaction changes to a current one.

A transaction can have three states:
+ pending
+ accepted
+ declined

In the application, a user can find its transactions on the transactions-list. There you can change the view between inbound, outbound and current by using the segment control at the top of the page.

![state_diagram](https://github.com/macmillen/tool23/blob/master/doc-resources/state_diagram.png?raw=true)

### User

To use the application every user has to sign up for an account with the following pieces of information:

![User Interface](https://github.com/macmillen/tool23/blob/master/doc-resources/user_class.png?raw=true)

Accept for the username all the data is saved invisible for other users. The address is saved for two reasons:

1. We calculate the distance to other users to display all articles in your surroundings.
1. After accepting a transaction the address gets displayed for the corresponding user.

![Address Interface](https://github.com/macmillen/tool23/blob/master/doc-resources/address_class.png?raw=true)

In the application, every page is protected so that only valid users can access them. Only the signup page is publicly accessible.