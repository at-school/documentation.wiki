## Auth Flow
### Register
#### Register Page
On the register page, only the school administrator can register an account. When registering, always check if someone has already register for the school. If it does exist, prevent the user from making a new account.

##### Avoiding school repetition
When a person makes an account as an administrator, take the user to a page which contains a form that the user can fill in all the information about the school. 

After submitting the form, someone with admin access has to review the information. If all the information are correct and there isn't any duplication in the school, that user will be granted access to @ school as an administrator.

#### How to create other types of account?
##### School Administrator
School Administrator can invite other people to make accounts by typing their emails into a provided text box, or uploading a txt file containing their emails. The system will then send out links to create account to every single email that is provided. With that link, people can activate accounts and fill in personal information.
##### Teacher
Teachers can send out creating account emails to their students.
##### Student
Students can't send out any emails for creating account. 

### Sign In
All users sign in using the way they normally do.

## Access Levels
We have a middleware validating every request. By that, we can authenticate to see which user is which. To differentiate users, we have three different access levels:
- Student Access - 1
- Teacher Access - 2
- School Administrator - 3

## Models structure
We have a single table called Token for storing all generated tokens. This table has the following attributes:
- refreshToken
- accessToken
- purpose (ACCOUNT_CONFIRMATION, ACCOUNT_ACCESS, PASSWORD_RESET)
- blacklisted

### How token works?
Whenever creating a new token, give it a purpose, and then add it to the token table. Next time, when requesting using that token, check if the token is blacklisted.

For the case where we both use accessToken and refreshToken, we generate accessToken, dispatch it to the client side (user). If the user wants to make request, he has to use that accessToken. Provided that fetching using accessToken is successful, return the appropriate data. If it's not, on the client side, ask the user to get a new accessToken by sending refreshToken to the server. Once the user has new accessToken, he can then use that to get data from the server.