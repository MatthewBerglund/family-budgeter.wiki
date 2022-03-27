Welcome to the family-budgeter wiki!

## Step 1

We aim for the app to be useful for Mat:

- We only have a single (monthly) budget; the user can not edit it yet (hardcoded)
- The user can add/remove expenses (not edit)
- The user can see the difference between this month's expenses and budget

![image](https://user-images.githubusercontent.com/1439041/160273186-ed5936d8-a6d4-4cbf-b02b-7403fa2d07e3.png)

**Technical constraints**

- We use React
- We use bootstrap
- We persist using mostash (implemented & hosted by Tom, I added the documentation in the Wiki)

# User Input

## Mat

I must be able to:

- Create at least one budget (if I'm budgeting for my family I will pretend we are one person)
- Set my monthly income
- Edit my monthly income
- Add expenses individually
- Edit expenses individually
- Remove expenses individually
- Create at least one savings plan
- Set the monthly rate at which I want to save, either as a fixed amount or a percentage of my income
- Edit the monthly rate at which I want to save
- Remove the savings plan
- See at a glance how much money I have available for non-essential spending this month

## Giu

Only one user:
As a User I want to enter my income & expenses in order to get an overview on my budget. 
As a User I want to set savings goals in order to see whether I can achieve them based on my budget. 
As a User I want to see what is left of my budget after expenses and saving goals in order to make decisions

Group of Users:
As a User I want to share my budget with other users in order to create a group budget. 
As a User I want to create group saving plans in order to see whether I can achieve them based on the my group budget
As a User I want to see what is left of my budget after expenses and group saving goals in order to make decisions
