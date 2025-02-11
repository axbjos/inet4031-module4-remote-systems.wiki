# Step 1 - Clone an Existing Repository to Your Account on the Server

In Lab 2 you created a new GitHub repository.

The repository should be named (unless you deviated from the instructions): inet4031-module2-lab2

## Access the Server

Login to the Ubuntu Linux Server located at:

66.41.52.227

From your computer's terminal prompt:

ssh <yourusername>@66.41.52.227

A **username/password** has been created for you.

Your username will be your UMN ID.  You can find that on the "People" page of the Canvas site. 

Your initial password will be the same as you UMN ID.

Upon logging in, change your password by using the "passwd" command:

```
passwd
```

## Clone Your Repo

Once logged into the server make sure you are in your user's directory.

```
pwd
```

The home directory name should match your username.

Clone the repo using git clone (the below example is the instructor's repo, use YOUR REPO)

```
git clone https://github.com/axbjos/inet4031-module2-lab2.git
```

Use the "cd" command to change into the repo directory.

Then run the "user processing" Python file.

```
python3 user-processing.py
```

## LAB 4 - PART 6 - STEP 1 - SUBMISSION ITEM #1

Take a screenshot of the code WORKING and submit to your submission document.

**End Of Step 1**