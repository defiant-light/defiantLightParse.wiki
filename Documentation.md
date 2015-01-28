Welcome to the defiantLightParse wiki!

## Public APIs/Libraries used

**Express**

**Parse**

**Coinbase**
- Used to receive and process bitcoin transactions

**Mandrill**

- Allows for creating, sending, and tracking emails
- We used Mandrill to send buyers their purchased digital content via email attachments

**ChanceJS**

- Creates a randomly generated sequence of numbers, characters, strings, etc.
- Based on the one product we are selling right now, we used ChanceJS to randomly generate short Edgar Allen Poe poems. 

## Application Flow

1. User clicks on the 'Pay with Bitcoin' button.
1. Coinbase will get the order. Once the order has been fully cleared, Coinbase will send a message to the url we provide with some data about the transaction.
1. Url will be set up to extract email of customer, generate content, and put content into the body of an email to send off.
