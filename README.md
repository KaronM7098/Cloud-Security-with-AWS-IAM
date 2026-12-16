# Cloud-Security-with-AWS-IAM

### Introducing Today's Project! October 2026

A project based off a project template from Nextwork.ai 

##### URL: https://nextwork.ai/projects/51a5fd24-7458-58a6-8653-9b90119a0e4a?track=high



## Project overview

In this project, I will demonstrate... I'm doing this project to learn user management with AWS IAM policies to access EC2 Instances

#### Tools and concepts

Services I used were within the Root User's IAM Console which were the IAM user groups, Policies, IAM users, Policy Simulator, and EC2 instance creation. Key concepts I learnt included what are some of the best practices to test IAM policies and how to manage collections of users.


#### Project reflection

This project took me approximately 2-3 hours. The most challenging part was navigating the platform as it was the first time interacting with AWS resources. It was most rewarding to finally see everything working and to see how this process can mirror what a professional does in the actual field.

I chose to do this project today because I want to be well-versed in cloud and security while interacting with Amazon's resources. Something that would make learning with NextWork even better is actively taking notes and checking out all of the resources that they offer at their disposal.

## Tags

#### What I did in this step

In this step, I will boost computer power by using one of Amazon's resources known as EC2 Instances

#### Understanding tags

Tags are useful for filtering and for usage in user management through policies as EC2 instances will be able to allow or deny Users to them depending on their tag values

#### My tag configuration

The tags names are Env as for the type of environment for the EC2 instances and the value of them are either production or development depending on the EC2 instance's purpose.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/bdaa357e-dbe0-44b0-99f6-94bdbf46aa57" />



## IAM Policies

#### What I did in this step

In this step, I will use AWS's IAM to create a policy to allow for the Intern to access the development EC2 instance and not the production one

#### Understanding IAM policies

IAM Policies are ways to manage the roles and permissions of users as a whole

#### The policy I set up

For this project, I’ve set up a policy using JSON

#### Policy effect

I’ve created a policy that Allows all the available actions in the Development ec2, allow the describing action too all of the ec2s and also deny the ability to delete and create tags for all of them.

#### Understanding Effect, Action, and Resource

The Effect, Action, and Resource attributes of a JSON policy means what effect or outcome the policy will incorporate (to allow or deny), which actions are allowed or denied, and what EC2 resources does this policy apply to

#### My JSON Policy

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/9cf1d68b-219b-4068-a198-ac8d5007cc20" />



## Account Alias

#### What I did in this step

In this step, I will create an Account Alias for the intern so that they can access the platform easier

#### Understanding account aliases

An account alias is a url that replaces the account id that allows for an IAM user to access and account

#### Setting up my account alias

Creating an account alias took me 3 minutes Now, my new AWS console sign-in URL is https://nextwork-alias-karon.signin.aws.amazon.com/console

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/b243b088-2056-4576-b38f-dd1fd2ff338b" />



## IAM Users and User Groups

#### What I did in this step

In this step, I will set up IAM groups for IAM users and an IAM user for the new intern

#### Understanding user groups

IAM user groups are collections of IAM users to apply policies and manage them as a whole

#### Attaching policies to user groups

I attached the policy I created to this user group, which means the rules within the policy apply to all of the IAM users within the group

#### Understanding IAM users

IAM users are users that are under management by a root user. They have their own access to the console which can be through Account Aliases or through other measures

## Logging in as an IAM User

#### Sharing sign-in details

The first way is through a csv file that can be downloaded or through emailing sign in instructions

#### Observations from the IAM user dashboard

Once I logged in as my IAM user, I noticed some of my permissions being denied, such as access to the cost and usage metrics for the instances and access to security.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/67aeff64-bc11-49f4-bcfc-51dac9d9e396" />



## Testing IAM Policies

#### What I did in this step

In this step, I will test the IAM user's access to resources through accessing their account

#### Testing policy actions

I tested my JSON IAM policy by attempting to stop both the production and development EC2 instances from an IAM user account using the stop instance action

#### Stopping the production instance

When I tried to stop the production instance, it showed an error popup because the account that I am currently in has no access to the production EC2 instance

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/89652d86-ce9c-4411-92c7-1adcd2361854" />



## Stopping the development instance

Next, when I tried to stop the development instance it successfully went through because the current IAM user has been added to a IAM user group policy that allows for them to perform actions on the development EC2 instance

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/34219e84-665d-4bbf-aeb6-4bfb3f422075" />



## IAM Policy Simulator

To extend my project, I'm going to use the policy simulator because it will be a less disruptive way to validate and test policies without affecting actual production resources

#### Understanding the IAM Policy Simulator

The IAM Policy Simulator is a great way to test how group policies affect different actions that the IAM user is allowed and denied too.

#### How I used the simulator

I set up a simulation for the testing of group policies on an Intern's IAM account and the results for it were that they were not able to stop Instances or delete tags from all of the EC2 resources at hand however they were allowed to stop the development EC2 instance because of the policies specificities.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/f290f3e5-42df-4115-b8a0-d7976c9b77b0" />
