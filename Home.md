# Welcome to the phpbbCognitoAuth wiki!

This extension is still under development and is not ready for production user.

## Target Abundance 
It is assumed that users of this extension will be familiar with the process of adding removing extensions to phppBB and are familiar with Amazon Web Services (AWS). The configuration of AWS services is beyond the scope of this Wiki, but hints will be added over time.

## Prerequisites
* An AWS Account (Free Tire is sufficient)
* A Identity and Access Management (IAM) user with appropriate policies assigned, this will be a subset of the following policies (TBA).
    + AmazonCognitoDeveloperAuthenticatedIdentities
    + AmazonCognitoReadOnly
    + AmazonCognitoPowerUser
    + AmazonESCognitoAccess

## AWS Cognito

This extension is dependant on AWS Cognito, the basic configuration of which is handled by the extension once the credentials for the IAM user are configured in the ACP. For more advanced configuration using the Amazon Cognito Hosted UI for Sign-Up and Sign-In configuration is via the AWS Console (Note: support for using the Hosted UI is not currently implemented).