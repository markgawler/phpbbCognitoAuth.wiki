
# Experimental support 
Support of the AWS Cognito Hosted UI is being added this allows login with email address. In the future this could potentially replace the phpBB registration process and allow signup using Google, Facebook, Amazon, etc. 

## Supported Functionality
* Login
* Login with email

## Known Issues
* Logins using both username and email are case sensitive.  
* Login with username uses the phpBB username_clean (which is a normalised lowercase form of the username).
* Users registered through the hosted UI cannot login to phpBB.

## Unsupported
* User Registration
* User Migration 